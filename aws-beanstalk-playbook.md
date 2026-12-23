# AWS Elastic Beanstalk playbook

How to run a containerised web app on AWS Elastic Beanstalk with RDS Postgres: setup, releases, secrets, logs, alarms, rollbacks and restores. It is the AWS-specific companion to section 14 (Infrastructure, operations and recovery) of [shipping-to-production.md](shipping-to-production.md).

Beanstalk suits a small product: one Docker image, a load balancer, managed TLS, rolling deploys and logs in CloudWatch, without running a cluster. Everything below is scripted in the repository (`deploy/aws/`), so the setup can be read, rerun and rebuilt.

---

## 1. Shape

- **One image per release**, built from the git tag (`git archive v1.2.3 | docker buildx build --platform linux/amd64 ...`), pushed to ECR with the version as its tag. Building from the tag, not the working tree, means production never runs uncommitted code. Pass the commit in as the build id, so the app reports `1.2.3+<commit>`.
- **Docker platform on Amazon Linux 2023**, a single container from ECR (`Dockerrun.aws.json` v1).
- **Load-balanced environment**: an Application Load Balancer with an ACM certificate, one to two instances.
- **RDS Postgres** outside the environment (so rebuilding the environment never touches the data): encrypted, deletion protection, 35 days of point-in-time backups, reachable only from the app's security group, `sslmode=verify-full`.
- **Secrets in Secrets Manager** as `<app>/<VARIABLE>`; the release script maps every one of them into the environment on each deploy. Non-secret settings in a file in the repository, applied on every release.
- **No SSH.** Systems Manager for a shell (Session Manager) and for running support commands in the live container (Run Command).

## 2. Setup checklist

- [ ] A setup script that is safe to run again: ECR repository, service and instance roles, security groups (app, database), the RDS instance, the first secrets, the Beanstalk application.
- [ ] The bundle (`.ebextensions`, `.platform` hooks):
  - health check on the app's `/healthz`;
  - load balancer idle timeout and nginx timeouts longer than the slowest legitimate request, and an nginx body limit that fits the largest upload;
  - **IMDSv2 only**, and containers blocked from the instance metadata service (`169.254.169.254`) in a prebuild hook, on top of the app refusing link-local addresses;
  - the RDS CA bundle downloaded on each instance and trusted by the container (`NODE_EXTRA_CA_CERTS` or equivalent);
  - **rolling deploys with an additional batch**, so capacity never drops during a release;
  - managed platform updates (weekly, minor);
  - logs streamed to CloudWatch, with retention set (400 days covers a yearly audit).
- [ ] HTTPS: an ACM certificate in the same region, validated by DNS (keep the validation record: ACM renews with it), and an HTTPS listener. nginx redirects HTTP to HTTPS and `www` to the apex using `X-Forwarded-Proto`.
- [ ] DNS at Cloudflare (or similar): **CNAME** records to the environment's CNAME, not A records (the load balancer's addresses change), and **DNS only** (no proxy), so the load balancer and the app see visitors' real addresses for rate limits.
- [ ] Alarms (a script, safe to rerun): app and load balancer 5xx, no healthy instance, slow responses, database CPU and CPU credits, low database storage, all emailed through SNS. Confirm the SNS subscription email, or nothing arrives. Rerun the script after rebuilding the environment: the load balancer alarms name the load balancer.
- [ ] An uptime check from **outside** AWS on `/healthz`. Route 53 health checks need their alarm in `us-east-1`; an account that can't use SNS there needs an outside monitor instead.
- [ ] Billing alerts on the AWS account.
- [ ] A restore check script that reads a restored database copy (schema version, row counts, newest rows, no personal data).

## 3. Releasing

```bash
aws login                                   # sessions expire: sign in first
deploy/aws/release.sh 1.2.3
```

- **Expired sessions stop the script at its first AWS call**, before it builds or deploys anything. Sign in again and rerun.
- **Health goes Red for a moment at the end of a rolling deploy with an additional batch**: the new instance is in, and the old one is being terminated, so causes read "incorrect application version on 1 out of 2 instances" and "ELB health failing for 1 out of 2 instances". It turns Green within a minute or two. Wait before acting.
- **Confirm the running version from the app**, not from Beanstalk: the startup line in the app's log (`version 1.2.3+<commit>`), or an endpoint that reports it.
- **Then check:** the home page, `/healthz`, and the app log since startup for errors.
- **Migrations run on start**, and are written so the previous version still runs against the new schema. Then a rollback never needs the database rolled back.

## 4. Operating

- **Logs.** The app's stdout is in CloudWatch under `/aws/elasticbeanstalk/<env>/var/log/eb-docker/containers/eb-current-app/stdouterr.log`. Other groups hold nginx, the deploy engine and the hooks. Query with `aws logs filter-log-events --log-group-name <group> --start-time <ms> --filter-pattern '"text"'`.
- **Support commands** run in the live container through Systems Manager: the script passes its arguments base64-encoded (so quotes and spaces survive), runs `docker exec` on the newest instance, and prints the output. The database stays private.
- **Adding a secret:** create `<app>/<VARIABLE>` in Secrets Manager (paste it on stdin, so it isn't in your shell history), then redeploy the running version.
- **Rotating a provider key:** new key in the provider's console, update the secret, redeploy, revoke the old key.
- **Scaling:** instance count and type are environment settings; the database class changes with a short failover (single-AZ) or none (multi-AZ).

## 5. When things go wrong

- **Roll back:** `release.sh <previous version>`. The image is still in ECR, so it isn't rebuilt.
- **Restore the database:** RDS point-in-time restore always makes a **new** instance (about 20 minutes). Check it with the restore check script, point the `DATABASE_URL` secret at it, redeploy the running version, and keep the old instance for a few days. To recover a few rows, restore to a new instance, copy them across, and leave the app where it is.
- **Test the restore** every six months and after any change to the database setup, and write down the date.
- **An instance that keeps failing health checks:** read the app log for a crash at startup (a missing secret or a migration error), then the deploy engine log.

## 6. Lessons

- **An expired `aws login` looks like a failed release.** It isn't: nothing was built or deployed. Sign in and rerun.
- **Red right after a deploy is usually the old instance leaving.** Read the causes before rolling back.
- **Secrets map by name, so a missing one is silent.** A feature whose key never made it into Secrets Manager is simply off in production. Check the app's startup summary (which features are on) after adding one.
- **Some regions' services aren't available to every account.** SNS in `us-east-1` was blocked for the production account, which broke the Route 53 health check alarm; an outside uptime monitor replaced it.
- **AWS is easy to start and easy to overspend on.** Set billing alerts on day one, and keep the setup scripted so moving elsewhere later is a known amount of work.

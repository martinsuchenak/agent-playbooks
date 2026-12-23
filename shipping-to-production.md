# Shipping a product to production

A template and checklist for taking a product from an idea to paying users. It isn't tied to a language, framework or platform. Copy this file into a new project, fill in the first section, and work down the list.

Labels mark the items that don't apply everywhere:

- **[web]**: products with a browser UI
- **[native]**: mobile (iOS, Android) and desktop apps. Section 16 covers what's different for them.
- **[paid]**: products that charge
- **[api]**: products with a public API, CLI, SDK or integrations
- **[b2b]**: products sold to teams and companies

Everything without a label applies to every product.

Provider-specific detail lives in companion playbooks, linked from the sections they belong to: [Stripe](stripe-playbook.md) (payments), [transactional email](email-playbook.md), [pentests](pentest-playbook.md) and [AWS Elastic Beanstalk](aws-beanstalk-playbook.md).

The most important rule: **most of this is cheap on day one and expensive later.** Tests, the code structure, the audit log, migrations, the admin UI, email templates, the provider seams, the brand and the docs all cost little at the start. Adding them to a live product with users costs a lot more. The [Day one](#1-day-one-before-the-first-feature) section exists because of that rule.

---

## 0. This project

Fill this in first. It is the one page someone new reads.

| | |
|---|---|
| Product | |
| Who it's for | |
| What it does, in one sentence | |
| Platforms | web, iOS, Android, desktop, API/CLI |
| Stack | language, framework, database, hosting |
| Environments | local, test/staging, production, with URLs |
| Domain(s) | app, marketing, email sending domain |
| Brand | name checked (domain, trademark), logo, palette, fonts, where the assets live |
| Email provider | |
| Sign-in | email link / passkeys / password / Google / Apple / other OIDC; two-step |
| Payments | provider (and app store billing for native), plans |
| Bot protection | |
| Error, log and uptime tooling | |
| Security testing | scanners in CI, pentest tool or firm, last pentest date |
| Where the docs live | |
| Who has production access | names, and how they get it |
| Targets | uptime (SLO), recovery time (RTO) and data loss (RPO) |

**Decisions log.** Record each choice that would be expensive to reverse, with the reason, as it is made. Examples: email links instead of passwords; one database; server-rendered pages; invite-only beta.

---

## 1. Day one: before the first feature

These are the foundations. Each one is a small job now and a project later.

### Repository and workflow
- [ ] One command each to run locally, test and build. Note it in the README.
- [ ] Seed data, so a fresh checkout has realistic accounts and content in one command.
- [ ] Branch protection on the main branch: changes go in through PRs that pass CI.
- [ ] CI on every push: typecheck or lint, unit tests, e2e tests, accessibility checks [web], security scans (section 9). Nothing deploys unless CI passes.
- [ ] Releases come from a git tag, built from the tag rather than the working tree. The release script refuses to run on a dirty tree.
- [ ] The version is visible in the running app: logs, a health endpoint, the footer or the admin UI. You need it to answer "is the fix live?".
- [ ] A `CHANGELOG`, or release notes generated from commits.
- [ ] Dependencies
  - Pinned with a lockfile.
  - Install scripts disabled where the ecosystem allows.
  - Automated update PRs (Dependabot or Renovate).
  - A licence check, so nothing ships under a licence you can't meet.

### Configuration and secrets
- [ ] All configuration comes from the environment, validated at startup. The app refuses to start with a missing or bad value and names it.
- [ ] One `.env.example` lists every variable with a line on what it does.
- [ ] Secrets never go in the repo, in logs, in error pages or in support output. In production they come from a secrets manager.
- [ ] Secret rotation was designed in from the start. The app accepts `SECRET` and `SECRET_PREVIOUS`, so a rotation doesn't sign everyone out or break encrypted data and links.
- [ ] **Feature flags and launch switches** are configuration, not code: `BETA`, `BILLING=off`, a feature on or off, a feature for some accounts only. Launching then means flipping a value, not shipping a release, and a broken feature can be switched off without a deploy.

### Data and the upgrade path
- [ ] Migrations from the first table: versioned, and run automatically at startup or deploy.
  - Forward-only.
  - Each one is safe to run while the previous version is still serving traffic.
  - Split breaking changes into expand, migrate, then contract.
- [ ] Every table has `created_at`. The ones people edit also get `updated_at`.
- [ ] Every API and client contract is versioned, so old clients (native apps, CLIs, integrations) keep working after an upgrade. See sections 6 and 16.
- [ ] Rules for running several instances: no in-memory state that has to be shared, and background jobs use a lock or queue so they don't run twice. Jobs can be retried safely.
- [ ] A retention period for each kind of data (tokens, sessions, logs, deleted accounts, uploads), with housekeeping jobs that enforce it.
- [ ] Multi-tenancy decided up front: how one customer's data is kept from another's, enforced in one place in the data layer rather than in each query. [b2b]

### Seams for things that will change
Put each external service behind a small interface, with a local or console implementation for development and tests:

- [ ] **Email:** a `Mailer` with `send(message)`, and a console mailer that prints or stores messages for tests.
- [ ] **Sign-in providers:** a list of OIDC providers driven by configuration. Adding Microsoft, GitHub or Apple later is configuration, not a rewrite.
- [ ] **Payments:** a billing module the rest of the app calls through. A demo mode that runs locally without the provider.
- [ ] **Push notifications, SMS, storage, queues, AI and other third-party APIs:** the same pattern.
- [ ] Tests run with none of these services available.

### Code structure
The aim is code where a new feature has an obvious place to go, and a rule lives in one place. Decide the layers before the first feature and write them down in `ARCHITECTURE`.

- [ ] **Layers, each with one job, depending only downwards:**
  - **Routes / handlers:** parse and validate the input, call one service function, and turn its result or error into a response. No business rules and no SQL.
  - **Services:** the business rules and workflows, such as "create an audit", "change plan" or "delete account". They know nothing about HTTP, so the web app, API, CLI, admin UI and background jobs all call the same functions.
  - **Storage (repositories):** the only code that writes SQL or talks to the database. It returns typed objects, not raw rows.
  - **Adapters:** the seams above (email, payments, AI and other providers).
  - **Views / templates:** render what they are given. No queries and no decisions about access.
- [ ] **Access checks in one place.** Split them into two halves:
  - **Authentication, at the edge: who is calling?** Session cookie, API key, CLI operator or background job. Route middleware turns each into the same `actor` object: the account, how they came in, when they last re-confirmed, and their role. Every route is closed unless it is listed as open, and the router table shows which routes are open, so a new route can't be left open by accident.
  - **Authorization, in the service: may this actor do this?** Every service method takes the actor as its first argument and checks ownership, sharing, plan, role, re-confirmation and suspension there. The web, API, MCP, CLI and admin UI then all take the same path, and a route can't skip a check because it can't reach the data without the service. "Not yours" and "doesn't exist" return the same error.
  - Repository methods that change or list a customer's rows take the owner's id and include it in the SQL. A missed check then still can't return someone else's data. [b2b] adds the team.
  - Tests on both halves: each route asks for the right kind of caller, and each service method refuses the wrong actor (anonymous, another account, a lower plan, a non-admin).
- [ ] **One router**, grouped by feature (`auth`, `billing`, `reports`, `admin`), rather than one file of every route.
- [ ] **Organised by feature, not by kind of file**, once the app grows past a handful of features. Each feature folder holds its routes, service, storage and tests.
- [ ] **Extension points for things that grow.** Things that keep being added (checks, integrations, report sections, notification types) go in a registry. Adding one means adding a module and one registry entry, with no edits to the core.
- [ ] **Errors are typed.** Services throw domain errors (not found, forbidden, limit reached, invalid input), and one handler maps them to status codes and pages. Code never compares error message text.
- [ ] **The rules are enforced, not just written down:**
  - lint rules on import direction (e.g. dependency-cruiser or ESLint boundaries), so a route can't import the database and a service can't import the web framework
  - a soft size limit on files and functions (around 500 lines for a file), and a split when a file passes it
  - no circular imports
  - a code review that checks a change follows the layers
- [ ] **A refactor budget:** when a file starts mixing layers or a feature has no clear home, fix the structure in the next change rather than at the end.

### Error handling
Decide early what happens when things fail, because the answer is different for each kind of failure, and a wrong default (everything becomes a server error, or everything is swallowed) is copied into every feature.

- [ ] **Three kinds of error, handled in three ways:**
  - **The caller's mistake** (invalid input, not allowed, not found, limit reached): a typed domain error, shown as a message saying what to do. Never a 500.
  - **A dependency failed** (provider down, timeout, rate limited): retried where safe, then a message saying it's temporary. Logged with the provider and the outcome.
  - **A bug**: a 500 with an ID to quote, logged with the stack, and an alert.
- [ ] **Catch only the errors you mean to handle, and rethrow the rest.** A `catch` that turns every error into "wrong password" hides bugs and outages behind a user mistake.
- [ ] **Decide what a failed side effect means, per side effect.** When the change is done and only its notice failed (an email, a webhook), keep the change and say the notice failed: "The email to the owner could not be sent: tell them yourself." When the side effect *is* the action (an invite email, a payment), undo what it carried and say why. Test both with a dependency that always fails.
- [ ] **Bad input stops at the edge, before it reaches the database.** Bound every number (an offset of `1e20` overflowed the database integer), length-limit every string, refuse control characters such as NUL, and check allowlists with an own-property check (`Object.hasOwn`), not `in`, which also matches `constructor`. Each of these was a 500 in a real round of testing.
- [ ] **Every external call has a timeout**, and retries only where retrying is safe: network errors, 429 and 5xx, with backoff and an idempotency key; never a 4xx.
- [ ] **Background work records failures instead of throwing them away**: a failed job is marked failed with its reason, retried if it can be, and visible in the admin UI. Quota or credits spent on it are given back.
- [ ] **A server error reaches you with what you need to act:** request ID, route, version and build, time, account ID (not email). The person sees the same request ID on the error page. With the build in the alert, an error from an old build is recognised as already fixed.
- [ ] **Messages are written for their reader.** People get what happened and what to do next. Operators get the specific cause and the next step. Logs get the technical detail. Nobody gets a stack trace on a page.
- [ ] **When fixing a failure mode, search for every other place it can happen**, and give each fix a test that fails without it.

### Tests from the start
- [ ] Unit and integration tests against a real database rather than mocks of it, in a throwaway container or schema.
- [ ] End-to-end tests for the main journeys: sign up, sign in, the core action, pay [paid], delete the account. Use a real browser [web], or simulators and emulators for native apps [native]. A new journey gets an e2e test in the same change.
- [ ] An accessibility gate in CI [web]. Every page (and every error state, empty state and modal) is checked against WCAG 2.2 AA with axe or similar, at desktop width and at 320px, plus keyboard focus.
- [ ] A performance check: a budget for page weight, Core Web Vitals [web], app start time [native] and response time, plus a load test script you can run before launch and after big changes.
- [ ] A test for every bug fixed, named after what went wrong.
- [ ] **Real data at scale.** Hand-written fixtures are cleaner than what users actually send. Build a corpus of real inputs, a hundred or more, covering what the product will meet: popular and obscure sites, large and small customers, every language and every content type. Run every feature over it, not just the core one.
  - **Save the inputs** (pages, files, API responses, imports), so the run can be repeated offline and gives the same result each time.
  - **Check the results with oracles**, not just "it didn't crash":
    - an independent second implementation of the key logic
    - invariants (a score matches its parts, a pass never comes with a warning message, no `undefined` or `NaN` in text people read)
    - perturbations (change the input in a way that should or shouldn't change the result, and check that it does or doesn't)
    - running the same input twice gives the same result
    - distributions across the corpus (a check that never passes, or always passes, is usually wrong)
  - **Have a person read a sample** of the output for each kind of input. Some mistakes only a reader notices.
  - **Rerun it after every change to the core logic.** Compare it with the last run and explain every result that moved.
  - **Anonymise any customer data** before it goes in the corpus, and keep the corpus out of the repo if it holds anything that isn't public.

### Documentation from the start
Write each doc while you build the feature it describes:

- [ ] `README`: what it is, how to run, test and deploy it.
- [ ] `ARCHITECTURE`: the parts, how a request flows, where the data lives, and the decisions log.
- [ ] `ACCOUNTS`: sign-in, sessions, recovery, and the emails the product sends.
- [ ] `DEPLOY`: from zero to production, step by step (server, DNS, email, payments, secrets, backups).
- [ ] `RUNBOOK`: what to do for each alert, and for each kind of incident.
- [ ] `SUPPORT`: every admin and support action, and when to use it.
- [ ] `TESTING`: what is covered, and how to add a test.
- [ ] `ACCESSIBILITY`: what the UI does for each WCAG criterion, and the manual checklist.
- [ ] `REVIEW`: findings from security and code reviews, how each was fixed, and what was accepted and why.
- [ ] User-facing help: how people set up, configure and manage the product. API reference [api].

Docs describe what the product does. Leave out costs, pricing reasoning and internal debates.

### Working with an AI coding agent
An agent builds what you ask for, not what you expect but never said. Give it the expectations on day one.

- [ ] An agent instructions file (`AGENTS.md`, with `CLAUDE.md` pointing to it) that names the layers, the docs to read first, the commands, and which test enforces which rule.
- [ ] This checklist in the repo, so the agent can be asked to review the code against a section of it.
- [ ] Skills for the general habits, rather than writing your own:
  - [Superpowers](https://github.com/obra/superpowers): systematic debugging (root cause before a fix), a failing test first, and checking the fix before calling it done.
  - The provider's own skill where one exists, e.g. [Stripe's](https://docs.stripe.com/skills) `stripe-best-practices`. The playbooks here add what they don't cover.
- [ ] Two habits on top of those, in the agent instructions:
  - **Find the set.** When fixing a bug, look for every other place the same mistake can happen, and fix and test them together.
  - **Turn the lesson into an item.** After a bug, an incident or a pentest finding, write the lesson in a sentence with its why, and add it to this checklist or a playbook.

---

## 2. Brand and design

Settle the name and the look before the UI, emails and domain multiply them. A rename later touches the domain, the email sending reputation, cookies, API key prefixes, package names, app store listings and every page.

### Name
- [ ] Before committing to a name, check:
  - the domain (and the obvious typo domains)
  - a trademark search in your main markets
  - social handles
  - package names and app store names (npm, PyPI, App Store, Google Play)
  - that it reads clearly when said aloud
- [ ] The product name, short prefix (for cookies, API keys, CLI) and domain are each defined once in code, so a rename is one change plus redirects.

### Identity
- [ ] **Logo**
  - A wordmark and a small mark, as SVG.
  - Versions for light and dark backgrounds.
  - A PNG for email headers (email clients don't show SVG).
  - SVG Tiny PS, if you'll want BIMI later.
- [ ] **Icons**
  - favicon set (`favicon.ico`, SVG, Apple touch icon, maskable PWA icon)
  - app icons for each platform [native]
  - a social card image (Open Graph and Twitter, 1200×630)
- [ ] **Design tokens in one place**, shared by web and native:
  - colours, with their roles (background, ink, muted, accent, danger, success)
  - type scale and fonts (self-host the fonts)
  - spacing, radius and shadows

  **Check contrast against WCAG AA when you choose the palette**, not after.
- [ ] Decide on dark mode now, even if the answer is "not yet". Retrofitting it touches every colour.
- [ ] **Components:** buttons, form fields, alerts, tables, cards, tabs, empty states, error pages, a loading state. Build them once and reuse them. A hidden `/styleguide` page or a component catalogue shows them all.
- [ ] Native apps follow each platform's conventions (Apple Human Interface Guidelines, Material) where they differ from the web, while keeping the brand. [native]
- [ ] **Voice and tone:** a short guide.
  - Plain language, second person, no jargon.
  - Errors say what happened and what to do next.
  - The same words for the same things everywhere ("sign in", not a mix of "log in" and "sign in").

### Applied everywhere
- [ ] The same brand everywhere: app, marketing site, emails, docs, generated reports and PDFs, CLI output, status page, app store listings, and invoices (payment provider branding settings).
- [ ] A `BRAND` doc and an assets folder: logo files, colours, fonts, usage do's and don'ts.
- [ ] Before the public launch, get a review from a designer, or at least a critical second pair of eyes, on the home page, sign-in, the main screen and the emails.
- [ ] Screenshots and a short demo video for the marketing site, the app stores and the docs. Keep them up to date as the UI changes.

---

## 3. Accounts and sign-in

### Signing in
- [ ] Decide the primary method early.
  - **Email links** avoid storing passwords and handling password resets.
  - **Passkeys (WebAuthn)** are now the standard for phishing-resistant sign-in. Offer them early, as a first method or as an option next to email links.
  - **Passwords**, if you must:
    - follow NIST SP 800-63B: length over complexity, no forced rotation
    - refuse known-breached passwords
    - hash with Argon2id
    - rate-limit attempts
- [ ] **Email links**
  - Single use, short-lived (about 20 minutes), stored only as a hash.
  - Rate limited per address and per requester.
  - A plain GET must not use up the link, because mail scanners open every link.
  - Sign in at once only in the browser or app that asked for the link (a signed cookie, or a universal or app link [native]). Everywhere else, show a confirm button.
- [ ] **Social sign-in (OIDC): Google first, more providers by configuration**
  - PKCE, `state` and `nonce`, with issuer and audience checks.
  - Link a provider to an existing account only when the provider says the email is verified.
  - When sign-in fails, say which provider account was used, so people can tell when they picked the wrong one.
  - Settings lists linked sign-in methods, with unlink.
  - Apple requires Sign in with Apple, or an equivalent privacy-focused option, in iOS apps that offer other social sign-in. [native]
- [ ] The same answer for every address. The sign-in form must not reveal whether an email has an account. Explain refusals by email instead.

### Sessions
- [ ] A random token stored only as a hash, with a new token at every sign-in.
- [ ] Cookie flags: `HttpOnly`, `Secure`, `SameSite=Lax`, and the `__Host-` prefix. [web]
- [ ] Native apps keep tokens in the Keychain or Keystore, use short-lived access tokens with rotating refresh tokens, and can be signed out from the server. [native]
- [ ] Idle timeout (e.g. 7 days) plus an absolute limit (e.g. 30 days).
- [ ] Each session stores created, last seen, sign-in method, device and IP. Settings has "Where you're signed in" with per-device sign-out and "sign out everywhere else".
- [ ] Sign-out is done on the server, not just by deleting the cookie. Send `Clear-Site-Data: "storage"` (not `"cache"`: Chrome can stall the redirect after it), then go to a page that says "You're signed out." [web]
- [ ] `Cache-Control: no-store` on every signed-in response.

### Two-step sign-in (2FA)
- [ ] TOTP per RFC 6238. Refuse a code that was already used. Encrypt the secret at rest. Passkeys count as a second step too.
- [ ] Recovery codes: shown once, stored as HMACs. Using one sends a notice, and the user can generate a new set.
- [ ] Turning it on or off needs a fresh confirmation (a code or an emailed code), not just a session. Otherwise a stolen session can lock the owner out.
- [ ] Plan a recovery path for someone who lost both the device and the codes: support turns two-step off after a check you've written down.
- [ ] Admins of a team can require two-step for everyone in it. [b2b]

### Sensitive actions
- [ ] Re-confirm before a sensitive action when the session is older than about 15 minutes: new API key, linking a sign-in method, email change, turning two-step on or off, deleting the account.
- [ ] Email change: confirm the new address, notify the old one, and cancel sign-in links still outstanding.
- [ ] Changing credentials or turning two-step on ends the account's other sessions.
- [ ] Security notices by email: new device or network, sign-in method added, two-step on or off, recovery code used, email changed.

### Teams and roles [b2b]
- [ ] Organisations or workspaces from the start, even if each user has only one. Adding them later means moving every record.
- [ ] Roles (owner, admin, member, billing, read-only) checked in one place.
- [ ] Inviting teammates by email, removing them, and transferring ownership.
- [ ] Enterprise sign-in when larger customers ask: SAML or OIDC SSO, SCIM provisioning, verified domains, and the team's audit log available to its admins.

### Account lifecycle
- [ ] Data export (GDPR).
- [ ] Account deletion through an emailed link, and from inside native apps (the App Store and Google Play require it). Say what is deleted and what is kept, and why (for example, invoices for tax).
- [ ] Suspension, done by support: the person can't sign in, and gets the same response as anyone else.

---

## 4. Email

Setup, testing, deliverability and failure handling are in [email-playbook.md](email-playbook.md).

- [ ] **Provider:** Resend, Postmark, SES or similar, behind the `Mailer` seam.
- [ ] **Authentication on the sending domain**
  - SPF and DKIM.
  - DMARC, starting at `p=none` and moving to `quarantine` once reports are clean.
  - A custom return-path (bounce) domain.
- [ ] **Templates outside the code:** one file per email, with a subject and a body in a small markdown-like syntax.
  - The renderer is strict: a missing or unused value throws, and every template is rendered in tests.
  - Values are escaped. Only the template can add formatting.
- [ ] **HTML and plain text:** one layout built from tables with inline styles. It needs to work in Outlook, dark mode and on mobile. A button shows its address under it.
- [ ] **Footer by audience.** Account emails say why the person received the email. Marketing and alert emails get an unsubscribe link plus `List-Unsubscribe` and `List-Unsubscribe-Post` headers.
- [ ] Notification preferences per kind of email (and per channel: email, push, in-app), honoured everywhere.
- [ ] **Deliverability**
  - A new domain starts with no reputation and often lands in spam. Register the domain and start sending well before launch.
  - Send to yourself and to testers first, and mark messages "Not junk".
  - Invite in small batches.
  - Turn off click and open tracking: rewritten links point at another domain, and spam filters dislike that.
  - Avoid alarm-style wording ("security alert", "verify now").
  - Set up Google Postmaster Tools, and check the DMARC reports.
  - Handle bounces and complaints: stop sending to addresses that bounce or complain.
- [ ] Sender identity: a real "from" name, a reply-to address someone reads, and a physical address in marketing email where the law requires one.
- [ ] Later, once the brand is settled and DMARC is at enforcement: BIMI (needs a VMC or CMC certificate to show the logo in Gmail and Apple Mail).

---

## 5. Payments [paid]

For Stripe, the setup steps, the test environment, a test matrix and the pitfalls are in [stripe-playbook.md](stripe-playbook.md).

- [ ] Provider (e.g. Stripe): hosted Checkout and the Customer Portal, so you never handle card details.
- [ ] Webhooks
  - Verify the signature.
  - Handle each event idempotently, and accept events out of order.
  - Treat webhooks as the source of truth for subscription state.
- [ ] Handle every subscription transition explicitly: upgrade, downgrade, cancel, resume, duplicate checkout. A second subscription must never silently replace the first.
- [ ] Close out checkouts that were started and not paid (a declined card, an abandoned tab): they can often still be paid later, into a second subscription.
- [ ] Reconcile with the provider on a schedule, not only from webhooks: a lost webhook otherwise shows up only when the plan changes later.
- [ ] Plans live in configuration, in one place. Every limit check in the code reads from there.
- [ ] Separate the plan someone pays for from a plan granted to them (beta, partner, goodwill), each with an optional end date. The account gets the higher of the two, and drops back to the paid plan when the grant ends.
- [ ] Dunning: failed payment emails, a grace period, then a downgrade, never a deletion.
- [ ] Invoices, tax (Stripe Tax or similar), and a refund policy written down in the terms.
- [ ] A billing kill switch (`BILLING=off`) shows "coming soon" and a waitlist instead of checkout.
- [ ] A demo or test mode for local development and e2e tests.
- [ ] Test end to end in the provider's test mode on a deployed test environment, webhooks included: check the first webhook actually arrived, and that the deployed config, not only the local one, has the keys.
- [ ] In native apps, digital goods usually have to use App Store and Google Play billing. The rules vary by region and change often, so check them for each market. One entitlement record on the server combines every source: web, App Store, Google Play. [native]

---

## 6. API and integrations [api]

- [ ] **Versioned from the first release:** a version in the path or a header, a written deprecation policy, and a `Sunset` header before an old version is removed.
- [ ] An OpenAPI (or similar) description, generated from the code or tested against it, with published reference docs.
- [ ] **API keys**
  - Shown once, stored as a hash.
  - Scoped, and can be rotated.
  - A recognisable prefix, so secret scanners can find leaked keys.
- [ ] Rate limits with `RateLimit` and `Retry-After` headers, and clear error bodies with a stable error code.
- [ ] Idempotency keys on create and payment endpoints. Cursor pagination on lists.
- [ ] **Webhooks you send**
  - Signed, with a secret people can rotate.
  - Retries with backoff.
  - A delivery log the customer can see, and a way to re-send.
- [ ] SDKs and the CLI released from tags, with provenance or signatures where the registry supports them.

---

## 7. Abuse, spam and bots

- [ ] Bot check on public forms (sign-in, sign-up, waitlist, contact). Cloudflare Turnstile is free and doesn't ask users to solve puzzles [web]. Native apps use App Attest and Play Integrity [native].
- [ ] Rate limits per IP, per account and per email address. Count IPv6 per /64, not per address.
- [ ] A daily cap on new accounts per network.
- [ ] Block disposable email domains, using a list you can update.
- [ ] A per-day quota on anything expensive (anonymous use, AI calls, crawls, SMS).
- [ ] **Server-side request forgery (SSRF):** if the product fetches URLs that users give it, refuse private, loopback and link-local addresses, including IPv6 forms that embed IPv4. Check again after every redirect and after DNS resolution.
- [ ] Limits on upload size, request body size and timeouts. Check uploaded files for type and malware.
- [ ] For user-generated content: a way to report abuse, and a moderation queue in the admin UI.

---

## 8. Web security baseline [web]

- [ ] CSRF: every unsafe request must come from your own origin (check `Sec-Fetch-Site` or `Origin`), or carry a token.
- [ ] Headers:
  - A strict CSP with no inline scripts
  - `frame-ancestors 'none'`
  - HSTS for a year with `includeSubDomains`
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy`
  - `Permissions-Policy`
  - COOP
- [ ] Escape all output by default in templates, and make raw HTML an explicit opt-in.
- [ ] Private by default: anything a user creates is private until they choose to share it. Shared links use unguessable IDs and can be turned back to private or deleted.
- [ ] Error pages show an ID to quote, never a stack trace.
- [ ] Security review against the OWASP ASVS (and the OWASP MASVS for mobile apps) before launch. Pentests and scanning are in section 9.

---

## 9. Security testing and pentests

How to prepare, read, fix and record each round is in [pentest-playbook.md](pentest-playbook.md).

Security testing is a habit, not a single event before launch.

### Design time
- [ ] A one-page threat model:
  - what's valuable (accounts, payment state, customer data, API keys)
  - who might attack it
  - where the trust boundaries are (browser, app, API, webhooks, fetched URLs, uploads, admin UI)

  Update it when a new boundary appears.

### In CI, on every change
- [ ] **Static analysis:** Semgrep or CodeQL.
- [ ] **Dependency scanning:** `npm audit`, OSV-Scanner or similar, failing on high-severity issues that can be reached.
- [ ] **Secret scanning:** gitleaks in CI, plus the host's push protection.
- [ ] **Image scanning:** e.g. Trivy, if you ship containers.
- [ ] An SBOM produced for each release.
- [ ] **An authorization test matrix:** every route called as anonymous, as another account, as another team [b2b], and as a lower plan. Each must refuse, and must not leak whether the thing exists. This catches IDOR, the most common serious bug.
- [ ] **A DAST baseline against a running test environment:** e.g. OWASP ZAP baseline.

### Pentests
- [ ] **Automated AI pentest (e.g. Strix):**
  - Run it against the test environment on every major release, and again after fixing its findings.
  - Expect several rounds: each fix exposes the next layer.
  - Switch models or tools now and then, since each finds different things.
- [ ] **A manual or third-party pentest:**
  - before the paid launch
  - yearly after that (SOC 2 expects it)
  - after big changes: new auth method, payments, file uploads, multi-tenant features, a new native app
- [ ] Set it up properly:
  - a written scope and rules of engagement
  - a production-like test environment (same config, separate data and keys)
  - test accounts on each plan and role
  - a contact during the test
  - the hosting provider's pentest policy checked first
- [ ] Never point a pentest at production data, real payment keys or real email sending.

### After each test
- [ ] Every finding goes into `REVIEW` with its severity, the fix, the test that now covers it, and the retest result. Findings accepted as risk get a written reason.
- [ ] Each fix ships with a regression test named after the finding.
- [ ] Retest, and record the version that passed.

### Disclosure
- [ ] `/.well-known/security.txt` with a contact address, plus a short vulnerability disclosure policy page.
- [ ] A bug bounty later, once the basics are solid and someone has time to triage reports.

---

## 10. Logs, audit and monitoring

- [ ] **Structured JSON logs** with a request ID, account ID, route, status, duration and version.
  - No email addresses, tokens or secrets in log lines.
  - Retention is set and written down.
- [ ] **Security audit trail**, in its own append-only table, written for:
  - every sign-in path, success and failure
  - code failures
  - two-step changes
  - credential rotations
  - sign-in methods added or removed
  - email changes
  - admin and support actions
  - sign-outs

  Each event also goes to the logs. Keep it about 400 days. Users see their own recent security activity in Settings. Admins see all of it.
- [ ] Error tracking (e.g. Sentry) with release tags, for the server, the browser and native apps (crash reports with symbol files uploaded).
- [ ] Metrics for request rate, errors and latency per route, job queue depth and run time, and external API failures.
- [ ] Tracing across services once there is more than one (OpenTelemetry).
- [ ] Alerts by email or chat for server errors, failed jobs, webhook failures and queue backlog. Every alert links to its runbook entry.
- [ ] Uptime checks on `/healthz` and the main pages, from outside your hosting provider.
- [ ] Privacy-respecting product analytics: sign-ups per day, activation, use of the core feature, and retention.

---

## 11. Admin UI and support (from the start)

Build the admin UI from the start, alongside the support CLI. A UI is quicker to use day to day; the CLI is for scripting, bulk changes and emergencies. Both call the same service functions, so every rule, check and audit entry is the same whichever one you use.

### Admin UI
- [ ] Access
  - Its own role, granted to named people only.
  - Two-step sign-in required.
  - Shorter sessions than the main app.
  - Re-confirm before destructive actions.
  - Ideally on its own subdomain or path, with tighter rate limits.
- [ ] **Search** accounts by email, ID, team or payment customer ID.
- [ ] **Account view**
  - plan and grants, billing status
  - sign-in methods, sessions, two-step status
  - recent security events and recent activity
  - usage against limits
  - notes from support
- [ ] **Account actions**
  - change plan or grant one, with an end date
  - suspend and unsuspend
  - turn off two-step
  - sign out everywhere
  - re-send an email
  - delete

  Each asks for a reason, writes the audit trail, and, when the user is affected, emails them from a template.
- [ ] **Impersonation**, if you offer it: read-only by default, time-limited, audited, and shown to the user in their security activity.
- [ ] **Growth and beta**
  - invite codes: create, see uses, copy the share link
  - waitlists: invite the next people
  - the announcement banner, with a start and end time
- [ ] **Health**
  - stats: sign-ups per day, active accounts, plan mix
  - failed jobs and webhooks, with retry
  - feedback, abuse reports and the moderation queue
  - the version that is running
- [ ] The admin UI goes through the same tests as the app: e2e, accessibility, and the authorization matrix. A normal account must not reach any admin route.

### Support CLI
- [ ] The same actions as the admin UI, from the first week. Every command takes `--operator` and `--reason`, writes the audit trail, and names any missing argument in its error.

### Feedback and help
- [ ] A feedback form in the app that records the page, version and platform. A support email address someone actually reads.
- [ ] A help centre or FAQ that grows from real support questions, linked from the app.
- [ ] A public changelog, and a status page for incidents.

---

## 12. Accessibility: WCAG 2.2 AA

- [ ] The automated gate in CI covers every page and every state (errors, empty states, signed in and out). [web]
- [ ] Contrast checks cover text and UI parts, and user-chosen brand colours are adjusted to stay readable.
- [ ] Full keyboard use: visible focus, a skip link, no traps, logical order, and targets at least 24×24. [web]
- [ ] Every form field has a label. Errors are linked to their fields, announced, and say how to fix the problem. Fields carry `autocomplete` values.
- [ ] Usable at 320px wide and at 200% zoom. Respect `prefers-reduced-motion`. [web]
- [ ] Native apps
  - VoiceOver and TalkBack labels on every control.
  - Dynamic Type and font scaling without clipping.
  - Touch targets at least 44pt (iOS) or 48dp (Android).
  - Platform accessibility scanners run in CI.
- [ ] Before each UI release, check by hand with a screen reader (VoiceOver, NVDA or TalkBack) and with only the keyboard or switch control.
- [ ] An accessibility statement page. The European Accessibility Act applies to many consumer products sold in the EU from June 2025.

---

## 13. Product quality

- [ ] **Onboarding:** a first-run path to the core action, empty states that say what to do next, and sample data where it helps.
- [ ] **Performance**
  - Core Web Vitals within "good" on real devices.
  - Static assets on a CDN with long cache lifetimes and hashed file names.
  - Images sized and compressed.
  - Slow work moved to background jobs.
- [ ] **Supported platforms written down**
  - browsers and versions [web]
  - OS versions and devices [native]

  Tested on the oldest ones.
- [ ] **Localisation readiness**, even if you launch in one language:
  - text kept out of the code
  - dates, numbers and currencies formatted per locale
  - times stored in UTC and shown in the user's time zone
  - layouts that survive longer words and right-to-left text
- [ ] **Offline and poor networks:** clear messages, retries, and nothing lost when a request fails. [native] [web]
- [ ] **SEO basics:** titles, descriptions, canonical URLs, sitemap, `robots.txt`, social cards, structured data, and private pages marked `noindex`. [web]

---

## 14. Infrastructure, operations and recovery

For AWS Elastic Beanstalk with RDS, the setup, releases, logs, rollbacks and restores are in [aws-beanstalk-playbook.md](aws-beanstalk-playbook.md).

### Infrastructure
- [ ] Infrastructure as code or a written, repeatable runbook: no hand-built servers.
- [ ] HTTPS everywhere, with automatic renewal.
- [ ] Production and test are separate: different databases, secrets, payment keys and email domains or subdomains. Test is as close to production as you can make it.
- [ ] Use the minimum permissions: the app's credentials can do only what the app needs, and the email API key can only send.
- [ ] Graceful shutdown (finish in-flight requests), restart on crash, and resource limits.
- [ ] Billing alerts on the cloud account, so a runaway job or an attack is noticed within a day.

### Deploys
- [ ] Rolling or blue/green deploys, with health checks.
- [ ] Health may show red for a minute during a rolling deploy. Decide in advance what counts as a failure.
- [ ] Rollback is one command and has been tested.
- [ ] Risky features roll out gradually behind a flag: internal, then some accounts, then everyone.

### Backups and disaster recovery
- [ ] Backups
  - Automatic, encrypted, with a retention period.
  - Kept in another region or account.
  - **Restore tested** on a schedule, with a note of the last test.
  - Point-in-time recovery for the database where available.
- [ ] Targets written down: how long you can be down (RTO) and how much data you can lose (RPO). The backup schedule matches them.
- [ ] A disaster recovery drill once a year: rebuild from the runbook and backups into a fresh environment.

### Operations
- [ ] Service level objectives (SLOs) for availability and latency, with alerts on the error budget rather than on every blip.
- [ ] Clear on-call: who gets alerts, when, and who is next if they don't answer. That's still true when it's one person.
- [ ] Incidents
  - a status page update
  - a short timeline kept during the incident
  - a blameless write-up afterwards, with follow-ups tracked to done
- [ ] A load test at about 3× the expected peak before launch. Record the results and the limits you found.
- [ ] Capacity reviews as usage grows: database size, connections, queue depth.

---

## 15. Compliance: SOC 2 readiness and privacy

Most of SOC 2 happens outside the code. Start the habits early, so there is evidence when a customer asks.

- [ ] MFA on every human account with production access: cloud, database, registry, payments, email, DNS, GitHub, app store consoles.
- [ ] A named list of who has access to what, reviewed every quarter. Access removed on the day someone leaves.
- [ ] Change management: every change goes through a PR and CI, with a record of who deployed what and when (the release tag plus the deploy log).
- [ ] An incident response and breach notification procedure, written before you need it (GDPR gives 72 hours to notify the regulator).
- [ ] A list of vendors and sub-processors, with a security review of each. The list is also published on the privacy page.
- [ ] Log retention, alerting, and the audit trail (section 10).
- [ ] A penetration test every year, and after big changes (section 9).
- [ ] Security awareness for everyone with access: phishing, password managers, device encryption.
- [ ] Consider a compliance tool (Vanta, Drata, Secureframe) once a customer asks for the report.
- [ ] Legal pages
  - Terms
  - Privacy (what is stored, why, for how long, and the sub-processors)
  - Cookies (only essential cookies means no banner)
  - Acceptable use
  - DPA, for business customers [b2b]
  - SLA, if you promise one [b2b]
- [ ] GDPR and CCPA: export, deletion, a contact address for privacy requests, a record of processing activities, and data residency stated.
- [ ] App store privacy disclosures: Apple's privacy nutrition labels, the Google Play Data safety form, and a privacy manifest for the SDKs you use. [native]

---

## 16. Native apps [native]

Most of this checklist applies to native apps unchanged: the backend, accounts, email, logs, admin, security, compliance and launch stages. These are the extra items.

### Accounts and distribution
- [ ] Apple Developer and Google Play developer accounts in the company's name, with two-step sign-in and more than one admin.
- [ ] Signing keys and certificates in a secrets store, with a backup and a written renewal date. Use Play App Signing, so a lost upload key can be replaced.
- [ ] Desktop: code signing on every platform, notarization on macOS, and an auto-updater that checks signatures (Sparkle, electron-updater or the platform store).

### Releases
- [ ] CI builds signed releases from tags (fastlane, Xcode Cloud, EAS or similar).
- [ ] Beta channels: TestFlight, and Google Play internal and closed testing. These also suit an invite-only beta.
- [ ] Staged rollouts (phased release on iOS, a percentage on Google Play), watching crash-free sessions before going to 100%.
- [ ] **Old versions stay installed for months.**
  - The API stays backwards-compatible.
  - The app sends its version with each request.
  - The server can require a minimum version, so the app asks people to update when it must.
- [ ] Remote configuration and feature flags, so behaviour can change without waiting for app review.
- [ ] Store review
  - Read the guidelines before building payments, sign-in or user content.
  - Give reviewers a demo account. An invite-only beta still needs one for review.
  - Allow for review time in release plans.

### Platform features
- [ ] Deep links: universal links (iOS) and app links (Android), so links in emails and on the web open the app. That includes sign-in links.
- [ ] Push notifications (APNs, FCM) behind a seam, with opt-in, per-kind preferences, and tokens removed when they stop working.
- [ ] Permissions asked for in context, only when needed, with a clear reason. App Tracking Transparency, if you track across apps.
- [ ] Offline behaviour and sync: what works without a network, how conflicts are resolved, and nothing lost on a bad connection.
- [ ] Secure storage: Keychain or Keystore for tokens, and no secrets in the app bundle (anything in the app can be extracted).
- [ ] Optionally, certificate pinning and checks for rooted or jailbroken devices, for apps with high-value data.

### Store presence
- [ ] Listings for each store: name, subtitle, description, keywords, screenshots for each device size, preview video, support and privacy URLs, age rating.
- [ ] Ask for ratings at a good moment, through the platform's own prompt, and answer reviews.

---

## 17. Launch stages

### Private beta (invite only, nothing paid)
- [ ] `BETA=1`: sign-up needs an invite code. Existing accounts sign in as normal. Social sign-in can't create accounts during the beta, and the page says so.
- [ ] Invite codes
  - Each code has a number of uses and an optional plan with an end date.
  - Shareable as a link that fills in the code (`/login?invite=CODE`).
  - Emailed one by one or to the next people on the waitlist.
  - On the sign-in page, the code field is hidden from people who already have an account. Show it only to those who ask for it, or who arrive through an invite link.
- [ ] Waitlists for the beta and for features not open yet, each asking for an email address only.
- [ ] Beta users get a paid plan free for the beta, shown as "Free during the beta". Email them before it ends.
- [ ] Pricing shows the plans as "coming soon", with a waitlist.
- [ ] A "Beta" label in the header, and an easy way to send feedback.
- [ ] Native apps in TestFlight and Google Play testing tracks. [native]
- [ ] Watch: errors, crashes, the support inbox, feedback, where emails land (inbox or spam), and the sign-up funnel.

### Opening up
- [ ] Turn off invite-only. Check that the sign-up caps, bot checks and disposable-email blocks are on.
- [ ] A pentest of the production-like environment is done, and its findings are fixed or accepted in writing.
- [ ] Turn billing on. Test a real payment end to end with a live card, then refund it.
- [ ] Marketing pages: home, pricing, FAQ, docs, changelog. [web]
- [ ] Store listings live, with a staged rollout. [native]
- [ ] An announcement for existing users (email and banner).

---

## 18. Before every release

- [ ] CI is green: unit tests, e2e tests, accessibility, typecheck, and the security scans.
- [ ] If the core logic changed, the real-data corpus has been rerun and every result that moved is explained.
- [ ] Migrations are backwards-compatible with the version still running, and with native app versions still in use.
- [ ] Docs and the changelog are updated for anything people can see.
- [ ] Release from a clean tree, as a tag.
- [ ] After the deploy:
  - health is green
  - the main pages return 200
  - the logs show the new version
  - spot-check the changed feature in production
- [ ] Known follow-ups are written down, not left in someone's head.

---

## 19. Lessons

General principles from shipping real products. Each is covered by items above; they're here as reminders of why.

- **Machines open your links.** Mail scanners, link previews and security tools follow every link in an email. A GET must never change state or use up a one-time token.
- **Every extra step gets questioned.** A confirm button that protects against scanners still confuses the people who just clicked. Remove steps for the common case, and keep them only where they're needed.
- **Test security headers in real browsers.** Headers behave differently across browsers. Something correct on paper (like `Clear-Site-Data: "cache"`) can stall a page in one of them. The e2e tests catch this; reading the spec doesn't.
- **Email deliverability is reputation, not configuration.** Perfect SPF, DKIM and DMARC don't stop a new domain landing in spam. Give it time, design the emails properly, and warm the domain up before launch.
- **Optional fields confuse the people they aren't for.** An input shown to everyone makes everyone wonder whether they need it. Show it only to the people who do.
- **External state has more transitions than you expect.** Payments, subscriptions and webhooks arrive twice, late and out of order. Handle every transition and duplicate explicitly.
- **A test environment can quietly skip the hard part.** Our test site took payments while receiving no webhooks (the provider couldn't reach it) and, before that, had billing off because the deploy file never passed the keys. Check that the path you think you're testing actually runs.
- **Deferred security work gets done under pressure.** Session hardening, re-confirming sensitive actions and an audit trail are small at the start and take several releases to add later.
- **Names are expensive to change.** A rename touches the domain, the sending reputation, cookies, key prefixes, packages and listings. Check the name before building, and keep it in one place.
- **Security testing converges over rounds.** Each pentest round fixes one layer and the next round finds the one under it. Plan for several rounds, not one pass.
- **Real input breaks assumptions fixtures don't.** A hundred real pages turned up bugs no hand-written test had: words run together where markup had line breaks, hidden markup leaking into text, a valid file with ten times more rules than the limit allowed. Test on real data before users do it for you.
- **A rule needs to know what it's looking at.** A check tuned for articles wrongly fails a short contact page. Test each rule on every kind of input it will meet, not just the typical one.
- **Rules spread when there's no place for them.** An access check written in each route gets missed in one of them. A file that mixes routes, rules and SQL grows until nobody wants to change it. Give each rule one home early, while moving it is cheap.
- **Internal tools need good UX too.** Clear error messages and an admin UI save time on every support request. A CLI that only prints its usage costs that time again and again.

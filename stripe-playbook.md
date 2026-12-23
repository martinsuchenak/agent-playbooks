# Stripe playbook

How to set up, test and launch subscription billing on Stripe. It is the Stripe-specific companion to section 5 (Payments) of [shipping-to-production.md](shipping-to-production.md), which covers the principles. It assumes hosted Checkout for the first payment, the Customer Portal for everything after, and webhooks to keep the app in step.

If you build with an AI coding agent, install Stripe's own agent skill first ([Skills for agents](https://docs.stripe.com/skills): `stripe agent setup`). It covers Stripe's general best practices. This playbook covers what that leaves out: the test environment, the test matrix, and the pitfalls found in real testing.

Stripe's dashboard moves things around. The menu paths below were right in late 2026; if one has moved, search the dashboard for the setting's name.

---

## 1. The design in one paragraph

Stripe is the source of truth for who pays for what. The app never handles card details: it opens a Checkout session for the first payment, and sends subscribers to the Customer Portal to change plan, cancel, update a card or download invoices. Webhooks tell the app what changed. The app also **reconciles**: after every webhook, and once a day for every customer, it lists the customer's subscriptions at Stripe and corrects the account. Webhooks make it fast; reconciliation makes it right when a webhook is lost.

## 2. Code checklist

- [ ] **Verify every webhook's signature** and refuse an event whose timestamp is too old (5 minutes) or far in the future.
- [ ] **Record each event id** and apply each event once. A re-sent event is answered 200 and does nothing.
- [ ] **Accept events in any order.** `customer.subscription.created` often arrives before `checkout.session.completed`, and an old event can be re-sent after a newer one. Never let an older event undo a newer state: compare against the subscription the account records, or better, read the subscription's current state from Stripe.
- [ ] **The success page provisions too**, idempotently with the webhook: it retrieves the Checkout session, and if it is complete and recent, applies the plan. Then a user who comes back before the webhook arrives already sees their plan. It must never sign anyone in: a leaked success URL must be worthless.
- [ ] **One live subscription per customer.** A second checkout paid from an old tab makes a second subscription. Keep the newest (the one they paid for last) and cancel the others with the unused time credited.
- [ ] **Subscribers never get a second checkout.** "Upgrade" for someone already paying goes to the portal's plan-change page for their subscription.
- [ ] **Close out unpaid checkouts.** A checkout with a declined card stays **open for 24 hours** with an `incomplete` subscription attached, and Stripe refuses to cancel that subscription ("You cannot cancel a subscription with an active checkout session"). Expire the checkout instead (`POST /v1/checkout/sessions/{id}/expire`): its subscription becomes `incomplete_expired`, and the old tab can no longer be paid. Do it during reconciliation whenever the customer has a live subscription.
- [ ] **Cancel leftover `incomplete` subscriptions** that have no open checkout, so the portal can't offer their unpaid invoice later. Read their status first: one paid seconds ago is no longer a leftover.
- [ ] **Cancellation at period end keeps the plan** until that date, and the account page shows the date. Only `customer.subscription.deleted` (or reconciliation finding the subscription ended) moves the account down.
- [ ] **Map plans from the price id**, not from the product name or metadata you set at checkout. Plan changes in the portal change the price.
- [ ] **Separate paid plans from granted ones** (beta, partner, goodwill). Reconciliation only touches accounts with a Stripe customer, and never removes a grant.
- [ ] **Keep the customer's email in step** when the account's email changes.
- [ ] **Refuse to delete an account with a live subscription**: the customer cancels first.
- [ ] **A billing switch** (`BILLING=off`) shows "coming soon" instead of checkout, so billing can launch without a release.
- [ ] **Log every event and what it did** in one line (`[stripe] customer.subscription.updated evt_…: active → pro`). Testing and support both read these lines.

## 3. Setup

Do all of this in a **sandbox** first (account menu → Sandboxes; older accounts have a Test mode switch). Products, prices, webhooks and settings in a sandbox don't exist in live mode: at launch, make them again in live mode.

1. **Products and prices** (Product catalog): one product per plan, each with a recurring price. Copy the price ids (`price_…`) into the app's configuration.
2. **API key** (Developers → API keys): the secret key (`sk_test_…` in a sandbox, `sk_live_…` live). The publishable key isn't needed with hosted Checkout.
3. **Webhook endpoint** (Developers → Webhooks → Add endpoint): `https://<domain>/<webhook path>`, with only the events the app handles, typically `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated` and `customer.subscription.deleted`. Copy its signing secret (`whsec_…`).
4. **Customer portal** (Settings → Billing → Customer portal):
   - cancellations on (at period end);
   - "Customers can switch plans", with every plan's price listed;
   - payment method updates on;
   - **invoice history** on, so customers download their own invoices.
5. **Customer emails** (Settings → Customer emails). The app usually sends no invoices or receipts: Stripe does, **only if these are on**.
   - successful payments (receipts);
   - finalized invoices and credit notes;
   - upcoming renewals, expiring cards, failed payments (these link to the page where the customer updates their card).
6. **Branding** (Settings → Branding): logo, colours and the public business name, which appear on Checkout, the portal, receipts and invoices.
7. **Tax** (Settings → Tax), if you charge tax: business address, the default product tax code ("Software as a service"), each price's tax behaviour (inclusive or exclusive), and a registration for every place you collect tax. Turn Stripe Tax on in Stripe **before** the app asks Checkout for it, or checkout fails.
8. **Other payment methods** (Settings → Payment methods): if Checkout doesn't pin payment methods, new ones (PayPal, local methods) appear without a code change. Some need an application that takes weeks: start early.

Pass every value through to the deployed app's configuration, not only to the local `.env`. A deploy file (Nomad job, Kubernetes manifest, Beanstalk settings) that never sets them leaves billing off in that environment without any error.

## 4. The test environment

- **Stripe must reach the webhook URL.** A test site on a private address (a home lab, a VPN, an internal DNS name) receives nothing from a dashboard endpoint: Stripe's servers can't connect, and keep retrying until they email you that the endpoint is failing. Check with public DNS (`dig +short <host> @1.1.1.1`).
- **For a site Stripe can't reach, forward with the CLI** from a machine that can reach it:

  ```bash
  stripe login        # authorise the sandbox, not only the live account
  stripe listen --events checkout.session.completed,customer.subscription.created,customer.subscription.updated,customer.subscription.deleted --forward-to https://<host>/<webhook path>
  ```

  `stripe listen` signs with **its own secret** (printed at start, the same on every run; `stripe listen --print-secret`). Configure the app with that secret, not the dashboard endpoint's, or every event fails its signature check. Disable the dashboard endpoint for that sandbox. Webhooks only flow while `stripe listen` runs; events sent while it was stopped are not delivered later.
- **Stripe sends no customer emails in test mode.** Check receipts and invoices on the first live payment.
- **Test cards** (any future expiry, any CVC):
  - `4242 4242 4242 4242`: succeeds
  - `4000 0000 0000 9995`: declined (insufficient funds)
  - `4000 0025 0000 3155`: asks for 3D Secure; the test page has Complete and Fail
  - `4000 0000 0000 0341`: attaches, then fails on the next charge (needs a test clock to reach the renewal)
- **CLI habits:**
  - Commands that delete or cancel ask for confirmation: add `--confirm` in scripts, or they wait forever.
  - Check which account a command runs in: the CLI prints it (`Running in <account> · sandbox`).
  - `stripe events list`, `stripe events resend <evt_id>`, `stripe subscriptions list --customer <cus_id> --status all`, `stripe checkout sessions list --customer <cus_id>`.
  - Updating harmless metadata (`stripe subscriptions update <sub_id> -d "metadata[check]=1"`) makes Stripe send a fresh `customer.subscription.updated`, which is a quick way to make the app reconcile one customer.
- **The dashboard hides some actions.** A subscription already set to cancel at period end has no "cancel immediately"; use `stripe subscriptions cancel <sub_id> --confirm`.

## 5. Test matrix

Run these in the sandbox against a deployed test environment, reading the app's log and the account page after each. Automated tests with a fake Stripe cover the logic; these cover what only real Stripe shows.

| # | Do | Expect |
|---|---|---|
| 1 | Pay a checkout with `4242…` | The success page shows the plan; the webhooks arrive and agree; one subscription |
| 2 | Re-send `checkout.session.completed` (`stripe events resend`) | Ignored as a duplicate |
| 3 | Re-send an older `customer.subscription.created` (status `incomplete`) after the newer `updated` (`active`) | Ignored as stale; the plan stays |
| 4 | Switch plan in the portal, and back | Each `customer.subscription.updated` changes the plan; still one subscription |
| 5 | Cancel in the portal | Plan kept, end date shown |
| 6 | Cancel immediately (CLI) | `customer.subscription.deleted`; the account goes to the free plan |
| 7 | Checkout with `…9995`, leave it, then pay a new checkout with `4242…` | No plan from the declined one; after the paid one, the declined checkout is **expired** and its subscription `incomplete_expired`; one live subscription |
| 8 | Checkout with `…3155`, complete the challenge | No plan until approved, then the plan |
| 9 | Stop webhooks (`stripe listen` off), cancel immediately, then let reconciliation run | The account is corrected to the free plan without the webhook |
| 10 | A subscriber opens checkout for another plan | Sent to the portal's plan-change page, not a second checkout |
| 11 | Change the account's email | The Stripe customer's email changes |
| 12 | Try to delete an account with a live subscription | Refused until cancelled |
| 13 | Optional: a failed renewal (test clock, card `…0341`) | `past_due` keeps the plan with a warning; ending the subscription moves the account down |

A **test clock** (Billing → Test clocks) moves one customer's time forward, so renewals, retries and period ends happen in minutes. It only works for a customer created on the clock, so an app that creates its own customers needs a way to attach a test account to one.

## 6. Going live

- [ ] Products, prices, webhook endpoint, portal, customer emails, branding and tax made again **in live mode**.
- [ ] Live keys, live price ids and the live webhook secret in production's configuration, and nowhere else.
- [ ] The live webhook endpoint reachable from the internet, with only the events the app handles.
- [ ] One real payment end to end with your own card: receipt and invoice emails arrive, the portal shows the invoice, then cancel and refund it.
- [ ] Watch the first day's webhook deliveries in the dashboard (Developers → Webhooks → the endpoint): any non-2xx answer needs a look.
- [ ] The refund policy is in the terms, and support knows how to refund (dashboard) and how that relates to the plan (a refund doesn't cancel the subscription; cancel it too).

## 7. Lessons

- **A deploy can silently lack billing.** The keys were in the docs and the local config, but the deploy file never passed them through, so the test site had billing off with no error. Check the running app's startup line, not the config file.
- **A test site Stripe can't reach looks like a working setup.** The checkout and success page work without webhooks, so nothing seems wrong until you look for webhook deliveries. Check that the first event arrived.
- **`stripe listen` has its own secret.** Using the dashboard endpoint's secret makes every forwarded event fail its signature check.
- **An unpaid checkout is still live.** A declined card leaves a checkout that can be paid for 24 hours, and a subscription Stripe won't cancel while it is open. Expire it.
- **The success page hides lost webhooks.** Because it provisions on its own, a missing webhook only shows when the plan changes later. Reconciliation is what makes that safe.

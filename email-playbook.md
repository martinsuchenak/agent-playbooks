# Transactional email playbook

How to send the email a product depends on (sign-in links, security notices, receipts, alerts) so that it arrives, and so that a failed send never breaks the product. Written around Resend; most of it applies to any sending provider. It is the companion to section 4 (Email) of [shipping-to-production.md](shipping-to-production.md), which covers templates, footers and the wording of each email.

---

## 1. Code checklist

- [ ] **One mailer module** the rest of the app calls through, with three implementations: the provider, a console mailer for development (logs that a mail was sent, **never its body**, which holds sign-in links), and a test mailer that keeps an outbox for tests to read.
- [ ] **Retries with one idempotency key.** Retry network errors, timeouts, 429 and 5xx (twice, with a short backoff, honouring `Retry-After` up to a few seconds), all with the same `Idempotency-Key`, so a retry never sends twice. A 4xx (bad address, bad key) fails at once.
- [ ] **A timeout per attempt** (around 10 s), so a slow provider can't hold a request open.
- [ ] **Decide, per email, what a failed send means:**
  - **The email reports an action** (a plan was given, an account suspended, two-step sign-in turned off): the action stands. Catch the failure, log it, and tell whoever did it: "The email to the owner could not be sent: tell them yourself." Never turn it into a server error after the change was made.
  - **The email is the action** (an invite code, a sign-in link, an email-change confirmation): undo or stop what it carries (stop the unsent code), and tell the person in a message, not a server error.
  - Write the rule down and test both kinds with a mailer that always fails.
- [ ] **No email addresses in logs.** Log the template and the outcome; the provider's dashboard has the address.
- [ ] **Links in email never change state on GET.** Mail scanners and link previews open every link. A GET shows a page; a button on it (POST) uses the token.
- [ ] **One-time tokens are single-use, expire, and are bound to what they're for** (sign-in, email change, unsubscribe).
- [ ] **Throttle what anyone can trigger** (sign-in links, password resets) per address and per requester, so nobody can flood an inbox or burn your sending reputation.
- [ ] **Security notices go to the account's address** for every change that matters: new sign-in device, two-step on or off, recovery code used, email changed (to both addresses), API key rotated.

## 2. Setup (Resend)

1. **Verify the sending domain**: add the DNS records Resend gives (SPF and DKIM). Send from a subdomain or the main domain, but decide once: the sending reputation belongs to it.
2. **DMARC** on the domain (`_dmarc` TXT), starting at `p=none` with reports, then `quarantine` once reports are clean.
3. **The API key** in the deployed configuration's secrets, with sending access only.
4. **`MAIL_FROM`** with a name and an address on the verified domain (`Product <hello@domain>`). A reply-to that someone reads.
5. **Branding and plain text**: every email has a plain-text part, and the HTML version renders in dark mode and without images.

## 3. Testing

- **Resend refuses reserved domains** such as `example.com`: a send to one fails with a 422 ("Invalid `to` field"). Use test accounts on addresses that exist, or Resend's test addresses: `delivered@resend.dev`, `bounced@resend.dev`, `complained@resend.dev`. A test site full of `@example.com` accounts will log a failed send for every email; that is the test data, not a bug, as long as the action itself still succeeds.
- **A mail catcher for staging** (Mailpit, smtp4dev) when you want to read every email without sending any.
- **Test that a failed send doesn't fail the action**, with a mailer that always throws, for each kind in section 1.
- **Check where real email lands**: Gmail, Outlook and Apple Mail, inbox or spam, before launch and after any change to the templates or the domain.

## 4. Deliverability

- **Reputation, not configuration.** Perfect SPF, DKIM and DMARC don't stop a new domain landing in spam. Send real, expected email from the new domain for a few weeks before launch, and grow volume gradually.
- **Design emails like a person wrote them:** plain wording, one link per purpose, no alarm words ("security alert", "verify now"), the product name and why they're getting it.
- **Suppression.** Resend stops sending to an address after a hard bounce or a spam complaint, across all your email. When someone gets nothing at all, look the address up under Suppressions, and remove it once they've fixed their mailbox or marked you as not spam.
- **Gmail doesn't report complaints** to senders, so a Gmail address that gets nothing is more likely in spam than suppressed.
- **Marketing and transactional mail apart**: a different subdomain (or provider stream), so a newsletter complaint can't hurt sign-in links.
- **One-click unsubscribe** (`List-Unsubscribe` and `List-Unsubscribe-Post`) on anything that isn't strictly about the account.

## 5. Support

- **"I didn't get the email"**: check the provider's log for that address (delivered, bounced, suppressed), then spam. Have a way in that doesn't need email for when it fails: a sign-in link printed from the support CLI, or another sign-in method.
- **Alerts for sending failures**: a burst of failed sends usually means a rotated key, a domain record removed, or the provider down.

## 6. Lessons

- **A failed email turned a finished admin action into a server error.** The plan was given, then the notice email failed and the page showed a 500, so it looked as if nothing had happened. Every notice email now goes through one helper that catches the failure and reports "could not be sent".
- **The same bug hid in a second place.** Fixing the notices left invites sending directly, which still failed with a 500 and left a live code nobody had received. When fixing a failure mode, search for every caller of the thing that fails.
- **Test data addresses fail on a real provider.** `@example.com` accounts make every send fail on a test site using the real provider. Expect it, and make sure the failures are handled, not hidden.
- **Machines open your links.** A sign-in link that signs in on GET gets used up by the recipient's mail scanner before they click it.

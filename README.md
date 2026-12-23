# Agent Playbooks

Checklists and playbooks I use when building and shipping software with AI coding agents.

## What's here

- [Shipping a product to production](shipping-to-production.md): the main checklist, from the first commit to paying users, not tied to a language or platform.
- [Stripe playbook](stripe-playbook.md): setting up, testing and launching subscription billing on Stripe.
- [Transactional email playbook](email-playbook.md): sending the email a product depends on so that it arrives, and so a failed send never breaks the product.
- [Pentest playbook](pentest-playbook.md): running security tests in rounds and turning what they find into lasting fixes.
- [AWS Elastic Beanstalk playbook](aws-beanstalk-playbook.md): running a containerised web app on Elastic Beanstalk with RDS Postgres.

## How to use them

Copy the files you want into your project, for example under `docs/`, and reference them from `AGENTS.md`. Then ask your agent to review the code against them as you go.

## Shared as-is

These are my living working notes. They work for me and might be useful to you. They're shared as-is, not as a maintained framework.

They will change as I ship more projects. There's no formal versioning; the git history is the changelog. If you copy or fork a file, note the commit you took it from.

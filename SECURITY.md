# Security Policy

Relian Technologies takes the security of its platform seriously. This
document explains how to report a vulnerability, what is in scope, and what
you can expect from us. It is the policy referenced by
[`/.well-known/security.txt`](https://relian.ca/.well-known/security.txt)
(RFC 9116).

## Reporting a vulnerability

Please report security issues **privately** — do not open a public issue, pull
request, or discussion for anything security-sensitive.

Two channels, in order of preference:

1. **GitHub Private Vulnerability Reporting** — on the affected repository, open
   the **Security** tab and choose **"Report a vulnerability"**. This keeps the
   report, the fix, and the advisory in one private place.
2. **Email** — [security@relian.ca](mailto:security@relian.ca) if you prefer
   email or cannot use GitHub.

When you report, please include:

- A description of the issue and its impact.
- Steps to reproduce (proof-of-concept, affected URL or endpoint, request/
  response samples).
- The affected version, commit, or environment where you observed it.

If you need to send sensitive details, ask us in your first message and we will
arrange an encrypted channel.

## Scope

**In scope**

- The Relian platform in the Relian repositories (dashboard, public marketing
  app and shared layers).
- First-party hub integrations maintained in those repositories.
- The `relian.ca` and `dash.relian.ca` production surfaces.

**Out of scope**

- **Customer data and customer-operated deployments.** Relian is designed to be
  self-hosted; a finding in someone else's deployment should go to that
  operator, not to us, unless it stems from a defect in this code.
- **Third-party dependencies** — report these to the upstream project. We still
  want to hear about it if our usage makes an upstream issue exploitable.
- **Denial-of-service (DoS), volumetric, or resource-exhaustion testing.**
- Social engineering, physical attacks, and spam/phishing of Relian staff or
  customers.
- Findings that require an already-compromised device, rooted browser, or
  physical access.
- Reports from automated scanners with no demonstrated impact.

## Our commitment

- We will **acknowledge** your report within **5 business days**.
- We will keep you informed as we triage, reproduce, and work on a fix.
- We aim for **coordinated disclosure within 90 days** of the initial report.
  We will work with you on timing and are happy to credit you in the advisory
  (or keep you anonymous — your call).

## Safe harbour

We will not pursue or support legal action against anyone who, in **good
faith**, discovers and reports a vulnerability under this policy, provided you:

- Make a good-faith effort to avoid privacy violations, data destruction, and
  interruption or degradation of our services (and others').
- Only interact with accounts you own or have explicit permission to access,
  and do not access, modify, or exfiltrate other people's data.
- Do not run denial-of-service tests or spam.
- Give us a reasonable time to remediate before disclosing publicly, and do not
  publicly disclose details until we have coordinated a fix.

Activity conducted consistent with this policy is considered authorized, and we
will not recommend or pursue legal action related to it. If legal action is
initiated by a third party against you for activity that complied with this
policy, we will make this authorization known.

Thank you for helping keep Relian and its users safe.

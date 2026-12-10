# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability or sensitive issue

Do **not** open a public issue for a vulnerability, leaked secret, personal data, or confidential tenant detail.

Use GitHub's private vulnerability reporting feature if enabled for this repository. If it is not enabled, contact the repository owner through a private channel listed on the maintainer's GitHub profile and include only the minimum necessary information.

Provide:

- affected file/version;
- issue summary and impact;
- reproduction steps using synthetic data;
- suggested mitigation if known;
- whether any real secret or data may have been exposed.

Do not send working credentials, production transcripts, or confidential architecture. Revoke any exposed credential through the owning system immediately; repository maintainers cannot secure your tenant.

## Scope

This repository contains documentation and templates, not a deployed service. Security issues can still include:

- examples that encourage unsafe identity, authorization, DLP, or secret handling;
- malicious links or content;
- accidental confidential or personal information in contributions;
- dependency or workflow changes added later.

Product vulnerabilities in Microsoft services should be reported through Microsoft's official security response process, not this repository.

## Response goals

Maintainers aim to acknowledge a valid report within seven calendar days, coordinate a fix, and credit reporters when desired and safe. This is a community goal, not a service-level agreement.

---
title: "Administration and security"
---
# Administration and security

Use a dedicated technical ACE for Nexa administrators and separate organizational roles for daily work. A staff job, document share, Studio role and technical administration permission are not interchangeable. Do not grant the technical ACE to all employees merely to resolve a missing app.

- Define workstation access and application permissions independently. Review allowlisted SDK resources, declarations, activation and capabilities as separate steps. Read-only inspection is not authorization to run an extension.
- Use real session identity from the chosen adapter. Review what happens when a player changes character, leaves an organization, loses a job grade or has a permission revoked.
- Share the minimum access on a document and test with a second authorized profile. A link, shortcut, attachment or printout does not imply access to the original. RP workflows have local approvals and are not enabled by package import.
- Give admins only sanitized error codes, version, framework, times and reproduction steps. Never send credentials, API tokens, connection strings or unfiltered player data. If a sensitive credential was exposed, rotate it through the authorized service.

Run tests with an allowed and denied fictional profile. Do not bypass an access denial by turning off policy checks or enabling QuickTest broadly.

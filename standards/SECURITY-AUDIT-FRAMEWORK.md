# BNSH security audit framework
Version 1.0 | SES-008 | 2026-12-28
Baseline: 66bbd56a2497c532351d0365f19c53c5022a318e
Parent: [BNSH-SES-001](./BNSH-SES-001.md), [AGENTS](./AGENTS.md), [Roadmap](./ROADMAP-FRAMEWORK.md), [Issue/PR](./ISSUE-PR-FRAMEWORK.md).
Canonical guidance only; local approved exceptions and platform protections apply. Adoption requires separate approval.

## Scope and authorization
Audit owned systems within authorized access; no intrusive production tests or destructive actions without explicit approval. Pin commit and environment; inventory assets, trust boundaries, data flows and dependencies. Use least privilege and private evidence channels.
## Control checklist
Authentication and MFA where appropriate; authorization/RBAC and tenant isolation; input validation, injection, CSRF, SSRF and XSS; session/cookie security; HTTPS and certificate validation; secrets and key rotation; dependency/SBOM and license review; signed artifacts and update integrity; rate limiting; audit logs and tamper resistance; privacy/data retention; backups and restore; container/host hardening; network exposure; incident response. Map applicable controls to OWASP ASVS/MASVS and relevant platform guidance; record version used. Do not claim certification.
## Findings and remediation
Record ID, asset, commit, evidence, reproducibility, impact, likelihood, severity P0–P4, proposed fix, acceptance tests, owner, status and residual risk. Use CVSS where applicable with vector and version; operational priority may differ. Redact secrets and personal data. Missing evidence is unassessed, not pass. Critical blockers prevent production certification. Obtain scoped approval before fixes; retest and document closure. Escalate active incidents promptly without unauthorized changes.
## Audit record template
Scope/authorization; SHA; tools/versions; commands/results; control status C/P/N/U/X with justified X; findings; limitations; remediation queue; retest evidence; reviewer/date.

# BNSH deployment recovery framework
Version 1.0 | SES-009 | 2026-12-28
Baseline: 8533665fbf6867bf8f97975d55ef59fb633315c6
Parent: [BNSH-SES-001](./BNSH-SES-001.md), [AGENTS](./AGENTS.md), [Roadmap](./ROADMAP-FRAMEWORK.md), [Issue/PR](./ISSUE-PR-FRAMEWORK.md).
Canonical guidance only; local approved exceptions and platform protections apply. Adoption requires separate approval.

## Deployment
Prefer isolated Docker Compose where appropriate; provide install, update, health and uninstall procedures plus environment example. Prompt for configurable ports/domains; validate DNS, TLS, port conflicts, permissions, storage and dependencies. Respect existing infrastructure conventions; never hardcode public IPs or secrets. Use least privilege, persistent volumes, health checks, resource limits and idempotent scripts. Verify configuration and migration compatibility before update.
## Data and recovery
Separate update, clean install and restore. Clean install may destroy data and requires explicit authorization and disclosed impact; never silently back up or delete against approved scope. Define RPO/RTO with owner; encrypted off-host backups, retention, integrity checks and access controls. Test restoration in isolated environment; document dependencies, keys, recovery order and actual recovery time. Backups alone are not recovery evidence.
## Release deployment gates
Pin artifact digest/version; preflight; approved maintenance window if needed; migration and rollback plan; health and functional smoke checks; monitor errors; verify actual runtime version. Stop or roll back on failed gates where safe; avoid incompatible schema downgrade. Never claim deployment from build success.
## Record template
Environment; approval; artifact/SHA; config references; preflight; migration; backup/restore evidence; RPO/RTO; commands/results; health; rollback; operator/date; limitations. No production actions authorized by this document.

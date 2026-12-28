# BNSH release framework
Version 1.0 | SES-007 | 2026-12-28
Baseline: bd3ba5415cecf057084176c9dc9f994d61b42630
Parent: [BNSH-SES-001](./BNSH-SES-001.md), [AGENTS](./AGENTS.md), [Roadmap](./ROADMAP-FRAMEWORK.md), [Issue/PR](./ISSUE-PR-FRAMEWORK.md).
Canonical guidance only; local approved exceptions and platform protections apply. Adoption requires separate approval.

## Release gates
One approved change per release; use SemVer (major incompatible, minor compatible feature, patch compatible fix), monotonic platform build numbers. Record approval, baseline, exact source SHA, diff, dependencies, acceptance criteria and rollback. Reconcile PRD, roadmap, issues, PRs and changelog. Build from pinned source with locked dependencies where feasible. Run relevant tests and security checks; never disable required checks. Manual verification where CI prohibited.
## Artifacts and publication
Verify artifact existence, size, SHA-256, signing identity, install/upgrade behavior and platform compatibility. Protect signing keys; never commit credentials. Publish immutable versioned artifacts and release notes only when authorized and gates pass. Record platform-specific results; partial platform releases require authorized scope and explicit unbuilt platforms. Do not claim untested platforms. Never overwrite a published version; issue a corrective version or withdraw with notice. Verify published downloads and metadata. Separate build, release and deployment statuses.
## Failure and recovery
Stop on failed gates; fix within scope and retest. Preserve prior known-good release, compatible data migration and recovery instructions. Rollback must account for schema and OS downgrade restrictions; prefer forward fixes when necessary. Record incident and follow-up.
## Release record template
Change ID; approval; baseline and release SHA; version/build; platform matrix; commands/results; artifact URL/hash/signature; changelog (added/changed/fixed/security); known limitations; migration; rollback; publication verification; deployment evidence or pending; owner/date. Documentation-only governance uses document version without application binary.

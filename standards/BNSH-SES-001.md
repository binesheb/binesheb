# BNSH Software Engineering Standard — BNSH-SES-001
Version 1.1 | 2026-12-28 | Owner: Binesh Ellupurayil Balachandran

## Purpose and scope
Build secure, maintainable, accessible, scalable products. This is the canonical governance baseline for owned application repositories. Third-party forks, experiments and archived projects require classification before adoption. Existing approved repository-specific controls take precedence; document exceptions. No automatic code changes are authorized by this document.

## Governance
GitHub is the source of truth. One scoped change, one approval, one verified release. Maintain a prioritized roadmap and traceable issue per change. Record baseline commit SHA, scope, rationale, dependencies, risk, acceptance criteria, tests, rollback and target version. APPROVE authorizes only that scope; REJECT closes with rationale; HOLD retains backlog. Reassess approval when intervening commits affect scope. Never fabricate evidence. Stop on failed verification; fix and retest within scope, otherwise seek approval.

## Repository management
Use main directly where authorized and compatible with branch protections; do not create branches without permission. Never bypass protections. Maintain README, PRD, architecture, roadmap, changelog, security, deployment, testing, decisions, contribution and agent instructions, and appropriate license; equivalent existing documents are acceptable. Keep issues, PRs, code and docs aligned. Review stale PRs individually; do not blindly merge or close. Do not introduce CI where explicitly prohibited; use reproducible manual checks instead.

## Engineering
Prefer simple modular architecture, explicit interfaces, minimal dependencies, configurable environments and backwards compatibility. Assess scalability, portability, accessibility, privacy and commercial readiness. Compare relevant alternatives before proposing improvements. Prioritize information, communication, usability, accessibility, performance, aesthetics and meaningful animation. Change one UI component at a time; preserve user choice and reduced-motion support.

## Security
Threat model relevant changes; apply least privilege, secure authentication, authorization, input validation, CSRF protection where relevant, secure transport, secrets management, dependency scanning, audit trails and data minimization. Never commit secrets. Assess backup, restore, migrations and incident response. Destructive operations require explicit approval. Do not expose private credentials in clients.

## Releases and updates
Use semantic versioning according to compatibility impact. One approved change per release; documentation-only governance changes may use the standard's own version without publishing an application binary. Tag immutable verified artifacts, document checksums/signatures, release notes, known limitations and rollback. Android independently distributed apps start with a minimal 0.0.1 foundation and updater where feasible; fetch approved release metadata and signed APKs, verify integrity and signing identity, prevent unintended downgrades, respect OS installation consent, avoid embedded credentials. Store-distributed apps follow store update rules. Never equate a commit with a release.

## Deployment
Prefer isolated Docker services where appropriate. Provide install/update/health/uninstall procedures, environment templates, configurable ports and domains, preflight checks and idempotence. Separate clean install from update; disclose destructive effects. Verify health and recovery. Record deployment evidence separately from build evidence.

## Audit and priority
P0 critical security/data loss/outage; P1 functional or stability blocker; P2 performance/usability; P3 feature; P4 cosmetic/experimental. Reprioritize by severity, dependencies, impact and evidence. Audit repository alignment, security, dependencies, architecture, tests, issues, PRs, releases and deployment. Findings enter roadmap; audit is not implementation authorization.

## Definition of done
Approved scope implemented; relevant tests and regression checks pass; security and UI reviewed; documentation and issue status aligned; version and artifacts verified where applicable; recovery documented; limitations disclosed. Record exact commands/results, commit SHA and untested environments. Distinguish verified release from verified production deployment. Never claim completion without evidence.

## Rollout
1. Publish canonical standard (this document).
2. Inventory and classify owned repositories; identify forks and exceptions.
3. Audit one repository against its latest commit.
4. Present one scoped adoption change for approval.
5. Implement, verify, document and release; repeat sequentially.

## Control identifiers
GOV-001 governance; REP-001 repository; PRD-001 requirements; ARC-001 architecture; SEC-001 security; DEV-001 development; UX-001 interface; QA-001 testing; REL-001 release; DEP-001 deployment; OTA-001 updates; AI-001 AI accountability; AUD-001 audit; DR-001 recovery; OPT-001 optimization. All prefixed BNSH-.

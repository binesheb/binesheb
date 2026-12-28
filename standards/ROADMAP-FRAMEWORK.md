# BNSH canonical roadmap and change-tracking framework
Version 1.0 | SES-005 | 2026-12-28
Owner: Binesh Ellupurayil Balachandran
Parents: [BNSH-SES-001 v1.1](./BNSH-SES-001.md), [canonical AGENTS.md](./AGENTS.md).
Scope: template and governance only. Repository adoption requires separate approval; existing roadmaps remain unchanged.

## Rules
GitHub is the source of truth. Maintain a durable roadmap and one traceable issue per approved change; equivalent existing records may be retained. Use a unique immutable ID such as PROJECT-AREA-001; never reuse IDs. Record findings even when implementation is deferred, within authorized documentation scope. Link duplicates to the canonical record. Keep roadmap, issue, PR (if authorized), commit, release and deployment evidence aligned. Do not create branches or CI contrary to local policy. Do not expose private details in public records.

## Priority and queue
P0 critical security/data loss/outage; P1 functional/stability; P2 performance/usability; P3 feature; P4 cosmetic/experimental. Reassess against current HEAD, severity, dependencies, operational impact and risk. Dependency prerequisites precede dependent work; unresolved dependencies block implementation. Within comparable priorities prefer ready changes with higher impact and lower risk, then oldest discovery date. Record reasons for reprioritization. P0 requires immediate assessment, not automatic authorization. One active approved change per governed workflow; do not bundle unrelated work. A held/rejected item cannot enter implementation without new approval.

## Independent status fields
Approval: PENDING | APPROVED | REJECTED | HOLD.
Implementation: DISCOVERED | ANALYSED | PRIORITISED | READY | IMPLEMENTING | TESTING | FAILED_VERIFICATION | BLOCKED | VERIFIED | DOCUMENTED | SUPERSEDED | CLOSED.
Release: NOT_APPLICABLE | PENDING | BUILT | RELEASED | WITHDRAWN.
Deployment: NOT_APPLICABLE | NOT_DEPLOYED | DEPLOYING | VERIFIED | FAILED | ROLLED_BACK.
Record status changes with date, actor, reason and evidence. Approval must reference scope and baseline commit. Recheck target HEAD before write; reassess approval if intervening changes affect scope. Never mark VERIFIED without actual acceptance evidence. Failed tests return to implementation within approved scope; otherwise request approval. A release is not a deployment. Use NOT_APPLICABLE only with reason. CLOSED requires verified applicable acceptance criteria, documentation, release and deployment evidence where required, or explicit rejection/supersession disposition with reason. Do not silently close unresolved blockers.

## Copyable ROADMAP.md template
```markdown
# Project roadmap
Repository: owner/name
Reviewed HEAD: [SHA]
Last reviewed: [UTC timestamp]
Policy: BNSH-SES-001 v1.1; local exceptions: [links or none]

| Order | Change ID | Summary | Priority | Dependencies | Approval | Implementation | Release | Deployment | Issue |
|---|---|---|---|---|---|---|---|---|---|
| 1 | PROJECT-AREA-001 | [summary] | P1 | none | PENDING | PRIORITISED | PENDING | NOT_DEPLOYED | [link or pending] |

## Active change
[One approved ID or none]
## Blocked and held
[IDs, reasons, prerequisites and next review]
## Closed and superseded
[IDs, disposition and evidence links]
## Review history
[date, actor, baseline SHA, queue changes and rationale]
```

## Copyable individual change record / issue template
```markdown
# [CHANGE-ID] [Title]
- Repository / target branch:
- Discovered date / source:
- Baseline commit SHA:
- Classification: feature / defect / security / optimization / documentation
- Priority / rationale:
- Dependencies / blockers:
- Approval: PENDING
- Approval actor / date / approved scope / baseline:
- Implementation: DISCOVERED
- Target version:
- Release: PENDING
- Deployment: NOT_DEPLOYED

## Problem and evidence
[Observed behavior, references, impact; distinguish facts from assumptions.]
## Proposed solution and scope
[In scope, out of scope, affected files/components, alternatives.]
## Risks and rollback
[Security, privacy, data, compatibility, operational risks; recovery steps.]
## Acceptance criteria
- [ ] [Measurable condition]
## Verification plan
[Commands, environments, expected outcomes, regression checks.]
## Actual implementation and evidence
[Changed files, exact commands/results, failures, retests, untested areas.]
## Traceability
[Issue, PR if applicable, commit SHA, release/tag/artifact and deployment evidence.]
## Status history
[UTC date, actor, old/new status, reason, evidence.]
## Closure
[Disposition, criteria results, actual version, limitations, follow-up IDs.]
```

## Approval and release gate
Present one proposal with baseline SHA, scope, risk, acceptance criteria, test plan, rollback and target version. APPROVE authorizes only that scope; REJECT records reason; HOLD retains item. No implementation from audit permission alone. Verify latest HEAD and approved scope before changes. Test, fix and retest; document exact results. One approved change per release using semantic versioning; documentation-only governance changes may use document versions without application binary. Never fabricate releases or deployment evidence. If tooling cannot perform a required action, mark blocked and disclose.

## Review and reconciliation
Before each proposal and after each implementation, reconcile current HEAD, roadmap, open issues/PRs, releases and relevant docs. Record discrepancies and propose fixes rather than silently expanding scope. Do not blindly merge or close stale PRs. Maintain historical records, link superseding IDs and preserve audit trail. Keep sensitive evidence private.

## Acceptance checks for adoption
Unique IDs; valid statuses; explicit dependencies with no cycles; at most one active approved change per workflow; approval tied to scope and SHA; no closed item lacking disposition/evidence; no release or deployment claim without proof; roadmap and issue links consistent. Manual checks are acceptable where CI is prohibited. This template does not automatically enforce these checks.

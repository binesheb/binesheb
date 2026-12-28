# BNSH canonical GitHub issue and pull request management framework
Version 1.0 | SES-006 | 2026-12-28
Owner: Binesh Ellupurayil Balachandran
Baseline: 6ff60526545e3ce8db52a18c0f98e36201dc7796
Parents: [BNSH-SES-001](./BNSH-SES-001.md), [AGENTS](./AGENTS.md), [Roadmap framework](./ROADMAP-FRAMEWORK.md).
Scope: canonical guidance and copyable templates only. Adoption, live labels, issue edits, PR actions and automation require separate authorization. Existing approved local policies and upstream rules take precedence; never bypass protections.

## Issue controls
- ISS-001: Review all open issues, following pagination; record review scope, date and target HEAD. Reconcile with PRD, roadmap, open PRs and releases.
- ISS-002: Assign each actionable canonical issue a permanent change ID; link equivalent existing records rather than duplicating.
- ISS-003: Identify duplicates and overlapping scope; link canonical issue and preserve unique evidence before proposing closure.
- ISS-004: Classify by P0–P4, type, impact, dependencies and evidence. P0 triggers assessment, not automatic implementation.
- ISS-005: Confirm requirements alignment; propose requirement changes explicitly when necessary.
- ISS-006: APPROVE / REJECT / HOLD applies to one defined scope and baseline. Audit permission is not write permission.
- ISS-007: Link actual commits, PRs if applicable, releases and deployment evidence; do not invent links.
- ISS-008: Close only on verified applicable acceptance and documented disposition, or authorized rejection, duplicate or supersession. Keep unresolved release/deployment gates visible.
- ISS-009: Review stale and blocked issues individually; age alone is not a closure reason. Record next review and owner where known.
- ISS-010: Preserve decision history, evidence and reopening rationale. Reopen regressions with new evidence or create linked follow-up if scope differs.

## Pull request controls
- PR-001: Review all open PRs, including drafts and pagination, before proposing changes; record reviewed head/base SHAs and review scope.
- PR-002: Compare against current target branch; re-evaluate changed scope and approvals after intervening commits.
- PR-003: Identify conflicts, overlapping PRs, dependencies and superseded work; never discard others' work silently.
- PR-004: Require approved change ID and scope for owned implementation; third-party contributions follow upstream rules.
- PR-005: Review actual diff for functionality, security, privacy, dependencies, licensing, migrations, UI and regressions as applicable.
- PR-006: Verify relevant test evidence, required checks and review approvals at current head; manual checks where CI is explicitly prohibited. Pending or failed required checks block merge.
- PR-007: Passing CI alone is insufficient. Confirm acceptance criteria, documentation, rollback, unresolved review threads and release implications.
- PR-008: Respect permissions, branch protections and required reviews. Never force merge, bypass or disable checks to achieve completion.
- PR-009: Record merge, rejection, duplicate or supersession rationale and resulting commit; preserve history. Do not close or merge merely because a PR is old.
- PR-010: Follow upstream contribution guidelines, license and maintainer decisions. Do not impose owned-project rules on upstream repositories.

## Direct-to-main
Use main only where authorized and allowed. Do not create branches or PRs unnecessarily. Record issue/change ID, reviewed HEAD, exact diff, test evidence and resulting commit; recheck HEAD before writing. If protections require a PR, request authorization for the required workflow rather than bypassing. No new CI where prohibited. One approved change per release; documentation-only governance may use document versions.

## Proposed label taxonomy
Labels are optional mirrors, not authority. Existing equivalents may be retained. Do not create or apply labels without adoption approval.
- priority:P0 through priority:P4 (same definitions as roadmap).
- type:feature, type:defect, type:security, type:optimization, type:documentation.
- approval:pending, approval:approved, approval:hold, approval:rejected.
- status:blocked, status:in-progress, status:verification, status:verified.
- disposition:duplicate, disposition:superseded, disposition:not-planned.
- needs:review, needs:evidence, needs:decision.
Use one priority and one approval label at a time; canonical roadmap status fields remain authoritative. Never treat an approval label alone as authorization. Sensitive vulnerabilities belong in authorized private reporting channels, not public issues.

## Copyable issue template
```markdown
# [CHANGE-ID] Summary
Repository / branch / baseline SHA:
Type / priority / rationale:
PRD and roadmap links:
Observed problem / reproduction / impact:
Proposed scope / out of scope:
Dependencies / related issues and PRs:
Risks / rollback:
Acceptance criteria:
Verification plan:
Approval actor / date / scope / status:
Target version:
Actual evidence / commit / PR / release / deployment:
Disposition / closure reason / remaining limitations:
```

## Copyable PR template
```markdown
# [CHANGE-ID] Summary
Linked issue / approved scope / approval reference:
Base branch / reviewed base SHA / head SHA:
What changed and why:
Out of scope:
Security / privacy / compatibility / migration impact:
Acceptance criteria and exact tests/results:
Untested areas / screenshots where applicable:
Documentation and roadmap updates:
Rollback / release target:
Review checklist:
- [ ] Scope and latest base reviewed
- [ ] Relevant tests and required checks verified
- [ ] Security and regression review complete
- [ ] Required approvals and review threads resolved
- [ ] Documentation and traceability aligned
```

## Review and disposition
Before each change and after verification, enumerate issues/PRs, reconcile links, identify stale items and propose one next action. For each item record number, title, state, priority, related change, head/base if applicable, evidence, blockers, recommended disposition and rationale. Do not claim complete review if pagination or permissions limit coverage. A draft is not merge-ready. Recheck current PR head and base before authorized merge; verify resulting commit and reconcile issue/roadmap status. Use GitHub automatic closing keywords only when merge itself satisfies closure criteria; otherwise link without auto-close and track outstanding release/deployment gates. Never publish confidential logs or credentials.

## Adoption acceptance checks
All open issues/PRs accounted for or coverage limitation disclosed; duplicate links preserved; approval and scope traceable; current head/base and required checks verified before merge; no unauthorized branch/CI/label changes; closure evidence or authorized disposition recorded; roadmap and release links reconciled. These are documented controls, not automatic enforcement.

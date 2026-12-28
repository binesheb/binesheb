# BNSH universal repository adoption policy
SES-013 | v1.0 | 2026-12-28
Baseline: a66d287bfa0065dd7494cf2fceee7bd3d8cce091
All owned repositories shall adopt [BNSH-SES-001](./BNSH-SES-001.md) and the canonical frameworks in this directory. Apply proportionately to repository purpose; document justified exceptions and preserve approved local controls. Upstream forks follow upstream contribution rules; do not impose incompatible files.
## Required practices
Use GitHub as source of truth; one approved change at a time; main where authorized; no bypass of protections; evidence-based tests, security, releases and deployment. Maintain README, AGENTS, PRD, architecture, roadmap, changelog, security, contribution, testing, deployment, recovery, governance and appropriate license or equivalent existing documents. Never invent requirements or change licenses without approval. Use issue/PR templates where applicable; no new CI where prohibited.
## Adoption sequence
Inventory and classify; pin HEAD; inspect existing instructions, documents, issues, PRs and release state; map controls to evidence; identify conflicts and missing documents; integrate canonical references without overwriting local requirements; verify remote changes; update private compliance matrix with actual evidence. Prioritize A1 then A2/A3/A4; forks require upstream-compatible treatment. Do not publish private inventory or secrets. No application code, release, production or destructive changes under documentation adoption alone.
## Acceptance
Canonical reference and applicable local requirements reconciled; exceptions recorded; existing functionality and documents preserved; exact commit and readback evidence; unassessed controls remain unassessed. Policy publication is not repository adoption or automated enforcement.

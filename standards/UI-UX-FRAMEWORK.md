# BNSH ui ux framework
Version 1.0 | SES-011 | 2026-12-28
Baseline: 775bdfb30503f55626a6d50d0509b7dea3f6e783
Parent: [BNSH-SES-001](./BNSH-SES-001.md), [AGENTS](./AGENTS.md), [Roadmap](./ROADMAP-FRAMEWORK.md), [Issue/PR](./ISSUE-PR-FRAMEWORK.md).
Canonical guidance only; local approved exceptions and platform protections apply. Adoption requires separate approval.

## Design hierarchy
Information first, communication second, usability/accessibility/performance before aesthetics and animation. Follow Apple HIG where applicable and Android platform conventions; do not force identical interactions across platforms. Consistent typography, spacing, colors, navigation and components; responsive layouts, dark/light themes, readable contrast and scalable text.
## Interaction
One approved component/change at a time. Provide clear loading, empty, error, offline and success states; progress for long tasks, cancellation where safe, confirmation for destructive actions. Preserve user choice, reduced motion, keyboard/focus, screen reader semantics and touch target usability. Avoid misleading status, inaccessible color-only cues and unnecessary animation. Protect sensitive data in screenshots and notifications.
## Verification
Define user task and acceptance criteria; compare before/after; test representative screen sizes, orientation, text scaling, themes, accessibility, latency and error states. For web use applicable WCAG 2.2 AA criteria; document exceptions, not blanket compliance claims. Verify on actual devices where possible; distinguish screenshots from functional tests.
## Record template
Change ID; user need; component; design references; states; accessibility checks; devices; performance evidence; screenshots; limitations; approval and release.

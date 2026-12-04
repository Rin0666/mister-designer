# Workflow

For every UI audit, design or implementation, retrieve [ui-tricks.md](ui-tricks.md) at the same knowledge revision before proceeding. Apply its rules throughout; they are not optional inspiration. The design brief and final house-rule review are required, proportionate to scope. Respect explicit project requirements, accessibility and existing behavior. Also retrieve [ux-principles.md](ux-principles.md) at that revision; use its 20-concept applicability scan in audit, design decisions and review. Do not force irrelevant principles onto the task.

## Discover
Identify product, audience, priority task, user pain, desired outcome, constraints, platform, brand, and scope. For existing code inspect README, package manifest, routes, shared components, CSS/tokens, data contracts and tests. Locate the actual rendered experience if possible. Distinguish observations, hypotheses and missing evidence. Do not invent personas or analytics.

## Audit
Walk through the primary task and failure/recovery paths. Inventory screens, navigation, actions, data states and responsive breakpoints. Identify issues by route, component, viewport, reproduction, expected outcome, severity and applicable source. Check accessibility and broken flows first. Map relevant UX-principle IDs to observed issues, user consequences and testable proposed changes; label hypotheses. If only a screenshot exists, do not claim keyboard, code, performance or interaction tests.

## Design brief (before design or implementation)
Create the brief specified in ui-tricks.md: product, audience, core task, scope, preserved features, visual direction, single focal point and CTA, typography, tokens, copy, state matrix, acceptance tests and exceptions. For a substantial authorized redesign, save DESIGN_BRIEF.md in the target project if documentation is in scope; otherwise include the brief in the response. Use a short intent statement for audit-only work or small fixes. Add a UX decision record with selected principle IDs, user need, concrete application and verification plan. Document tradeoffs, and proportionately note concepts not applicable. Do not require extra approval unless the user requested it.

## Design
Define a one-sentence design intent and task hierarchy. Map the shortest understandable path (not necessarily the fewest clicks). Choose a visual direction fitted to the product and a small token set; describe alternate directions only when useful. Design representative mobile and desktop states before scaling changes. Include empty, loading, error, success, disabled, focus, and destructive states. Consider localization, long names and values, slow networks and reduced motion. State tradeoffs. Apply the selected UX principles to the actual layout, controls, information hierarchy and task journey, not merely as a list of buzzwords.

## Implement
Use the target framework and existing dependencies where practical. Keep API, auth, permission, persistence, URLs, keyboard access and meaningful content intact. Make small reversible changes; avoid wholesale rewrites unless justified and requested. Reuse components where semantics and variants match. Respect repo rules. Do not use demo data in production paths. Never add fake functional buttons, fake social proof or analytics. Do not write outside the scope.

## Validate
Run available lint/typecheck/build/unit tests. If browser tools exist, exercise main user flow and failure states, capture at mobile/tablet/desktop and keyboard-test. Compare before/after evidence. Fix regressions, retest, report not-run items explicitly. Run the mandatory V/C/S anti-template review in ui-tricks.md and verify real loading, error/retry, empty and invalid-route/404 behavior where applicable. Review the selected UX decisions against their acceptance checks; distinguish implementation evidence from measured user outcomes. See quality.md.

## Deliver
For audits: summary, top 3 issues, issue table, concrete fixes, evidence and remaining tests.
For design: design brief, page hierarchy, journey, responsive behavior, tokens, component states, acceptance criteria and house-rule review.
For implementation: design brief, changes by file, what behavior was preserved, checks and results, remaining risk, screenshot evidence if captured, commit/PR only if actually performed.

# Workflow

## Discover
Identify product, audience, priority task, user pain, desired outcome, constraints, platform, brand, and scope. For existing code inspect README, package manifest, routes, shared components, CSS/tokens, data contracts and tests. Locate the actual rendered experience if possible. Distinguish observations, hypotheses and missing evidence. Do not invent personas or analytics.

## Audit
Walk through the primary task and failure/recovery paths. Inventory screens, navigation, actions, data states and responsive breakpoints. Identify issues by route, component, viewport, reproduction, expected outcome, severity and applicable source. Check accessibility and broken flows first. If only a screenshot exists, do not claim keyboard, code, performance or interaction tests.

## Design
Define a one-sentence design intent and task hierarchy. Map the shortest understandable path (not necessarily the fewest clicks). Choose a visual direction fitted to the product and a small token set; describe alternate directions only when useful. Design representative mobile and desktop states before scaling changes. Include empty, loading, error, success, disabled, focus, and destructive states. Consider localization, long names and values, slow networks and reduced motion. State tradeoffs.

## Implement
Use the target framework and existing dependencies where practical. Keep API, auth, permission, persistence, URLs, keyboard access and meaningful content intact. Make small reversible changes; avoid wholesale rewrites unless justified and requested. Reuse components where semantics and variants match. Respect repo rules. Do not use demo data in production paths. Never add fake functional buttons, fake social proof or analytics. Do not write outside the scope.

## Validate
Run available lint/typecheck/build/unit tests. If browser tools exist, exercise main user flow and failure states, capture at mobile/tablet/desktop and keyboard-test. Compare before/after evidence. Fix regressions, retest, report not-run items explicitly. See quality.md.

## Deliver
For audits: summary, top 3 issues, issue table, concrete fixes, evidence and remaining tests.
For design: intent, page hierarchy, journey, responsive behavior, tokens, component states, acceptance criteria.
For implementation: changes by file, what behavior was preserved, checks and results, remaining risk, screenshot evidence if captured, commit/PR only if actually performed.

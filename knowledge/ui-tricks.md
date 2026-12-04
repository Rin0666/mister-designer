# UI tricks — mandatory anti-template design rules

These are owner-defined house rules, not claims of universal UX research or WCAG requirements. Apply them to all new or redesigned UI in scope. For audits, report violations without editing. Preserve existing business functionality, user-generated content, accessibility and explicit brand requirements. If an explicit project requirement necessitates a deviation, document the exception and reason in the design brief. Never invent evidence, omit necessary functionality, or compromise accessibility to comply with a stylistic rule.

## Visual direction

- V01 — Remove purple gradients. Use flat, intentional colors and solid surfaces rather than a purple gradient as a shortcut to visual interest. Do not interpret this as a ban on all solid purple brand colors.
- V02 — No gradient text. Use readable solid foreground colors with verified contrast.
- V03 — No decorative glow effects: remove neon halos, luminous shadows and glows around headings, cards and controls. Retain visible accessible focus indicators.
- V04 — Remove glossy blobs, floating abstract gradient orbs, and decorative glass-like blobs. Replace them with meaningful product imagery, diagrams, typography or whitespace.
- V05 — No emojis as designed interface copy, icons or decoration. Use descriptive text or consistent accessible icons when useful. Preserve actual user-entered content and data.
- V06 — Remove the promotional pill/eyebrow above the headline. Lead with the headline itself. Keep necessary semantic labels, breadcrumbs and genuine status indicators.
- V07 — Stop centering everything. Default to aligned, left-aligned content for left-to-right reading; use intentional asymmetric or grid compositions. Center only where a specific component warrants it (e.g. short dialog or empty state).
- V08 — Use a 4-point spacing grid. Define spacing tokens in 4px increments, e.g. 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96. Use tokens for padding, gap and margins; intrinsic text, borders, fluid layout and accessibility are not forced to exact multiples.
- V09 — Remove decorative pill corners from buttons, cards and containers. Prefer modest, consistent radii (e.g. 4–8px on controls, 8–12px on cards) or square corners according to the brief. Preserve functional shapes such as switches, avatars and required status treatments.
- V10 — Do not select Inter for new or redesigned UI by default. Choose typography suited to the product, e.g. Manrope, DM Sans, Source Sans 3, IBM Plex Sans, or a system stack; consider readability, licensing and loading. Replace existing Inter in scope unless a required brand rule or explicit request says otherwise.
- V11 — No tiny all-caps labels or excessive tracking. Use clear sentence-case labels in readable sizes, with exceptions only for meaningful acronyms or identifiers.
- V12 — Remove repeated decorative icon boxes on every card. Use icons only when they convey meaning, aid scanning or represent an actual action.
- V13 — Give the hero one bright, intentional focal moment: a single focal accent, product demonstration, compelling image or primary action. Keep other elements subordinate. Do not add a marketing hero to a utility screen or dashboard that doesn't need one; establish a single relevant focal area instead.
- V14 — Stop bouncing. Remove decorative bounce loops, floating animations, gratuitous entrance effects and attention-seeking motion. Use short, purposeful feedback transitions only where helpful, respecting reduced motion.

## Copy, hierarchy and trust

- C01 — Say what the product does. Write a concrete headline and supporting copy that describes the task, user and outcome. Example: "Split game purchases with friends" rather than "Unlock the future of gaming together."
- C02 — Remove hype words and unsupported superlatives (e.g. revolutionary, game-changing, next-generation, ultimate, seamless, world-class). Replace them with specific, truthful capability statements.
- C03 — One visually dominant primary button per screen, task or hero. Use secondary text links or quieter controls for alternatives; keep necessary navigation and task actions. Do not make multiple actions compete for the same attention.
- C04 — No fake reviews, testimonials, star ratings, logos, metrics or endorsements. Use only attributable, verified evidence. If none exists, omit the proof section; do not invent placeholders presented as real.
- C05 — Remove promotional stat banners and decorative KPI strips. Keep legitimate operational metrics, reporting dashboards, and verified data required for the task.
- C06 — Make every card say something. Require distinct useful content, a clear purpose and, if actionable, an understandable next step. Merge or remove repetitive filler cards; keep real features accessible.

## Production interaction states

- S01 — Implement proper loading states for asynchronous work. Keep layout stable, use skeletons for recognizable content shapes or a labeled progress state for actions, prevent duplicate submissions as appropriate, preserve existing content for refreshes, and support timeout/retry or cancellation where possible. Do not invent progress percentages or delay responses artificially.
- S02 — Provide a useful 404 page for route-based apps with clear explanation, a home or relevant recovery link, and a working not-found route. Preserve correct HTTP 404 status where the platform permits; document SPA hosting limitations. Test an invalid URL rather than merely designing a mock page.
- S03 — Display real, actionable error messages grounded in actual validation, API, permission or network outcomes. Explain what failed and what the user can do; retain entered data when safe. Do not expose secrets, raw stack traces, internal SQL or sensitive backend details. Generic fallback copy is allowed only for genuinely unknown failures.
- S04 — Cover applicable empty, loading, success, error, offline/timeout, disabled and focus states in the component state matrix. Test failure and recovery paths rather than only the happy path.

## Required design brief

Before implementing a new design or redesign, produce a brief (DESIGN_BRIEF.md in the target project when writing documentation is in scope; otherwise present it in the response). For a small fix, use a proportionate short brief. For a read-only audit, record a short scope/intent statement instead of writing a file. Include:

1. Product and audience; primary user problem and task.
2. Scope, business constraints, features/data contracts to preserve, and evidence versus assumptions.
3. Visual direction (three attributes), layout/alignment, single focal point and primary action.
4. Typography choice (not Inter by default), colors, 4-point spacing tokens, corner-radius and motion rules.
5. Concrete headline/copy, meaningful sections/cards, genuine evidence only.
6. Mobile/desktop behavior, accessibility and applicable interaction states (including 404 and real errors).
7. Acceptance criteria, testing plan and any explicit exceptions to the house rules.
8. UX decision record from [ux-principles.md](ux-principles.md): applicable concept IDs, user need, concrete design decision, expected benefit as a hypothesis, and verification method. Note conflicts and scope exclusions.

Do not turn the brief into an unnecessary approval gate; if the request authorizes implementation, proceed after documenting the brief unless approval was requested.

## Final review

For each relevant V, C and S rule, record pass, fail, not applicable (with reason) or not verified (with missing evidence). Fix failures in scope during implementation and repeat the review. Do not claim a full house-rule pass or release readiness when relevant checks remain failed or unverified. Report any justified exceptions, and do not conflate these preferences with accessibility conformance.

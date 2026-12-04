# Quality gates and review rubric

## Severity
P0 critical: data loss, unauthorized exposure, unsafe payment/transaction, or essential task impossible. P1 high: major flow blocked for a relevant user group, meaningful accessibility violation, broken mobile action, serious misleading UI. P2 medium: recoverable friction or inconsistency. P3 low: polish. For every issue include evidence/location, consequence, proposed fix, and verification method. Mark inferred findings as hypotheses.

## Scoring
This internal heuristic rubric is an opinionated decision aid, not research-validated measurement or certification.

| Criterion | Max points |
|---|---:|
| Visual aesthetics and product-fit | 20 |
| Usability and task completion | 20 |
| Hierarchy and content clarity | 15 |
| Responsive behavior | 15 |
| Accessibility | 10 |
| Design consistency | 10 |
| Performance | 5 |
| Interaction feedback | 5 |

For each criterion assign a 0–5 anchor: 0 absent/broken, 1 severe, 2 substantial gaps, 3 functional with notable gaps, 4 strong with minor gaps, 5 strong with supporting evidence. Multiply by max points / 5. Mark unknown if evidence is insufficient; show assessed weight and subtotal separately rather than treating unknown as zero or passing. Only report a full score out of 100 if all dimensions have evidence. Target 90 for a full review, never a claimed objective guarantee. P0/P1 and known accessibility failures override a high score; do not approve release with unresolved critical issues. Note subjective judgment separately.

## Mandatory house-rule gate
Read [ui-tricks.md](ui-tricks.md) for all UI tasks. Require its design brief (or audit scope statement) and check every applicable V/C/S rule. Mark each pass, fail, not applicable with reason, or not verified with reason. For implementation fix in-scope violations, retest, and report any explicit project exceptions. A high aesthetic score never overrides unresolved failures; distinguish house style from accessibility/security requirements. Verify actual loading, error/retry and not-found routes where applicable. Do not claim production-ready status with relevant checks unverified.

## UX-principle review gate
Read [ux-principles.md](ux-principles.md) for every UI task. Confirm that the brief or audit identifies applicable principle IDs and ties them to concrete user needs, design choices and verification. Review relevant choices as implemented/observed, failed, not verified, or not applicable with a reason. A design inspection is not evidence of an actual cognitive or behavioral effect. Test realistic task completion, recovery, discoverability and comprehension where possible. Preserve the mandatory house-rule gate; do not introduce deceptive progress, coercive defaults, artificial urgency, unnecessary complexity, or hidden essential controls to satisfy a principle.

## Acceptance checks
- Primary task succeeds and existing features remain intact.
- Real labels, feedback and recoverable error states; no deceptive or dead controls.
- Main view readable at small and large widths with no unintentional overflow.
- Relevant accessibility checks verified and remaining criteria explicitly untested.
- Consistent tokens and hierarchy; design direction fits the audience.
- Tests and performance evidence reflect what was actually executed.

For screenshot-only reviews, score only observable dimensions; do not label the project production-ready. For production reviews, report exact test evidence and limitations. For recommendations, differentiate verified standard, research-supported heuristic and house style.

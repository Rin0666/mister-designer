# UX principles — applied decision framework

All 20 owner-requested concepts must be considered in UI audit, design and implementation tasks, alongside the mandatory ui-tricks.md house rules. Apply those relevant to the actual task; do not force all 20 into a screen. IDs are stable for design briefs, issue reports and final review. Research effects describe tendencies under particular conditions, not guaranteed design outcomes. Gestalt principles concern perceptual grouping; interface applications are design translations. Heuristics and management adages are not empirical laws of all human behavior. See sources.md for references and limitations.

## Visual perception and hierarchy

| ID / concept | Apply in design | Verify / avoid |
|---|---|---|
| UX01 — Aesthetic-usability effect | Use coherent typography, alignment, meaningful imagery and polished feedback to strengthen perceived ease and trust. | Measure task completion, errors and time separately from perceived attractiveness. Attractive design can hide usability problems. Do not trade accessibility for polish. |
| UX02 — Law of proximity | Use the 4-point grid: smaller gaps inside related groups, larger gaps between unrelated groups; associate labels, inputs, hints and errors spatially. | Check groups at desktop and mobile widths. Do not group unrelated actions accidentally or shrink accessible target spacing. |
| UX03 — Von Restorff effect (isolation effect) | Make the primary action or critical information distinctive from comparable neighbors through restrained contrast, scale or placement; use the single focal point rule. | Check that the intended action stands out without distracting from warnings or accessibility. Distinctiveness alone does not prove better conversion; avoid competing highlights. |
| UX06 — Law of Prägnanz (good form) | Prefer coherent, easily parsed composition, simple recognizable shapes, aligned structures and uncomplicated iconography. | Check comprehension, not merely visual minimalism. Do not remove labels, required controls or meaningful detail. |
| UX09 — Law of common region | Use a shared boundary or surface for elements that belong together, e.g. a form section or order summary. Use it selectively; spacing alone may suffice. | Ensure boundaries match task relationships and survive reflow; do not create decorative card wrappers everywhere. |
| UX11 — Law of similarity | Give equivalent controls consistent visual treatment, component states, typography and semantic behavior. | Check that visually similar controls act alike; differentiate destructive or special actions without relying on color alone. |
| UX16 — Uniform connectedness | Use continuous surfaces, shared visual properties or explicit connectors to convey genuine relationships, e.g. segmented controls or step sequences. | Check that connection implies the correct grouping or sequence. Distinguish uniform connectedness (continuous homogeneous regions) from element connectedness (visible links between elements); the latter is also useful. Avoid spurious connections. |

## Memory, discoverability and cognitive effort

| ID / concept | Apply in design | Verify / avoid |
|---|---|---|
| UX07 — Serial position effect | Place high-priority information near the beginning of a meaningful sequence and summarize the key outcome or next action at its end. Preserve familiar navigation order. | Check scanning and recall with realistic tasks. Primacy and recency depend on presentation and retrieval conditions; do not bury essential middle items or reorder familiar navigation without reason. |
| UX08 — Progressive disclosure | Make core actions visible; reveal infrequent advanced options through clearly labeled, keyboard-accessible expansion or secondary views. Use staged disclosure only for separable sequential steps. | Test discovery, back navigation, preserved settings and expert workflows. Do not hide prices, consent, cancellation, warnings or options required for the primary task. |
| UX12 — Recognition over recall | Use persistent labels, meaningful menu text, visible choices, contextual help, recent items and previously entered values where safe. | Test whether users can complete tasks without remembering codes or information from other screens. Do not expose sensitive history or replace all labels with icons. |
| UX17 — Paradox of the active user | Support learning through the task itself: understandable defaults, contextual guidance, examples and reversible exploration. Allow optional help rather than compulsory lengthy tours. | Test first-use behavior and recovery without giving instructions; users may favor completing work over learning new methods. Do not claim nobody reads manuals or omit important safety instructions. |
| UX18 — Cognitive load | Remove irrelevant decisions and duplicate steps, group information meaningfully, use plain language, provide feedback and retain context across steps. Match information density to task complexity and expertise. | Observe confusion, errors, task time and self-reported effort when feasible. Do not impose a fixed maximum number of options or assume fewer clicks always mean less effort. The learning theory is not a universal UI formula. |

## Complexity and prioritization

| ID / concept | Apply in design | Verify / avoid |
|---|---|---|
| UX05 — Tesler's law (conservation of complexity) | Shift avoidable work from the user to the system through validated defaults, calculations, autofill, sensible automation and clear error handling. | Preserve transparency, overrides, review steps and error recovery. Some domain complexity remains; this is a design maxim, not a measurable conservation law. |
| UX13 — Pareto principle | Use actual usage, support and task data to prioritize the few workflows or defects with the greatest impact. Keep frequently used actions easy to reach. | Do not assume an exact 80/20 split or remove infrequent but essential, accessibility-related or high-risk tasks. With no data, label priorities hypotheses. |
| UX14 — Occam's razor | Among solutions that meet the same requirements, prefer the one with fewer unnecessary assumptions, components and interaction steps. | Compare actual flows and maintenance burden; simpler appearance alone is not simpler use. Preserve correctness, control, accessibility and recoverability. |
| UX15 — Parkinson's law | Treat as a planning adage: set realistic timeboxes for discovery and iteration; avoid needless scope expansion and reduce unnecessary waiting in the user flow. | Do not impose artificial countdowns, forced session deadlines or rushed decisions. Timeboxes do not waive necessary testing; this is not a validated universal UX law. |

## Motivation, choice and experience

| ID / concept | Apply in design | Verify / avoid |
|---|---|---|
| UX04 — Zeigarnik effect | For genuinely multi-step tasks, save drafts when permitted and show unfinished work and a clear resume action. Support the related tendency to resume interrupted tasks (Ovsiankina effect). | A 2025 meta-analysis did not establish a general memory benefit for unfinished tasks; do not promise that effect. Test actual resumption, preservation and dismissal. No guilt, artificial incompleteness or manufactured engagement loops. |
| UX10 — Goal-gradient effect | Where a user chooses a meaningful, finite goal, show actual completed steps and remaining work; give clear, truthful progress and completion feedback. | Verify progress is calculated from real state, is accessible and handles changing totals. No fake progress, arbitrary streaks, pressured spending or false urgency. Findings from reward programs are context-specific. |
| UX19 — Default effect | Select helpful, low-risk, transparent and editable defaults based on user intent or a justified system convention. Preserve user preferences when appropriate. | Verify defaults are accurate, reversible and do not opt people into optional charges, tracking, marketing or consent. Leave consequential choices unselected when necessary. Default effects vary by context. |
| UX20 — Peak-end rule | Improve the most consequential moments (including frustration and recovery), and end successful tasks with clear confirmation, outcome, receipt or useful next step. | Test the whole journey, including negative peaks, duration and failures. Do not disguise friction or rely on a celebratory animation to compensate for harm; remembered experience is not the only measure of usability. |

## Applying principles in the design pipeline

1. Identify the priority user task and evidence. Use all four groups above as an applicability scan, selecting only materially relevant principles. For a small change, use a short scan rather than creating paperwork.
2. In the design brief, record for each selected principle: ID and name, observed issue or user need, concrete design decision, expected benefit as a hypothesis, and acceptance/verification method. Record conflicts (e.g. simplifying versus exposing required controls) and explain the resolution. Prioritize accessibility, security, real user needs and functionality over aesthetic or behavioral effects.
3. In design and implementation, map principles to actual components, layout, copy, states and flow. Keep the owner's UI tricks in force. Never add features solely to tick a principle box.
4. In final review, record status for relevant decisions: implemented/observed, failed, not verified, or not applicable (reason). Distinguish inspecting the implementation from validating the human outcome. Test relevant tasks and adverse states where possible. Do not declare all 20 laws satisfied or claim a causal uplift without evidence.

### Example decision record

| Principle | User need | Design decision | Acceptance and evidence |
|---|---|---|---|
| UX02 proximity + UX12 recognition | Users must understand which amount belongs to each member in a shared purchase. | Place member, owed amount and status in the same aligned row; use a larger gap before the next group. | At 390px and desktop, each amount is unambiguously associated; keyboard and screen-reader labels checked. Actual reduction in confusion requires user testing. |
| UX08 disclosure + UX05 complexity | Users add an ordinary item quickly but sometimes need advanced settings. | Show required fields first, put optional advanced settings behind a labeled expansion; maintain existing validation and defaults. | Common and advanced paths work; controls discoverable by keyboard; no hidden fees or required inputs. |
| UX04 resumption + UX10 progress + UX20 ending | Users may leave a lengthy form and return later. | Save authorized draft; show true step count, Resume draft and final confirmation only after success. | Interrupt and reopen; restore permitted fields; no false success, fabricated progress or lost data; test cancellation. |

These principles complement rather than replace WCAG, existing user research, usability testing, and the house-rule quality gate.

# Research sources

Initial source review: 2026-12-04. Verify live source text when applying a specific requirement; do not rely on a stale summary. The operational guides are original synthesis, not reproduced articles.

| Source | Type | Application |
|---|---|---|
| [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative accessibility standard | Contrast, reflow, keyboard, focus, targets and form requirements |
| [W3C understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/intro.html) | Explanatory guidance | Criteria interpretation and testing limitations |
| [WAI ARIA dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) | Implementation guidance | Dialog semantics and keyboard focus |
| [WAI keyboard interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/) | Implementation guidance | Native semantics and predictable focus |
| [NN/g usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) | Expert inspection heuristics | Usability audit and error recovery |
| [GOV.UK error summary](https://design-system.service.gov.uk/components/error-summary/) | Public design-system pattern | Accessible form validation |
| [Baymard checkout fields](https://baymard.com/research-articles/checkout-flow-average-form-fields) | Ecommerce-specific applied research | Reduce unnecessary form input effort |
| [web.dev Web Vitals](https://web.dev/articles/vitals) | Performance metric guidance | LCP, INP, CLS, field thresholds |

## UX principles source expansion (v1.2.0)

Reviewed source summaries and accessible guidance on 2026-12-04. The design translations in ux-principles.md are original recommendations. This is not an exhaustive systematic literature review.

| Source | Type | Concepts and caveat |
|---|---|---|
| [Laws of UX index](https://lawsofux.com/laws/) | Secondary design reference | Overview and terminology; not primary experimental proof of every named law |
| [NN/g aesthetic-usability effect](https://www.nngroup.com/articles/aesthetic-usability-effect/) | Applied UX guidance | Perceived ease may differ from observed task performance |
| [NN/g proximity](https://www.nngroup.com/articles/gestalt-proximity/) and [similarity](https://www.nngroup.com/articles/gestalt-similarity/) | Applied visual design guidance | Perceptual grouping and UI applications |
| [Wagemans et al. (2012), A century of Gestalt psychology in visual perception](https://pubmed.ncbi.nlm.nih.gov/22845751/) | Review article | Classical and newer grouping principles; visual perception is not task-performance validation |
| [Palmer & Rock (1994), Rethinking perceptual organization](https://pubmed.ncbi.nlm.nih.gov/24203413/) | Primary theoretical research | Uniform connectedness and homogeneous regions; distinguish from visible links |
| [NN/g progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/) | Applied UX guidance | Essential vs advanced features, discovery and staged disclosure tradeoffs |
| [NN/g usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) | Expert heuristic | Recognition rather than recall; contextual help and error prevention |
| [Ghibellini & Meier (2025), Interruption, recall and resumption](https://www.nature.com/articles/s41599-025-05000-w) | Meta-analysis | Resumption tendency supported; no general unfinished-task memory advantage established |
| [Kivetz, Urminsky & Zheng (2006), Goal-gradient hypothesis](https://doi.org/10.1509/jmkr.43.1.39) | Empirical research | Reward-goal proximity in specific contexts, not evidence for every UI progress bar |
| [Jachimowicz et al. (2019), When and why defaults influence decisions](https://doi.org/10.1017/bpp.2018.43) | Meta-analysis | Default effects vary across settings; no justification for manipulative defaults |
| [UK CMA online choice architecture evidence review](https://www.gov.uk/government/publications/online-choice-architecture-how-digital-design-can-harm-competition-and-consumers/evidence-review-of-online-choice-architecture-and-consumer-and-competition-harm) | Evidence review | Consumer autonomy and harm from choice architecture |
| [Alaybek et al. (2022), Peak-end rule meta-analysis](https://doi.org/10.1016/j.obhdp.2022.104149) | Meta-analysis | Retrospective evaluations, not a replacement for end-to-end usability |
| [Sweller (1988), Cognitive load during problem solving](https://doi.org/10.1207/s15516709cog1202_4) | Primary research | Learning and problem solving; UI translation needs contextual evaluation |
| [Public Design Atlas, paradox of the active user](https://www.designatlas.org/en/foundations/hci/paradox-of-the-active-user/) | Secondary HCI reference | Carroll and Rosson's active-user learning tradeoff; avoid absolute claims |

Tesler's law, Pareto, Occam and Parkinson are used here as design or planning heuristics, not experimentally proven universal UI laws. Serial position and isolation effects are memory research concepts; their UI applications in this guide are hypotheses, not guaranteed conversion effects.

Further reading for subsequent research (not a claim of completed review): [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/), [Material Design](https://m3.material.io/), [GOV.UK Service Manual user research](https://www.gov.uk/service-manual/user-research).

The typography scales, sample palette, spacing defaults, art direction rules, viewport matrix and scoring system are house recommendations. They are not universal research findings or mandatory WCAG rules. Validate against users and project constraints. Avoid extending checkout findings to unrelated products without testing.

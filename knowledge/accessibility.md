# Web accessibility

Target WCAG 2.2 AA unless the project requires a different standard. Consult the actual criterion and exceptions before reporting conformance. This guide is not a complete audit.

- Text contrast: ordinarily at least 4.5:1; large text at least 3:1 (1.4.3, exceptions apply). Relevant non-text UI boundaries and meaningful graphics generally require 3:1 against adjacent colors (1.4.11). Test all meaningful states.
- Preserve text resizing to 200% (1.4.4) and reflow at 320 CSS px equivalent width (1.4.10; exceptions for inherently two-dimensional content). Avoid global horizontal overflow. Keep tables usable through localized scroll where necessary.
- Pointer targets: 24 x 24 CSS px minimum at AA (2.5.8, spacing and other exceptions apply). Prefer 44 x 44 CSS px for comfortable touch use where practical, not a blanket AA requirement.
- Use semantic headings, native buttons/links/inputs, accessible names, labels and meaningful image alternatives. Do not use placeholders instead of labels. Decorative images can have empty alt. Avoid inappropriate ARIA or positive tabindex.
- All meaningful functionality must be keyboard-operable. Preserve visible focus and logical order; ensure sticky content does not fully obscure focused controls (2.4.11). Do not trap focus outside appropriate dialogs. Dialogs should move focus inside, keep Tab within, close on Escape where appropriate, and restore focus logically (APG). Provide visible dismissal.
- Associate errors with fields and identify them in text. Announce meaningful dynamic status when appropriate without interrupting constantly. Provide instructions and preserve entries after errors; do not rely on color alone. Review accessible authentication and redundant entry criteria where applicable.
- Respect prefers-reduced-motion and provide alternatives to motion/drag-only interactions. Avoid disabling zoom. Give captions/transcripts as applicable.
- Test with keyboard, zoom/reflow, automated checks and screen-reader spot checks (e.g. VoiceOver or NVDA if available). Report exact tooling and coverage. Automated scans do not establish WCAG compliance. Mark untested items unknown.

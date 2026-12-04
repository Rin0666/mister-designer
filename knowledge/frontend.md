# Frontend implementation and verification

Use existing framework, component conventions and dependencies. Do not introduce a UI kit solely to mimic a reference. Read current docs if changing an unfamiliar API.

## CSS and behavior
Prefer native semantic HTML and CSS layout. Use Grid/Flexbox with min-width:0 for flexible children, content-driven breakpoints, fluid widths and responsive images. Apply min/max width where needed; avoid fixed heights for content that can wrap. Keep overflow localized. Use design tokens as CSS variables or framework theme equivalents. Avoid !important cascades; separate tokens, primitives, components and page composition. Preserve dark theme if supported. Use reduced-motion variants. Avoid CSS that removes focus rings without replacement.

## Test matrix
At minimum inspect 320 or 360, 390, 768, 1024 and 1440 CSS px where relevant. Also test long content, empty/slow/error states, keyboard, 200% text zoom, reduced motion and portrait/landscape. These sizes are representative, not a substitute for actual device testing. For critical workflows use browser automation (existing Playwright/Cypress if available), test behavior not just screenshots, and capture before/after when possible. Use non-sensitive fixtures.

## Performance
Measure before changing performance-sensitive paths. Core Web Vitals good thresholds: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 at the 75th percentile of real visits, segmented by device (web.dev). Lab checks are diagnostic and not equivalent to field results. Reserve image dimensions, optimize formats and sizes, load below-fold images lazily, avoid delaying the LCP asset, limit font variants and unnecessary JS, and avoid layout thrashing. Do not invent performance numbers.

## Release checklist
Enforce the design brief and house-rule checklist from [ui-tricks.md](ui-tricks.md). For route-based apps test unknown routes and recovery; for asynchronous operations test pending, duplicate-submit handling, real error/timeout and retry, and preserve safe input. Inspect typography, spacing tokens, focal hierarchy and reduced-motion behavior.
Run project-defined lint, type checks, build and tests when possible. Inspect diff for secrets, broken links, unused dependencies, changes to auth/data contracts and unrelated rewrites. Verify primary workflows. Report commands, exit status, actual screenshots and untested items. Push/deploy/merge only with explicit authorization; prefer a reviewable change set. 

# Product and interaction patterns

## Navigation
Use task-oriented labels and predictable ordering. Preserve deep links, browser back and active state. Choose tabs for peer views, not sequential steps; avoid hidden navigation if it makes core tasks undiscoverable. Keep mobile navigation compact without burying the main action.

## Forms and payments
Ask only for information the operation needs. Use persistent labels, appropriate input type/inputmode/autocomplete, explicit required/optional fields, readable formats and inline hints. Validate after a meaningful interaction or submit; avoid premature red errors while typing. Provide actionable field errors, and for longer forms a linked error summary with focus (GOV.UK pattern). Preserve values. Prevent accidental duplicate submission without locking out recovery. Show pending, success, error and retry states. Confirm irreversible actions and never imply payment succeeded until the backend confirms; manual evidence must be labeled.

## Dashboards
Start with the decisions the dashboard supports. Show date range, units, definitions, freshness and filter state. Use line charts for trends, bars for comparison and tables for exact detail. Sort, search, paginate or virtualize where justified; retain accessible headers and keyboard operation. Use aligned numerals, consistent precision, meaningful missing-data indicators, and avoid misleading scales or decorative 3D. On narrow screens prioritize key KPIs and allow local table scrolling when needed. Preserve filtering, exports, permissions and data semantics.

## Landing pages / ecommerce
Explain what the product is, for whom and why it matters before adding decorative sections. Use one clear primary next action, genuine proof, transparent pricing and an accessible path to details. Reduce unnecessary checkout fields; make total cost, account options and order review explicit. Use real assets and no invented reviews or countdowns. Apply the headline, CTA, card content, typography, focal moment and promotional-stat restrictions in ui-tricks.md.

## Mobile
Design from content constraints, not desktop shrinkage. Avoid clipped dialogs and overlapping fixed bars; account for safe areas and soft keyboards. Use comfortable touch controls, visible focus, accessible labels and enough space around inputs. On iOS web, 16px input text is a practical default to reduce unwanted focus zoom; verify on actual devices. Do not disable pinch zoom. Test scroll and orientation. Preserve actions and meaningful content at narrow widths.

## Component state matrix
Every interactive component: default, hover where available, focus-visible, active, disabled, loading (if async), success, error and empty (if data-driven). Define transitions and user recovery. For destructive actions offer confirmation or undo appropriate to consequence. Avoid spinners with no explanation or recovery. Include stable loading layouts, real actionable validation/API errors, retry where possible, and a useful not-found page on route-based apps. Verify actual states, not just mock designs; see ui-tricks.md.

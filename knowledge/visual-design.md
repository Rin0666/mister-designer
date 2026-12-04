# Visual design and art direction

These are adaptable design defaults, not accessibility standards. Apply the mandatory owner-defined [ui-tricks.md](ui-tricks.md) rules first; they override conflicting aesthetic defaults in this guide. Judge visual choices against the product and its content.

## Composition
Give each view an obvious first read and action hierarchy. Group related elements by alignment and proximity; reserve enclosures for real boundaries. Use consistent gutters and a constrained reading measure. Avoid every section becoming a rounded card; use open layouts, typography, dividers and meaningful whitespace. For dashboards optimize scanning and comparison rather than editorial drama. For expressive brand sites establish a distinct composition, restrained imagery and deliberate typography.

## Type
Choose one readable body family other than Inter by default and optionally one complementary display family; preserve a specifically required brand font as a documented exception. Use actual font weight and size differences to indicate hierarchy. Starting scale: 12/14/16/20/24/32/40/56px, adapt to content. Body typically 16px with 1.4–1.6 line height; dense tables may need 13–14px with sufficient row spacing. Prefer 45–75 characters for long prose; use tabular numerals for aligned metrics. Avoid tiny, low-contrast labels, all-caps paragraphs, overly tight tracking, and text embedded in images. Test font loading and fallbacks.

## Color and surfaces
Define semantic tokens (canvas, surface, text, muted text, border, accent, on-accent, focus, success, warning, danger). Use accent to express interaction or hierarchy; never make color the only signal. Test actual foreground/background pairs including states and dark theme if present. Use a neutral surface palette plus brand-specific accents as a starting point, not a compulsory aesthetic. Use restrained solid surfaces; no purple gradients, gradient text, decorative glow or glossy blobs. Subtle functional shadows may convey depth but do not substitute for contrast or structure.

## Spacing and shape
Use a 4-point spacing grid, starting with a spacing scale 4/8/12/16/24/32/48/64/96px; align to components and adapt where needed. Use smaller spacing within groups and larger between groups. Set consistent radius and border tokens; avoid decorative pill corners on cards and buttons; preserve functional shapes when needed. Keep controls aligned and primary actions visible. Use flexible grid rather than arbitrary pixel positioning.

## Art direction
Pick a specific direction with three descriptive attributes, e.g. precise, calm, data-dense for analytics; editorial, warm, tactile for a craft store. Let imagery serve the product; use licensed or authorized assets, appropriate cropping and consistent icon stroke. Use one intentional focal moment, aligned composition and meaningful content. Remove decorative gradient text, purple gradients, emojis, glossy blobs, repeated icon-box cards and bouncing loops under the house rules; preserve genuine task content and semantic UI.

## Example token specification
Role | Starting value
---|---
canvas / surface | #F8FAFC / #FFFFFF
text / muted | #0F172A / #475569
border | #CBD5E1
accent / on-accent | #1D4ED8 / #FFFFFF
focus | #2563EB
radius | 8px / 12px
control height | 44px comfortable default
spacing | 4, 8, 12, 16, 24, 32, 48, 64
Adapt this palette; validate actual contrast, including borders that communicate state.

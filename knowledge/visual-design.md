# Visual design and art direction

These are adaptable design defaults, not accessibility standards. Judge visual choices against the product and its content.

## Composition
Give each view an obvious first read and action hierarchy. Group related elements by alignment and proximity; reserve enclosures for real boundaries. Use consistent gutters and a constrained reading measure. Avoid every section becoming a rounded card; use open layouts, typography, dividers and meaningful whitespace. For dashboards optimize scanning and comparison rather than editorial drama. For expressive brand sites establish a distinct composition, restrained imagery and deliberate typography.

## Type
Choose one readable body family and optionally one complementary display family; reuse the existing brand font. Use actual font weight and size differences to indicate hierarchy. Starting scale: 12/14/16/20/24/32/40/56px, adapt to content. Body typically 16px with 1.4–1.6 line height; dense tables may need 13–14px with sufficient row spacing. Prefer 45–75 characters for long prose; use tabular numerals for aligned metrics. Avoid tiny, low-contrast labels, all-caps paragraphs, overly tight tracking, and text embedded in images. Test font loading and fallbacks.

## Color and surfaces
Define semantic tokens (canvas, surface, text, muted text, border, accent, on-accent, focus, success, warning, danger). Use accent to express interaction or hierarchy; never make color the only signal. Test actual foreground/background pairs including states and dark theme if present. Use a neutral surface palette plus brand-specific accents as a starting point, not a compulsory aesthetic. Shadows and gradients must serve depth or brand; do not substitute for contrast or structure.

## Spacing and shape
Start with a spacing scale 4/8/12/16/24/32/48/64/96px; align to components and adapt where needed. Use smaller spacing within groups and larger between groups. Set consistent radius and border tokens; reserve pill geometry for compact tags or appropriate controls. Keep controls aligned and primary actions visible. Use flexible grid rather than arbitrary pixel positioning.

## Art direction
Pick a specific direction with three descriptive attributes, e.g. precise, calm, data-dense for analytics; editorial, warm, tactile for a craft store. Let imagery serve the product; use licensed or authorized assets, appropriate cropping and consistent icon stroke. Avoid generic gradient heroes, repeated feature-card grids, random emoji, glass overlays, dashboard decoration and excessive motion unless context warrants. These are design judgments, not universal bans.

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

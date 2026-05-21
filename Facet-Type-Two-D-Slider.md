# Facet Type: 2D Slider

> 📐 **Shipped (experimental).**

A two-dimensional slider that lets shoppers drag a rectangle across an XY plane to filter on two numeric ranges at once. Replaces the slow two-thumb-slider-stacked-on-another-two-thumb-slider routine with a single gesture.

## what it is

A "view" facet — it doesn't have its own data source. Instead it composes two existing range facets and renders them as a draggable rectangle on a 2D plane. Drag = pan; resize handles = adjust range; click anywhere = jump.

Both ranges update on a single commit so the result set refetches once per gesture, not twice.

## when to use it

- Stores where two numeric attributes correlate: price × rating, weight × volume, BTU × room size
- Power-user filters where exploring the curve matters more than typing exact bounds
- Mobile-first pages where stacking two range sliders eats the viewport

## when not to use it

- Only one numeric range to filter → use [Range Slider](Facet-Type-Range-Slider)
- More than two numeric ranges → 2D + another Range Slider works fine, but three sliders gets noisy
- Discrete categories on one axis → no, this is for continuous numerics only

## configuration

A 2D slider is a **view** facet (`kind: "view"`) that references two **range** facets by name.

```json
{
  "name": "explore",
  "kind": "view",
  "display": "two_d_slider",
  "label": "Explore",
  "settings": {
    "x_facet": "price",
    "y_facet": "rating"
  }
}
```

### options

| Field | Values | What |
|---|---|---|
| `kind` | `"view"` | Required — 2D slider has no source of its own |
| `display` | `"two_d_slider"` | Required |
| `settings.x_facet` | facet name | Must reference an existing facet with `display: "range"` |
| `settings.y_facet` | facet name | Same |
| `source` | — | **Not used.** View facets compose other facets and ignore `source`. |

Both referenced facets must already exist with `display: "range"`. The admin UI's 2D-slider editor dropdowns are populated from configured range facets only.

## interaction model

| Gesture | Action |
|---|---|
| Drag inside the rect | Pan both ranges together |
| Drag a corner handle (NW/NE/SW/SE) | Resize both ranges from that corner |
| Drag an edge (N/S/E/W) | Resize one range |
| Click on the plane | Center a small rect there |
| Drag outside the rect | Marquee — replace the rect |
| Click while at full bounds | Treated as a marquee start |

Min drag = 6px; rects under 12% of the plane act as a click; min axis size = 2% so a rect can't collapse to a line.

## URL state

The 2D slider writes through to the underlying range facets — it doesn't have its own URL key.

```
?_hof_price=10,80&_hof_rating=3.5,5
```

This is the design point: deep links carry the *meaning*, not the *UI*. Switching the display from `two_d_slider` to two stacked range sliders doesn't break shared links.

## visual customization

```css
:root {
  --hof-2d-plane-bg: var(--hof-surface-subtle);
  --hof-2d-rect-stroke: var(--hof-accent);
  --hof-2d-rect-fill: color-mix(in srgb, var(--hof-accent) 12%, transparent);
  --hof-2d-handle-size: 12px;
}
```

Axis labels come from the referenced facets' `label` field. Override with `settings.x_label` / `settings.y_label` if a 2D context needs different copy.

## planned PHP filters

```php
apply_filters( 'hof_facet_two_d_slider_axes', $axes, $facet );
apply_filters( 'hof_facet_two_d_slider_initial_rect', $rect, $facet );
```

## see also

- [Range Slider](Facet-Type-Range-Slider) — the building block. Configure two of these before adding a 2D slider that references them.
- [[Core Concepts|Core-Concepts]] — what view facets are
- [[Architecture]] — why view facets exist as a separate kind

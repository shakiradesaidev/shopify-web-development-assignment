# Shopify Frontend Assignment — Architecture & Implementation Notes
## Overview

This implementation contains the two requested assignment tests as reusable Shopify theme components.

Test 1 is composed of three independent sections:

- Assignment Hero
- Assignment Drop Teaser
- Assignment Display Text

Test 2 is implemented as a collection-driven product grid using a reusable product-card snippet.

Each section has its own Shopify schema and preset so it can be added, removed, reordered, and configured independently through the Shopify theme editor.

## Structure

### Sections

- `sections/assignment-hero.liquid`
- `sections/assignment-drop-teaser.liquid`
- `sections/assignment-display-text.liquid`
- `sections/assignment-product-grid.liquid`

### Reusable snippet

- `snippets/assignment-product-card.liquid`

The product card is kept as a snippet because it is driven by real Shopify product and variant data and needs to be reusable inside different grid contexts.

The grid owns collection-level configuration, while the card owns product presentation and variant interactions.

## Implementation approach

Liquid is used wherever Shopify data is available, including:

- products
- variants
- collections
- product images
- prices
- compare-at prices
- inventory availability
- vendor data
- product tags

The countdown uses client-side JavaScript because it needs to update in real time in the browser.

Quick Add uses Shopify's cart AJAX endpoint so the selected variant can be added without a full page reload.

Newsletter signup uses Shopify's native customer form rather than a placeholder endpoint.

CSS is scoped to each component using section-specific selectors and component naming to reduce collisions with the rest of the theme.

No jQuery, CSS framework, page-builder, or section-builder app is used.

## Responsive behaviour

The Figma is provided at desktop width, so desktop is treated as the primary fidelity target.

The implementation uses these breakpoints:

- Desktop: `990px` and above
- Tablet: `750px–989px`
- Mobile: below `750px`

On smaller screens, two-column layouts stack vertically where necessary and product cards adapt to the available width.

The goal is to preserve hierarchy, readability, touch usability, and prevent horizontal overflow rather than forcing the desktop composition onto small screens.

## Accessibility

Interactive controls are keyboard reachable and have visible focus states.

Images use meaningful alt text where image content is available.

The display-text component uses real HTML text rather than an image or outlined SVG, allowing the text to remain selectable and translatable.

The image-filled typography uses a CSS text-clipping technique with a readable fallback when the clipping technique is unavailable.

Reduced-motion preferences are respected for component animations and transitions.

## Design decisions and pushback

### Countdown

The countdown is implemented as four explicit units:

- Days
- Hours
- Minutes
- Seconds

Each unit uses two digit tiles. This keeps the design consistent while remaining unambiguous for durations longer than 24 hours.

When the countdown reaches zero, all values remain at zero and the configured completion message is displayed.

### Colour swatch overflow

The product card keeps the swatch row compact so it does not interfere with the product image.

When a product has more colours than can reasonably fit, an overflow indicator is displayed rather than allowing the swatches to break the card layout.

For a production implementation, I would make the overflow indicator explicitly expandable or keyboard-accessible to expose all available colours.

### Typography

The Figma typography uses named design styles such as `Website / Body / Font Family Sans` and `Website / Title Hero Accent`. Where the exact Figma font could not be established as a web-licensed font from the design information available, a system-safe editorial serif fallback was used rather than introducing a third-party dependency into the theme.

## Team conventions

If three developers were extending this work simultaneously, I would standardise:

1. One responsibility per Shopify section.
2. Reusable UI belongs in snippets rather than duplicated Liquid.
3. Section-specific CSS and JavaScript should be scoped to the section/component.
4. BEM-style component naming should be used consistently.
5. Shopify data should remain in Liquid rather than being duplicated as hardcoded markup.
6. JavaScript should use data attributes for behaviour hooks rather than coupling behaviour to presentation classes.
7. Section settings should use merchant-facing names and descriptions.
8. Commits should be small and responsibility-focused so changes can be reviewed and merged independently.

## Known theme baseline

Theme Check may report warnings from the existing Dawn theme files that were not part of this assignment implementation. Assignment-specific files should not introduce additional Theme Check warnings.

## Testing

The implementation was tested against the requested product data cases, including:

- single-colour products
- products with many colours
- sold-out products
- sold-out individual variants
- products with and without compare-at pricing
- long product titles
- products without images
- variant image switching
- AJAX quick add
- cart updates
- rapid repeated Quick Add clicks
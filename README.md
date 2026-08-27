Shopify Web Development Assignment

Overview

This repository contains the Shopify theme implementation for the supplied technical assignment. It is built on Dawn and uses native Shopify Online Store 2.0 sections, Liquid product data, scoped CSS, and JavaScript only for interactions that require client-side behaviour.

The assignment sections are intentionally isolated under the assignment-* naming convention so the implementation is easy to identify and review alongside the underlying Dawn theme.

Builds

Test 1

Test 1 is composed from native Shopify sections:

sections/assignment-hero.liquid

sections/assignment-display-text.liquid

sections/assignment-drop-teaser.liquid

These sections are kept separate because they represent distinct visual/content responsibilities and can be configured and reordered independently in the Shopify theme editor.

Test 2 — Product Grid

Test 2 is implemented through:

sections/assignment-product-grid.liquid

snippets/assignment-product-card.liquid

The section owns collection selection, product iteration, merchant-facing settings, grid layout and interaction orchestration. The product-card snippet owns the reusable product presentation and exposes the Shopify variant data needed by the client-side interactions.

The implementation supports:

Shopify product and variant images

Colour swatches derived from the product colour option

Variant-specific image switching

Variant-specific price and compare-at-price updates

Availability and sold-out states

Clearance and Final Sale badges

More-colour expansion for products with more than five colours

Quick Add

Cart drawer refresh without a page reload

Cart count updates from the current Shopify cart

Shopify data

The product grid is driven by Shopify data rather than hardcoded catalogue markup.

The implementation uses product, variant, media, tags, vendor and metafield data where available. Variant information needed by JavaScript is rendered by Liquid into data attributes and a JSON variant payload.

Prices remain Liquid-formatted for the displayed value. After a cart mutation, the current cart is fetched from Shopify and cart.item_count is used as the source of truth for the cart count.

Typography

The supplied Figma exposes typography through design-token names rather than a directly identifiable underlying web font family in the inspected properties. I therefore did not represent an unverified font as the original Figma font.

For this implementation, Helvetica, Arial, sans-serif is used as the practical web-available sans-serif substitute for the assignment UI. Serif display text uses the existing design treatment where appropriate.

This is a documented substitution, not a claim that Helvetica is the original Figma font.

Responsive behaviour

The Figma reference is primarily desktop-oriented, so the implementation adds deliberate responsive behaviour rather than allowing the desktop layout to simply collapse.

The assignment sections use responsive CSS with mobile adjustments at approximately 750px. The product grid also has intermediate behaviour for tablet-sized screens.

On small screens:

Product columns reduce to maintain usable card widths.

Hero content and controls are resized and repositioned.

Product swatches remain contained within the product media.

Expanded colour sets are constrained so they do not create page-level horizontal overflow.

Accessibility

Interactive elements use semantic links and buttons with accessible labels.

The implementation includes:

Meaningful image alt text

Keyboard-accessible swatches and Quick Add

aria-pressed state for the selected colour

Visible :focus-visible states

Disabled sold-out controls

Reduced-motion handling for loading animation

Logical heading/content structure

Cart behaviour

Quick Add uses Shopify's Cart API.

The flow is:

Add the selected variant through /cart/add.js.

Fetch the current cart through /cart.js.

Update the cart bubble using Shopify's current cart.item_count.

Refresh the server-rendered cart drawer.

Open the existing Dawn cart drawer without a page reload.

The cart is therefore not maintained as browser-only state.

Theme editor

The assignment sections use Shopify section schema and presets so they can be added, configured, reordered and removed from the theme editor.

The assignment JavaScript is scoped to the relevant section and is designed to tolerate Shopify Theme Editor section lifecycle events rather than assuming a single full-page initialization.

Code organisation

sections/
  assignment-hero.liquid
  assignment-display-text.liquid
  assignment-drop-teaser.liquid
  assignment-product-grid.liquid

snippets/
  assignment-product-card.liquid

docs/
  ARCHITECTURE.md

The assignment-specific files use an assignment- namespace. CSS selectors are scoped to their section IDs to reduce the chance of affecting unrelated Dawn components.

Development

Start local theme development with:

shopify theme dev

Run Theme Check with:

shopify theme check

Push the completed assignment explicitly to the required Shopify theme with:

shopify theme push --theme "themeId"

The explicit theme ID avoids accidentally pushing to the temporary development theme created by shopify theme dev.

Final QA

Before submission, verify the live preview in a private browser window:

Both tests are visible on the same page.

Product images are present.

Every colour swatch maps to the correct variant image.

Products with many colours do not overflow.

Additional swatches revealed by the overflow control remain clickable.

Quick Add adds the selected variant.

Cart drawer updates without a page refresh.

Cart count updates immediately.

Currency formatting remains correct after swatch changes.

Sold-out and mixed-availability states behave correctly.

Mobile and tablet layouts remain usable.

Browser console is clean.

Submission

The final submission includes:

GitHub repository

Live Shopify development-store preview

Storefront password

Direct URL to the assignment page

This README

The one-page architecture note in docs/ARCHITECTURE.md

The live preview should remain available for the requested 14-day review period.
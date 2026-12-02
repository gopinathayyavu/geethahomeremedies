# Geetha Home Remedies — Signature Header & Footer V4

## What was actually changed
This update replaces the HTML header and footer markup (not only CSS) across all 19 storefront pages.

### Header
- Replaced Unicode placeholders (⌕, ♡, ♙, ▢, ☰) with inline SVG icons.
- Desktop header is a three-column grid: brand/logo left, navigation centered, search/wishlist/account/bag right.
- Desktop hamburger is hidden. It is available only at tablet/mobile breakpoints.
- Search drawer is functional and submits the search query to `shop.html?q=...`.
- Active page state, hover underline, focus states and responsive sizing are included.

### Footer and global actions
- Added visible Instagram, Facebook and WhatsApp SVG social icons in the footer on all pages.
- Rebuilt footer hierarchy and navigation columns.
- Added a fixed WhatsApp group button at bottom-right.
- Added a scroll-aware back-to-top button and footer back-to-top link.
- Added hover/motion effects and reduced-motion accessibility support.

## Required before client demo / launch
1. In `app.js`, replace `PASTE_REAL_WHATSAPP_GROUP_INVITE_URL_HERE` with the real WhatsApp group invite URL.
2. Replace generic Instagram / Facebook / WhatsApp platform links in the footer with the official Geetha profiles. These profile URLs were not provided, so no fake brand account has been invented.

## Validation
- JavaScript syntax check with Node.js.
- Local HTML asset/link reference check.
- Confirmed header, social icons and floating controls are present on all 19 storefront pages.
- ZIP integrity test.

## Important scope
This is a frontend demo package. Static checks do not prove the absence of every browser/runtime issue. Real payment processing, secure production admin authentication, server-side order persistence, and real newsletter/contact delivery require backend integration and live testing.

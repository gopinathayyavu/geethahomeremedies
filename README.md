# Geetha Home Remedies — Premium Multi-page Ecommerce Demo

A standalone, multi-page storefront built with semantic HTML pages, custom responsive CSS, Tailwind CSS CDN utilities, and vanilla JavaScript. This is a frontend demo package intended for client presentation and static hosting.

## Run locally

Use a local web server (do not open pages with `file://`):

```bash
python -m http.server 5500
```

Open `http://localhost:5500`.

## Storefront pages

- `index.html` — animated homepage, hero carousel, featured products, story, values and journal previews
- `shop.html` — catalogue, category filters, search and sorting
- `product.html?id=hair-oil` — product detail page (other IDs: `aloe-gel`, `hair-mask`, `turmeric-powder`, `face-cleanser`, `herbal-balm`)
- `wishlist.html` — saved favourites
- `cart.html` — editable cart, totals and delivery calculation
- `checkout.html` — delivery form and simulated payment result
- `confirmation.html` — demo order confirmation
- `account.html` — local demo profile
- `orders.html` — local order history
- `about.html`, `goodness.html`, `journal.html`, `article.html?id=0`, `contact.html`, `faq.html`
- `shipping.html`, `returns.html`, `privacy.html`, `terms.html`

## Admin panel

Open `admin/login.html`.

Demo credentials:

- Username: `admin`
- Password: `geetha-demo`

Admin pages:

- Overview dashboard with demo metrics and chart
- Product catalogue CRUD (add, edit, delete) in browser localStorage
- Demo orders list and editable presentation status
- Customer summary
- Inventory overview
- Discount/coupon preview
- Store settings preview

The admin panel is a browser-only demonstration, not a secure production admin system. It uses sessionStorage for the demo login gate. Do not deploy this credential gate as real authentication.

## Demo functionality

- Separate HTML page for each major storefront workflow
- Responsive desktop/tablet/mobile header and navigation
- Mobile menu, search drawer, bag and wishlist counters
- Homepage image carousel, scroll reveal, hover transitions, floating hero visual and reduced-motion support
- Category filtering, product search and price sorting
- Product detail, quantity controls, add-to-cart and wishlist
- Cart quantity updates/removal and delivery threshold calculation
- Checkout field validation and simulated UPI/card/COD choices
- Successful payment simulation creates a local demo order; failure simulation keeps the cart intact
- Local profile and order history
- Demo admin order status updates and product CRUD

## Payment, backend and production warning

**Payments are simulated only.** There is no Razorpay/UPI/card gateway connection, no charge, no bank interaction and no payment credentials collected. Demo orders are stored in the browser only. Do not represent them as paid real orders.

This package has no Django/API backend, database, real customer authentication, email/SMS sending, courier integration, stock reservation, tax engine or server-side payment verification. It is not production-ready for live transactions as-is. For production, connect the frontend to the client's authenticated backend, persist catalogue/cart/orders in a database, use server-side role-based admin access, integrate a payment provider's official checkout and verify payments server-side/webhooks. Never expose secret keys in frontend code.

## Replace before client launch

The seed catalogue, prices, product descriptions, ratings, ingredient text, policy content, contact address and images are illustrative. Replace them with client-approved assets and verified legal/product copy. In particular, do not publish unverified medical, therapeutic or ingredient claims.

## Tech notes

- HTML pages are separate files in the project root.
- `styles.css` contains the visual system, responsive layout, transitions and animation keyframes.
- `app.js` contains storefront behaviour and local demo state.
- `admin.js` contains the demo admin dashboard and CRUD behaviour.
- Tailwind CSS and Google Fonts are loaded from CDNs; Unsplash is used for sample product photography. An internet connection is needed for these external assets.
- Data is stored in this browser's `localStorage`; demo admin login uses `sessionStorage`.


## December 2026 visual and reliability update

This repair addresses the blank dynamically-rendered sections visible in the supplied screenshots:
- Dynamically injected product and journal cards are no longer permanently hidden when the first scroll observer runs before those cards exist.
- Reveal animations now have a visible-by-default fallback, so content remains readable if animation observation is unavailable.
- Newly rendered content is observed after page-specific rendering.
- The homepage hero now has an automatic three-slide carousel with clickable indicators.
- The contact page has been redesigned with a structured enquiry form, topic selection, optional order reference, validation, and an inline demo confirmation.
- Header spacing, logo sizing, desktop navigation, icon hit areas, mobile navigation styling, card hover motion, and footer interactions have been polished.
- `app.js` and `admin.js` pass Node.js syntax checks; all local HTML asset/link references were checked.

## Important test scope

The checks performed are JavaScript syntax validation and local HTML asset/link existence checks. This is not a guarantee of zero browser-specific issues. Please test the complete user journey in your target browsers and devices before the client presentation.

The project remains a static frontend demo. Local browser storage is not a shared database, and the demo admin gate is not production authentication. Live customer accounts, real email delivery, shipping integrations, backend inventory, server-side order management and verified Razorpay payments require the production backend.

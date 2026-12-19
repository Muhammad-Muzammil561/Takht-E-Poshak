# Takht-E-Poshaak frontend prototype

A responsive multi-page prototype for a tailoring and fabric business in Sargodha, Pakistan. Uses the supplied official logo and a black, gold, ivory and burgundy design system.

## Run locally
1. Extract the ZIP.
2. Open `index.html` directly in a browser, or run a local server from this folder:
   - `python -m http.server 8000`
   - Visit `http://localhost:8000`

No dependencies, build tools, backend or database are required.

## Pages
- Home
- About
- Men's Collection
- Women's Collection
- Services
- Offers
- Family Plan (interactive member and garment builder)
- How It Works
- Order (individual order preview)
- Tracking (sample ID `TP-DEMO-1024`)
- Contact (demo form)
- Coming Soon
- 404
- Customer Dashboard (demo): `pages/dashboard.html`
- Admin Dashboard (demo): `pages/admin.html`

## Prototype scope / limitations
- This is frontend-only. Forms display local preview messages and summaries.
- No orders, customer details, uploaded files or form data are transmitted or persisted.
- Tracking uses sample data only; `TP-DEMO-1024` is not a real order.
- Customer and admin dashboards are sample visualizations, not accounts. No authentication or backend admin controls exist.
- No prices, discounts, ratings, testimonials, contact details or stock availability are invented.
- Delivery estimates displayed are provided in the brief: normal 7–10 days; urgent 1–2 days with additional charges. Confirm operational availability before publishing.
- External Google Fonts and sample catalogue presentation may require internet access. Logo is bundled locally at `assets/official-logo.jpeg`.

## Before real launch
Add verified contact information, business photography, inventory and pricing; validate offer terms and service commitments; and implement a secure backend, data storage, order IDs/statuses, upload storage, admin authentication and any payment processing through a secure provider.

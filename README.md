# مفتاح — Meftah · Real-estate demo

A static demo of an Arabic-first property portal for the Egyptian market (sale and rent), built to show the client the shape of the product without any backend.

**Demo build.** All units, prices, agents and messages are sample data. Nothing is sent anywhere and no keys or services are used.

## What is in it

- **Listings** — search by area or unit code, area dropdown, price range, sale/rent segmented filter, property type, bedrooms chips, sorting.
- **Unit page** — 5-view gallery, price, price per m², size, bedrooms/bathrooms, floor, description, amenities, agent card, "request a viewing" form (mock, shows a success state and sends nothing), similar units.
- **Mock login** — any email and password sign you in; the session is kept in `localStorage`. No server, no validation beyond non-empty.
- **Admin panel** — add, edit and delete units, live stats, search. Changes are stored in `localStorage` and appear on the listings immediately. "استعادة البيانات الأصلية" restores the 12 sample units.
- **Arabic-first RTL** with an AR/EN toggle that flips direction and every label.

## Data

12 sample units across New Cairo, Maadi, Sheikh Zayed, 6th of October, Alexandria and Hurghada. Prices are indicative market figures for December 2026 (New Cairo averages around 71k EGP/m² for apartments) and are labelled as demo data in the footer.

## Imagery

No real photos are used. Every image is a generated SVG architectural illustration (`scene()` in `index.html`): the same building rendered in five views (day, sunset, night, facade detail, balcony view), deterministic per unit from a seed.

## Tech

One `index.html`, no build step, no dependencies, no network calls. Fonts (Cairo) are embedded. Open the file or serve it statically.

## Deploy

GitHub Pages, `main` branch, repository root.

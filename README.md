# Mini E‑Commerce Storefront (Frontend‑Only)

A small React + Tailwind demo implementing product listing with search/filter, a cart with quantity control, a checkout **simulation** with validation, and optional login + order history (mock), per your assignment brief.

## Tech
- React + Vite
- Tailwind CSS
- React Router
- Context API for state

## Run locally
```bash
# 1) Install deps
npm install

# 2) Start dev server
npm run dev
# Open the printed local URL in your browser
```

## Notes
- Product data is mocked in `src/data/products.js`.
- Orders & user name persist to `localStorage`.
- Checkout is a simulation: submitting the form validates inputs and "places" an order in memory.
- Currency is displayed in INR for convenience (converted from USD price × 83).

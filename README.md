# e-plantShopping

**Paradise Nursery Shopping Application**: a React + Redux Toolkit shopping cart for an online plant shop.

## Overview

Paradise Nursery is a single-page storefront for house plants. Users can:

- Start on a landing page with a background image, company description, and a **Get Started** button
- Browse plants grouped into categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, Low Maintenance), each shown as a card with a thumbnail, name, description, and price
- Add plants to the cart (the button disables and reads "Added to Cart" once added)
- See the live item count on the cart icon in the navbar
- View the cart, change quantities, delete items, see per-item subtotals and the overall total, continue shopping, or check out (coming soon)

## Tech stack

- React 18 (function components, `useState`)
- Redux Toolkit + React Redux (`CartSlice` with `addItem`, `removeItem`, `updateQuantity`)
- Vite

## Run locally

```bash
npm install
npm run preview
```

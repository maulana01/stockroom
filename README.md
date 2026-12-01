# Stockroom

An inventory and orders dashboard for a small shop. Log in, manage products and stock, review orders, and see the key numbers on one screen.

**Live demo:** [stockroom-orpin.vercel.app](https://stockroom-orpin.vercel.app)

**Demo login:** `emilys` / `emilyspass`

> 🚧 In progress. Built week by week in December 2026. See the roadmap below for what works today.

## Why I built it

I've spent three years building Odoo systems for real businesses: dealerships, clinics, garment makers and distributors. Inventory, stock levels and sales orders are problems I deal with every day on the backend. Stockroom is me building the other side: a fast, clear frontend for the same kind of work, using React and TypeScript.

## Roadmap

- [x] Project setup: Vite, React, TypeScript, Tailwind CSS, deployed on Vercel
- [ ] App layout with sidebar navigation, responsive on mobile
- [ ] Login with form validation and protected pages
- [ ] Products table with search, category filter, sorting and pagination (filters kept in the URL)
- [ ] Product details, plus create, edit and delete with validation
- [ ] Orders list and order details
- [ ] Dashboard with key numbers, a stock-by-category chart and a low-stock list
- [ ] Dark mode and accessibility pass

## Built with

- [React](https://react.dev) and [TypeScript](https://www.typescriptlang.org)
- [Vite](https://vite.dev)
- [Tailwind CSS v4](https://tailwindcss.com)
- [DummyJSON](https://dummyjson.com) as the demo API

More libraries (React Router, TanStack Query, React Hook Form, Zod, Zustand, Recharts) will be added as each feature is built.

## Run locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/maulana01/stockroom.git
cd stockroom
npm install
npm run dev
```

Then open http://localhost:5173.

## About the demo API

Stockroom uses [DummyJSON](https://dummyjson.com), a free demo API. Create, edit and delete requests return realistic responses but aren't saved on the server, so the app updates its own cache to show the change. In a real deployment this would point at a real backend, such as an Odoo REST API.

## What I learned

Notes added as the project grows.

## Author

**Maulana Imam Malik** · [Portfolio](https://maulana01.github.io) · [LinkedIn](https://www.linkedin.com/in/maulanaimammalik) · [GitHub](https://github.com/maulana01)
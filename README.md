# ShopEasy

A responsive e-commerce storefront built with React and Vite. Shoppers can browse products, open a product's details, manage a cart and view a checkout page. It is a front-end only project: product data comes from the public [Fake Store API](https://fakestoreapi.com/), and there is no backend, login or payment processing.

## Features

- Home page with a hero section and three featured products
- Product listing and product detail pages
- Cart with add, remove, quantity controls and a subtotal
- Cart item count in the navigation bar
- Checkout page with an order summary and a shipping/payment form (UI only)
- About, Contact and error pages
- Responsive layout with a hamburger menu on small screens
- Animated page transitions

## Tech stack

| Purpose | Library |
| --- | --- |
| UI | React 19 |
| Build tool | Vite 7 |
| Styling | Tailwind CSS 4 |
| Routing | React Router 7 |
| State | React Context |
| HTTP requests | Axios |
| Animation | Framer Motion |
| Icons | React Icons |

## Getting started

You need Node.js 20.19+ or 22.12+, and an internet connection to load the products.

```bash
git clone https://github.com/shubham21881/ecommerce.git
cd ecommerce
npm install
npm run dev
```

Open the URL printed in the terminal (by default http://localhost:5173). No environment variables are needed.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

## Routes

| Path | Page |
| --- | --- |
| `/` | Home |
| `/Product` | All products |
| `/ProductDetails/:id` | Product details (also at `/Product/ProductDetails/:id`) |
| `/CartPage` | Cart |
| `/Checkout` | Checkout |
| `/Aboutus` | About |
| `/Contactus` | Contact |

When deploying, configure the host to serve `index.html` for unknown paths so that these routes work on refresh.

## Project structure

```text
src/
├── Components/   # NavBar, Footer, Layout, ProductCard, Cartitems, ScrollToTop
├── Context/      # ProductContext (fetches products), CartContext (cart state)
├── Data/         # Product fetch helper (not currently used)
├── Pages/        # One component per route, plus ErrorPage
├── App.jsx       # Route definitions
├── main.jsx      # Entry point and context providers
└── index.css     # Global styles
```

## Current limitations

- The cart is held in memory, so refreshing the page empties it.
- The checkout, contact and newsletter forms do not submit anywhere. Do not enter real card details.
- There are no automated tests.

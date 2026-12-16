# Maison Noir — Fashion E-commerce Storefront

A minimal, premium fashion store built with **React 19**, **React Router 7**, **Tailwind CSS 4** and **Vite**. The palette is black, white and beige, with serif display type paired with a clean sans-serif body.

## Getting started

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in /dist
npm run preview  # preview the production build
```

## Features

- Hero banner, shop-by-category grid, new arrivals, editorial banner and collections on the homepage
- Navigation: Home, Men, Women, Collections, Contact (with a mobile menu)
- Search (navbar and shop page), category chips, price range filter and sorting
- Product cards with image, name, price and Add to Cart
- Product detail page with image gallery, colour and size selection, quantity, details, and related items
- Shopping bag with quantity updates, remove and clear, free-shipping threshold and order summary
- Wishlist with heart toggles on every card and a dedicated wishlist page
- Contact form with validation
- Footer with newsletter signup and social media links
- Cart and wishlist persist in `localStorage`

## Project structure

```
src/
  App.jsx                 Routes and page layout
  main.jsx                App entry point (router + store providers)
  index.css               Tailwind theme (colours, fonts) and shared button styles
  data/products.js        Product catalogue, collections and categories
  context/StoreContext.jsx  Cart and wishlist state (persisted)
  components/             Navbar, Footer, ProductCard, Icons
  pages/                  Home, Shop, Collections, ProductDetail, Cart, Wishlist, Contact
```

## Customising

- **Brand and colours:** edit the `@theme` block in `src/index.css`.
- **Products:** edit `src/data/products.js`. Each product needs `id`, `name`, `price`, `gender` (`men`/`women`), `category`, `collection`, `colors`, `sizes`, `images` and `details`.
- **Images:** the catalogue uses Unsplash photos as placeholders. Replace them with your own licensed photography before launch.
- **Contact details, social links and store address:** `src/components/Footer.jsx` and `src/pages/Contact.jsx`.
- **Checkout:** the checkout button is a demo. Connect it to a payment provider such as Stripe and your order API.

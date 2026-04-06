# Paradise Nursery - E-Plant Shopping Web App

A React + Redux shopping experience for indoor plant enthusiasts. This website showcases a plant nursery landing page with categories of plants, product cards, cart management, and a responsive UI built using Vite.

## 🚀 Features

- Landing page with a welcoming hero section and nursery branding
- Plant product catalogue grouped by categories:
  - Air Purifying Plants
  - Aromatic Fragrant Plants
  - Insect Repellent Plants
  - Medicinal Plants
  - Low Maintenance Plants
- Add-to-cart behavior with quantity management
- Cart total calculation and cart item removal
- Responsive layout for desktop and mobile screens
- Styled product cards with hover effects and interactive UI

## 🧱 Technology Stack

- React 18
- Redux Toolkit
- React Redux
- Vite
- CSS modules for styling and responsive design

## 📁 Project Structure

- `src/App.jsx` — main app container and landing page logic
- `src/ProductList.jsx` — product categories, add-to-cart flow, and navigation
- `src/CartSlice.jsx` — Redux cart state with add, remove, and quantity update reducers
- `src/CartItem.jsx` — cart item list and total amount display
- `src/AboutUs.jsx` — About Us section content
- `src/store.js` — Redux store configuration

## 💡 Getting Started

### Install dependencies

```bash
npm install
```

### Run locally

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

### Preview production build

```bash
npm run preview
```

## 📌 Notes

- The app currently uses a frontend-only cart and demo product data.
- Checkout behavior is stubbed for future implementation.
- Plant images are loaded from external URLs.

## 🎯 Summary

Paradise Nursery is a polished plant shopping demo built with modern React tooling. It combines a beautiful landing page, category-driven products, and cart state management for an interactive plant store experience.
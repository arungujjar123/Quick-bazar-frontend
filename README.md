# QuickBazaar — Frontend

React web app for **QuickBazaar**, a hyperlocal multi-shop marketplace. Customers browse products from nearby shops, chat with an AI shopping assistant, and place orders. Shop owners and the super admin manage everything from a built-in admin panel.

> Backend (Node.js / Express / MongoDB): [Quick-bazar-backend](https://github.com/arungujjar123/Quick-bazar-backend)

---

## Features

### Customer
- **Nearby shopping** — enter a pincode/city (geocoded via OpenStreetMap Nominatim) to see products from shops near you
- **Shop map** — shops shown on an interactive map (Leaflet / React-Leaflet)
- Product listing, categories, offers, search and product detail pages
- Cart, checkout and order history
- Login / register and profile management
- **AI support chat widget**
  - Natural-language product questions answered with live store data (RAG)
  - Search by image (upload a photo to find similar products)
  - Personalized greeting based on your browsing activity

### Admin panel (`/admin/*`)
- Dashboard with sales/order stats
- Add, edit, delete products and categories
- **Bulk upload** products from an Excel template
- **Inventory auto-sync** from a OneDrive (.xlsx) or Google Sheets link
- Manage orders, customers and shops
- Super admin: manage shop owners and all shops
- Support-docs management for the AI assistant

---

## Tech stack

| Area | Tools |
|---|---|
| UI | React 18, Create React App (`react-scripts`) |
| Routing | React Router v6 |
| HTTP | Axios |
| Maps | Leaflet, React-Leaflet |
| State | React Context (`CartContext`) |

---

## Getting started

### Prerequisites
- Node.js 18+
- The [backend](https://github.com/arungujjar123/Quick-bazar-backend) running locally or deployed

### 1. Install

```bash
git clone https://github.com/arungujjar123/Quick-bazar-frontend.git
cd Quick-bazar-frontend
npm install
```

### 2. Configure

Create a `.env` file in the project root (see `.env.example`):

```env
REACT_APP_API_BASE_URL=http://localhost:5000
```

If this variable is not set, the app falls back to the URL in `src/config.js`.

### 3. Run

```bash
npm start
```

The app opens at <http://localhost:3000>.

### 4. Production build

```bash
npm run build
```

The optimized static files go to `build/` and can be hosted on any static host (e.g. Vercel, Netlify).

---

## Pages

| Route | Page |
|---|---|
| `/` | Home (nearby products, carousels) |
| `/product/:id` | Product detail |
| `/categories` | Categories |
| `/offers` | Offers |
| `/cart` | Cart |
| `/checkout` | Checkout |
| `/orders` | Order history |
| `/profile` | User profile |
| `/login`, `/register` | Customer auth |
| `/admin/login`, `/admin/register` | Admin auth |
| `/admin/dashboard` | Admin dashboard |
| `/admin/products`, `/admin/add-product` | Product management |
| `/admin/categories` | Category management |
| `/admin/orders` | Order management |
| `/admin/customers` | Customers |
| `/admin/shops`, `/admin/shop-owners` | Shops and shop owners (super admin) |
| `/admin/bulk-upload` | Excel bulk upload |
| `/admin/auto-sync` | Inventory auto-sync |
| `/admin/support` | AI support docs |
| `/admin/settings` | Settings |

---

## Project structure

```
src/
├── App.js                 # Routes
├── index.js               # Entry point
├── config.js              # API base URL
├── Navbar.js
├── context/
│   └── CartContext.js     # Global cart state
├── components/
│   ├── SupportChatWidget.js   # AI assistant chat
│   ├── ShopMap.js             # Leaflet map of shops
│   ├── ProductCarousel.js
│   ├── PromoCarousel.js
│   └── Footer.js
└── pages/                 # Customer and admin pages (+ CSS)
public/
└── index.html
```

---

## Data model

High-level entity relationships (full diagram in [`image.png`](image.png), design notes in [`ER.md`](ER.md)):

```
User ──owns──▶ Shop ──sells──▶ Product ◀──references── OrderItem
 │                                                        ▲
 ├──places──▶ Order ──contains────────────────────────────┘
 └──generates──▶ UserActivity
```

---

## Scripts

| Command | What it does |
|---|---|
| `npm start` / `npm run dev` | Start the dev server |
| `npm run build` | Create a production build |

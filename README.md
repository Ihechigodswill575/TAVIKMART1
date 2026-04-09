# TAVIKMART Frontend

> Vanilla HTML/CSS/JS multi-page e-commerce frontend. No build step needed. Deploy directly to Vercel or GitHub Pages.

---

## GitHub Repo Structure

You need **two separate repos** (or two folders in one repo):

```
tavikmart/              ← THIS REPO (frontend)
├── index.html
├── assets/
│   └── logo.svg
├── css/
│   ├── main.css
│   ├── home.css
│   ├── auth.css
│   ├── products.css
│   └── dashboard.css
├── js/
│   ├── firebase-config.js
│   ├── api.js             ← wires to backend
│   ├── auth-state.js
│   ├── auth.js
│   ├── products.js
│   ├── cart.js
│   ├── home.js
│   ├── products-page.js
│   ├── seller-dashboard.js
│   └── admin-dashboard.js
└── pages/
    ├── auth.html
    ├── products.html
    ├── product-detail.html
    ├── cart.html
    ├── checkout.html
    ├── seller-dashboard.html
    ├── admin-dashboard.html
    ├── orders.html
    └── wishlist.html

tavikmart-backend/      ← SEPARATE REPO (backend)
└── ... (see backend README)
```

---

## ⚡ Quick Setup

### 1. Point Frontend to Your Backend

Open `js/api.js` and change line 2:

```js
// Change this:
const API_BASE = window.TAVIK_API_URL || 'https://tavikmart-api.up.railway.app/api';

// To your Railway URL after deploying backend:
const API_BASE = 'https://YOUR-RAILWAY-APP.up.railway.app/api';
```

### 2. Deploy Frontend to Vercel

1. Push this folder to GitHub as `tavikmart` repo
2. Go to [vercel.com](https://vercel.com) → New Project → Import your repo
3. **Framework Preset**: Other (no build needed)
4. **Root Directory**: `/` (root)
5. Click Deploy
6. Done ✅ — Vercel handles the static files automatically

### 3. Deploy Frontend to GitHub Pages (alternative)

1. Push to GitHub
2. Go to repo Settings → Pages
3. Source: `Deploy from a branch` → `main` → `/ (root)`
4. Your site: `https://yourusername.github.io/tavikmart`

> **Note**: On GitHub Pages, internal links use `/pages/cart.html` etc. which works fine.

---

## Page Links Reference

Every page is linked to the others. Here's the full map:

| Page | File | Links to |
|---|---|---|
| Home | `index.html` | products, cart, auth, seller-dashboard |
| All Products | `pages/products.html` | product-detail, cart |
| Product Detail | `pages/product-detail.html` | cart, checkout |
| Cart | `pages/cart.html` | checkout, products |
| Checkout | `pages/checkout.html` | orders (after placing) |
| Sign In / Register | `pages/auth.html` | index, seller-dashboard, admin-dashboard |
| Seller Dashboard | `pages/seller-dashboard.html` | index |
| Admin Dashboard | `pages/admin-dashboard.html` | index |
| My Orders | `pages/orders.html` | product-detail |
| Wishlist | `pages/wishlist.html` | cart, product-detail |

---

## How Auth Works

1. User signs in on `pages/auth.html`
2. `auth.js` calls `POST /api/auth/login` on the backend
3. Backend returns `{ token, user }`
4. Token saved to `localStorage` as `tavik_token`
5. User info saved as `tavik_user`
6. All subsequent API calls include `Authorization: Bearer <token>`
7. `auth-state.js` reads `tavik_user` and renders the correct nav (name, dashboard link, sign out)

---

## Firebase Config

The Firebase config in `js/firebase-config.js` is used for:
- Google Sign-In (Firebase Auth)
- Direct Firestore reads on public pages (product listing)
- Firebase Storage for image uploads

The backend also uses Firebase Admin SDK separately for server-side operations.

---

## Changing the Backend URL

The frontend auto-detects the backend URL via:

```js
const API_BASE = window.TAVIK_API_URL || 'https://your-railway-app.up.railway.app/api';
```

You can set `window.TAVIK_API_URL` in a `<script>` tag in any page before loading `api.js`, or just hardcode it directly in `js/api.js`.

---

## Logo

Replace `assets/logo.svg` with your actual TAVIKMART logo. The SVG used throughout all pages.

# Aura Store

A responsive shopping demo built with React, Vite, Express, and MongoDB. Browse a 62-item catalog, create an account, save products, place demo orders, and view order status.

**Live site:** [aura-store-taupe-kappa.vercel.app](https://aura-store-taupe-kappa.vercel.app)  
**Source:** [github.com/atharsharagavan/aura-store](https://github.com/atharsharagavan/aura-store)

## Features

- Browse products by department, clothing audience, search, and price.
- Add products to a cart or wishlist. Cart and wishlist are saved in the browser.
- Register and sign in with bcrypt-hashed passwords and JWT authentication.
- Place demo orders and view order history.
- Track an order after signing in to the account that placed it.
- Responsive layout with prices shown in Indian rupees (INR).

Checkout is a demo flow: it records an order but does not collect payment. Order statuses are stored by the app; there is no carrier or live shipment integration.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | React, Vite, JavaScript, CSS |
| API | Node.js, Express |
| Database | MongoDB with Mongoose |
| Authentication | bcryptjs, JSON Web Tokens |
| Hosting | Vercel |

## Run locally

### Requirements

- Node.js 22 or newer
- MongoDB Community Server or a MongoDB Atlas database

### Configure the API

Create `server/.env`:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/aura-store
JWT_SECRET=replace-with-a-long-random-secret
PORT=5000
```

For Atlas, use your Atlas connection URI in `MONGODB_URI`. Keep this file private; `.env*` files are ignored by Git.

### Install and start

From the repository root, install the API dependencies, then install the client dependencies:

```bash
npm install
cd client
npm ci
npm run dev
```

In a second terminal, start the API:

```bash
cd server
npm run dev
```

Open the Vite URL shown in the client terminal, usually [http://localhost:5173](http://localhost:5173). Vite proxies `/api` requests to the Express server on port `5000`.

### Populate the product database

The source catalog contains 62 sample products. To insert or refresh them in the database configured by `server/.env`, run:

```bash
cd server
npm run seed
```

The seed script upserts catalog records and can be run again safely. Make sure `MONGODB_URI` points to the database you intend to populate.

## API routes

| Method | Route | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | Public | Create an account |
| `POST` | `/api/auth/login` | Public | Sign in |
| `GET` | `/api/products` | Public | List products |
| `GET` | `/api/products/:id` | Public | Get a product |
| `POST` | `/api/orders` | Signed in | Place a demo order |
| `GET` | `/api/orders/mine` | Signed in | View order history and tracking data |
| `GET` | `/api/health` | Public | Check API health |

Order tracking is available at the site's **Track an order** page. Enter an order ID while signed in to the account used to place it.

## Deploy on Vercel

The GitHub repository is connected to Vercel. Pushes to `main` create a production deployment. The Vercel project root is the repository root; `vercel.json` builds the Vite client and routes API requests to serverless functions.

Set these project environment variables in Vercel:

- `MONGODB_URI` — MongoDB Atlas URI for the `aura-store` database.
- `JWT_SECRET` — long random signing secret for account tokens.

Add them to Production and, if you use preview links, Preview as well. Redeploy after changing environment variables. Never put either value in a `VITE_` variable or commit it to GitHub.

To populate the production catalog, run `npm run seed` from `server` with `MONGODB_URI` set to the same Atlas database used by Vercel.

## Project structure

```text
api/
  [...path].js
  auth/[...path].js
  orders/[...path].js
client/
  src/
    catalog.js
    components.jsx
    pages.jsx
    shop-context.jsx
    styles.css
server/
  middleware/
  models/
  routes/
  app.js
  mongo.js
  seed.js
vercel.json
```

## Security notes

- Passwords are hashed with bcrypt before storage.
- Protected order routes require a valid JWT.
- Keep database credentials and signing secrets in server-side environment variables only.

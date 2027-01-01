# E-Commerce-backend — Node.js & MongoDB REST API

Production-oriented Node.js, Express, and MongoDB REST API powering the E-Commerce storefront with JWT cookie authentication, rate limiting, Helmet security headers, and role-based admin routes.

## Architecture

```
app.js          Express app, middleware & API route mounting
server.js       HTTP server & database bootstrap
config/         Database & environment configuration
controllers/    Auth, product, category, order & admin handlers
middleware/     Authentication, authorization & error handling
models/         Category, Order, Product, Review, User schemas
routes/         /api/auth, /api/users, /api/products, /api/categories, /api/orders, /api/admin
validators/     Request payload validation
seed/           Sample data seeders
```

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and provide your own `MONGO_URI`, `JWT_SECRET`, and `CLIENT_URL`.
3. Run locally:
   ```bash
   npm run dev
   ```

---
Author: **Muhammad Rashid** ([@rashidkhandev](https://github.com/rashidkhandev))

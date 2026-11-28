# GOVIND FASHION — Online Shop

Responsive clothing storefront with a protected admin dashboard.

## Features
- Men, Women, Kids and Accessories categories
- Product images, sizes, price and stock
- Shopping cart and customer checkout
- Per-product minimum and maximum purchase quantity
- Per-product minimum and maximum payment amount per order line (unit price × quantity)
- Admin can add, edit and hide products
- Admin can view orders and update status: Pending, Verified, Packed, Shipped, Delivered, Cancelled
- Cash on Delivery and UPI manual-verification order labels

## Run locally
Requires Node.js 18+.

1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env`
3. Set `ADMIN_PASSWORD` to a unique password (at least 12 characters).
4. Set `SESSION_SECRET` to a random secret (at least 32 characters).
5. Run `npm start`
6. Open `http://localhost:3000`; admin: `http://localhost:3000/admin.html`

## Deploy
Deploy as a Node.js service with start command `npm start`. Add environment variables `ADMIN_PASSWORD`, `SESSION_SECRET`, and `NODE_ENV=production`. Attach persistent storage for the `data/` directory because products and orders are saved there. Never commit your real `.env` file or secrets.

## Payments
This starter does not collect card details or UPI PINs and does not pretend an online payment succeeded. UPI orders remain pending until the shop manually verifies payment. Automated payments require a legitimate payment provider integration and server-side webhook verification.

## Before accepting real orders
Use HTTPS, strong secrets, persistent storage and backups. Test checkout and all limits. For high-volume production, replace JSON storage with a transactional database and add CSRF protection, audit logs, shipping integration and payment-provider webhook verification.

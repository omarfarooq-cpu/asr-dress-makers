# ASR Dress Makers

> Responsive e-commerce storefront and custom tailoring platform for **ASR Dress Makers** (Pallavaram, Chennai) — featuring product browsing, appointment booking, shopping cart, PDF invoice generation, WhatsApp ordering, and an admin panel.

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/jsPDF-2.5.1-red?style=for-the-badge" alt="jsPDF"/>
  <img src="https://img.shields.io/badge/Vercel-Live-black?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"/>
</p>

🔗 **Live Website:** [https://asr-dress-makers.vercel.app](https://asr-dress-makers.vercel.app)

---

## 📖 Overview

**ASR Dress Makers** is a multi-page static web storefront built to give a custom tailoring and boutique business in Chennai a polished digital presence. Customers can explore bridal wear, maxi dresses, party wear, designer collections, and matching outfits, book custom stitching appointments, manage their cart in the browser, download A4 PDF invoices, and place orders directly via WhatsApp.

---

## ✨ Features

- **Home & Hero Showcase (`index.html`)** — Auto-rotating 6-slide hero banner, featured collections, splash screen, slide-over cart drawer, and floating quick-action links.
- **Product Catalog (`products.html`, `products.js`, `data.js`)** — Merges predefined base catalog items with dynamically added admin products stored in `localStorage`.
- **Product Details (`product.html`, `product.js`)** — Dynamic product detail view loaded via query parameter (`?id=...`).
- **Custom Tailoring Services (`services.html`, `services.js`, `services.css`)** — Service booking form with input validation, unique `ASR-` booking ID generation, local persistence, and WhatsApp booking handoff.
- **Shopping Cart (`cart.html`, `cart.js`)** — Add/remove/update items, live cart badge count, automatic total calculation, and `localStorage` persistence.
- **Checkout & PDF Invoices (`checkout.html`, `orders.js`, `invoice.js`)** — Order summary, customer details form, payment method options (*Cash on Delivery*, *UPI*, *Cash at Store*), local order logging, WhatsApp order confirmation, and client-side A4 PDF invoice download via **jsPDF**.
- **Admin Dashboard (`admin.html`, `admin.js`)** — Admin login view and order management panel backed by `localStorage`.
- **SEO Ready** — Includes meta description/keywords, Open Graph & Twitter Card tags, canonical URL, Google Search Console verification, JSON-LD `ClothingStore` structured data, `robots.txt`, and `sitemap.xml`.

---

## 📂 Project Structure

```text
asr-dress-makers/
├── index.html          # Landing page with 6-slide hero & featured collections
├── products.html       # Shop / product catalog page
├── product.html        # Individual product details page
├── services.html       # Custom tailoring services & appointment booking
├── cart.html           # Shopping cart page
├── checkout.html       # Order summary, WhatsApp ordering & PDF invoice trigger
├── admin.html          # Admin login & order dashboard
├── app.js              # Base + admin product rendering & category filtering
├── data.js             # Predefined base product catalog data
├── products.js         # Catalog page rendering & interaction logic
├── product.js          # Product details page logic
├── services.js         # Tailoring appointment validation & WhatsApp booking
├── cart.js             # Cart drawer / page state management
├── orders.js           # localStorage helpers for reading/saving orders
├── invoice.js          # A4 PDF invoice generator (powered by jsPDF)
├── admin.js            # Admin login, logout & order listing
├── style.css           # Global glassmorphic & responsive styles
├── services.css        # Services page styling
├── robots.txt          # Search engine crawling rules
├── sitemap.xml         # XML sitemap for indexing
└── README.md
```

---

## 🚀 Getting Started / Live Usage

### Live Site
Visit **[asr-dress-makers.vercel.app](https://asr-dress-makers.vercel.app)** to browse the deployed storefront.

### Run Locally
No build step or backend server is required:

```bash
git clone https://github.com/omarfarooq-cpu/asr-dress-makers.git
cd asr-dress-makers
```

Open `index.html` in a modern browser (or serve with VS Code Live Server / `npx serve .`).

> **Note:** Cart items, orders, bookings, and admin-added products are stored client-side in browser `localStorage`. PDF invoice generation uses the jsPDF `2.5.1` CDN script in `checkout.html`.

---

## 🗺️ Roadmap Notes

- Move product/order storage from `localStorage` to a backend database with proper server-side admin authentication.
- Externalize shop contact configuration instead of hardcoding values in client scripts.
- Add bundled local product imagery for items that reference `images/...` paths.

---
## 👤 Author

**Mohamed Omar Farooq**  
B.Tech ECE Student · CTO at Sha's Det™ · Chennai, India

- 🌐 Portfolio: [farooqengineertech.netlify.app](https://farooqengineertech.netlify.app)
- 💼 LinkedIn: [mohamed-omar-farooq-693630300](https://www.linkedin.com/in/mohamed-omar-farooq-693630300/)
- 🐙 GitHub: [@omarfarooq-cpu](https://github.com/omarfarooq-cpu)

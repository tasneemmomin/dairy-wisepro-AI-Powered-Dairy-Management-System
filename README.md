<div align="center">

# 🥛 DairyOS Pro

### Real-Time Dairy Order Management for Vasant Dairy Agency

*Subscriptions, deliveries, billing, UPI payments and AI forecasting in one system.*

<!-- TODO: add badges after confirming versions, e.g. React, Node.js, MongoDB, FastAPI -->

</div>

---

## 📖 Overview

Local dairy distributors often run on paper registers, phone calls and WhatsApp messages. Daily milk subscriptions get missed, payments are hard to track and owners have no clear view of demand.

**DairyOS Pro** is a full-stack system built for **Vasant Dairy Agency** that brings the whole workflow into one place.

- **For customers:** browse fresh dairy products, order, schedule daily milk delivery and pay through a UPI QR code.
- **For the owner and staff:** a role-based dashboard to manage orders, deliveries, billing and payment approvals, with live analytics and AI insights.
- **For delivery agents:** real-time notifications for orders that are out for delivery.

---

## 📸 Application Showcase

### 1. Home Page

<div align="center">
  <img src="docs/screenshots/01-landing-hero.png" alt="DairyOS Pro home page" width="90%" />
</div>
<p align="center"><i>The customer-facing landing page of Vasant Dairy Agency, with quick access to Shop and Subscriptions and a row of product categories.</i></p>

### 2. Why DairyOS Pro

<div align="center">
  <img src="docs/screenshots/02-why-choose.png" alt="Feature overview" width="90%" />
</div>
<p align="center"><i>Summarises what customers get: easy ordering, daily delivery, flexible subscriptions, AI analytics, quality checks and real-time updates.</i></p>

### 3. Subscription Call to Action

<div align="center">
  <img src="docs/screenshots/03-subscription-cta.png" alt="Subscription call to action and footer" width="90%" />
</div>
<p align="center"><i>Encourages customers to start a daily milk subscription, with agency details and product links in the footer.</i></p>

### 4. Shop

<div align="center">
  <img src="docs/screenshots/04-shop.png" alt="Product shop" width="90%" />
</div>
<p align="center"><i>Logged-in customers browse dairy products with live stock status and prices, and add items to the cart.</i></p>

### 5. Admin Dashboard

<div align="center">
  <img src="docs/screenshots/05-admin-dashboard.png" alt="Admin dashboard" width="90%" />
</div>
<p align="center"><i>The owner’s control centre: revenue, orders, customers and product counts, trend charts, and an AI demand forecast for tomorrow’s milk requirement. The sidebar links to subscriptions, deliveries, bills, inventory, vendors and AI insights.</i></p>

### 6. Customer Management

<div align="center">
  <img src="docs/screenshots/06-admin-customers.png" alt="Admin customer list" width="90%" />
</div>
<p align="center"><i>Staff view all registered customers and their status in one place. Contact details are blurred in this screenshot for privacy.</i></p>

---

## ✨ Key Features

| Area | What it does |
| --- | --- |
| 🛒 **Storefront** | Browse fresh dairy products and add them to the cart |
| 📅 **Subscriptions** | Customers schedule daily milk delivery |
| 💳 **UPI Payments** | QR codes generated from the owner's UPI ID; customers submit payment proof and admins approve it |
| 🧾 **Billing & Invoicing** | Customer bills and invoices, with WhatsApp integration |
| 🚚 **Delivery Management** | Delivery assignments, live tracking and out-for-delivery alerts for agents |
| 🛡️ **Role-Based Access** | Only `OWNER`, `ADMIN` or `STAFF` can manage agency records |
| 📊 **Admin Dashboard** | Live analytics for the owner |
| 🤖 **AI Forecasting** | Demand, spoilage risk, churn probability and sales prediction through the ML API |

---

## 🏗️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React, Vite, Tailwind CSS, Framer Motion |
| **Backend** | Node.js, Express |
| **Database** | MongoDB |
| **Machine Learning** | Python, FastAPI |
| **Authentication** | JWT email/password (migrated from Firebase OTP) |
| **Deployment** | Vercel (frontend), Render (backend and ML) |

---

## 📚 Documentation

1. [INSTALLATION.md](./INSTALLATION.md): local setup and running the apps
2. [DEPLOYMENT.md](./DEPLOYMENT.md): production deployment (Vercel and Render)
3. [API_DOCUMENTATION.md](./API_DOCUMENTATION.md): REST endpoints and ML API
4. [TROUBLESHOOTING.md](./TROUBLESHOOTING.md): common issues and fixes

---

## 🔐 Demo Access

<!-- TODO: add demo owner/customer credentials if the demo is public, or delete this section -->

---

## 👥 Team

<!-- TODO: add your name, role and GitHub link -->

| **Name** | **Role** | **Profile** |
| --- | --- | --- |
| | | |

---

## ⚖️ Disclaimer

<!-- TODO: add a short note, e.g. whether this is a demo or a live production system, and not to enter real customer data in the public demo -->

<div align="center">
  <img src="./frontend/src/style/images/nexaflow-crm-erp.svg" alt="NexaFlow ERP & CRM" width="260" />
  <h1>NexaFlow ERP &amp; CRM</h1>
  <p><strong>Unified Revenue Command, Lead-to-Cash Pipeline, Invoicing, Quotes &amp; Inventory Operations</strong></p>
</div>

---

## Overview

**NexaFlow ERP & CRM** is a full-stack TypeScript business operations platform built on **React 19**, **Vite 8**, **Ant Design 6**, **Redux Toolkit**, **Express 5**, and **MongoDB / Mongoose**.

### Key Capabilities & USPs

- **Executive Revenue & Operations Command Dashboard**
  - Interactive time-range analytics (`7D`, `30D`, `90D`, `12M`, `All`) backed by live MongoDB aggregations (`GET /api/dashboard/analytics`).
  - **KPI Cards:** Invoiced Revenue (with average invoice value), Cash Collected (with live collection rate %), Receivables Due (with overdue alerts), and Quote Pipeline (with win rate %).
  - **Revenue vs Collections Trend Chart:** Interactive visual comparison of Invoiced, Collected, and Quoted totals.
  - **Lead-to-Cash Funnel:** Clickable 6-stage pipeline (`New Leads` → `Reached` → `Interested` → `Quoted` → `Invoiced` → `Paid`).
  - **Overdue Receivables Watchlist:** Aging overdue invoices with one-click payment collection.
  - **Inventory Risk Radar:** Total SKUs, available units, stock cost valuation, and automated low/out-of-stock alerts.
  - **Top Revenue Clients Leaderboard** & **CSV Snapshot Export**.
- **One-Click Quote-to-Invoice Conversion (`GET /api/quote/convert/:id`)**
  - Converts approved quotes directly into invoices with server-side stock validation and automatic deduction.
- **Full ERP & CRM Modules**
  - Customers, Leads, Quotes, Invoices, Payments, Payment Modes, Taxes, Products, Product Categories, Inventory Stock, PDF generation, and Settings.

---

## Quick Start

### Prerequisites
- **Node.js** `v20+`
- **MongoDB** running locally (`mongodb://localhost:27017/nexaflow`) or a MongoDB Atlas URI

### 1. Configure & Start the Backend (`:8888`)
```bash
cd backend
npm install
# Configure backend/.env (DATABASE, JWT_SECRET)
npm run setup      # Creates admin owner & default settings
npm run seed       # (Optional) Seeds demo clients, leads, products, quotes, invoices & payments
npm run dev        # Starts Express API on http://localhost:8888
```

### 2. Start the Frontend (`:3000`)
```bash
cd frontend
npm install
npm run dev        # Starts Vite SPA on http://localhost:3000
```

---

## Architecture & Docs

- [00 — First-Time Setup](./doc/00-first-time-setup.md)
- [01 — Architecture](./doc/01-architecture.md)
- [02 — Backend Development](./doc/02-backend-development.md)
- [03 — Backend API Reference](./doc/03-backend-api-reference.md)
- [04 — Frontend Development](./doc/04-frontend-development.md)
- [05 — Frontend Component Playbook](./doc/05-frontend-component-playbook.md)
- [06 — Data Model & Settings](./doc/06-data-model-and-settings.md)
- [07 — Authentication & Security](./doc/07-authentication-and-security.md)
- [08 — Extend Entity Playbook](./doc/08-extend-entity-playbook.md)
- [09 — Customization Playbook](./doc/09-customization-playbook.md)
- [10 — Solo-Owner Operations](./doc/10-solo-owner-operations.md)
- [11 — Deployment & Operations](./doc/11-deployment-operations.md)
- [12 — Troubleshooting & Known Gaps](./doc/12-troubleshooting-and-known-gaps.md)

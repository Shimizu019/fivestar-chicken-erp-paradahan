# Development of an Integrated Sales, Inventory, and Supplier Management System for Five Star Chicken – Tanza, Cavite, Paradahan Branch

**Research Title:** ERP Module for Five Star Chicken – Paradahan Branch: An Integrated Sales, Inventory, and Supplier Management System

An offline-ready, branch-level Enterprise Resource Planning (ERP) web application built for **Five Star Chicken – Paradahan Branch (Tanza, Cavite)**. The system unifies Point-of-Sale (POS) transactions, recipe-based raw ingredient inventory tracking, and supplier purchase orders into a single real-time workflow.

---

## Core Modules

1. **Integrated POS & Sales Terminal**
   - Fast cashier checkout supporting **Cash, GCash, and Maya** payments.
   - **Bill of Materials (BOM) Auto-Deduction:** Automatically calculates and subtracts exact raw ingredients (raw chicken cuts, breading mix, cooking oil, and packaging) from inventory the moment a sale is completed.
2. **Inventory & Batch Management**
   - Real-time stock monitoring with **In Stock**, **Low Stock**, and **Critical** status badges.
   - **FIFO (First-In, First-Out)** batch and expiration tracking to minimize perishable spoilage.
   - Controlled stock adjustment and spoilage logging for branch managers.
3. **Supplier & Purchase Order (PO) Management**
   - Approved supplier directory for Cavite poultry, dry goods, and packaging vendors.
   - One-click Purchase Order generation triggered directly from low-stock alerts.
   - **Auto-Restock Receiving:** Marking a Purchase Order as *Delivered* automatically updates inventory stock levels.
4. **Role-Based Access Control (RBAC)**
   - **Branch Manager:** Full access to Dashboard KPIs, Inventory adjustments, Supplier pricing, Purchase Order approvals, and System Reports.
   - **Cashier:** Restricted access to the POS Terminal and daily shift transaction logs.
5. **Reports & Analytics**
   - Visual Sales vs. Stock Consumption analytics and itemized inventory valuation.
   - Exportable daily sales summaries and printable Purchase Orders (PDF/CSV).

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React 19 + Tailwind CSS v4.3 | Interactive POS interface, live stock alerts, and responsive dashboards |
| **Bundler** | Vite 8 | Fast frontend asset compilation and Hot Module Replacement (HMR) |
| **Bridge** | Inertia.js | Connects Laravel backend controllers directly to React pages without a separate REST API |
| **Backend** | Laravel 13 (PHP 8.3+) | Authentication, RBAC middleware, PO workflows, and atomic `DB::transaction()` stock deductions |
| **Database** | MySQL | Relational storage for menu recipes, ingredient batches, sales receipts, and suppliers |
| **Local Server** | Laragon | Local Windows web/database environment for offline-resilient branch operation |
| **UI/UX Design** | Figma | Interactive wireframes and system user flows |

---

## Local Development Setup (Laragon)

Follow these steps to run the project locally on your machine:

### 1. Prerequisites
- **Laragon** (with PHP 8.3+ and MySQL running)
- **Composer**
- **Node.js (v20+) & npm**

### 2. Clone & Install Dependencies
```bash
git clone [https://github.com/fivestar-paradahan/fivestar-chicken-erp-paradahan.git](https://github.com/fivestar-paradahan/fivestar-chicken-erp-paradahan.git)
cd fivestar-chicken-erp-paradahan

# Install PHP & Laravel dependencies
composer install

# Install React, Tailwind, and Vite dependencies
npm install
```

### 3. Configure Environment & Database
```bash
# Copy the environment file and generate an app key
cp .env.example .env
php artisan key:generate
```
Open `.env` and set your MySQL database credentials:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=fivestar_erp
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Run Migrations & Seed Initial Branch Data
```bash
php artisan migrate --seed
```

### 5. Start the Development Servers
Run both commands in separate terminal tabs (or use `composer run dev`):
```bash
# Terminal 1: Start Laravel backend
php artisan serve

# Terminal 2: Start Vite + React frontend
npm run dev
```
Visit **`http://127.0.0.1:8000`** in your browser.

---

## Default User Roles

| Role | System Permissions |
| :--- | :--- |
| **Branch Manager** | Dashboard Overview, POS Terminal, Inventory Adjustments, Supplier Directory, Purchase Order Creation & Receiving, Financial/Stock Reports |
| **Cashier** | POS Terminal Checkout, Receipt History, Shift Summary |

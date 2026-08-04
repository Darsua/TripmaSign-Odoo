# TripmaSign-Odoo

An **E-Commerce & Signage Manufacturing Enterprise Resource Planning (ERP) System** built on the Odoo framework. Developed for IF3141 (Enterprise Information Systems) at STEI ITB.

---

## Team G07

| NIM | Name | Role / Implementation Focus |
| :--- | :--- | :--- |
| **13523013** | Nathaniel Jonathan Rusli | Core System Architecture |
| **13523021** | Muhammad Raihan Nazhim Oktana | Backend Module Development |
| **13523023** | Muhammad Aufa Farabi | Production Dashboard & Workflows |
| **13523043** | Najwa Kahani Fatima | Sales Order Controls & UI Views |
| **13523061** | **Darrel Adinarya Sunanda** | Database Seeder, Security Record Rules, Currency Validation, Transaction Safety, Dashboard UI Grids |

---

## System Description

**TripmaSign** is an Odoo-based ERP solution designed to streamline custom signage ordering, production control, and status tracking. The platform integrates:
- **Customer Front-End:** Online portal for ordering custom signage products
- **Internal Sales Control:** Administrative interface for reviewing, pricing, and confirming customer orders
- **Production Dashboard:** Real-time tracking interface for production staff to update manufacturing stages

---

## Key Features & Custom Modules

- **Custom Odoo Modules:** Tailored models for signage orders, production stages, and custom product catalogs
- **Security & Access Control:** Custom record rules restricting customer data visibility and enforcing role-based permissions
- **Transaction Safety & Validation:** Robust currency parsing and transaction validation
- **Seeder & Environment Tools:** Automated database seeders for development setup
- **Responsive Dashboard:** Optimized grid layouts and navigation flows across orders, invoices, and dashboards

---

## Requirements

- **Odoo Framework** (version 16.0 or newer)
- **Python** (version 3.10+)
- **PostgreSQL Database**

---

## How to Run

```bash
# Clone repository
git clone https://github.com/Darsua/TripmaSign-Odoo.git
cd TripmaSign-Odoo

# Run Odoo server with custom add-ons path
odoo-bin --addons-path=addons -d tripma_db
```

---

## License

MIT

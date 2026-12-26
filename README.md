# Medix Web

Web frontend for Medix, a pharmacy management system: point-of-sale checkout, drug inventory, stock/expiry alerts, sales reports, and user management, with role-based access for admin, cashier (kasir), and owner.

## Features

- **Dashboard** — today's sales summary, revenue/volume trends, top/bottom selling medications, stock & expiry alerts (role-aware: cashiers see only today's summary).
- **Transactions (POS)** — cart-based checkout, cash/QRIS/debit/credit/transfer payment, printable receipt, email/WhatsApp receipt sharing.
- **Drug management** — CRUD for medicines and drug categories, barcode lookup, low-stock and expiring-soon alerts.
- **Reports** — sales summary and drug ranking charts, Excel export.
- **User management** — CRUD for system users with role-based permissions.
- **Auth** — login, forgot/reset password, profile management.

## Tech stack

- React 19 + TypeScript, built with Vite 8
- Tailwind CSS v4 (`@tailwindcss/vite`)
- `react-router-dom` v7 for routing
- `@tanstack/react-table` for tables
- `recharts` for charts
- `sweetalert2` for alerts/dialogs

## Getting started

```bash
npm install
npm run dev      # start dev server (http://localhost:5173)
npm run build    # tsc -b && vite build
npm run lint     # eslint .
npm run preview  # preview production build
```

Set the API base URL in a `.env` file if it differs from the default:

```
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

The app expects the Medix backend running on port 8080 — see [medix-be](https://github.com/mhmdarfiansyahp/medix-be).

## Project structure

```
src/
  components/   # shared / layout components
  features/     # feature-scoped code (components, hooks, types)
  pages/        # route-level page components
  routes/       # routing + guards
  services/     # API clients and service modules
  types/        # shared/global types
  utils/        # utilities
```

See `AGENTS.md` for detailed conventions (API client, auth, role permissions, folder structure).

# University Client

A React front end for a university student portal — registration, course enrollment, fee payment, results, and an admin panel for managing faculties and courses.

## What it does

Students sign up through a multi-step registration flow, log in, register for courses each semester, check their final results, and pay school fees. Admins manage faculties and upload course lists. Authentication is handled via Laravel Sanctum against a separate backend (see below).

## Tech stack

- **React 17** (Create React App, class and function components mixed)
- **React Router v5** for client-side routing, with a `ProtectedRoutes` wrapper for authenticated pages
- **Material-UI v4 / MUI v5** (both present — a sign the app was migrated mid-project) and Bootstrap for layout
- **Axios** for HTTP, using Sanctum's CSRF-cookie flow (`/sanctum/csrf-cookie` before login/register)
- **SheetJS (xlsx)** for exporting data to spreadsheets
- **SweetAlert** for user-facing confirmation dialogs

## Architecture

```mermaid
flowchart LR
  subgraph Client["University Client (this repo)"]
    Login["Login / Registration"]
    Account["Student Account\n(Dashboard, Course Reg, Fees, Results)"]
    Admin["Admin Panel\n(Faculty, Courses)"]
  end
  Client -->|Axios + Sanctum CSRF cookie| API["Laravel API\n(transaction-manager backend)"]
  API --> DB[(Database)]
```

The client calls a Laravel backend over Sanctum's cookie-based auth — the frontend fetches `/sanctum/csrf-cookie` before any login or registration request, then hits REST endpoints like `/api/login`, `/api/register`, `/api/user`, and `/api/has-paid-fee`. In the code, that backend is reached at `transaction-manager-cmr.herokuapp.com` in some components and `localhost:8000` in others — it corresponds to the [transaction-manager](https://github.com/ndenyambi/transaction-manager) repo, a related but separate project, rather than to the newer COT-Buea suite (COT-Buea-Client/Server/Admin), which is a different, independently-built student portal.

## Key features

- **Multi-step registration** (`src/components/Registration`) — a four-page sign-up flow with a confirmation ("Thanks") screen
- **Student account area** (`src/components/Account`) — dashboard, course registration, CA scores, final results, fee payment, transaction history, and photo/password management
- **Admin panel** (`src/components/Admin`) — manage faculties, upload course lists, change admin password
- **Protected routing** — `ProtectedRoutes.jsx` gates authenticated pages
- **Excel export** (`Excel.jsx`, `Exports.js`) — exports student/course data to spreadsheets using SheetJS

## Local setup

```bash
npm install
npm start
```

Runs on `http://localhost:3000`. The app expects a compatible Laravel Sanctum API — by default pointed at `http://localhost:8000` in most components (a few still hardcode the Heroku staging URL, so check `src/components` before running against a different backend).

## Environment

This project predates `.env`-based configuration — API URLs are hardcoded per-component rather than read from environment variables. To run it against your own backend, update the `axios` base URLs in `src/components/Login`, `src/components/Account`, and `src/components/Admin`.

## Deployment

This is a pure React SPA, so it's static-deployable (Vercel, Netlify, or GitHub Pages) once the API URLs point at a live backend. It was previously deployed alongside the `transaction-manager` Heroku app referenced in the code.

---

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com)

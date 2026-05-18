# 🖥️ AssetIQ — IT Asset Inventory Management System

A full-featured IT Asset Inventory Management System built with **React + Vite**, featuring dual consoles for Admins and Users.

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+ 
- npm v9+ or yarn

### Installation & Run

```bash
# 1. Navigate to project folder
cd it-asset-inventory

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open browser at
http://localhost:5173
```

### Build for Production
```bash
npm run build
npm run preview   # preview the production build
```

---

## 🔐 Login Credentials

| Role  | Email                  | Password   |
|-------|------------------------|------------|
| Admin | admin@company.com      | admin123   |
| User  | sneha@company.com      | user123    |
| User  | rahul@company.com      | user123    |
| User  | arjun@company.com      | user123    |
| User  | kavita@company.com     | user123    |

> Use the **Quick Access** buttons on the login screen for fast switching.

---

## 📁 Folder Structure

```
it-asset-inventory/
├── public/
│   └── vite.svg
├── src/
│   ├── context/
│   │   ├── AuthContext.jsx        # Auth state: login, logout, user CRUD
│   │   └── AssetContext.jsx       # Asset & request state management
│   ├── data/
│   │   └── mockData.js            # Seed data: assets, requests, users, constants
│   ├── pages/
│   │   ├── auth/
│   │   │   └── LoginPage.jsx      # Login screen with quick access
│   │   ├── admin/
│   │   │   ├── AdminLayout.jsx    # Admin sidebar + topbar shell
│   │   │   ├── AdminDashboard.jsx # KPIs, charts, pending requests
│   │   │   ├── AdminAssets.jsx    # Full CRUD: add/edit/delete assets
│   │   │   ├── AdminRequests.jsx  # Review, approve, reject requests
│   │   │   ├── AdminUsers.jsx     # User management
│   │   │   ├── AdminReports.jsx   # Charts & analytics
│   │   │   └── AdminActivityLog.jsx  # Audit trail
│   │   └── user/
│   │       ├── UserLayout.jsx     # User sidebar + topbar shell
│   │       ├── UserDashboard.jsx  # Personal dashboard
│   │       ├── UserMyAssets.jsx   # Assets assigned to me
│   │       ├── UserRequests.jsx   # Submit & track requests
│   │       └── UserBrowseAssets.jsx  # Browse all org assets (read-only)
│   ├── App.jsx                    # Router: protected routes, role guards
│   ├── main.jsx                   # React DOM entry
│   └── index.css                  # Design system: variables, utilities, components
├── index.html
├── vite.config.js
└── package.json
```

---

## 🎯 Feature Overview

### 👑 Admin Console
| Page            | Features                                                       |
|-----------------|----------------------------------------------------------------|
| Dashboard       | KPI cards, bar/pie charts, pending requests, activity feed     |
| Asset Inventory | Add, edit, delete assets; filter by category & status; table   |
| Requests        | Review all requests; approve/reject with admin notes           |
| User Management | Add, edit, delete users; role assignment                       |
| Reports         | Department breakdown, category pie, warranty status charts     |
| Activity Log    | Full audit trail of all system actions                         |

### 👤 User Console
| Page            | Features                                                       |
|-----------------|----------------------------------------------------------------|
| Dashboard       | Personal KPIs, my assets, recent requests                      |
| My Assets       | Card view of assigned assets with warranty alerts              |
| My Requests     | Submit new requests; track status; see admin notes             |
| Browse Assets   | View complete org inventory (read-only); search & filter       |

---

## 🏗️ Architecture

```
Login → AuthContext (role check)
      ↓
  Admin Role → /admin/* routes → AdminLayout
  User Role  → /user/*  routes → UserLayout

Data Flow:
  mockData.js (seed) → AssetContext (state) → Pages (UI)
                     → AuthContext  (state)
```

### State Management
- **AuthContext** — manages current user session, users list (CRUD)  
- **AssetContext** — manages assets, requests, activity log (CRUD)
- All state is **in-memory** (resets on page refresh — production would use an API/DB)

### Routing
- React Router v6 with nested routes
- `ProtectedRoute` — redirects unauthenticated users to `/login`
- Role guard — admin users cannot access `/user` routes and vice versa

---

## 🎨 Design System

The app uses CSS custom properties for theming:
- **Dark theme** by default (`--bg-primary: #0a0c10`)
- **Accent colors**: Cyan (primary), Green (success), Amber (warning), Red (danger)
- **Fonts**: Syne (display/headings) + JetBrains Mono (body/mono)
- Component classes: `.card`, `.btn`, `.badge`, `.input`, `.stat-card`, `.table-wrapper`

---

## 📦 Tech Stack

| Library              | Version  | Purpose                        |
|----------------------|----------|--------------------------------|
| react                | 18.3.x   | UI framework                   |
| react-dom            | 18.3.x   | DOM rendering                  |
| react-router-dom     | 6.23.x   | Client-side routing            |
| recharts             | 2.12.x   | Charts (bar, pie, line)        |
| lucide-react         | 0.383.x  | Icon library                   |
| date-fns             | 3.6.x    | Date utilities                 |
| vite                 | 5.3.x    | Build tool & dev server        |

---

## 🔧 Extending the Project

### Add Real Backend (API)
Replace context state setters with `fetch`/`axios` calls to your REST API.

### Add Persistent Storage
Integrate localStorage, IndexedDB, or a backend (Node.js + Express + MongoDB/PostgreSQL).

### Add More Features
- Email notifications on request status change
- QR code generation per asset
- CSV/PDF export for reports
- Asset lifecycle timeline
- Bulk import via Excel

# AssetHQ — Company Asset Management Portal

A full-stack Node.js web application to manage company assets (laptops, monitors, phones, etc.), track employee assignments, and view analytics.

## Features
- Dashboard with live charts & KPI cards
- Asset management (add, edit, delete, assign)
- Employee management with department grouping
- Reports with category & status charts + CSV export
- Smart alerts (overdue maintenance, expiring warranties, idle assets)
- Secure session-based login
- SQLite database (no external DB needed)

## Tech Stack
- **Backend**: Node.js + Express
- **Database**: SQLite (via better-sqlite3)
- **Auth**: bcryptjs + express-session
- **Frontend**: Vanilla JS + Chart.js

---

## Quick Start

### 1. Install Node.js
Download from https://nodejs.org (version 18 or higher recommended)

### 2. Install dependencies
```bash
cd assetHQ
npm install
```

### 3. Start the server
```bash
npm start
```

### 4. Open in browser
Visit: **http://localhost:3000**

**Default login:**
- Email: `admin@company.com`
- Password: `admin123`

---

## Development (auto-restart on file changes)
```bash
npm run dev
```

## Project Structure
```
assetHQ/
├── server.js           # Express server entry point
├── package.json
├── db/
│   └── database.js     # SQLite setup + seed data
├── routes/
│   ├── auth.js         # Login / logout / session
│   ├── assets.js       # Asset CRUD + stats + alerts
│   └── employees.js    # Employee CRUD
└── public/
    ├── index.html      # Single-page app shell
    ├── css/style.css
    └── js/app.js       # All frontend logic
```

## Deploying to the Internet (Free Options)

### Option A — Railway (easiest)
1. Push this folder to GitHub
2. Go to https://railway.app → New Project → Deploy from GitHub
3. Select your repo — it auto-detects Node.js and deploys!

### Option B — Render
1. Push to GitHub
2. Go to https://render.com → New Web Service
3. Connect GitHub repo, set start command: `node server.js`

### Option C — Your own VPS
```bash
# Install PM2 to keep it running
npm install -g pm2
pm2 start server.js --name assethq
pm2 startup   # auto-start on reboot
```

---

## Customization
- Change secret key in `server.js` before going to production
- Add more departments in `db/database.js` seed section
- Port can be changed via `PORT` environment variable: `PORT=8080 npm start`

## Adding More Users
Connect to the SQLite DB with any SQLite browser (e.g. DB Browser for SQLite) and insert into the `users` table, or add a registration endpoint in `routes/auth.js`.

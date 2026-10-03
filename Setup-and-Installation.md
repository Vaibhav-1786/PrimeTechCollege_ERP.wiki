## Prerequisites

- Node.js 18+
- PHP 8+ with `pdo_mysql` and `curl`
- MySQL 8+

## 1. Database

Run the base schema, then module schemas, patches and seeds in the order documented by the repository README.

```bash
mysql -u root -p < database/schema.sql
```

Then load the module schemas such as admissions, faculty modules, messages, fees, results, timetable, suggestions, transportation and Telegram, followed by the documented patch/fix SQL files.

Finally load the seed files for base data, admissions, faculty modules and timetable.

## 2. PHP API

```bash
cd backend
php -S localhost:8000 api/router.php
```

The router is important for `PATH_INFO`-based API routes.

## 3. Realtime server

```bash
cd backend
npm install
npm run dev
```

Default realtime server: `http://localhost:3001`

## 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

The Vite proxy can route `/api` to the local PHP service; the repository README notes that local API base values may need adjustment in `frontend/src/utils/api.js`.

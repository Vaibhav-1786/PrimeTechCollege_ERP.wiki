```text
┌───────────────────────────────┐
│      React + Vite SPA         │
│ Student / Faculty / Admin     │
└──────────────┬────────────────┘
               │ HTTP / Axios
       ┌───────┴────────┐
       ▼                ▼
┌──────────────┐  ┌───────────────┐
│ PHP REST API │  │ Node + Socket │
│ /api/*.php   │  │.IO realtime   │
└──────┬───────┘  └───────┬───────┘
       │                  │
       └────────┬─────────┘
                ▼
          ┌────────────┐
          │   MySQL 8  │
          └────────────┘

External services:
Razorpay • OpenRouter • Telegram
```

## PHP API

The PHP layer owns the main CRUD and business endpoints for authentication, administration, admissions, fees, results, timetable, social content, messages, users, suggestions and transportation.

## Node realtime

The Node server provides conversation/message endpoints and Socket.IO events for live messaging, typing indicators, presence and notifications.

## Frontend

React contexts, pages, components, RBAC helpers and API wrappers organize the SPA.

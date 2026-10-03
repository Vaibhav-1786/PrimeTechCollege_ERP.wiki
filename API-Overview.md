The main REST API lives under `/api` and uses script-based endpoints.

## PHP modules

- `admin` — student/faculty records and activity log
- `admission` — admissions and enrolment
- `ai-assistant` — AI chat proxy
- `auth` — login/register/session
- `clubs` — clubs
- `events` — events
- `faculty` — faculty dashboard and attendance
- `fees` — fee structures and receipts
- `messages` — message history
- `posts` — feed posts
- `results` — results
- `router` — route dispatcher
- `suggestions` — suggestion box
- `telegram_webhook` — Telegram webhook
- `timetable` — timetable
- `transportation` — transport routes
- `users` — profiles and suggested people

## Realtime API

The Node service provides conversation/message HTTP endpoints and Socket.IO events for:

- sending messages
- typing indicators
- presence
- live notifications

## Frontend wrappers

`frontend/src/utils/api.js` exports typed/grouped client helpers such as `authApi`, `adminApi`, `feesApi`, `resultsApi` and `timetableApi`.

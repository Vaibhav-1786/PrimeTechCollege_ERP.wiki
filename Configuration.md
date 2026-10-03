The backend uses `.env.example` as the configuration template.

## Main environment groups

- `PORT` — Node realtime server port
- `CLIENT_URL` and `EXTRA_CLIENT_URLS` — allowed frontend origins
- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_NAME` — MySQL connection
- `APP_TOKEN_SECRET` — application token signing secret
- `COLLEGE_NAME` — generated document branding
- `OPENROUTER_API_KEY` and `OPENROUTER_MODEL` — AI assistant
- `TELEGRAM_BOT_TOKEN` and `TELEGRAM_BOT_USERNAME` — Telegram integration
- `TELEGRAM_WEBHOOK_SECRET` — webhook validation

Generate a strong token secret using the command documented by the repository README.

> `backend/.env` is gitignored. Never commit real secrets.

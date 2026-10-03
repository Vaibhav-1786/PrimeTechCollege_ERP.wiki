## Secrets

- Keep `backend/.env` private.
- Never commit API keys, bot tokens or real student data.
- Rotate any credential that has ever been exposed.

## Admin credentials

The repository documents static admin credentials in `backend/config/helpers.php`. Change them before deployment and prefer environment-based secrets for production.

## Session model

The repository notes different session behavior for admin versus student/faculty users. Server-side PHP authorization should remain the authoritative control for protected actions.

## AI proxy

OpenRouter credentials are kept on the server and the proxy limits payload sizes.

## Production

Serve frontend build output as static files, run PHP through PHP-FPM, and run the Node realtime server under a process manager such as PM2/systemd as documented by the project.

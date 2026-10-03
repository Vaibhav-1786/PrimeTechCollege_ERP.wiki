## PHP API returns 404 / empty PATH_INFO

Start the development server with the router:

```bash
php -S localhost:8000 api/router.php
```

## CORS errors

Check `CLIENT_URL` and `EXTRA_CLIENT_URLS` in `backend/.env`, then restart the services.

## Chat does not connect

Confirm the Node server is running on its configured port and that `NODE_BASE` in `frontend/src/utils/api.js` points to it.

## Frontend login/session issues

Inspect the `ccc_user` localStorage value and verify that its role matches the route being accessed.

## Admin activity log missing entries

The repository documents an optional static-admin seed SQL file that provides the placeholder row required by the activity-log foreign key.

## Database errors

Load the base schema first, then module schemas, patches and seeds in the documented order.
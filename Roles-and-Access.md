| Role | Main access |
|---|---|
| Admin | Full administrative management across students, faculty, fees, results, timetable, admissions, suggestions and records |
| Faculty | Faculty dashboard, attendance entry, results entry, timetable, notices and own profile |
| Student | Student dashboard, feed, clubs, events, chat, study, AI assistant, timetable, results, fees, placements, admissions, suggestions and profile |

## RBAC

The frontend contains RBAC helpers for UI routing, while PHP endpoints are responsible for enforcing server-side authorization.

## Admin authentication

The repository documents a separate admin sign-in route and static admin credentials defined in `backend/config/helpers.php`. These must be changed before public deployment.

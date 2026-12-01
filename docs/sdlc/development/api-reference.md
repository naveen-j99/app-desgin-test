# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /account
- DELETE /notes/{id}
- DELETE /notes/{id}/share
- DELETE /notes/{id}/tags/{tag_id}
- GET /account
- GET /account/export
- GET /auth/verify
- GET /docs/help
- GET /notes
- GET /notes/search
- GET /notes/{id}
- GET /notes/{id}/export
- GET /public/share/{token}
- GET /tags
- PATCH /notes/{id}
- POST /auth/logout
- POST /auth/password-reset/confirm
- POST /auth/password-reset/request
- POST /auth/register
- POST /auth/verify/resend
- POST /notes
- POST /notes/{id}/share
- POST /notes/{id}/tags
- POST /tags

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `e73d110`
<!-- sdlc:auto:end source -->

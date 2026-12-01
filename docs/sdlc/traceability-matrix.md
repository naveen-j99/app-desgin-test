# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Register with email and password | US-001, US-001-T1, US-001-T2, US-001-T3, US-001-T4 | 1 | POST /auth/register, api, db, email, email_tokens, users, web | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-002 | EPIC-001 | Verify email address | US-002 | 1 | GET /auth/verify, POST /auth/verify/resend, api, db, email, email_tokens, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-003 | EPIC-001 | Sign in and sign out | US-003 | 1 | POST /auth/login, POST /auth/logout, api, db, sessions, users | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-004 | EPIC-001 | Reset a forgotten password | US-004 | 2 | POST /auth/password-reset/confirm, POST /auth/password-reset/request, api, db, email, email_tokens, sessions, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-001 | Export my own data | US-005 | 2 | GET /account/export, api, db, notes, tags, users | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-001 | Delete my account and data | US-006 | 2 | DELETE /account, api, db, note_tags, notes, sessions, share_links, tags, users | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-007 | EPIC-002 | Create a private note | US-007 | 2 | GET /notes/{id}, POST /notes, api, db, notes | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-008 | EPIC-002 | Format note content as rich text | US-008, US-008-T1, US-008-T2, US-008-T3, US-008-T4 | 3 | PATCH /notes/{id}, api, notes, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-009 | EPIC-002 | Auto-save while editing | US-009 | 3 | PATCH /notes/{id}, api, notes, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-010 | EPIC-002 | Edit an existing note | US-010 | 3 | GET /notes/{id}, PATCH /notes/{id}, api, notes, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-011 | EPIC-002 | Delete a note | US-011 | 3 | DELETE /notes/{id}, api, db, notes, share_links | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-003 | Browse my notes in a flat list | US-012 | 4 | GET /notes, api, notes, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-013 | EPIC-003 | Search my notes by full text | US-013 | 4 | GET /notes/search, api, db, notes | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-003 | Create and apply tags to notes | US-014 | 4 | DELETE /notes/{id}/tags/{tag_id}, GET /tags, POST /notes/{id}/tags, POST /tags, api, db, note_tags, tags | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-004 | Publish a read-only public share link | US-015 | 5 | GET /public/share/{token}, POST /notes/{id}/share, api, db, notes, share_links | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-016 | EPIC-004 | Revoke a public share link | US-016 | 5 | DELETE /notes/{id}/share, api, db, share_links | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-004 | Export a note to PDF or Markdown | US-017, US-017-T1, US-017-T2, US-017-T3, US-017-T4 | 5 | GET /notes/{id}/export, api, notes | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-005 | Use the app on desktop and mobile browsers | US-018 | 4 | web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-019 | EPIC-005 | Use the product free of charge | US-019 | 1 | — | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-020 | EPIC-005 | Read basic product documentation | US-020 | 5 | GET /docs/help, api, web | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
<!-- sdlc:auto:end matrix -->

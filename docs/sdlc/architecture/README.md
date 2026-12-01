# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Approved architecture (v1) for a lightweight, GDPR-aligned personal notepad: React 19 SPA, FastAPI 0.115 backend, PostgreSQL 16 for all structured data and full-text search, deployed on AWS with managed Postgres (RDS) in a GDPR-appropriate region.

SPA and API are served from two separate origins. Sign-in uses server-side sessions with an opaque bearer token stored client-side, sent as Authorization: Bearer on every call, and revoked on sign-out, password reset, and account deletion. PostgreSQL's built-in full-text search powers note search with strict per-owner scoping, so no separate search engine is added. SendGrid sends verification and password-reset email. The backend renders PDF and Markdown exports server-side.

### ARCH-002 · approved · source: architecture:component-web

React 19 SPA is the responsive notepad UI covering registration/consent, sign-in, the rich-text editor, note list, search, tagging, share-link management, export triggers, and account settings.

Provides: registration/consent screen, sign-in, rich-text editor with auto-save, flat note list, full-text search, tagging, share-link management, export triggers, and account settings (data export, deletion). Stores the opaque session token client-side and sends it as Authorization: Bearer on every API call. Reads the API base URL from the VITE_API_BASE_URL environment variable.

**Related:** ARCH-003

### ARCH-003 · approved · source: architecture:component-api

FastAPI 0.115 backend serves all REST endpoints: accounts/email verification, session issue/revoke, note CRUD with auto-save, tagging, owner-scoped full-text search, share links, export, and GDPR data export/deletion.

Enforces per-owner authorization and password hashing across all endpoints. Responsible for: accounts and email verification; opaque session issue/revoke; private note CRUD with auto-save; tags; full-text search scoped to the owner; share-link publish/revoke and public read; PDF/Markdown export; GDPR data export and account deletion.

**Related:** ARCH-002, ARCH-004, ARCH-005

### ARCH-004 · approved · source: architecture:component-db

PostgreSQL 16 is the durable store for all application data and provides built-in full-text search over each owner's notes.

Stores users, sessions, email tokens, notes (rich-text JSON plus extracted text), tags, note-tag links and share links. Provides built-in full-text search (tsvector/tsquery) over the owner's note title and text. Encryption at rest is enabled for GDPR-sensitive data.

**Related:** ARCH-003, ARCH-011

### ARCH-005 · approved · source: architecture:component-email

SendGrid delivers transactional account-verification and password-reset emails via API key.

Dedicated SaaS email provider responsible for reliable delivery of verification and password-reset emails to recipients' inboxes, invoked by the backend via API key.

**Related:** ARCH-003

### ARCH-006 · approved · source: architecture:critical-path-register-verify-signin

Registration, email verification, and sign-in flow for a visitor becoming a verified, signed-in user.

A visitor registers with email, password and explicit privacy consent; the account is created unverified with a salted password hash, and a time-limited verification token is emailed via SendGrid. Opening the link verifies the account. Sign-in validates credentials and issues an opaque session token returned in the response body.

**Related:** ARCH-002, ARCH-003, ARCH-004, ARCH-005

### ARCH-007 · approved · source: architecture:critical-path-edit-autosave-search

Note editing flow combining debounced client-side auto-save with owner-scoped PostgreSQL full-text search.

A signed-in, verified user edits a note; the SPA debounces changes and PATCHes the rich-text JSON. The backend extracts plain text, updates the tsvector, and returns a saved status. Search queries PostgreSQL full-text search, scoped strictly to the requesting user.

**Related:** ARCH-002, ARCH-003, ARCH-004

### ARCH-008 · approved · source: architecture:critical-path-share-link

Publishing and revoking a read-only public share link for a note.

An owner publishes a read-only share link with a unique token; unauthenticated visitors read the current saved content via a public endpoint. Revoking deactivates the token so it stops resolving; republishing issues a fresh token.

**Related:** ARCH-003, ARCH-004

### ARCH-009 · approved · source: architecture:critical-path-export

Server-side export of a note to PDF or Markdown.

An owner exports a note. The backend renders the stored rich-text JSON to HTML and produces a PDF preserving headings, bold, lists, checkboxes and links, or converts the content to Markdown.

**Related:** ARCH-003

### ARCH-010 · approved · source: architecture:critical-path-gdpr

GDPR data export and account deletion flow for a signed-in user.

A signed-in user can export all their profile, notes and tags as machine-readable JSON, or permanently delete the account: notes, tags, share links and sessions are removed, all sessions end, and the email becomes reusable.

**Related:** ARCH-003, ARCH-004

### ARCH-011 · approved · source: architecture:entities

Data model covers users, email tokens, sessions, notes, tags, note-tag links and share links.

users: id, email, password_hash, is_verified, consent_given_at, created_at, updated_at. email_tokens: id, user_id, token_hash, purpose, expires_at, used_at, created_at. sessions: id, user_id, token_hash, expires_at, last_active_at, created_at. notes: id, user_id, title, content_json, content_text, search_vector, created_at, updated_at. tags: id, user_id, name, created_at. note_tags: note_id, tag_id. share_links: id, note_id, token, is_active, created_at, revoked_at.

**Related:** ARCH-004

### ARCH-012 · approved · source: architecture:endpoints

Full REST API surface for accounts/auth, notes, tags, sharing, export and GDPR operations.

Auth/account: POST /auth/register (create unverified account, send verification email, reject used email); GET /auth/verify (verify via valid unused time-limited token); POST /auth/verify/resend; POST /auth/login (issue opaque session token, generic failure error); POST /auth/logout (revoke session server-side); POST /auth/password-reset/request (same confirmation regardless of email existence); POST /auth/password-reset/confirm (set new salted-hash password, end all sessions); GET /account (profile); GET /account/export (GDPR JSON export of profile, notes, tags); DELETE /account (permanent deletion of account, notes, tags, share links, sessions; email becomes reusable). Notes: GET /notes (flat list, optional tag filter); POST /notes (create empty note); GET /notes/{id} (open owned note, deny non-owners); PATCH /notes/{id} (auto-save content/title, re-index search, return saved timestamp); DELETE /notes/{id} (delete note, its share links stop resolving); GET /notes/search (full-text search scoped to owner). Tags: GET /tags; POST /tags; POST /notes/{id}/tags; DELETE /notes/{id}/tags/{tag_id}. Sharing: POST /notes/{id}/share (publish unique read-only link, replace prior active link); DELETE /notes/{id}/share (revoke active link); GET /public/share/{token} (public read-only view, 404 if revoked or note/account deleted). Export: GET /notes/{id}/export (PDF or Markdown, preserving headings, bold, lists, checkboxes, links). Help: GET /docs/help (serves in-app help content).

**Related:** ARCH-003, ARCH-006, ARCH-007, ARCH-008, ARCH-009, ARCH-010

### ARCH-013 · approved · source: architecture:deployment-nodes

Deployment topology on AWS: static SPA host, containerized API behind a load balancer, managed Postgres, and SendGrid as an external SaaS dependency.

Web SPA Host: React 19 static build (Vite) served from S3 + CloudFront. API Service: FastAPI 0.115 on ECS Fargate (or App Runner) behind an ALB, running Python 3.12 / Uvicorn. Database: Amazon RDS for PostgreSQL 16. Email Provider: SendGrid transactional email as a SaaS API dependency.

**Related:** ARCH-002, ARCH-003, ARCH-004, ARCH-005

### ARCH-014 · approved · source: architecture:tech-frontend

Frontend stack is React 19, approved over Vue 3 and Svelte alternatives.

Built as a Vite SPA served from its own origin; hosts the rich-text editor with auto-save, flat list, search, tagging and share/export UI, and reads the API base URL from VITE_API_BASE_URL. The opaque session token is stored client-side and sent as Authorization: Bearer on every request.

**Related:** ARCH-002

### ARCH-015 · approved · source: architecture:tech-backend

Backend stack is FastAPI 0.115, approved over Django REST Framework and Flask alternatives.

Covers accounts, email verification, note CRUD with auto-save, owner-scoped PostgreSQL full-text search, share links and server-side PDF/Markdown rendering with little ceremony. Its Python base makes PDF rendering and GDPR export jobs straightforward.

**Related:** ARCH-003

### ARCH-016 · approved · source: architecture:tech-database

Database stack is PostgreSQL 16, approved over MySQL 8 and SQLite alternatives.

Stores users, notes (rich-text JSONB plus extracted text), tags and share links with clear ownership, and its built-in full-text search (tsvector/GIN) delivers owner-scoped note search with no second search system needed.

**Related:** ARCH-004, ARCH-011

### ARCH-017 · approved · source: architecture:tech-cloud

Cloud platform is AWS, approved over Google Cloud and Azure alternatives.

Provides managed PostgreSQL (RDS) in a GDPR-appropriate EU region, encryption at rest, a CDN-fronted static host for the SPA, and a container service for the API, scaling from a free, modest-scale launch upward.

**Related:** ARCH-013
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | React Web SPA | React 19 | Responsive notepad UI: registration/consent, sign-in, rich-text editor with auto-save, flat note list, full-text search, tagging, share-link management, export triggers, and account settings (data export, deletion). Stores the opaque session token and sends it as Authorization: Bearer on every API call. Reads API base URL from VITE_API_BASE_URL. | api |
| api | FastAPI Backend | FastAPI 0.115 | Serves all REST endpoints: accounts and email verification, opaque session issue/revoke, private note CRUD with auto-save, tags, full-text search scoped to the owner, share-link publish/revoke and public read, PDF/Markdown export, and GDPR data export and account deletion. Enforces per-owner authorization and password hashing. | db, email |
| db | PostgreSQL Database | PostgreSQL 16 | Durable store for users, sessions, email tokens, notes (rich-text JSON plus extracted text), tags, note-tag links and share links. Provides built-in full-text search (tsvector/tsquery) over the owner's note title and text. Encryption at rest enabled for GDPR-sensitive data. | — |
| email | SendGrid Transactional Email | SendGrid | Delivers account verification and password-reset emails reliably to recipients' inboxes via API key. | — |

```mermaid
graph TD
  c_web["React Web SPA"]
  c_api["FastAPI Backend"]
  c_db["PostgreSQL Database"]
  c_email["SendGrid Transactional Email"]
  c_web --> c_api
  c_api --> c_db
  c_api --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Register, verify and sign in

A visitor registers with email, password and explicit privacy consent; the account is created unverified with a salted password hash, and a time-limited verification token is emailed. Opening the link verifies the account. Sign-in validates credentials and issues an opaque session token returned in the response body.

- **Components:** web, api, db, email
- **Modules:** auth.router, auth.service, auth.security, tokens.service, email.sender
- **Key functions:** register(email, password, consent), hash_password(password), create_email_token(user_id, purpose), send_verification_email(email, token), verify_email(token), sign_in(email, password), issue_session(user_id), revoke_session(token)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as FastAPI
  participant D as PostgreSQL
  participant E as SendGrid
  U->>A: POST /auth/register email, password, consent
  A->>D: insert user unverified, salted hash, consent_at
  A->>D: insert verification token with expiry
  A->>E: send verification email with link
  E-->>U: verification email
  U->>A: GET /auth/verify token
  A->>D: mark user verified, token used
  U->>A: POST /auth/login email, password
  A->>D: load user, check hash and verified
  A->>D: insert session row, opaque token
  A-->>U: 200 token in body
  U->>U: store token, send Bearer on each call
```

### Edit note with auto-save and full-text search

A signed-in, verified user edits a note; the SPA debounces changes and PATCHes the rich-text JSON. The backend extracts plain text, updates the tsvector and returns a saved status. Search queries PostgreSQL full-text, scoped strictly to the requesting user.

- **Components:** web, api, db
- **Modules:** notes.router, notes.service, notes.search, auth.deps
- **Key functions:** require_verified_user(token), autosave_note(note_id, content_json, user_id), extract_plain_text(content_json), update_search_vector(note_id), search_notes(user_id, query)

```mermaid
sequenceDiagram
  participant U as Browser SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: PATCH /notes/id content_json, Bearer token
  A->>D: load session, resolve verified user
  A->>A: check note owner equals user
  A->>A: extract plain text from content
  A->>D: update note content and search_vector
  A-->>U: 200 saved at timestamp
  U->>A: GET /notes/search q=term, Bearer token
  A->>D: select where user_id=me and search_vector matches query
  A-->>U: 200 matching notes only
```

### Publish and revoke a public share link

An owner publishes a read-only share link with a unique token; unauthenticated visitors read the current saved content via a public endpoint. Revoking deactivates the token so it stops resolving; republishing issues a fresh token.

- **Components:** web, api, db
- **Modules:** share.router, share.service, notes.service
- **Key functions:** publish_share_link(note_id, user_id), revoke_share_link(note_id, user_id), get_public_note(share_token)

```mermaid
sequenceDiagram
  participant U as Owner SPA
  participant A as FastAPI
  participant D as PostgreSQL
  participant V as Visitor Browser
  U->>A: POST /notes/id/share Bearer token
  A->>D: deactivate old links, insert active link token
  A-->>U: 200 public url
  V->>A: GET /public/share/token
  A->>D: find active link, load note content
  A-->>V: 200 read-only note or 404 if revoked or deleted
  U->>A: DELETE /notes/id/share Bearer token
  A->>D: mark link revoked
  A-->>U: 204 link no longer resolves
```

### Export note to PDF or Markdown

An owner exports a note. The backend renders the stored rich-text JSON to HTML and produces a PDF preserving headings, bold, lists, checkboxes and links, or converts to Markdown.

- **Components:** web, api, db
- **Modules:** export.router, export.pdf, export.markdown, notes.service
- **Key functions:** render_note_html(note), export_pdf(note_id, user_id), export_markdown(note_id, user_id)

```mermaid
sequenceDiagram
  participant U as Owner SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: GET /notes/id/export?format=pdf Bearer token
  A->>D: load note, check owner
  A->>A: render content json to HTML
  A->>A: produce PDF or Markdown from HTML
  A-->>U: 200 file download
```

### GDPR data export and account deletion

A signed-in user exports all their profile, notes and tags as machine-readable JSON, or permanently deletes the account: notes, tags, share links and sessions are removed, all sessions end, and the email becomes reusable.

- **Components:** web, api, db
- **Modules:** account.router, account.service, auth.service
- **Key functions:** export_my_data(user_id), delete_account(user_id), revoke_all_sessions(user_id)

```mermaid
sequenceDiagram
  participant U as SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>A: GET /account/export Bearer token
  A->>D: select profile, notes, tags for user only
  A-->>U: 200 machine-readable JSON
  U->>A: DELETE /account confirm, Bearer token
  A->>D: delete notes, tags, share links, sessions, user
  A-->>U: 204 account and data removed
  Note over A,D: email address becomes reusable
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Host | React 19 static build on S3 + CloudFront | Static assets (Vite build) | CDN edge cache | dev |
| API Service | FastAPI 0.115 on ECS Fargate (or App Runner) behind ALB | Python 3.12 / Uvicorn | 1-2 tasks at dev, horizontal for thousands of users | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single instance at dev, storage autoscaling | dev |
| Email Provider | SendGrid transactional email | SaaS API | Managed by provider | dev |

| Source | Target | Protocol |
|---|---|---|
| Web SPA Host | API Service | HTTPS |
| API Service | Database | PostgreSQL/TLS |
| API Service | Email Provider | HTTPS |

```mermaid
graph LR
  n_Web_SPA_Host["Web SPA Host<br/>React 19 static build on S3 + CloudFront"]
  n_API_Service["API Service<br/>FastAPI 0.115 on ECS Fargate (or App Runner) behind ALB"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Email_Provider["Email Provider<br/>SendGrid transactional email"]
  n_Web_SPA_Host -->|"HTTPS"| n_API_Service
  n_API_Service -->|"PostgreSQL/TLS"| n_Database
  n_API_Service -->|"HTTPS"| n_Email_Provider
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->

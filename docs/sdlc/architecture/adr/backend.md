<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Approved stack. Covers accounts, email verification, note CRUD with auto-save, owner-scoped PostgreSQL full-text search, share links and server-side PDF/Markdown rendering with little ceremony. Its Python base makes PDF rendering and GDPR export jobs straightforward.

## Consequences

Session, email-token and authorization logic are hand-rolled rather than framework-provided, which is acceptable at this lightweight scope and keeps the service small.
<!-- sdlc:auto:end adr -->
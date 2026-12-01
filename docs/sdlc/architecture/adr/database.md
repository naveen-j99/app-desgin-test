<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL 8
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Approved stack. Stores users, notes (rich-text JSONB plus extracted text), tags and share links with clear ownership, and its built-in full-text search (tsvector/GIN) delivers owner-scoped note search with no second search system.

## Consequences

Built-in full-text search lacks typo tolerance and relevance tuning of a dedicated engine, which is acceptable for a flat personal note list at modest scale.
<!-- sdlc:auto:end adr -->
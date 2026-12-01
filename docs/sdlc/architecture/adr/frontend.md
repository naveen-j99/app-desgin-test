<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue 3
- Svelte

## Decision Outcome

Chosen option: React 19, because Approved stack. Built as a Vite SPA served from its own origin; it hosts the rich-text editor with auto-save, flat list, search, tagging and share/export UI, and reads the API base URL from VITE_API_BASE_URL. The opaque session token is stored client-side and sent as Authorization: Bearer on every request.

## Consequences

A separate SPA origin means no shared-cookie session with the API, which is exactly why token-based auth is used; it also requires CORS configuration on the API.
<!-- sdlc:auto:end adr -->
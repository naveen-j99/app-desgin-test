# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Core account foundation: registration, email verification, sign-in/out

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Register with email and password | 8 | backend-agent | — |
| ↳ US-001-T1 | Task | Add users and email_tokens schema and migration | — | backend-agent | — |
| ↳ US-001-T2 | Task | Implement POST /auth/register endpoint | — | backend-agent | — |
| ↳ US-001-T3 | Task | Integrate SendGrid to send verification email | — | integration-agent | — |
| ↳ US-001-T4 | Task | Build sign-up form with consent checkbox | — | frontend-agent | — |
| US-002 | Story | Verify email address | 5 | backend-agent | US-001 |
| US-003 | Story | Sign in and sign out | 5 | backend-agent | US-001, US-002 |
| US-019 | Story | Use the product free of charge | 1 | qa-agent | — |

## Sprint 2: Sprint 2

Complete auth lifecycle (reset, export, deletion) and enable note creation

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-004 | Story | Reset a forgotten password | 5 | backend-agent | US-001, US-003 |
| US-005 | Story | Export my own data | 5 | backend-agent | US-001, US-003 |
| US-006 | Story | Delete my account and data | 5 | backend-agent | US-003 |
| US-007 | Story | Create a private note | 3 | backend-agent | US-003 |

## Sprint 3: Sprint 3

Rich-text editing, auto-save, edit and delete of notes

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-008 | Story | Format note content as rich text | 8 | frontend-agent | US-007 |
| ↳ US-008-T1 | Task | Integrate rich-text editor with headings, bold and lists | — | frontend-agent | — |
| ↳ US-008-T2 | Task | Implement checkbox list items and link insertion | — | frontend-agent | — |
| ↳ US-008-T3 | Task | Wire editor content to PATCH /notes/{id} | — | frontend-agent | — |
| ↳ US-008-T4 | Task | Add editor formatting test suite | — | qa-agent | — |
| US-009 | Story | Auto-save while editing | 5 | frontend-agent | US-007 |
| US-010 | Story | Edit an existing note | 3 | frontend-agent | US-007 |
| US-011 | Story | Delete a note | 3 | backend-agent | US-007 |

## Sprint 4: Sprint 4

Note organisation: flat list, search, tags, responsive layout

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-012 | Story | Browse my notes in a flat list | 3 | frontend-agent | US-007 |
| US-013 | Story | Search my notes by full text | 5 | backend-agent | US-012 |
| US-014 | Story | Create and apply tags to notes | 5 | backend-agent | US-007 |
| US-018 | Story | Use the app on desktop and mobile browsers | 5 | frontend-agent | US-008 |

## Sprint 5: Sprint 5

Sharing, export, free-to-use confirmation and documentation

Capacity: 20 points · Committed: 17

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-015 | Story | Publish a read-only public share link | 5 | backend-agent | US-007 |
| US-016 | Story | Revoke a public share link | 2 | backend-agent | US-015 |
| US-017 | Story | Export a note to PDF or Markdown | 8 | backend-agent | US-008 |
| ↳ US-017-T1 | Task | Implement Markdown export generation | — | backend-agent | — |
| ↳ US-017-T2 | Task | Implement PDF export generation | — | backend-agent | — |
| ↳ US-017-T3 | Task | Add GET /notes/{id}/export endpoint | — | backend-agent | — |
| ↳ US-017-T4 | Task | Add export fidelity test suite | — | qa-agent | — |
| US-020 | Story | Read basic product documentation | 2 | frontend-agent | US-007 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->

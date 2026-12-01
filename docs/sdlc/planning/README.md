# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Public self-service registration with email/password and email verification, sign-in, password reset, session security, and the GDPR-aligned privacy baseline (consent, data export, account/data deletion).

Email-and-password only; no single sign-on at launch. Transactional email (verification, password reset) is sent via a standard provider such as SendGrid, which requires an API key configured as a placeholder such as <sendgrid-api-key>.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006

### EPIC-002 · approved · source: planning:EPIC-002

Core note actions: create, edit, auto-save and delete, with rich-text formatting (headings, bold, lists, checkboxes, links) on notes private to the owning account.

Image and file attachments inside notes are out of scope at launch.

**Related:** US-007, US-008, US-009, US-010, US-011

### EPIC-003 · approved · source: planning:EPIC-003

Notes live in a flat list with no folder hierarchy; users navigate via full-text search across their own notes and group them with self-created tags/labels.

**Related:** US-012, US-013, US-014

### EPIC-004 · approved · source: planning:EPIC-004

Owners can publish a read-only public share link to an individual note, revocable at any time, with no collaborative editing, and can export notes to PDF or Markdown.

**Related:** US-015, US-016, US-017

### EPIC-005 · approved · source: planning:EPIC-005

Delivered as a responsive web application usable on desktop and mobile browsers with no native app; free to use with no payment or subscription at launch; basic product documentation provided.

No special performance constraints beyond modest scale (thousands of users).

**Related:** US-018, US-019, US-020
<!-- sdlc:auto:end narrative -->

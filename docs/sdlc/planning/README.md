# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Covers public self-service registration, email verification, sign-in/out, password reset, and the GDPR-aligned privacy baseline (consent, data export, account/data deletion).

Email-and-password only at launch, no SSO. Transactional email (verification, reset) sent via a provider such as SendGrid, requiring an API key configured as a placeholder such as <sendgrid-api-key>. Story keys: US-001 through US-006.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006

### EPIC-002 · approved · source: planning:EPIC-002

Core note lifecycle actions -- create, edit, auto-save, delete -- with rich-text formatting (headings, bold, lists, checkboxes, links). Notes are private to the owning account.

Image and file attachments inside notes are explicitly out of scope at launch. Story keys: US-007 through US-011.

**Related:** US-007, US-008, US-009, US-010, US-011

### EPIC-003 · approved · source: planning:EPIC-003

Notes are organised in a flat list with no folder hierarchy; users navigate via full-text search and self-created tags/labels.

Story keys: US-012, US-013, US-014.

**Related:** US-012, US-013, US-014

### EPIC-004 · approved · source: planning:EPIC-004

Owners can publish a revocable, read-only public share link for an individual note and export notes to PDF or Markdown, with no collaborative editing.

Story keys: US-015, US-016, US-017.

**Related:** US-015, US-016, US-017

### EPIC-005 · approved · source: planning:EPIC-005

Delivery as a responsive web app usable on desktop and mobile browsers (no native app), free to use at launch with no payment/subscription, plus basic product documentation.

No special performance constraints beyond modest scale (thousands of users). Story keys: US-018, US-019, US-020.

**Related:** US-018, US-019, US-020

### SPRINT-1 · approved · source: planning:plan v1:Sprint 1

First sprint builds the core account foundation: registration, email verification, and sign-in/sign-out.

Goal: 'Core account foundation: registration, email verification, sign-in/out'. Capacity: 20 points. Story mapping (US-001, US-002, US-003) inferred from the goal text matching those stories' titles; not an explicit sprint assignment in the input.

**Related:** US-001, US-002, US-003

### SPRINT-2 · approved · source: planning:plan v1:Sprint 2

Second sprint completes the auth lifecycle (password reset, data export, account deletion) and starts note creation.

Goal: 'Complete auth lifecycle (reset, export, deletion) and enable note creation'. Capacity: 20 points. Story mapping (US-004, US-005, US-006, US-007) inferred from the goal text; not an explicit sprint assignment in the input.

**Related:** US-004, US-005, US-006, US-007

### SPRINT-3 · approved · source: planning:plan v1:Sprint 3

Third sprint delivers rich-text editing, auto-save, and edit/delete of notes.

Goal: 'Rich-text editing, auto-save, edit and delete of notes'. Capacity: 20 points. Story mapping (US-008, US-009, US-010, US-011) inferred from the goal text; not an explicit sprint assignment in the input.

**Related:** US-008, US-009, US-010, US-011

### SPRINT-4 · approved · source: planning:plan v1:Sprint 4

Fourth sprint covers note organisation (flat list, search, tags) and the responsive layout.

Goal: 'Note organisation: flat list, search, tags, responsive layout'. Capacity: 20 points. Story mapping (US-012, US-013, US-014, US-018) inferred from the goal text; not an explicit sprint assignment in the input.

**Related:** US-012, US-013, US-014, US-018

### SPRINT-5 · approved · source: planning:plan v1:Sprint 5

Fifth sprint delivers sharing, export, confirms free-to-use status, and produces documentation.

Goal: 'Sharing, export, free-to-use confirmation and documentation'. Capacity: 20 points. Story mapping (US-015, US-016, US-017, US-019, US-020) inferred from the goal text; not an explicit sprint assignment in the input.

**Related:** US-015, US-016, US-017, US-019, US-020
<!-- sdlc:auto:end narrative -->

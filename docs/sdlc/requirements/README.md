# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Technology stack approved by the product owner for this project; design and build against exactly these choices.

- Backend: FastAPI 0.115 -- covers accounts with email verification, private notes with search/tags, share-link management, and PDF/Markdown export with little ceremony; Python base simplifies server-side PDF rendering and GDPR export jobs.
- Cloud: AWS -- supports a global audience, GDPR-aligned regional hosting, transactional email, managed PostgreSQL, and easy scaling from thousands of users without over-building for a free, modest-scale launch.
- Database: PostgreSQL 16 -- stores users, notes, tags and share links with clear ownership rules; built-in full-text search delivers the search/tag features without a second search system.
- Frontend: React 19 -- handles the live, interactive rich-text editing experience (headings, bold, lists, checkboxes, links) and auto-save, has mature rich-text editor components available, and renders cleanly on desktop and mobile browsers.

### REQ-SERVICES · approved · source: requirements:services

One external service is approved for runtime use: SendGrid for transactional email, needed for account verification and password reset.

- Email: SendGrid (SaaS), env var SENDGRID_API_KEY -- required because account sign-up needs reliable email verification and password reset delivery to strangers' inboxes; this is the provider the plan already assumed.
- API keys needed by the app: SENDGRID_API_KEY.

### REQ-SCOPE · approved · source: requirements:scope

Defines what is in scope (lightweight delivery) and explicitly out of scope for launch.

In scope: account registration and sign-in with email and password (no SSO); create, edit, delete private notes; rich-text formatting (headings, bold, lists, checkboxes, links); automatic saving while editing; flat list of the user's own notes; full-text search across the user's notes; user-created tags/labels; responsive layout for desktop and mobile; notes private to the owning account; basic product documentation; free to use with no payment or subscription.
Out of scope -- do not design or build: image and file attachments within notes; real-time multi-user collaborative editing of notes.
Delivery scope: lightweight. Requirements version: 1.

### REQ-FEAT-SIGNIN-ACCOUNTS · approved · source: requirements:feature:sign-in-accounts

Functional requirements covering account registration, verification, sign-in/out, password reset, data export and account deletion.

- Register with email and password: visitor creates an account with a valid, unused email and a password meeting stated rules; account starts unverified, verification email sent; duplicate emails rejected with no duplicate account; explicit consent to privacy terms required before account creation.
- Verify email address: user confirms email via a verification link, marking the account verified so they can sign in and use note features; until verified, user is prompted to verify before using note features.
- Sign in and sign out: verified user signs in with email/password and is taken to their notes list; can sign out to end session immediately; incorrect details refused with a generic message.
- Reset a forgotten password: user requests reset by email, receives a time-limited link; opening a valid link lets them set a new password meeting the rules.
- Export my own data: signed-in user requests an export from account settings and receives a machine-readable file with their profile, notes and tags, containing only their own data.
- Delete my account and data: signed-in user can permanently delete their account after confirming, removing account, notes, tags and any active share links with no recovery; the email address can be reused afterward for a new registration.

### REQ-FEAT-WRITING-NOTES · approved · source: requirements:feature:writing-notes

Functional requirements for creating, formatting, auto-saving, editing and deleting private notes.

- Create a private note: signed-in user creates a new, empty note, owned by them, opened in the editor.
- Format note content as rich text: user applies headings, bold, bulleted/numbered lists, checkbox items and links; formatting renders in the note; checkbox states are saved and shown again on reopen; no image or file attachments offered.
- Auto-save while editing: changes save automatically as the user pauses typing; most recent saved content shown on reopen.
- Edit an existing note: user opens a note they own from their list, sees current content in editable form; changes replace the previous version on auto-save.
- Delete a note: user deletes a note they own after confirming; it is removed from their list and no longer accessible, including through any share link it had.

### REQ-FEAT-FINDING-NOTES · approved · source: requirements:feature:finding-notes

Functional requirements for browsing, searching and tagging the user's own notes.

- Browse my notes in a flat list: signed-in user sees all of their own notes in a single flat list with no folder hierarchy; empty state invites them to create a first note when they have none.
- Search my notes by full text: user enters a search term to filter notes whose title or content matches; clear no-results message when nothing matches; other users' notes never appear in results.
- Create and apply tags to notes: user creates own tags and applies new or existing tags to notes, filters notes by a tag, and removes a tag from a note while other notes keep it.

### REQ-FEAT-SHARING-EXPORT · approved · source: requirements:feature:sharing-export

Functional requirements for publishing/revoking read-only share links and exporting notes to PDF or Markdown.

- Publish a read-only share link: note owner publishes a unique public link opening a read-only view of a single note for anyone, with no editing and no access to the owner's other notes; public view reflects the owner's latest saved content.
- Revoke a share link: owner revokes an active share link so it no longer shows the note; publishing a new link issues a fresh unique link while the old one stays invalid.
- Export a note to PDF or Markdown: owner exports a note to PDF or Markdown, preserving headings, bold, lists, checkboxes and links so it can be used outside the app.

### REQ-FEAT-HELP-ACCESS · approved · source: requirements:feature:help-access

Functional requirements for free access to all launch features and for basic product documentation.

- Use the product free of charge: all launch features (notes, search, tags, sharing, export) usable without any payment, subscription or billing step.
- Read basic product documentation: documentation explains main features and account actions, covering registration and verification, creating and formatting notes, search and tags, sharing, export, and account deletion and data export.

### NFR-001 · approved · source: requirements:NFR-001

Security: passwords must be stored only as salted hashes.

User passwords are stored only as a salted hash and are never kept or written to logs in plain text, both when an account is created and when a password is reset.

### NFR-002 · approved · source: requirements:NFR-002

Security: sessions must expire on inactivity and end fully on sign-out, password reset, or account deletion.

A signed-in session ends immediately when the user signs out, expires after the configured period of inactivity, and all of a user's sessions are ended when their password is reset or their account is deleted, requiring re-authentication.

### NFR-003 · approved · source: requirements:NFR-003

Security: verification and password-reset links must be time-limited and single-use.

Email verification and password-reset links are time-limited and stop working once expired or already used; the user can request a new one.

### NFR-004 · approved · source: requirements:NFR-004

Privacy: notes and tags must be visible only to their owning account.

Each note and tag is visible only to the account that owns it; no other signed-in user can open another person's note, and search and data export only ever return the requesting user's own content.

### NFR-005 · approved · source: requirements:NFR-005

Privacy: the system must not disclose whether an account exists.

Sign-in failures show a generic message that does not reveal which field was wrong, and a password-reset request shows the same confirmation whether or not the email address has an account.

### NFR-006 · approved · source: requirements:NFR-006

Compliance: GDPR-aligned privacy baseline covering consent, data export and account deletion.

GDPR: data subject rights and consent. The product follows a GDPR-aligned privacy baseline: explicit consent to privacy terms is required before an account is created, users can export their own profile, notes and tags in machine-readable form, and account deletion permanently removes the account and all its data with no recovery. (Note for human confirmation, not legal advice.)

### NFR-007 · approved · source: requirements:NFR-007

Usability: auto-save must give clear visible feedback, including failures.

While a note is being edited, changes save automatically and the app shows a visible indicator confirming the note is saved, and clearly tells the user when a save has failed so they can retry.

### NFR-008 · approved · source: requirements:NFR-008

Compatibility: must be a responsive web app usable on desktop and mobile browsers, no native app.

The app adapts to screen size, keeping layout, navigation, editing, search and sharing usable on both desktop and mobile browsers with no native app.

### NFR-009 · approved · source: requirements:NFR-009

Scalability: built for modest scale (thousands of users), no special performance constraints beyond that.

The system is built for a modest scale of thousands of users at launch, with no special performance constraints beyond this. Target: thousands of users.

### NFR-010 · approved · source: requirements:NFR-010

Availability: transactional email must reliably reach recipients via the approved provider.

Account verification and password-reset emails are sent as transactional email through the approved provider (SendGrid) so they reliably reach recipients' inboxes.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-01

**Capabilities in scope:** Account registration and sign-in with email and password, Create, edit and delete private notes, Rich-text formatting (headings, bold, lists, checkboxes, links), Automatic saving while editing a note, Flat list of the user's own notes, Full-text search across the user's notes, User-created tags and labels for grouping notes, Responsive layout for desktop and mobile browsers, Notes kept private to the owning account, Basic product documentation, Email-and-password sign-in only, no single sign-on, Free to use, with no payment or subscription, No image or file attachments inside notes

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The backend here is straightforward: accounts with email verification, private notes with search and tags, share-link management, and export to PDF/Markdown. FastAPI covers all of this with little ceremony, is quick to build and change given you have no fixed deadline but want to move efficiently, and comfortably handles thousands of users. Its Python base also makes server-side PDF rendering and GDPR export jobs easy to add. |
| cloud | AWS | A global audience, a GDPR-aligned privacy baseline, and transactional email all point to a provider with mature regional hosting and managed building blocks. AWS gives you managed PostgreSQL, easy scaling from thousands of users upward, and the ability to host in a region that supports your GDPR commitments — without over-building for a free, modest-scale launch. |
| database | PostgreSQL | Everything you described maps to structured records — users, notes, tags, and share links — with clear ownership rules keeping each person's notes private. PostgreSQL stores all of that reliably and, importantly, has strong built-in full-text search, which is exactly how users navigate their flat note list. That lets you deliver the search and tag features without running a second search system at your scale. |
| frontend | React | Your notepad is a responsive web app whose whole value is in the editing experience — rich text with headings, bold, lists, checkboxes and links, plus auto-save as the user types. React handles this kind of live, interactive editing well and has the widest choice of mature rich-text editor components to build on, so you don't write the editor from scratch. It also renders cleanly on both desktop and mobile browsers, which is your only target. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Account Registration, Sign-In and Privacy

Public self-service registration with email/password and email verification, sign-in, password reset, session security, and the GDPR-aligned privacy baseline (consent on sign-up, export of own data, account and data deletion). Email-and-password only; no single sign-on at launch. Transactional email (verification, password reset) is sent via a standard provider such as SendGrid, which requires an API key configured as a placeholder such as <sendgrid-api-key>.

### US-001: Register with email and password

**Priority:** critical

> As a new visitor, I want to create an account with my email address and a password, so that I can start keeping my own private notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the sign-up page | I enter a valid, unused email address and a password that meets the stated rules and submit | my account is created in an unverified state and a verification email is sent to that address |
| AC-002 | I am on the sign-up page | I enter an email address that already has an account | I am told the email cannot be used and no duplicate account is created |
| AC-003 | the sign-up form | it is displayed | I must give explicit consent to the privacy terms before the account can be created, in line with the GDPR-aligned baseline |
| AC-004 | my account has just been created | the password is persisted | it is stored only as a salted hash and never stored or logged in plain text |

### US-002: Verify email address

**Priority:** critical

> As a newly registered user, I want to confirm my email address via a link sent to me, so that my account becomes active and trusted.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I received a verification email | I open the verification link while it is still valid | my account is marked verified and I can sign in and use the app |
| AC-006 | a verification link | it has expired or has already been used | I am told it is no longer valid and offered the option to request a new one |
| AC-007 | I have not yet verified my email | I try to use note features | I am prompted to complete verification first |

### US-003: Sign in and sign out

**Priority:** critical

> As a registered user, I want to sign in with my email and password and sign out again, so that only I can reach my private notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I am a verified user on the sign-in page | I enter my correct email and password | I am signed in and taken to my notes list |
| AC-009 | I am on the sign-in page | I enter an incorrect email or password | I am refused access with a generic message that does not reveal which field was wrong |
| AC-010 | I am signed in | I choose to sign out | my session ends immediately and I must sign in again to reach my notes |
| AC-011 | I have been inactive beyond the configured session lifetime | I next make a request | my session has expired and I am asked to sign in again |

### US-004: Reset a forgotten password

**Priority:** high

> As a user who forgot my password, I want to request a password reset by email, so that I can regain access to my account.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I am on the password reset request page | I submit an email address that has an account | a password reset email with a time-limited link is sent to that address |
| AC-013 | I submit an email address that has no account | the request is processed | I see the same confirmation message so account existence is not disclosed |
| AC-014 | I open a valid reset link | I set a new password that meets the rules | my password is updated as a salted hash and any existing sessions are ended so I must sign in again |

### US-005: Export my own data

**Priority:** medium

> As a registered user, I want to download a copy of my account data and notes, so that I can exercise my GDPR data-portability rights.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I am signed in and on my account settings | I request an export of my data | I receive a machine-readable export containing my profile details, notes and tags |
| AC-016 | I request a data export | the export is produced | it includes only data belonging to my own account and no other user's data |

### US-006: Delete my account and data

**Priority:** high

> As a registered user, I want to permanently delete my account and all my notes, so that I can remove my personal data in line with GDPR.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am signed in and on my account settings | I request account deletion and confirm the action | my account, notes, tags and any active share links are permanently removed and cannot be recovered |
| AC-018 | my account has been deleted | someone opens a share link that previously pointed to one of my notes | the link no longer resolves to any content |
| AC-019 | my account has just been deleted | the deletion completes | all my sessions are ended and the email address may be reused for a new registration |

## EPIC-002: Note Creation, Rich-Text Editing and Auto-Save

Core note actions: create, edit, auto-save and delete. Notes support rich-text formatting (headings, bold, lists, checkboxes and links). Notes are private to the owning account. Image and file attachments inside notes are out of scope at launch.

### US-007: Create a private note

**Priority:** critical

> As a signed-in user, I want to create a new note, so that I can capture my thoughts.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I am signed in and viewing my notes | I choose to create a new note | an empty note is created, owned by me, and opened in the editor |
| AC-021 | a note I have created | any other signed-in user tries to open it | they are denied access because notes are private to the owning account |

### US-008: Format note content as rich text

**Priority:** high

> As a signed-in user, I want to apply headings, bold, lists, checkboxes and links in my note, so that I can structure my content clearly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | I am editing a note | I apply a heading, bold, a bulleted or numbered list, a checkbox item, or a link to selected text | the formatting is applied and rendered in the note |
| AC-023 | a note containing a checkbox list | I tick or untick a checkbox | the checked state is saved with the note and shown again when I reopen it |
| AC-024 | I am editing a note | I look for a way to attach an image or file | no attachment option is offered, because attachments are out of scope at launch |

### US-009: Auto-save while editing

**Priority:** critical

> As a signed-in user, I want my changes to be saved automatically as I type, so that I never lose work and do not have to press save.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | I am editing a note | I pause after making changes | the changes are saved automatically and a visible indicator confirms the note is saved |
| AC-026 | I have made edits that have just been auto-saved | I close and reopen the note | my most recent saved content is shown |
| AC-027 | a save cannot be completed | the auto-save fails | I am clearly told the note is not saved so I can retry |

### US-010: Edit an existing note

**Priority:** high

> As a signed-in user, I want to open and change a note I created earlier, so that I can keep it up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I own an existing note | I open it from my notes list | its current content is shown in an editable form |
| AC-029 | I am editing an existing note | I change its content | the updated content replaces the previous version on auto-save |

### US-011: Delete a note

**Priority:** high

> As a signed-in user, I want to delete a note I no longer need, so that my list stays relevant.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | I own a note | I choose to delete it and confirm | the note is removed from my list and is no longer accessible |
| AC-031 | a deleted note that had a public share link | someone opens that link | the link no longer shows any content |

## EPIC-003: Organising and Finding Notes

Notes live in a flat list (no folder hierarchy). Users navigate via full-text search across their own notes and group them with self-created tags/labels.

### US-012: Browse my notes in a flat list

**Priority:** high

> As a signed-in user, I want to see all my notes in a single list, so that I can find and open them easily.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I am signed in and have created notes | I open my notes area | I see a flat list of only my own notes with no folder hierarchy |
| AC-033 | I have no notes yet | I open my notes area | I see an empty state inviting me to create my first note |

### US-013: Search my notes by full text

**Priority:** high

> As a signed-in user, I want to search across the text of all my notes, so that I can quickly locate a specific note.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | I have several notes | I enter a search term | the list is filtered to my notes whose content or title matches the term |
| AC-035 | a search term that matches nothing | I run the search | I am shown a clear no-results message |
| AC-036 | another user has notes containing my search term | I run the search | their notes never appear in my results |

### US-014: Create and apply tags to notes

**Priority:** medium

> As a signed-in user, I want to create my own tags and apply them to notes, so that I can group related notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-037 | I am viewing or editing a note | I add a new or existing tag to it | the tag is associated with that note and is available to apply to other notes |
| AC-038 | I have tagged several notes | I filter by a tag | only my notes carrying that tag are shown |
| AC-039 | a tag I created | I remove it from a note | the note no longer carries that tag while other notes keep it |

## EPIC-004: Sharing and Exporting Notes

Owners can publish a read-only public share link to an individual note, revocable at any time, with no collaborative editing. Owners can export notes to PDF or Markdown.

### US-015: Publish a read-only public share link

**Priority:** medium

> As a note owner, I want to create a public link that lets anyone view a single note, so that I can share it without giving edit access.

| ID | Given | When | Then |
|---|---|---|---|
| AC-040 | I own a note | I choose to publish a public share link for it | a unique link is generated that opens a read-only view of that note |
| AC-041 | a published share link | an unauthenticated visitor opens it | they see the note content in read-only form with no ability to edit, and no access to my other notes |
| AC-042 | a note shown through a share link | the owner later edits the note | the public view reflects the current saved content |

### US-016: Revoke a public share link

**Priority:** medium

> As a note owner, I want to revoke a share link I previously created, so that I can stop sharing a note at any time.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | a note with an active public share link | I revoke the link | opening the link afterwards no longer shows the note |
| AC-044 | I have revoked a link | I publish a new share link for the same note | a new unique link is issued and the old one remains invalid |

### US-017: Export a note to PDF or Markdown

**Priority:** medium

> As a note owner, I want to export a note to PDF or Markdown, so that I can keep or use it outside the app.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | I own a note | I export it to PDF | I receive a PDF that preserves the note's headings, bold, lists, checkboxes and links |
| AC-046 | I own a note | I export it to Markdown | I receive a Markdown file representing the note's structure and formatting |

## EPIC-005: Responsive Web Experience and Documentation

Delivered as a responsive web application usable on desktop and mobile browsers; no native app. The product is free to use with no payment or subscription at launch. Basic product documentation is provided. No special performance constraints beyond modest scale (thousands of users).

### US-018: Use the app on desktop and mobile browsers

**Priority:** high

> As a user, I want the app to adapt to my screen size, so that I can use it on a phone or a computer.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | I open the app on a desktop browser | the pages render | layout, navigation, editing, search and sharing are usable at desktop widths |
| AC-048 | I open the app on a mobile browser | the pages render | the layout adapts to the smaller screen and the same core actions remain usable without a native app |

### US-019: Use the product free of charge

**Priority:** medium

> As a user, I want to use all launch features without paying, so that there is no barrier to getting started.

| ID | Given | When | Then |
|---|---|---|---|
| AC-049 | I am using the app at launch | I register and use notes, search, tags, sharing and export | no payment, subscription or billing step is required at any point |

### US-020: Read basic product documentation

**Priority:** low

> As a user, I want simple documentation explaining how to use the app, so that I can learn the main features and account actions.

| ID | Given | When | Then |
|---|---|---|---|
| AC-050 | I am looking for help | I open the product documentation | it explains registration and verification, creating and formatting notes, search and tags, sharing, export, and account deletion and data export |
<!-- sdlc:auto:end epics -->

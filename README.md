# Workday Student Companion

> A browser-native planning layer for Workday Student: see schedule conflicts, instructor context, and multi-degree progress without leaving the portal.

Workday Student Companion is a Chrome extension built on Manifest V3. It adds a floating weekly schedule, inline RateMyProfessors context, and a multi-degree planner to a university's Workday Student experience.

It is designed to work across `*.myworkday.com` tenants while keeping student planning data on the user's device.

## What it adds

| Feature | What it does |
|---|---|
| Live schedule calendar | Displays a draggable weekly calendar while browsing course sections and flags conflicts with saved courses. |
| Instructor context | Adds RateMyProfessors rating, difficulty, and would-take-again indicators, with comments and a correction flow for incorrect matches. |
| Multi-degree planning | Imports degree requirements from catalog URLs, tracks progress across degrees, identifies overlapping requirements, and suggests semester plans within prerequisites and credit caps. |

## Architecture

Workday does not expose a student-facing API for this use case. The extension therefore reads information already rendered or requested by the authenticated Workday session.

```mermaid
flowchart TD
    A[Workday Student page] --> B[MAIN-world fetch / XHR bridge]
    A --> C[Content-script DOM scrapers]
    B --> D[Extension message bridge]
    C --> D
    D --> E[Shared types and storage]
    E --> F[Calendar and conflict detection]
    E --> G[Instructor lookup]
    E --> H[Degree planner]
    G --> I[RateMyProfessors]
    H --> J[Anthropic API: catalog parsing]
```

- The MAIN-world script mirrors JSON responses used by Workday's own UI for schedule and academic-history data.
- Content-script scrapers provide fallback extraction and read course-search result rows.
- Selector definitions are isolated in `src/content/scrapers/selectors.default.json`, allowing tenant-specific overrides without rebuilding.
- A background message router centralizes extension storage writes.

## Privacy and data flow

- Schedule and planning data are stored in `chrome.storage.local`.
- Workday access is read-only; the extension does not submit registration changes.
- Outbound requests are limited to RateMyProfessors for instructor information and the Anthropic API for degree-catalog parsing.
- The Anthropic key is stored locally in Chrome storage. Use a key with a spending limit and do not share the browser profile.
- The extension reads data available to the user's existing authenticated browser session; it does not bypass Workday authentication.

## Tech stack

| Area | Technology |
|---|---|
| Extension platform | Chrome Extension Manifest V3 |
| Language / build | TypeScript, Vite, CRXJS |
| Content integration | MAIN-world bridge, content scripts, DOM scrapers |
| Local persistence | `chrome.storage.local` |
| Instructor data | RateMyProfessors |
| Degree requirement parsing | Anthropic API |
| Tests | Vitest |

## Build and install

### Requirements

- Node.js and npm
- Google Chrome
- Access to a Workday Student tenant

### Build

```bash
git clone https://github.com/eericzhuang/student-companion.git
cd student-companion
npm install
npm run build
```

### Load into Chrome

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Select **Load unpacked**.
4. Choose the generated `dist/` directory.

For development, run `npm run dev` and load `dist/` (CRXJS provides HMR).

## First-time setup

Open the extension's **Options** page (right-click the extension icon → **Options**) or use the settings control in the planner.

1. **School:** select the campus used to scope RateMyProfessors lookups.
2. **Anthropic API key:** configure the key used for degree-catalog parsing. It is stored on-device.
3. **Future terms:** define terms and credit caps for semester planning.

## Tests and manual verification

Run the automated tests:

```bash
npm test
```

The test suite covers time parsing, fuzzy matching, planner logic, and scrapers.

For an end-to-end check in a supported Workday tenant:

1. Open Academic History and the saved schedule so the extension can capture the relevant data.
2. Open Find Course Sections and confirm the floating calendar reflects saved courses.
3. Add a course and verify the calendar updates; inspect a conflicting result for its conflict indicator.
4. Open instructor details and verify rating/comment display and the correction flow.
5. Import two degree catalog URLs, review a parsed requirement, and inspect Progress, Overlap, and Semester Board views.

Tenant-specific page differences can be handled through **Options → Advanced** selector overrides.

## Repository layout

```text
src/
  shared/      types, storage wrappers, time/meeting parsing, fuzzy matching
  background/  message router, RMP client, Claude client
  page/        MAIN-world fetch/XHR interceptor
  content/     bridge, page detection, scrapers, injected UI
  options/     settings page
  planner/     degree import, review editor, progress, overlap, semester board
test/          Vitest suites
```

## Design focus

The extension is intentionally additive: it augments the existing Workday workflow instead of replacing it. The core engineering challenge is reconciling data from page-level network responses and DOM fallbacks across tenant-specific interfaces, then presenting useful planning context without writing back to the student system.

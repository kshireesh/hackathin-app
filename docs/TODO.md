# Implementation TODO

AI Coding Hackathon Project Board

Source of truth: [docs/requirements.md](./requirements.md)

Work top to bottom. Finish one checkbox before starting the next. Each step should leave the app runnable.

Out of scope for this list: auth, chat, admin tools, edit/delete projects, search/filters, team-size caps, and a shared backend.

---

## 1. Project initialization and Hello World

- [ ] Create a Vite + React + TypeScript app in the repo root
- [ ] Confirm `npm install` and `npm run dev` start without errors
- [ ] Replace the default Vite screen with a single page that shows **Hello World** and the app name
- [ ] Add a `.gitignore` that excludes `node_modules`, `dist`, and local env files
- [ ] Add a short `README.md` with: what the app is, how to install, how to run locally
- [ ] Security: do not commit secrets, API keys, or `.env` files; keep dependencies to the Vite/React starter set
- [ ] Docs: note in `README.md` that v1 has no backend and no login

## 2. First deploy (after Hello World)

- [ ] Run `npm run build` and confirm a static `dist` folder is produced
- [ ] Preview the production build locally (`npm run preview`)
- [ ] Deploy the Hello World static build to a simple host (GitHub Pages, Netlify, Vercel, or similar)
- [ ] Open the deployed URL and confirm Hello World is visible
- [ ] Security: deploy only the static build output; do not upload source maps with secrets (there should be none)
- [ ] Docs: add the live URL and deploy steps to `README.md`

## 3. CI/CD setup (early)

- [ ] Add a CI workflow that runs on push and pull request: install, typecheck, lint, and production build
- [ ] Make the workflow fail if install, typecheck, lint, or build fails
- [ ] Confirm the workflow passes on the Hello World commit
- [ ] Optional: add a deploy job that publishes the static build after CI succeeds on the main branch
- [ ] Security: pin action versions; grant the workflow the minimum permissions it needs; do not print env vars in logs
- [ ] Docs: add a CI badge or a one-line “CI runs on every push” note to `README.md`

## 4. Basic UI with mocked data

No real join/leave/propose logic yet. Hard-code sample data and click-through screens.

- [ ] Add a simple layout: header with app name, main content area
- [ ] Add a name-entry screen with a name field and a Continue button (button can always continue for now)
- [ ] Add a mocked project list: 3 sample projects with title, short description, and participant count
- [ ] Render each mocked project as a card on a board
- [ ] Add a mocked project detail view: full description, participant count, and participant names
- [ ] Add a way to open a card and return to the board
- [ ] Add a mocked “current project” indicator in the header
- [ ] Add a mocked Propose Project form with title and description fields (submit can be a no-op)
- [ ] Add placeholder Join, Leave, and Switch buttons on the detail view (no-ops)
- [ ] Security: render all mocked text as React text nodes; do not use `dangerouslySetInnerHTML`
- [ ] Docs: list the screens and mocked sample projects in `README.md`

## 5. Real functionality, piece by piece

Replace mocks with real client-side state. Keep each slice small.

### 5.1 Types and sample data

- [ ] Add TypeScript types for `Participant`, `Project`, and app state
- [ ] Move the 3 sample projects into a seed-data module
- [ ] Render the board from that module instead of inline JSX literals
- [ ] Security: keep seed data free of HTML; treat titles, descriptions, and names as plain text
- [ ] Docs: describe the `Project` and `Participant` fields in `README.md` or a short `docs/data-model.md`

### 5.2 Name entry

- [ ] Store the entered display name in React state
- [ ] Block Continue when the name is empty or only whitespace; show a short error
- [ ] Trim the name before saving
- [ ] After a valid name, show the project board
- [ ] Allow duplicate display names; do not try to detect “the same person”
- [ ] Security: cap name length (for example 40 characters); reject only empty/whitespace, do not execute name as HTML or code
- [ ] Docs: document the name-entry rule in `README.md`

### 5.3 Browse and view details

- [ ] Show participant count on each card from the project’s participant list length
- [ ] Open a project by id and show full description, count, and names
- [ ] Handle an unknown project id with a simple “Project not found” message and a back link
- [ ] Security: look up projects by id from app state only; ignore unexpected ids
- [ ] Docs: add the browse and detail flow to `README.md`

### 5.4 Join one project

- [ ] Add a current-participant id for this browser session
- [ ] Let an unassigned participant join a project
- [ ] Append that participant to the project’s list and show their name
- [ ] If the participant is already on a project, hide or disable Join on other projects
- [ ] Show the current project in the header after joining
- [ ] Security: a participant can only add **their own** session id/name, never an arbitrary other person
- [ ] Docs: document the one-project-at-a-time rule

### 5.5 Leave and switch

- [ ] Add Leave: remove the current participant from their project and mark them unassigned
- [ ] Add Switch: leave the current project and join the new one in one action
- [ ] Update counts and name lists on both affected projects
- [ ] After leaving, Join becomes available again
- [ ] Security: Leave/Switch may only change the current session’s membership
- [ ] Docs: document leave and switch in the user-flow section of `README.md`

### 5.6 Propose a project

- [ ] Wire the Propose form so submit creates a new project from title + description
- [ ] Reject empty/whitespace title or description and show field errors
- [ ] Trim title and description before saving
- [ ] Add the new project to the board
- [ ] Auto-join the proposer to the new project
- [ ] If the proposer was on another project, remove them from that project as part of propose
- [ ] Security: cap title and description length; store as plain text; generate ids in the app, do not trust free-typed ids
- [ ] Docs: document propose + auto-join, including the “leave previous project” behavior

### 5.7 Persist with localStorage

- [ ] Save name, session participant, projects, and memberships to `localStorage`
- [ ] Load that state on startup; if nothing is stored, use the seed projects
- [ ] Reload the page and confirm name, board, signups, and proposed projects remain
- [ ] If stored JSON is missing or invalid, fall back to seed data instead of crashing
- [ ] Security: parse `localStorage` defensively; validate shape before use; never `eval` stored data; do not store secrets (there are none)
- [ ] Docs: note that data is local to one browser and clearing site data resets the app

### 5.8 Empty, current, and edge states

- [ ] Show a clear empty-unassigned state after the user leaves a project
- [ ] Show “You are on this project” on the current project detail
- [ ] Prevent joining the same project twice
- [ ] Keep the board usable if a project has zero participants
- [ ] Security: keep all of these checks in app logic, not only in button visibility
- [ ] Docs: list the edge cases covered

## 6. Testing after core features

Add tests only after the flows above work in the browser.

- [ ] Add a unit-test runner (Vitest) and a first passing test
- [ ] Unit-test name validation: empty, whitespace, trimmed valid name
- [ ] Unit-test join: unassigned user can join; assigned user cannot join a second project
- [ ] Unit-test leave and switch: membership and counts update correctly
- [ ] Unit-test propose: creates a project, auto-joins, and leaves the previous project
- [ ] Unit-test `localStorage` load: valid data restores; invalid data falls back to seed
- [ ] Add a few component tests for name entry, board cards, and detail view
- [ ] Run the full test suite locally and in CI
- [ ] Security: tests should cover rejected empty input and invalid stored JSON
- [ ] Docs: add “how to run tests” to `README.md`

## 7. Accessibility, polish, and security pass

- [ ] Make name entry, cards, detail, and forms usable with keyboard only
- [ ] Associate labels with inputs; show errors in text, not color alone
- [ ] Check color contrast on cards, buttons, and error text
- [ ] Add a simple empty/error message style that matches the rest of the UI
- [ ] Confirm production build still works after tests and polish
- [ ] Redeploy the static build and click through: name → board → detail → join → switch → leave → propose → reload
- [ ] Security: re-check no `dangerouslySetInnerHTML`, input length caps, defensive `localStorage` parse, and no secrets in the repo or CI logs
- [ ] Docs: update `README.md` with the final v1 feature list, limitations (single-browser `localStorage`), and out-of-scope items

## 8. Done when

- [ ] A participant can enter a name and see sample project cards
- [ ] They can open details and see participant count and names
- [ ] They can join one project, switch, or leave
- [ ] They can propose a project and are auto-joined
- [ ] Reload keeps state in the same browser
- [ ] CI is green, tests pass, and the static app is deployed
- [ ] `README.md` explains run, test, deploy, and v1 limits

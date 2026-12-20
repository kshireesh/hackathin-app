# Project Requirements Document

AI Coding Hackathon Project Board

## Problem Statement

During a hackathon, participants often struggle to find interesting projects, see who is already working on what, and form teams quickly. Ideas live in chats, slides, or hallway conversations, so people waste time hunting for a team instead of building.

This app gives participants one place to browse coding projects, see who has joined, sign up for a single project, switch or leave, and propose new ideas for others to join.

## Target Users

**Primary users:** Hackathon participants who want to discover, join, or create coding projects.

Their needs:

- See available projects at a glance
- Understand what a project is about and who is already on it
- Join one project without a long signup process
- Change their mind by switching projects or leaving
- Propose a new idea and start a team around it

**Out of scope for this version:** organizers, judges, mentors, and admins. The app is built for participants only.

## Core Features

Features are listed in priority order.

1. **Enter a name to get started**  
   A participant types a display name and enters the app. No password, email, or account is required. Duplicate names are allowed; each browser session is treated as a separate participant.

2. **Browse available projects as cards**  
   After entering a name, the participant sees a board of project cards. Each card shows enough information to decide whether to open the project (title, short description, and participant count).

3. **View project details**  
   Opening a project shows the full description, the number of participants, and the names of people who have signed up.

4. **Sign up for one project at a time**  
   A participant can join a project if they are not already on one. After joining, their name appears on that project, and they cannot join a second project until they leave or switch.

5. **Switch projects or give up the current selection**  
   A participant on a project can leave it, which makes them unassigned. They can also switch directly to a different project; leaving the old project and joining the new one happens as one action.

6. **Propose a new project idea**  
   A participant can submit a new project with a title and description. The new project appears on the board, and the proposer automatically joins it. If they were already on another project, they leave that project as part of proposing.

7. **Start with sample projects**  
   The board is not empty on first load. A small set of sample projects is shown so participants can browse and join immediately.

## User Flows

### 1. First visit

1. The participant opens the app.
2. They see a name-entry screen.
3. They enter a non-empty name and continue.
4. They land on the project board with sample project cards.

If the name is empty or only whitespace, the app stays on the name-entry screen and asks for a name.

### 2. Browse and inspect

1. The participant scans project cards.
2. They open a card to view details.
3. They see the description, participant count, and participant names.
4. They can return to the board.

### 3. Join a project

1. An unassigned participant opens a project.
2. They choose to join.
3. Their name is added to that project’s participant list.
4. The card and detail view update to show the new count and name.
5. The app shows that this is their current project.

### 4. Switch or leave

1. A participant who is already on a project opens another project or uses a leave action.
2. If they switch, they leave the current project and join the new one.
3. If they give up the current selection, they become unassigned and can join later.
4. Participant lists and counts update on both affected projects.

### 5. Propose a project

1. The participant opens the propose-project form.
2. They enter a title and description.
3. They submit the form.
4. The new project appears on the board.
5. The proposer is automatically joined to it.
6. If they were on another project, they are removed from that project.

If the title or description is empty, the project is not created and the form asks for the missing information.

### 6. Return visit in the same browser

1. The participant reloads the app.
2. Their name, current project, proposed projects, and signup state are still present.

## Technical Constraints

- **Technology:** React, TypeScript, and Vite web app.
- **Persistence:** Browser `localStorage`. There is no backend, database, or shared server in this version. This is the simplest option that still supports the listed features for a single-browser demo.
- **Identity:** Display name stored in the current browser. No authentication.
- **Team size:** No maximum number of participants per project.
- **Discovery:** Browse project cards only. No search or filters in this version.
- **Deployment:** The app should be runnable locally with the Vite dev server. A static production build is enough; no special hosting is required for v1.
- **Limitations:**
  - Data is local to one browser. Two people on two computers will not see each other’s signups.
  - Reloading keeps data in that browser; clearing site data resets the app.
  - Duplicate display names are allowed and are not treated as the same person.
  - There is no live sync across tabs beyond whatever the browser already shares through `localStorage`.

## Success Metrics

The first version is successful if a participant can complete these tasks without help:

- Enter a name and reach the project board in one step.
- Browse sample projects as cards and open a project’s details.
- See both the participant count and the names of people on a project.
- Join a project, then see their name on that project.
- Switch to another project or leave and become unassigned.
- Propose a new project and land on it as a participant.
- Reload the page and still see their name, projects, and signups.

Qualitative check: a new participant can find a project to join, or propose one, without asking an organizer how team formation works.

## Out of Scope

This version does **not** include:

- Passwords, accounts, email login, or OAuth
- In-app chat or messaging
- An organizer or admin dashboard
- Editing or deleting a proposed project
- Live updates across different browsers or devices
- Search, filters, or sorting beyond the default card board
- Maximum team sizes
- Participant profiles, skills, or contact details
- A backend API or shared database
- Notifications, invitations, or approval flows for joining a team 

## Assumptions

These decisions were made to keep v1 small and demoable:

- Persistence uses `localStorage` because the stack has no backend and the brief asked for the simplest option that still supports the listed features.
- Sample projects are included so the board is useful on first load.
- Participant names are shown, not only a count, so teams can see who is already on a project.
- Proposing a project automatically joins the proposer to it.

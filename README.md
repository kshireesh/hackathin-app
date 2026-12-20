# AI Coding Hackathon Project Board

[![CI](https://github.com/kshireesh/hackathin-app/actions/workflows/ci.yml/badge.svg)](https://github.com/kshireesh/hackathin-app/actions/workflows/ci.yml)

A small web app for hackathon participants to browse coding projects, join one team at a time, and propose new ideas.

CI runs on every push and pull request. After CI succeeds on `main`, the static build is published to GitHub Pages.

This first version is a static React app. **v1 has no backend and no login.** Participants will enter a display name in the browser; there is no account, password, or shared server.

## Install

```bash
npm install
```

## Run locally

```bash
npm run dev
```

Then open the URL Vite prints (usually `http://localhost:5173`).

## Stack

- React
- TypeScript
- Vite

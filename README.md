# Dimitris Georgiadis — Portfolio

Personal portfolio for Dimitris Georgiadis, Front-End Developer. Built with React 19, Vite, and Tailwind CSS 4, and deployed on Vercel.

## Setup

```sh
npm install
```

## Scripts

```sh
npm run dev      # start the dev server at http://localhost:3000
npm run build    # build for production into dist/
npm run preview  # preview the production build
npm run lint     # run ESLint with auto-fix
```

## Agent docs

- [`AGENTS.md`](./AGENTS.md) — instructions for coding agents, including the request-to-skill map.
- `CLAUDE.md` — points Claude Code at `AGENTS.md`.
- `.agents/skills/` — project skills tracked in `skills-lock.json`. OpenCode discovers them natively and auto-invokes from each `description`; the `AGENTS.md` map routes common requests in any harness.

# AGENTS.md

Personal portfolio for Dimitris Georgiadis, Front-End Developer.

## Stack & commands

- React 19 + Vite + Tailwind CSS 4 + ESLint; deployed on Vercel (`dist/`)
- `npm run dev` (port 3000) · `npm run build` · `npm run preview` · `npm run lint` (ESLint `--fix`)
- Run lint and build before committing.

## Layout

- `src/main.jsx`, `src/App.jsx`, `src/index.css`
- `src/components/` — page sections (`Hero`, `About`, `Memorial`, `Skills`, `Project`, `Contact`, `Footer`, `Navbar`); `src/components/techs/` — small icon components
- `src/assets/`, `public/` — images/static files
- `.agents/skills/`, `skills-lock.json` — agent skills (tracked in git)
- Config: `vite.config.js`, `eslint.config.js`, `vercel.json`

## Skills

Load on demand, no `npx` needed:

- `frontend-design` — visual design guidance: `await tools.skill({ id: "frontend-design" })`
- `web-design-guidelines` — **must load when implementing or reviewing any UI** (accessibility, UX, design compliance); when implementing, read the skill's `references/command.md` as a checklist (no target file needed), when reviewing, apply it to the specified files: `await tools.skill({ id: "web-design-guidelines" })`
- `caveman-review` — **must load and review the diff before every commit/push**, fix findings first: `await tools.skill({ id: "caveman-review" })`

## Coding rules

- Plain JSX/CSS only — no TypeScript unless discussed first.
- Function components + hooks; no class components. One component per file, PascalCase names; match the existing export style of the file you edit.
- Keep components small, single-purpose, props explicit.
- Tailwind utilities only, no inline styles; mobile-first responsive.
- Respect `prefers-reduced-motion`; visible keyboard focus on interactive elements.
- Images in `src/assets/` or `public/`; use `vite-imagetools` for optimized imports where apt.

## Accessibility (do not regress)

- Keep the skip link (`<a href="#main">Skip to content</a>`) and `<main id="main">`.
- `alt` on all images, labels on all inputs, WCAG AA contrast.

## Git & deploy

- Imperative, concise commit messages (e.g. `Update portfolio Hero section`).
- Never commit `node_modules`, `dist`, `.env`, `*.local`.
- Vercel: build `npm run build`, output `dist`, SPA rewrite to `/index.html`, security headers in `vercel.json` — ask before changing build/deploy config.

## Ask first

New dependencies · build/deploy config changes · removing accessibility features.

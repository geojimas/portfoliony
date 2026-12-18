# AGENTS.md

Personal portfolio for Dimitris Georgiadis, Front-End Developer.

## Stack & commands

- React 19 + Vite + Tailwind CSS 4 + ESLint; deployed on Vercel (`dist/`)
- `npm run dev` (port 3000) · `npm run build` · `npm run preview` · `npm run lint` (ESLint `--fix`)
- Run lint and build before committing.

## Layout

- `src/main.jsx`, `src/App.jsx`, `src/index.css`, `index.html`
- `src/components/` — page sections (`Hero`, `About`, `Memorial`, `Skills`, `Project`, `Contact`, `Footer`, `Navbar`); `src/components/techs/` — icon components
- `src/assets/`, `public/` — images/static files
- `.agents/skills/`, `skills-lock.json` — agent skills (tracked in git)
- Config: `vite.config.js`, `eslint.config.js`, `vercel.json`

## Skills

Load on demand:

- `frontend-design` — **load when designing or reshaping UI** (visual direction, typography, palette).
- `web-design-guidelines` — **must load when writing or reviewing any UI** (accessibility, UX, design compliance).
- `code-review` — **must load and review the diff before every commit/push**; fix findings first.

## Coding rules

- Plain JSX/CSS only — no TypeScript unless discussed first.
- Function components + hooks. One component per file, PascalCase names; match the existing export style of the file you edit.
- Keep components small, single-purpose, props explicit.
- Tailwind utilities only, no inline styles; mobile-first responsive.
- Respect `prefers-reduced-motion`; visible keyboard focus on interactive elements.
- Images in `src/assets/` or `public/`; use `vite-imagetools` for optimized imports where apt.

## Accessibility (do not regress)

- Keep the skip link (`<a href="#main">Skip to content</a>`) and `<main id="main">`.
- `alt` on all images, labels on all inputs, WCAG AA contrast.

## Git & deploy

- Imperative, concise commit messages (e.g. `Update portfolio Hero section`).

## Ask first

New dependencies · build/deploy config changes · removing accessibility features.

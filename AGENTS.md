# AGENTS.md

Personal portfolio for Dimitris Georgiadis, Front-End Developer.

## Stack & commands

- React 19 + Vite + Tailwind CSS 4 + ESLint; deployed on Vercel (`dist/`).
- `npm run dev` (port 3000) · `npm run build` · `npm run preview` · `npm run lint` (ESLint `--fix`).
- Run `npm run lint` and `npm run build` before committing; CI (`.github/workflows/ci.yml`) runs ESLint and build on pushes to `main` and on PRs.

## Layout

- `src/main.jsx`, `src/App.jsx`, `src/index.css`, `index.html`
- `src/components/` — sections (`Hero`, `About`, `Skills`, `Project`, `Contact`), `Navbar`, `Footer`, and `Memorial` (experience list rendered inside `About`); `src/components/techs/` — icon components
- `src/assets/`, `public/` — images/static files
- `.agents/skills/`, `skills-lock.json` — project skills (tracked in git)
- Config: `vite.config.js`, `eslint.config.js`, `vercel.json`

## Skills

Project skills live in `.agents/skills/<id>/SKILL.md` and are tracked by `skills-lock.json`. Keep trigger routing here, not in skill files (they are upstream-managed). Load every matching skill before acting — use the harness's skill loader, or read `SKILL.md` directly when the harness does not advertise it — without waiting for the user to name it.

| User asks | Load |
| --- | --- |
| Review a diff, PR, or code changes | `code-review` |
| Create or reshape a page, section, layout, theme, or visual style | `frontend-design` |
| Write, change, or review any UI (accessibility, UX, responsive) | `web-design-guidelines` |

Read the skill's `SKILL.md` and any files it references relative to that directory.

## Coding rules

- Plain JSX/CSS only — no TypeScript unless discussed first.
- Function components + hooks. One component per file, PascalCase names; named exports for components (`export function Hero`), default export only for `App`.
- Keep components small, single-purpose, props explicit.
- Tailwind utilities and the shared classes in `src/index.css` (`.shell`, `.section`, `.marker`, `.skip-link`); no inline styles; use theme tokens (`paper`, `ink`, `muted`, `line`, `marker`, `sea`, `sea-deep`, `paper-deep`) instead of raw hex values; mobile-first responsive.
- Respect `prefers-reduced-motion` (keep animations covered by the reduced-motion block in `src/index.css`); visible keyboard focus on interactive elements.
- Images in `src/assets/` or `public/`; use `vite-imagetools` for optimized imports where apt.

## Accessibility (do not regress)

- Keep the skip link (`<a href="#main">Skip to content</a>`) and `<main id="main">`.
- `alt` on every `<img>` (empty `alt=""` for decorative images); `aria-hidden="true"` on decorative icons; labels on all inputs; WCAG AA contrast.

## Git & deploy

- Imperative, concise commit messages (e.g. `Update portfolio Hero section`).
- Before every commit/push, load `code-review` and fix findings first.
- Vercel: build `npm run build`, output `dist`, SPA rewrite to `/index.html`, security headers in `vercel.json`.

## Ask first

New dependencies · build/deploy config changes · removing accessibility features.

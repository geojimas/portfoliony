# AGENTS.md

Guidance for AI agents working in this repository. Read this before making changes.

## Project Overview

**portfoliony** — a personal portfolio site for Dimitris Georgiadis, Front-End Developer.

- **Stack:** React 19, Vite, Tailwind CSS 4, ESLint
- **Deploy:** Vercel (`vercel.json`, builds to `dist/`)
- **Dev server:** `npm run dev` (port 3000)
- **Build:** `npm run build`
- **Lint:** `npm run lint` (ESLint with `--fix`)
- **Preview:** `npm run preview`

## Folder Structure

```
portfoliony/
├── .agents/skills/          # Local agent skills (no npx required)
│   ├── code-review/         # Custom skill: code quality review
│   │   ├── SKILL.md
│   │   └── LICENSE.txt      # MIT
│   └── frontend-design/     # External skill: visual design guidance
│       ├── SKILL.md
│       └── LICENSE.txt
├── .gitignore               # Git ignore rules
├── skills-lock.json         # Skill version lock file (tracks local + external skills)
├── AGENTS.md                # This file
├── vercel.json              # Vercel deployment config
├── vite.config.js           # Vite config (React + Tailwind + Imagetools)
├── eslint.config.js         # ESLint flat config
├── index.html               # Entry HTML
├── package.json             # Dependencies & scripts
├── public/                  # Static assets
└── src/
    ├── main.jsx             # React entry point
    ├── App.jsx              # Root component (Hero, About, Skills, Project, Contact, Footer)
    ├── index.css            # Global styles / Tailwind directives
    ├── components/          # Page sections
    │   ├── About.jsx
    │   ├── Contact.jsx
    │   ├── Footer.jsx
    │   ├── Hero.jsx
    │   ├── Memorial.jsx
    │   ├── Navbar.jsx
    │   ├── Project.jsx
    │   ├── Skills.jsx
    │   └── techs/           # Tech icon components
    └── assets/              # Images, fonts, etc.
```

## Available Agent Skills

Skills live in `.agents/skills/` and are loaded on demand. No `npx` or remote install needed.

| Skill | ID | Purpose |
|-------|-----|---------|
| Code Review | `code-review` | Reviews code for correctness, portfolio quality, consistency, and accessibility |
| Frontend Design | `frontend-design` | Visual design guidance, typography, layout, avoiding templated defaults |

To load a skill:

```ts
await tools.skill({ id: "code-review" })
await tools.skill({ id: "frontend-design" })
```

## Coding Standards

### General
- **File types:** `.jsx` for React components, `.css` for styles
- **No TypeScript** — plain JavaScript/JSX. Do not add `.ts`/`.tsx` files unless discussed.
- **ESLint:** Run `npm run lint` before committing. Fix all warnings/errors.
- **React 19:** Use function components and hooks only. No class components.
- **JSX:** Single export per component file. Default export for the component.

### Styling (Tailwind CSS 4)
- Utility-first classes via Tailwind. Avoid inline styles.
- Responsive design is required — mobile-first approach.
- Respect `prefers-reduced-motion` for animations.
- Visible keyboard focus states on interactive elements.

### Accessibility
- Skip-to-content link is present (`<a href="#main">Skip to content</a>`).
- All images need `alt` text.
- Form inputs need associated labels.
- Color contrast must meet WCAG AA.
- Do not remove or break the skip link or main landmark (`id="main"`).

### Components
- Keep components small and single-purpose.
- Props should be explicit; avoid spreading unknown props.
- Component names are PascalCase (`Hero.jsx`, `Navbar.jsx`).
- Folder `src/components/techs/` holds small tech-icon components.

### Assets
- Images go in `src/assets/` or `public/`.
- Use `vite-imagetools` for optimized image imports when appropriate.

## Git & Commit Conventions

- Commit messages: imperative mood, concise, descriptive.
  - Example: `Add custom code-review skill to .agents`
- Branch off `main` for feature work; merge via PR when applicable.
- Do not commit `node_modules`, `dist`, `.env`, or `.local` files.
- `.agents/` and `skills-lock.json` are tracked — commit skill changes with them.

## Deployment

- Platform: Vercel
- Build command: `npm run build`
- Output directory: `dist`
- SPA fallback: all routes rewrite to `/index.html`
- Security headers are configured in `vercel.json` (HSTS, X-Frame-Options, etc.)

## When You're Unsure

- Ask before adding new dependencies.
- Ask before changing the build/deploy configuration.
- Ask before removing accessibility features (skip link, alt text, focus styles).
- Use the `code-review` skill to review your changes before committing.

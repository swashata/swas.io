# Agent Notes

## Project Shape

- This is an Astro site using TypeScript, MDX content collections, React islands, Tailwind
  CSS, and shadcn-style primitives.
- Routes live in `src/pages`. File paths map to URLs:
  - `src/pages/index.astro` -> `/`
  - `src/pages/writing/index.astro` -> `/writing`
  - `src/pages/writing/[slug].astro` -> writing detail pages
  - `src/pages/about.astro` -> `/about`
  - `src/pages/uses.astro` -> `/uses`
  - `src/pages/now.astro` -> `/now`
- Shared layouts live in `src/layouts`.
- Shared components live in `src/components`.
- Global CSS, theme tokens, font imports, prose styles, and layout helpers live in
  `src/styles/global.css`.
- Content lives in `src/content`:
  - `writing`: blog posts
  - `projects`: project entries for `/projects`
  - `pages`: standalone MDX pages such as about, uses, and now
- Content schemas and loaders live in `src/content.config.ts`.

## Workflow

- This is a single-maintainer repository. Issues and pull requests are disabled.
  Push straightforward changes directly to `main`. Use a feature branch for larger
  changes, experiments, or work that needs review. Share the branch or commit link.
- For blog drafts, previews, and publication, follow the
  [publish-swas-io skill](.agents/skills/publish-swas-io/SKILL.md). Only publish an
  article to `main` when the user asks to publish it.
- Assume `npm run dev` is already running unless proven otherwise. Check
  http://localhost:4321/ for the local dev site.
- Do not use the browser tool unless the user explicitly asks for browser verification. In
  particular, do not test native browser interactions by using Playwright/read-only
  evaluate, synthetic DOM clicks, or coordinate clicks through the browser tool; those
  checks can disagree with real user clicks.
- Before running a full build, prefer checking the relevant page manually only when the
  user explicitly asks for browser verification.
- Use `npm run build` after code/content/style changes that could affect routing, MDX,
  imports, or production output.
- Use the user's NVM-backed shell when npm/node are needed: run commands through
  `zsh -lic 'npm ...'` or `zsh -lic 'node ...'` so NVM initializes correctly. The sandbox
  may print zsh startup permission warnings, but npm/node still run.
- You don't have to verify the browser output for every change, do it only when explicitly
  asked.

## Useful Guardrails

- For design, styling, layout, typography, visual polish, or UI component work, read
  [DESIGN.md](./DESIGN.md) first.
- Prefer `.astro` components for static UI.
- Use React only for interactive islands, such as the share button.
- Keep the design sparse, typographic, and close to the monochrome editorial direction.
- Keep content editable as MDX.
- Preserve the npm workflow and `package-lock.json`.
- When changing styles, check both the homepage and an article page for horizontal
  overflow.

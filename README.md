# SOC Field Notes — Detection Engineering Lessons

A public, English-language SOC training library with a home-page lesson index and eight stable lesson pages. Each lesson contains an explanation, team handoffs, step-by-step guidance, an expected output, and an editable Markdown report template that can be copied or downloaded in the browser.

## Add or update a lesson

Edit `src/data/sessions.ts`. Each lesson entry includes a unique `slug`, title, purpose, roles, steps, deliverable, report guidance, and report sections. The home-page cards read from this data, and the build script creates a direct static page at `/lessons/<slug>/`. Keep slugs unique and avoid changing one after sharing its URL.

The report draft is not uploaded or saved by this site. Do not enter credentials, customer data, or sensitive raw logs; sanitize evidence before sharing or committing a report.

## Build and preview

Use Node.js 22 and pnpm 10.18.0:

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm check
pnpm build
```

The build outputs the static site to `dist/`, including one `index.html` for every lesson route and a GitHub Pages 404 fallback. GitHub Actions deploys `dist/` to the root Pages site at `https://user-name-lol.github.io/`.

## Safety

Atomic Red Team references are for instructor-approved exercises in an isolated, authorized lab only. Never run exercises on production or systems outside the approved scope.

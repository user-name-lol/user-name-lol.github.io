# SOC Field Notes — Connected Detection Engineering Posts

A public, English-language SOC learning library. The home page indexes posts; each post can group one or more connected lessons into a single, stable article. Every lesson inside a post has its own Explanation and editable Markdown Report template.

## Add a post or lesson

The content model is data-driven:

- Add or edit lesson content in `src/data/sessions.ts`. Each lesson has a unique `slug`, title, purpose, roles, steps, expected deliverable, report guidance, and report fields.
- Add a post entry in `src/data/posts.ts`. Give it a unique, permanent `slug`, title, description, and an ordered `lessonSlugs` list referencing lessons from `sessions.ts`.
- One post may contain a single lesson or a full learning series. The homepage creates a post card, and the build creates a direct page at `/posts/<post-slug>/` with in-page links to every Explanation and Report.
- Keep published slugs stable. Existing `/lessons/<lesson-slug>/` links redirect to the containing post and lesson section.

After editing, run:

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm build
```

The root repository keeps an editable source package named `soc-library-source.zip`. Updating that package on the `main` branch runs GitHub Actions, which validates and builds it before publishing the static site to `https://user-name-lol.github.io/`.

Report drafts stay in the visitor's browser tab only; they are not uploaded or saved automatically. Do not enter credentials, customer data, or sensitive raw logs. Sanitize evidence before sharing or committing a report.

## Safety

Atomic Red Team references are for instructor-approved exercises in an isolated, authorized lab only. Never run exercises on production or systems outside the approved scope.

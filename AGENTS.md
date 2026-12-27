<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# franckdisanza.ch: project context

Showcase site of Franck Di Sanza, Swiss javelin thrower. Next.js 16 (App Router),
React 19, TypeScript, Tailwind CSS 4. No database, no CMS.
Read [README.md](README.md) (in French) first: structure, languages, partners,
contact form and deployment are documented there.

## Setup on a new computer

1. Install Git and Node.js (last verified with Node 24.13.1, npm 11.19.0).
2. In this folder, run `npm ci`. It rebuilds `node_modules` from the lockfile.
3. Run `npm run dev`, then open http://localhost:3000.

- `node_modules/` and `.next/` are disposable. If anything behaves oddly after a
  move, delete both and run `npm ci` again.
- No `.env` file is required. `NEXT_PUBLIC_CONTACT_ENDPOINT` is an optional
  override (see `.env.example`).
- If Git reports "dubious ownership" after the copy, run
  `git config --global --add safe.directory <path of this folder>`.
- Pushing needs a GitHub login with access to the `origin` repository.
  Credentials are not stored in this folder.

## Rules

- **Every push to `main` deploys the live site** (Vercel, see README).
- `Sponsoring_Doc.pdf` and `branding-guidelines.html` are git-ignored on purpose.
  The PDF contains sponsoring amounts: never commit or publish it. A `git clone`
  does not include these two files.
- Site text lives in `data/fr.json` (reference), `data/en.json` and
  `data/de.json`. Keep the same structure in all three. Partners are in
  `data/partners.json`.
- German uses Swiss spelling: "ss", never "ß".
- Code comments, README and commit messages are in French.

## Checks before pushing

```bash
npm run typecheck
npm run build
```

There is no test suite. `npm run lint` calls `next lint`, which was removed in
Next.js 16, so do not rely on it.

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

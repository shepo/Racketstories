# Racket Stories

A humorous static blog about racket-club life, live at https://racketstories.com. The default branch is `master`, and every push to it deploys the site.

- **Writing or editing a story:** follow `content/WRITING.md`. Coach Terry moans, Coach Mel is enthusiastic, Malcolm the chair is dry.
- **Publishing a story:** follow "Publishing a story" in `README.md`. Only merge one when Jake says to.
- **How the site is built and deployed:** `README.md`.
- **Changing code or config:** run the `/pentest` skill (`.claude/skills/pentest/SKILL.md`) before merging.

Things that are easy to get wrong:

- Each story's reader comments go in their own file, `content/comments/<slug>.json`, holding a plain JSON array. There is no shared `content/comments.json` any more.
- `seoTitle` is 43 characters at most and `description` 160, or the build stops.
- Run `npm run build` before pushing. It has no dependencies to install, and Cloudflare runs the same command to deploy.
- This repository is public. Keep private details (accounts, file paths, email addresses) out of it.

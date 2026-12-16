# AGENTS.md

Hexo 7 static blog (`hexo-theme-oranges`, vendored in `themes/oranges`). Content-only repo: no tests, lint, or CI. "It works" means `hexo generate` succeeds and the page renders under `hexo server`.

## Commands

- `npm run preview` — local server at http://localhost:4000 with live reload.
- `npm run build` — `hexo generate` into `public/` (gitignored).
- `npm run clean` — `hexo clean`. Run it when config or theme edits do not show up; it deletes the `db.json` cache and `public/`.
- `npm run deploy` — `hexo deploy` **force-pushes** `public/` to `origin/gh-pages` over SSH (`git@github.com:xesam/xesam.github.io.git`). Run only when explicitly asked. It does not generate first, so deploy with `npm run build && npm run deploy`. Do not use `npm run p`: it joins the two with a single `&`, so they run concurrently and the deploy can push a half-built site.
- Install with `npm install`. No lockfile is committed (`pnpm-lock.yaml` is gitignored; `package-lock.json` is untracked) even though `README.md` mentions pnpm.

## Layout

- Posts live at `source/_posts/<category>/YYYY-MM-DD-<slug>.md`, and `categories:` in front matter is the directory name. Existing categories: `android`, `computer`, `fe`, `introspection`, `java`, `javascript`, `math`, `physics`, `product`, `software`, `talk`. Only `android/` has legacy year subdirectories; put new posts directly under the category directory. Reuse an existing category rather than creating a new one unless asked.
- `hexo new` writes `source/_posts/<title>.md` (`new_post_name: :title.md`), which bypasses that layout. Create new posts by hand at the correct path.
- A post's URL is `/:year/:month/:day/:slug/`, derived from the front-matter `date` and the filename (not `title`). Renaming a file or editing `date` changes a live URL.
- `_draft/` at the repo root (not `source/_drafts/`) holds unpublished raw notes without front matter. It is tracked in git and never rendered by Hexo.
- Images are referenced by absolute path: `/image/<file>` for the flat legacy `source/image/`, `/assets/<topic>/<file>` for `source/assets/`. `post_asset_folder` is disabled.
- `source/about/index.md` exists (`type: about`) but About and Friends are disabled under `navbar` in `_config.oranges.yml`.

## Post front matter

Match the existing posts:

```yaml
---
layout: post
title:  标题
date:   2026-05-01 13:46:04 +0800
categories: talk
tag: [talk]
---
```

- Delimit with `---`, never `***`.
- Use `tag:` (singular) with an unescaped bracket list; `\[talk]` is wrong (some editors escape brackets on paste). Hexo aliases `tag` to `tags`, so both are accepted, but stay consistent with the existing posts.
- Put `<!-- more -->` after the intro paragraph to set the list-page excerpt.

## Theme

- Theme settings belong in the root `_config.oranges.yml` (Hexo's `_config.<theme>.yml` override). Do not edit `themes/oranges/_config.yml`.
- `themes/oranges` is vendored, not a submodule, and carries local edits (post copyright notice, responsive breakpoints). Upstream theme updates have to be merged by hand.

## Commits

- Subject format is `type(scope): 中文描述`. Content changes use `docs(<category>): …` (for example `docs(talk): …`, `docs(fe): …`); theme edits use `style(oranges)` or `feat(theme)`; config and tooling use `chore` or `deploy`.
- `master` holds the source; `gh-pages` is generated output written only by `hexo deploy`. Never commit to `gh-pages` by hand.

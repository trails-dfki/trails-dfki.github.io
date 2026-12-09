# TRAILS website

Source of the TRAILS group website at **https://trails-dfki.github.io/**, built with [Hugo](https://gohugo.io/) and the HugoBlox [Research Group theme](https://github.com/HugoBlox/theme-research-group) ([HugoBlox docs](https://docs.hugoblox.com/)).

Every push to `main` builds and deploys the site to GitHub Pages (`.github/workflows/publish.yaml`).

## Repository layout

| Path | Contents |
| --- | --- |
| `config/_default/` | Site configuration (`hugo.yaml`, `params.yaml`, `menus.yaml`, …) |
| `content/authors/<name>/` | Group members (`_index.md` + `avatar.png`) |
| `content/publication/<folder>/` | One folder per paper (`index.md` + `cite.bib`) |
| `content/post/<venue>/` | News posts, one per venue (e.g. `acl2026`) |
| `layouts/` | Theme overrides (e.g. `partials/views/compact.html` for the news list) |
| `scripts/pubsync/` | Publication sync tool, see below |
| `.claude/skills/pubsync-local/` | Claude Code skill for running the publication sync locally |

## Testing changes locally

1. Install **Hugo extended** and Go (needed for the Hugo modules the theme is loaded from), see https://gohugo.io/installation/. Use the Hugo version from `WC_HUGO_VERSION` in `.github/workflows/publish.yaml` (currently **0.147.9**). Other versions may fail to build.
2. Run `hugo server` in the repository root.
3. Open http://localhost:1313.

## Adding publications and news

Publications are added with **pubsync** (`scripts/pubsync/`). It finds new papers by the group's authors, creates the publication pages and creates or updates the news post for each venue. Full documentation: [`scripts/pubsync/README.md`](scripts/pubsync/README.md). Settings are in `scripts/pubsync/config/` (`authors.yaml`, `ignore.yaml`, …).

**Via GitHub (monthly):**

1. On the 1st of each month, the *Publication candidates* workflow (`pubsync.yml`) opens an issue listing new papers as a checklist. You can also start it by hand under Actions → *Run workflow*.
2. Tick the papers that belong on the website and comment `/import` on the issue.
3. `pubsync-import.yml` opens a pull request with the new pages and news posts. Unticked papers are added to `ignore.yaml`. Review the PR and merge it to deploy.

**Locally:**

- With Claude Code, run `/pubsync-local`. Claude lists the candidates, asks which to import, writes the paper summaries and news texts, and prepares a branch for you to push.
- Without Claude:

  ```bash
  python -m venv .venv && .venv/bin/pip install -r scripts/requirements.txt
  cp .env.example .env                                  # optional local settings / API keys
  .venv/bin/python scripts/pubsync.py candidates        # list new papers, write nothing
  .venv/bin/python scripts/pubsync.py run --confirm     # import, asking for each paper
  .venv/bin/python scripts/pubsync.py add               # enter an accepted, not yet public paper
  ```

**By hand** (only if pubsync can't find the paper and `pubsync.py add` doesn't fit):

1. Copy an existing folder, e.g. `cp -r content/publication/wang-etal-2025-cross/ content/publication/<new-folder>`.
2. Replace its `cite.bib` with the paper's BibTeX.
3. Edit `index.md` to match `cite.bib`.
4. If needed, add or update the news post in `content/post/<venue>/index.md`.

## Adding a group member

Copy an existing folder in `content/authors/`, then edit `_index.md` and replace `avatar.png`. To have pubsync track the new member's papers, also add them to `scripts/pubsync/config/authors.yaml`.

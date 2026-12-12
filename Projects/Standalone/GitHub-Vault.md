---
type: project
group: Standalone
status: implemented
stack:
  - Markdown
  - Quartz
  - GitHub Actions
aliases: []
tags:
  - project/standalone
  - tech/quartz
  - tech/github-actions
  - tech/github-pages
---
# GitHub-Vault

> [!abstract] Summary
> This project is the Obsidian vault that holds these notes. A GitHub Actions workflow builds it with [[Quartz]] and publishes it on [[GitHub Pages]] at <https://brushnit.github.io/GitHub-Vault/>. The repository holds no Quartz code and no Quartz config file. The workflow file is the only file that the site adds to the vault.

## Lineage and related

- [[GitHub Projects Index]]: this project has no hub. The index lists it as a standalone project. The index note is also the home page of the site.
- [[Quartz]]: the static site generator that builds the site.
- [[GitHub Pages]]: the hosting service for the site.

## Purpose

Publish the vault as a website and keep the repository a plain Obsidian vault. Edit in Obsidian, commit, push to `main`. The site updates with no other step.

## Architecture

Repository root (file tree):

```
.
  .github/workflows/deploy.yml   Build and deploy workflow, the only site file
  .obsidian/                     Obsidian settings, not published
  Concepts/                      Concept notes
  Projects/                      Project notes, one folder per group
  GitHub Projects Index.md       Home page of the site
  README.md                      For GitHub readers, not published
```

Build-time dependencies:

- `quartz-community/action`: builds a Quartz site from a repository that holds only notes.
- Quartz 5.5.0, cloned from `github.com/jackyzha0/quartz` on each run.
- Quartz plugins from npm (`@quartz-community/*`), installed on each run.
- Node 24 on the runner. Quartz 5 needs Node 22.22 or later.

## Data flow

```mermaid
flowchart TD
    A["Edit notes in Obsidian"] --> B["Commit"]
    B --> C["Push to main"]
    C --> D["GitHub Actions: build job"]
    D --> E["On the runner only: remove README.md, add permalink: index to the index note"]
    E --> F["quartz-community/action: clone Quartz 5.5.0, install plugins, build"]
    F --> G["Upload the Pages artifact"]
    G --> H["Deploy job: actions/deploy-pages"]
    H --> I["brushnit.github.io/GitHub-Vault"]
```

A commit alone does not change the site. Only a push to `main` starts a build. If a build fails, the deploy job does not run and the site keeps the last good version.

## Key modules

| File | Role |
| --- | --- |
| `.github/workflows/deploy.yml` | Two jobs. `build` prepares the content and runs the Quartz action. `deploy` publishes the artifact. |

`.github/workflows/deploy.yml` (full content):

```yaml
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0 # full history, for created and modified dates

      # On the runner only, so the repository does not change:
      # README.md is for GitHub readers and is not published.
      # The index note gets the address "index", which makes it the home page.
      # Its own address redirects there, so links to it keep working.
      - name: Make the index note the home page
        run: |
          rm README.md
          [ "$(head -n 1 'GitHub Projects Index.md')" = "---" ]
          sed -i '1a permalink: index' 'GitHub Projects Index.md'

      - uses: quartz-community/action@3bece8acc3f94316e0f0962d70d22f98125c52bc # v1
        with:
          quartz-version: 5.5.0
          directory: .
          # The action lowercases the repository name, but the Pages path is case-sensitive.
          base-url: brushnit.github.io/GitHub-Vault
          configuration: |
            configuration:
              analytics: null
            plugins:
              - source: "@quartz-community/footer"
                options:
                  links:
                    "https://brushnit.github.io/": "https://brushnit.github.io/"
                    # null removes the default Quartz links. {} would keep them, because it merges.
                    GitHub: null
                    Discord Community: null

  deploy:
    needs: build
    permissions:
      contents: read
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

The guard line in the first step stops the build if the index note has no frontmatter. Without it, `sed` would put `permalink: index` into the note body.

## Design decisions

| Decision | Detail |
| --- | --- |
| One branch | `main` holds the notes and the workflow. A separate vault branch and site branch would add a second history and give nothing that the action does not give. Obsidian hides dot folders, so `.github/` does not show in the vault. |
| Note-only repository | `quartz-community/action` clones Quartz at build time. The repository holds no Quartz fork and no `quartz.config.yaml`. The settings go in the action's `configuration` input. |
| Changes on the runner only | The workflow removes `README.md` and adds `permalink: index` to the index note on the runner. The repository does not change. |
| `permalink: index` | Quartz publishes a note with a permalink at that address and makes the note's file path a redirect. `index` is the home page address. `/` does not work: Quartz strips the slashes and ignores the empty value. |
| `base-url` input | Workaround for the defect below. |
| `analytics: null` | The default config turns on Plausible analytics. `null` deletes the key, so no analytics script loads. |
| Footer links | The footer shows `https://brushnit.github.io/`. `GitHub: null` and `Discord Community: null` remove the default Quartz links. |
| Pinned versions | Quartz is pinned to 5.5.0. The action is pinned to a commit SHA. |
| Least privilege | Only the `deploy` job has `pages: write` and `id-token: write`. The `build` job runs third-party plugin code and has only `contents: read`. |

> [!bug] Known defect
> Without a config file, the action sets `baseUrl` from the repository name in lowercase (`brushnit.github.io/github-vault`). The repository part of a Pages project URL is case-sensitive, so the sitemap, RSS, `og:url` and social image links returned 404. The build still passed. The `base-url` input with the correct case fixes it.

> [!warning] Unpinned plugins
> The repository has no `quartz.lock.json`, so the Quartz plugins install at their latest version on each build. A plugin release can change the site without a commit. A lock file in the vault root would probably be published as a file on the site, because `publishAssets` is `all` by default.

> [!warning] Not verified
> - Nobody looked at the Mermaid diagrams in a browser. All 53 are in the HTML. The Quartz docs disagree about the default renderer (Pele or Mermaid.js).
> - The `private` and `templates` ignore patterns match only folders at the vault root. This is the fast-glob rule for a pattern without `**/`. It was not tested.
> - Files listed in `.gitignore` are skipped. This is from the action docs. It was not tested.

## Setup and run

One-time setup:

1. In the repository settings, set **Pages** > **Source** to "GitHub Actions". The workflow deploys an artifact, not a branch.
2. Add `.github/workflows/deploy.yml`.

Normal use:

1. Edit notes in Obsidian.
2. Commit and push to `main`.
3. Follow the run in the **Actions** tab. To build again without a commit, open **Actions** > **Deploy Quartz site to GitHub Pages** > **Run workflow**.
4. The host sends `Cache-Control: max-age=600`, so a browser can show the old page for up to 10 minutes.

What gets published: all notes and all other files in the repository, except `README.md`, dot files and dot folders, `private/` and `templates/` at the vault root, and notes with `draft: true` in their frontmatter. The repository is public, so a note that is not on the site is still visible on GitHub.

Checks on the live site after the first deploys (2026-12-12):

- All 133 pages in the sitemap load. The count includes the tag and folder pages.
- All 53 Mermaid blocks are in the HTML. No link has the broken-link class.
- The root shows the index note. Its old address and the `Home` alias redirect to the root.
- `README.md`, `.github/` and the action's config file return 404.
- The pages load no analytics script.
- Page addresses are lowercase. Capitalized paths are redirect pages.

> [!success] Lessons learned
> - Quartz 5 can build a repository that holds only notes. `quartz-community/action` with `directory: .` builds a vault at the repository root. A Quartz fork is not necessary.
> - Quartz 5 uses `quartz.config.yaml`. Quartz 4 used `quartz.config.ts`. Pin `quartz-version`, because a new major version can change the config format.
> - Config layers merge: objects merge key by key, arrays replace, and `null` deletes a key. An empty object such as `links: {}` keeps the default keys. Set each key to `null` to remove it.
> - The home page is the page at the address `index`. A note gets that address from `permalink: index`. An `index.md` file with no `title` gets the title "index".
> - Quartz 5 resolves wikilinks with the `shortest` rule, as Obsidian does by default. Aliases also resolve links and get redirect pages.
> - Check the live site, not only the build status. The lowercase base URL passed the build and showed only in the sitemap and page metadata.
> - The default Quartz config adds Plausible analytics and Quartz links in the footer. Review the defaults before the first deploy.
> - All non-Markdown files in the content folder are published (`publishAssets: all`). A note that is hidden from the site is still public in a public repository.

## Concepts

- [[Quartz]]
- [[GitHub Pages]]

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
> This repository is an Obsidian vault. A GitHub Actions workflow builds it with [[Quartz]] and publishes it on [[GitHub Pages]]. The repository holds no Quartz code and no Quartz config file.

Site: <https://brushnit.github.io/GitHub-Vault/>

## Lineage and related

- [[GitHub Projects Index]]: The home page of the site. This project has no hub.
- [[Quartz]]: The site generator.
- [[GitHub Pages]]: The host.

## Purpose

Publish the vault as a website. Keep the repository a plain Obsidian vault.

## Architecture

```text
.
  .github/workflows/deploy.yml   Build and deploy. The only file for the site.
  .gitignore                     Ignores .obsidian/ (local Obsidian settings)
  CLAUDE.md                      Rules for agents that edit notes
  Concepts/                      Concept notes
  Projects/<Group>/              Project notes
  GitHub Projects Index.md       Home page
  README.md                      For GitHub readers. Not published.
```

Each build downloads these dependencies:

| Dependency | Version |
| --- | --- |
| `quartz-community/action` | v1, pinned to a commit SHA |
| Quartz (`jackyzha0/quartz`) | 5.5.0. The action accepts 5.4.0 or later. |
| Quartz plugins (`@quartz-community/*`) | Latest. Not pinned. |
| Node | 24 on the runner. Quartz 5 accepts 22.22 or later. |

## Data flow

```mermaid
flowchart TD
    A["Edit notes in Obsidian"] --> B["Commit"]
    B --> C["Push to main"]
    C --> D["Build job"]
    D --> E["Runner only: remove README.md, add permalink: index"]
    E --> F["quartz-community/action: clone Quartz, install plugins, build"]
    F --> G["Upload the Pages artifact"]
    G --> H["Deploy job: actions/deploy-pages"]
    H --> I["Live site"]
    D -->|"build fails"| J["Deploy job does not run. The last good site stays."]
```

Only a push to `main` starts a build. A commit alone does not change the site.

## Key modules

`.github/workflows/deploy.yml`:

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

The `[ ... ]` line stops the build if the index note has no frontmatter. Without this check, `sed` writes `permalink: index` into the body of the note.

To use the workflow in a different vault, change these values:

| Item | New value |
| --- | --- |
| `base-url` | `<user>.github.io/<Repo-Name>`, with the exact case of the repository name |
| `'GitHub Projects Index.md'` (2 times) | The file name of the home page note |
| Footer `links` | Your links. Set each default link to `null`. |

## Design decisions

| Decision | Reason |
| --- | --- |
| One branch | A second branch adds a history and no function. Obsidian does not show `.github/`. |
| No Quartz fork | The action clones Quartz at build time. |
| Changes on the runner only | The repository stays a plain vault. |
| `permalink: index` | The file path of the note becomes a redirect, so wikilinks to the note still resolve. |
| `base-url` | The action writes the repository name in lowercase. |
| Pinned versions | Quartz and the action do not change without a commit. |

## Setup and run

Do these steps one time:

1. In the repository, set **Settings** > **Pages** > **Source** to "GitHub Actions".
2. Add `.github/workflows/deploy.yml`.

Do these steps for each change:

1. Edit the notes in Obsidian.
2. Commit and push to `main`.
3. Monitor the run in the **Actions** tab.

To build again without a commit, select **Actions** > **Deploy Quartz site to GitHub Pages** > **Run workflow**.

Quartz does not publish:

- `README.md`. The workflow removes it on the runner.
- Dot files and dot folders.
- `private/` and `templates/` at the vault root.
- Notes with `draft: true` in the frontmatter.

> [!warning] Public repository
> Do not commit private data. A note that is not on the site is still public on GitHub.

Examine the live site after a deploy:

```bash
SITE=https://brushnit.github.io/GitHub-Vault
# Print each sitemap page that does not load or has a broken link.
curl -s "$SITE/sitemap.xml" | grep -o '<loc>[^<]*' | cut -c6- |
while read -r url; do
  page=$(curl -s -w '\n%{http_code}' "$url")
  [ "$(printf '%s' "$page" | tail -n 1)" = 200 ] || echo "HTTP error: $url"
  if printf '%s' "$page" | grep -q 'class="[^"]*broken'; then echo "broken link: $url"; fi
done
```

Expected results:

- The script prints no lines.
- The root shows the index note. `/github-projects-index` and `/home` redirect to the root.
- `/readme` returns 404.
- Page addresses are lowercase. Capitalized paths redirect.
- No page loads an analytics script.

> [!warning] Unpinned plugins
> The repository has no `quartz.lock.json`, so each build installs the latest plugins. A plugin release can change the site without a commit. Do not put a lock file in the vault root: Quartz can publish it, because `publishAssets` is `all`.

> [!warning] Not verified
> - The Mermaid diagrams are in the HTML. Nobody examined them in a browser. The docs give two different default renderers: Pele and Mermaid.js.
> - `private` and `templates` match only at the vault root. This is the fast-glob rule for a pattern without `**/`.
> - Quartz skips the files that `.gitignore` lists. This statement is from the action docs.

> [!success] Lessons learned
> **Quartz**
> - Use `quartz-community/action` for a repository that holds only notes. Set `directory: .` for a vault at the repository root.
> - Pin `quartz-version`. Quartz 5 uses `quartz.config.yaml`, and Quartz 4 used `quartz.config.ts`.
> - To remove a default config key, set it to `null`. An empty object keeps the default keys. See the merge rules below.
> - To make a note the home page, add `permalink: index`. The value `/` has no effect.
> - Quartz 5 resolves wikilinks with the `shortest` rule, as Obsidian does by default. Aliases also resolve links.
> - Read the default config before the first deploy. It loads Plausible analytics and adds Quartz links to the footer.
> - Quartz publishes all non-Markdown files in the content folder (`publishAssets: all`).
>
> **Deployment**
> - Examine the live site after a deploy. Here, a base URL in the wrong case did not stop the build, but the sitemap links returned 404.
> - Give `pages: write` and `id-token: write` only to the deploy job. The build job runs third-party code.

Merge rules for a config layer on top of `extends: default`:

```yaml
# Default config
links:
  GitHub: https://github.com/jackyzha0/quartz
  Discord Community: https://discord.gg/cRFFHYye7t

# Layer                  Result
# links: {}              Both default links stay (objects merge key by key).
# links: {GitHub: null}  Only "Discord Community" stays (null deletes a key).
# ignorePatterns: [a]    The list is only [a] (a list replaces the default list).
```

## Concepts

- [[Quartz]]
- [[GitHub Pages]]

---
type: concept
aliases: []
tags:
  - concept
  - static-hosting
---
# Quartz

> [!note] General background
> This definition is general background. The version facts are from the Quartz 5.5.0 source and docs.

Quartz is a static site generator for Markdown notes. It reads Obsidian syntax: wikilinks, callouts, embeds and Mermaid diagrams. The default site has a file explorer, full-text search, a graph view and backlinks.

| Item | Quartz 5 |
| --- | --- |
| Install | `git clone https://github.com/jackyzha0/quartz`, then `npm i`. Quartz is not an npm package. |
| Runtime | Node 22.22 or later |
| Config | `quartz.config.yaml`. Quartz 4 used `quartz.config.ts`. |
| Features | npm plugins, `@quartz-community/*` |
| Build | `npx quartz build -d <content-folder>` |

## Used in

- [[GitHub-Vault]]: Quartz 5.5.0 builds the vault. `quartz-community/action` clones Quartz at build time, so the repository holds only notes.
- [[GitHub-Vault]]: The build adds `permalink: index` to [[GitHub Projects Index]]. This makes the note the home page.
- [[GitHub-Vault]]: The `configuration` input of the action holds the config. It sets `analytics: null` and one footer link.

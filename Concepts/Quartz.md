---
type: concept
aliases: []
tags:
  - concept
  - static-hosting
---
# Quartz

> [!note] General background
> This definition is general background. The version facts come from the Quartz 5.5.0 source and docs.

Quartz is a static site generator for Markdown notes. It reads Obsidian Flavored Markdown: wikilinks, callouts, embeds and Mermaid diagrams. The default site has a file explorer, full-text search, a graph view and backlinks. Quartz is installed by cloning its repository, not from npm. Quartz 5 needs Node 22.22 or later. Its settings are in `quartz.config.yaml`, and its features are plugins from npm (`@quartz-community/*`).

## Used in

- [[GitHub-Vault]]: Quartz 5.5.0 builds this vault into the site at <https://brushnit.github.io/GitHub-Vault/>. The repository holds only notes. `quartz-community/action` clones Quartz at build time.
- [[GitHub-Vault]]: `permalink: index`, added on the build runner, makes [[GitHub Projects Index]] the home page.
- [[GitHub-Vault]]: the workflow passes the settings in the action's `configuration` input: no analytics, and one footer link.

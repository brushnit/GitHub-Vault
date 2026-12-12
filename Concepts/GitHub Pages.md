---
type: concept
aliases: []
tags:
  - concept
  - static-hosting
---
# GitHub Pages

> [!note] General background
> This definition is general background. It is not taken from the project source.

GitHub Pages is a hosting service for static files. It serves the files of a repository branch as a website. A repository that follows the user-site naming pattern is available at the root of the Pages host. The service needs no server code. It can also serve a site that a GitHub Actions workflow builds and uploads.

## Used in

- [[personal-site]]: GitHub Pages hosts the site. No workflow file and no build step exist. A push to the published branch makes the host serve the files as is.
- [[personal-site]]: The host serves `404.html` for unknown paths.
- [[personal-site]]: The online page loads a third-party static page, also on GitHub Pages, in an iframe.
- [[personal-site]]: The repository name follows the user-site pattern, so the site is at the root of the Pages host. Root-relative links work only at that root.
- [[GitHub-Vault]]: a GitHub Actions workflow builds the site with [[Quartz]] and deploys it as an artifact. The Pages source is "GitHub Actions", not a branch.
- [[GitHub-Vault]]: the site is a project site at `brushnit.github.io/GitHub-Vault/`. The repository part of the path is case-sensitive: `/github-vault/` returns 404.
- [[GitHub-Vault]]: the host sends `Cache-Control: max-age=600`, so a new deploy can take up to 10 minutes to show in a browser.

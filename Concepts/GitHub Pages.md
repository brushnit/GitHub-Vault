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

- [[personal-site]]: The Pages source is "GitHub Actions". A workflow with no build step uploads the repository as an artifact and deploys it. With this source and no workflow, every path returned 404.
- [[personal-site]]: The host serves `404.html` for unknown paths.
- [[personal-site]]: The page loads its own widget page, `widget/`, in a sandboxed iframe.
- [[personal-site]]: The repository name follows the user-site pattern, so the site is at the root of the Pages host. Root-relative links work only at that root. `404.html` uses them, because the host serves it at any URL depth.
- [[GitHub-Vault]]: A GitHub Actions workflow builds the site with [[Quartz]] and deploys it as an artifact. The Pages source is "GitHub Actions".
- [[GitHub-Vault]]: The site is a project site at `brushnit.github.io/GitHub-Vault/`. The repository part of the path is case-sensitive: `/github-vault/` returns 404.
- [[GitHub-Vault]]: The host sends `Cache-Control: max-age=600`. After a deploy, a browser can show the old page for up to 10 minutes.

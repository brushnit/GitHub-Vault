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

GitHub Pages is a hosting service for static files. It serves the files of a repository branch as a website. A repository that follows the user-site naming pattern is available at the root of the Pages host. The service needs no server code.

## Used in

- [[personal-site]]: GitHub Pages hosts the site. No workflow file and no build step exist. A push to the published branch makes the host serve the files as is.
- [[personal-site]]: The host serves `404.html` for unknown paths.
- [[personal-site]]: The online page loads a third-party static page, also on GitHub Pages, in an iframe.
- [[personal-site]]: The repository name follows the user-site pattern, so the site is at the root of the Pages host. Root-relative links work only at that root.

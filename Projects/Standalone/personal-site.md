---
type: project
group: Standalone
status: implemented
stack:
  - HTML
  - CSS
  - JavaScript
aliases:
  - Static personal site
tags:
  - project/standalone
  - tech/html
  - tech/css
  - tech/github-pages
source: PERSONAL_SITE_README
---
# personal-site

> [!abstract] Summary
> This project is a static personal site. It has no build step, no framework and no server code. [[GitHub Pages]] hosts it. One page adds a third-party profile widget in an iframe.

## Lineage and related

- [[GitHub Projects Index]]: this project has no hub. The index lists it as a standalone project.
- [[GitHub Pages]]: the hosting service for the site.

## Purpose

A static personal site. It has no build step, no framework and no server code. [[GitHub Pages]] hosts it.

| Page | Content |
| --- | --- |
| `index.html` | Profile, links, about text. |
| `online.html` | Same layout. It adds a third-party profile widget in an iframe. |

## Architecture

Plain HTML and CSS. One inline script is the only JavaScript.

Project root (file tree):

```
.
  index.html        Main page
  online.html       Page with the embedded profile widget
  404.html          Error page
  robots.txt        Crawler rules
  README.md         Repository readme (link text only)
  resources/
    index.css       Styles for index.html
    online.css      Styles for online.html
    pfp.png         Page icon
    resume.pdf      Linked from index.html
```

External dependencies: Google Fonts (DM Mono, Syne) and a third-party static page, also on GitHub Pages, that the online page loads in an iframe.

`README.md` (repository readme, full content):

```
[<SITE_NAME>](https://<USER>.github.io/)

Steam profile iframe: https://github.com/<WIDGET_OWNER>/steam-miniprofile
```

## Data flow

```mermaid
flowchart TD
    B["Browser"] --> GP["GitHub Pages"]
    GP --> H["HTML page"]
    H --> F["Google Fonts stylesheet"]
    H --> C["resources/index.css or online.css"]
    H --> I["resources/pfp.png (icon)"]
    H --> J["Inline script: set footer year"]
    H -->|"online.html only"| W["Iframe: third-party widget host"]
    H -->|"index.html only, new tab"| P["resources/resume.pdf"]
    H -->|"new tab, rel=noopener"| X["External profile links"]
```

The site has no forms, no API calls and no backend. The iframe runs in its own browsing context.

## Key modules

| File | Role |
| --- | --- |
| `index.html` | Hero block, about section, footer. |
| `online.html` | Same structure. It adds `.iframe-wrapper` with one iframe. |
| `resources/index.css` | Theme variables, base, layout, hero, contact lines, footer, responsive rules. |
| `resources/online.css` | Same as `index.css`. It adds the iframe rules (see diff below). |
| `404.html` | Error page with `noindex`. GitHub Pages serves it for unknown paths. |
| `robots.txt` | Disallows all crawlers. |

Layout structure (both pages):

```mermaid
flowchart TD
    body["body (flex column, min-height 100vh)"] --> main["div.main"]
    body --> footer["footer (margin-top auto)"]
    main --> wrap["div.iframe-wrapper (online.html only)"]
    main --> cc["div.center-column (max-width 860px)"]
    wrap --> ifr["iframe.pinned-iframe"]
    cc --> hero["section.hero"]
    cc --> about["section#about"]
    hero --> hc["div.hero-content: h1, p.lead, div.contact-line rows"]
    about --> ab["div: h2, p"]
```

`index.html` (skeleton, personal text replaced):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><SITE_NAME></title>
    <meta name="author" content="<AUTHOR>">
    <link rel="icon" href="/resources/pfp.png">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&family=Syne:wght@400;700;800&display=swap">
    <link rel="stylesheet" href="resources/index.css">
  </head>
  <body>
    <div class="main">
      <div class="center-column">
        <section class="hero">
          <div class="hero-content">
            <h1><NAME></h1>
            <p class="lead"><TAGLINE></p>
            <div class="contact-line">
              <span class="lbl">Resume</span>
              <a href="/resources/resume.pdf" target="_blank" rel="noopener">resume.pdf</a>
            </div>
          </div>
        </section>
        <section id="about">
          <div>
            <h2>Hello!</h2>
            <p><ABOUT_TEXT_WITH_ONE_br></p>
          </div>
        </section>
      </div>
    </div>
    <footer>
      <small><span id="year"></span> <NAME></small>
    </footer>
    <script>
      document.getElementById('year').textContent = new Date().getFullYear();
    </script>
  </body>
</html>
```

`online.html` (differences only: stylesheet link, iframe block, more contact rows):

```html
<link rel="stylesheet" href="resources/online.css">
...
<div class="main">
  <div class="iframe-wrapper">
    <iframe
      class="pinned-iframe"
      src="https://<WIDGET_HOST>/steam-miniprofile/?accountId=<PROFILE_ID>"
      name="myiFrame"
      scrolling="no"
    ></iframe>
  </div>
  <div class="center-column">
    ... same hero and about sections, with one contact-line per profile link ...
```

`404.html` (em dash characters in the source are replaced here):

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>404, Not Found</title>
  <meta name="robots" content="noindex">
  <link rel="stylesheet" href="resources/main.css">
</head>
<body>
  <main class="container" style="padding-top:6rem; text-align:center">
    <h1 style="font-size:2rem;margin-bottom:0.25rem">404, Page not found</h1>
    ...
    <p style="margin-top:1.25rem">
      <a class="btn" href="/">Return home</a>
    </p>
    ...
  </main>
</body>
```

> [!bug] Known defect
> `404.html` links to `resources/main.css`, which does not exist. The error page has no theme. It also uses a `.btn` class that no stylesheet defines.

`robots.txt`:

```
User-agent: *
Disallow: /
```

## Design decisions

| Decision | Detail |
| --- | --- |
| Plain HTML and CSS | The content is small and rarely changes. A build tool adds cost and no value. |
| Dark theme only | One `:root` block holds the colors. There is no light theme and no `prefers-color-scheme` rule. |
| Fonts | DM Mono for the body, Syne for headings. Each rule has a generic fallback. |
| Two stylesheets | They share most rules. Only the iframe rules differ. This duplicates code. |
| No indexing | `robots.txt` disallows all crawlers. |
| Widget | A static page with a query parameter. It needs no API key on this site. |

`resources/index.css` (theme variables, base, footer):

```css
:root {
  --bg:      #0d0f12;
  --surface: #151820;
  --border:  #1e2330;
  --muted:   #4a5268;
  --text:    #c9cdd8;
  --heading: #eceef4;
  --accent:  #5b8af0;
  --accent2: #3de0b0;
}
body {
  background: var(--bg);
  color: var(--text);
  font-family: 'DM Mono', monospace;
  font-size: 14px;
  line-height: 1.8;
  margin: 0;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
footer {
  width: 100%;
  margin-top: auto;
  background: var(--surface);
  border-top: 1px solid var(--border);
  ...
  flex-shrink: 0;
}
```

> [!bug] Known defect
> The stylesheet has a `main` selector but the pages use `div.main`. The `div.main` element has no rule.

`resources/index.css` (layout, section divider, hero glow):

```css
.center-column {
  flex: 1;
  width: 100%;
  max-width: 860px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  overflow: hidden;
}
section::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0;
  width: 100%;
  height: 1px;
  background: var(--border);
  pointer-events: none;
}
section:last-child::after { display: none; }
.hero::before {
  content: '';
  position: absolute;
  top: -120px;
  right: -120px;
  width: 480px;
  height: 480px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(91,138,240,0.07) 0%, transparent 70%);
  pointer-events: none;
}
.hero h1 {
  ...
  font-size: clamp(36px, 6vw, 64px);
}
```

`resources/index.css` (responsive rules, two breakpoints):

```css
@media (max-width: 860px) {
  .center-column { padding: 0 16px; }
  .hero { padding: 40px 0 60px; }
  .hero-content { max-width: 100%; }
}

@media (max-width: 480px) {
  body { font-size: 13px; }
  .hero { padding: 28px 0 48px; }
  .hero h1 { font-size: clamp(28px, 8vw, 48px); margin-bottom: 14px; }
  .hero .lead { font-size: 13px; margin-bottom: 24px; }
  .contact-line { flex-wrap: wrap; gap: 6px; }
  h2 { font-size: 22px; }
  section { padding: 36px 0; }
  #about p br { display: none; }
}
```

`resources/online.css` (iframe rules, added to the same file):

```css
/* ── Iframe ── */
.iframe-wrapper {
  position: fixed;
  left: 24px;
  top: 24px;
  z-index: 100;
}
.pinned-iframe {
  display: block;
  border: 0;
  width: 75vh;
  height: 100vh;
  overflow: hidden; }

/* inside @media (max-width: 860px) */
  .iframe-wrapper {
    position: static;
    display: flex;
    justify-content: center;
    padding: 24px 16px 0;
  }

/* inside @media (max-width: 480px) */
  .iframe-wrapper { padding: 16px 16px 0; }
  .pinned-iframe { width: 100%; max-width: 300px; height: 400px; }
```

## Setup and run

Requirement: a modern browser. Internet access is needed for the fonts and the iframe.

Root-relative links (`/resources/pfp.png`, `/resources/resume.pdf`) need a server whose root is the repository folder. Run this command in that folder:

```
python -m http.server 8000
```

Open `http://localhost:8000/` and `http://localhost:8000/online.html`.

Deployment flow (no workflow file, no build):

```mermaid
flowchart LR
    A["Edit files"] --> B["Commit"]
    B --> C["Push to the published branch"]
    C --> D["GitHub Pages serves the files as is"]
    D --> E["Check both pages"]
```

The repository name follows the user-site pattern. The site is available at the root of the Pages host.

> [!success] Lessons learned
> - A static site is enough for a profile page. It has no build to break and no server to maintain.
> - Two near-identical CSS files cause drift. A shared base file plus a small page file is easier to keep in sync.
> - Root-relative paths work on the user-site root. They break from a sub-path or from a local file. Relative paths work in all cases.
> - `404.html` links to `resources/main.css`, which does not exist. The error page has no theme. It also uses a `.btn` class that no stylesheet defines.
> - A relative stylesheet path on an error page breaks for nested URLs. Use an existing stylesheet with a root-relative path.
> - A third-party iframe gives a feature with no backend. The cost is a runtime dependency. If the host is down, the widget is blank.
> - A fixed iframe sized with `vh` needs a mobile fallback. Moving it into normal flow below 860px fixed the overlap.

## Concepts

- [[GitHub Pages]]

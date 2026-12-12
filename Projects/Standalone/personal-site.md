---
type: project
group: Standalone
status: implemented
stack:
  - HTML
  - CSS
  - JavaScript
  - GitHub Actions
aliases:
  - Static personal site
tags:
  - project/standalone
  - tech/html
  - tech/css
  - tech/github-pages
  - tech/github-actions
source: PERSONAL_SITE_README
---
# personal-site

> [!abstract] Summary
> A static personal site: one page, an error page and a Steam profile widget. It has no build step and no server code. A GitHub Actions workflow publishes the repository as is on [[GitHub Pages]] at <https://brushnit.github.io/>.

## Lineage and related

- [[GitHub Projects Index]]: this project has no hub. The index lists it as a standalone project.
- [[GitHub Pages]]: the hosting service.
- [[GitHub-Vault]]: the docs site that the page links to. It uses the same Pages deploy pattern, with a Quartz build added.
- Versions up to v2.0 had a second page for the widget and a `resources/` folder. The 2026-12 refactor merged them into one page and `assets/`.

## Purpose

One screen with a name, a tagline, four links (Steam, GitHub, résumé, docs) and a Steam profile card.

## Architecture

```text
.
  .github/workflows/pages.yml   Deploy workflow
  index.html                    The page
  404.html                      Error page, served for unknown paths
  assets/
    css/style.css               One stylesheet for both pages
    docs/resume.pdf             Linked from the page
    img/favicon.png             Page icon
  widget/index.html             Steam mini profile, loaded in a sandboxed iframe
  README.md                     Links and credits
  .gitignore                    Ignores unused/ folders
```

Runtime dependencies:

| Dependency | Used by | If it fails |
|---|---|---|
| Google Fonts (Archivo, DM Mono) | Both pages | Fallback fonts |
| Steam `shared_global.css` | Widget | The card has no Steam styles |
| Third-party CORS proxy | Widget | The frame stays empty |

## Data flow

```mermaid
flowchart TD
    B["Browser"] --> GP["GitHub Pages"]
    GP --> I["index.html"]
    I --> F["Google Fonts"]
    I --> C["assets/css/style.css"]
    I --> IF["Sandboxed iframe: widget/?steamId=STEAM_ID64"]
    IF --> SC["Steam shared_global.css"]
    IF -->|"fetch, Origin: null"| P["CORS proxy"]
    P --> M["steamcommunity.com/miniprofile/STEAM_ID64"]
    M -->|"card HTML"| IF
    IF --> T["Replace the level row with the workshop row from a template"]
    IF --> Z["Scale the card to fit the frame"]
```

## Key modules

### index.html

```mermaid
flowchart TD
    body["body (flex column, 100dvh)"] --> main["main.page (max 860px, overflow hidden)"]
    body --> footer["footer (year set by an inline script)"]
    main --> hero["section.hero (glow ::before, divider ::after)"]
    main --> sp["section.steam-profile"]
    hero --> d["div: h1, p.lead, 4 x div.link-row"]
    sp --> ifr["iframe (fills the space left)"]
```

```html
<div class="link-row">
  <span class="label">Docs</span>
  <a href="https://brushnit.github.io/GitHub-Vault/" target="_blank" rel="noopener">brushnit.github.io/GitHub-Vault</a>
</div>
...
<section class="steam-profile">
  <!-- The widget inserts HTML from a third-party proxy. The sandbox keeps it out of this page. -->
  <iframe
    title="Steam mini profile"
    src="widget/?steamId=<STEAM_ID64>"
    sandbox="allow-scripts allow-popups allow-popups-to-escape-sandbox"
    loading="lazy"></iframe>
</section>
```

### widget/index.html

Adapted from an MIT-licensed Steam miniprofile widget (credits in `README.md`): no jQuery, one URL parameter. The page has `noindex, nofollow` and `referrer: no-referrer`.

```html
<!-- Replaces the Steam Level row. Steam cannot be queried for this from the browser (no CORS), so it is fixed here. -->
<template id="workshop-item">
  <a class="miniprofile_featuredcontainer" href="https://steamcommunity.com/sharedfiles/filedetails/?id=<WORKSHOP_ID>" target="_blank" rel="noopener">
    <img class="badge_icon workshop_icon" src="<WORKSHOP_IMAGE_URL>" alt="">
    <div class="description">
      <div class="name"><WORKSHOP_TITLE></div>
      <div class="xp">Workshop item</div>
    </div>
  </a>
</template>
```

```js
const CARD_SCALE = 0.6; // share of the largest fitting size the card uses
const MIN_ZOOM = 0.3;
const MAX_ZOOM = 1.8;

const steamId = new URLSearchParams(window.location.search).get('steamId'); // SteamID64
const miniprofileUrl = encodeURIComponent(`https://steamcommunity.com/miniprofile/${steamId}`);
const proxyUrl = `https://<CORS_PROXY>/api/hello?url=${miniprofileUrl}&l=english`; // l: card language

// On failure the frame stays empty.
if (steamId) {
  fetch(proxyUrl)
    .then((response) => {
      if (!response.ok) throw new Error(`proxy returned HTTP ${response.status}`);
      return response.text();
    })
    .then(showCard)
    .catch((error) => console.error('Steam mini profile not loaded:', error));
}

function showCard(html) {
  const profile = document.getElementById('profile');
  profile.innerHTML = html;
  const card = profile.querySelector('.miniprofile_container');
  if (!card) return;

  card.querySelector('.friendPlayerLevel')?.closest('.miniprofile_featuredcontainer')?.remove();
  card.querySelector('.miniprofile_detailssection')?.append(document.getElementById('workshop-item').content.cloneNode(true));

  // Clicking the card opens the Steam profile. Links inside it keep their own target.
  card.addEventListener('click', (event) => {
    if (!event.target.closest('a')) window.open(`https://steamcommunity.com/profiles/${steamId}`, '_blank', 'noopener');
  });

  const fitCard = () => {
    card.style.zoom = 1;
    const fitScale = Math.min(window.innerWidth / card.offsetWidth, window.innerHeight / card.offsetHeight);
    card.style.zoom = Math.min(Math.max(CARD_SCALE * fitScale, MIN_ZOOM), MAX_ZOOM);
  };
  fitCard();
  window.addEventListener('resize', fitCard);
  window.addEventListener('load', fitCard);
}
```

### assets/css/style.css

| Viewport | Layout | Steam frame |
|---|---|---|
| Landscape, wider than 600px, taller than 520px | One screen, no scroll | Fills the space left |
| Up to 600px wide, portrait, or up to 520px tall | The page scrolls | 420px |
| Up to 480px wide | Smaller text, link rows wrap | 420px |

```css
:root {
  --bg:               #0d0f12;
  --surface:          #151820;
  --border:           #1e2330;
  --text:             #c9cdd8;
  --text-muted:       #79839f; /* WCAG AA: 5.1:1 on --bg, 4.7:1 on --surface */
  --heading:          #eceef4;
  --accent:           #5b8af0;
  --accent-secondary: #3de0b0;
}

/* ── Responsive (keep last: these rules override the ones above) ── */
@media (max-width: 860px) {
  .page { padding: 0 16px; }
}

/* Phones, portrait and very short windows: let the page scroll */
@media (max-width: 600px), (orientation: portrait), (max-height: 520px) {
  body { height: auto; min-height: 100dvh; }
  .hero { padding: 32px 0; }
  .hero h1 { font-size: clamp(28px, 8vw, 48px); margin-bottom: 14px; }
  .lead { margin-bottom: 24px; }
  .link-row { margin-bottom: 12px; }
  .steam-profile { flex: none; }
  iframe { flex: none; height: 420px; }
}

@media (max-width: 480px) {
  body { font-size: 13px; }
  .lead { font-size: 13px; }
  .link-row { flex-wrap: wrap; gap: 6px; }
}
```

### 404.html

GitHub Pages serves it for every unknown path, at any URL depth, so all its asset paths are root-relative.

```html
<meta name="robots" content="noindex">
<link rel="icon" type="image/png" href="/assets/img/favicon.png">
<link rel="stylesheet" href="/assets/css/style.css">
...
<main class="page not-found">
  <h1>404: Page not found</h1>
  <p>This page does not exist.</p>
  <p><a href="/">Return home</a></p>
</main>
```

### .github/workflows/pages.yml

See [[#Deployment]] under Lessons learned.

## Design decisions

| Decision | Detail |
|---|---|
| No build | Plain HTML, CSS and one script per page. Nothing to compile, nothing to break. |
| One stylesheet | `index.html` and `404.html` share `assets/css/style.css`. |
| Widget in its own page | Third-party HTML runs in a sandboxed iframe without `allow-same-origin`. |
| CORS proxy | Steam sends no CORS headers, so the browser cannot read the card directly. |
| Fixed workshop row | The featured item cannot be read from the browser. A `<template>` holds it. |
| One screen on desktop | `body` is a `100dvh` flex column. `.page` has `overflow: hidden`. The frame takes the space left. |
| 420px frame on small, portrait or short screens | The page scrolls instead of shrinking the card. |
| Fonts | Archivo at 125% width and weight 800 for headings. DM Mono for the text. |
| Indexing | No `robots.txt`, so the site can be indexed. The widget page and `404.html` are `noindex`. |

## Setup and run

```mermaid
flowchart LR
    A["Edit files"] --> B["Commit"]
    B --> C["Push to main"]
    C --> D["Workflow uploads the repository as a Pages artifact"]
    D --> E["GitHub Pages serves it"]
    E --> F["Check the live files"]
```

Local preview: serve the repository root with any static file server. `404.html` uses root-relative paths, so it shows its styles only from the server root.

## Lessons learned

> [!info] Context
> A cleanup pass in 2026-12 had to keep the output pixel-identical. After it, the site moved to a [[GitHub Pages]] deploy from a GitHub Actions workflow.

### Site design

- A static site is enough for a profile page. It has no build to break and no server to maintain.
- Use one shared stylesheet. Two near-identical stylesheets drifted apart in earlier versions.
- Root-relative paths work only at the root of a user site. An error page needs them, because the host serves it at any URL depth. Relative paths work everywhere else.
- A third-party widget gives a feature with no backend. The cost is runtime dependencies: if the proxy is down, the frame is empty.

### CSS

- Two rules with the same specificity: the later rule wins. Put `@media` blocks at the end of the file. Base rules that come after them cancel them, and nothing warns you.

```css
@media (orientation: portrait) { iframe { flex: none; height: 420px; } }
iframe { flex: 1; } /* comes later, so the 420px never applies */
```

- `flex: 1` (basis `0%`) in a container with no definite height falls back to the content size. For an `<iframe>`, that is the browser default of 150px.
- A flex item with `overflow` other than `visible` already has a minimum size of 0, so `min-height: 0` next to `overflow: hidden` does nothing.
- `position: relative` changes paint order: positioned boxes paint after in-flow boxes. Two changes that "look the same" changed pixels: removing `position: relative`, and replacing a pseudo-element divider with `box-shadow: inset`.
- An underline uses the color of the element that sets it. Text inside an `<a>` keeps a link-colored underline even if the child sets its own color. Remove it on the `<a>`: `text-decoration: none`.

### HTML

- Load third-party HTML in a sandboxed iframe. Do not add `allow-same-origin`: together with `allow-scripts`, it removes the sandbox.
- A sandboxed frame has an opaque origin. Its requests send `Origin: null`, so the API must answer with `Access-Control-Allow-Origin: *`.
- Put fixed markup that a script inserts in a `<template>`, not in a chain of `createElement` calls.

```html
<template id="item">
  <a class="row" href="<URL>" target="_blank" rel="noopener"><img src="<IMG>" alt=""><span>Title</span></a>
</template>
<script>
  target.append(document.getElementById('item').content.cloneNode(true));
</script>
```

- An `<a>` with no `href` is a placeholder. It must not have `target` or `rel`. The iframe `scrolling` attribute is obsolete. Hide overflow inside the framed page.

### Testing a "no visible change" refactor

Measure and compare pixels. Do not trust that a CSS rule does what it says. The mobile defect above was found by measuring element sizes at several viewport sizes.

```mermaid
flowchart LR
    A["Site copy: before"] --> S["Local static server"]
    B["Site copy: after"] --> S
    P["Stub server: saved API responses and images"] --> S
    S --> H["Headless Chromium: one screenshot per viewport"]
    H --> D["Pixel diff: before vs after"]
```

- Take the baseline twice and compare the two runs. Images loaded from the network made the first baseline unstable. Serve them from the stub instead.
- A stub for third-party calls also keeps real account IDs out of test traffic.
- Headless Chromium has a minimum window width of about 500px. For phone sizes, load the page in an iframe of the target size, inside a wrapper page.

```bash
chrome --headless=new --hide-scrollbars --window-size=1280,720 \
  --virtual-time-budget=8000 --screenshot=out.png http://localhost:8000/
chrome --headless=new --virtual-time-budget=8000 \
  --dump-dom "http://localhost:8000/widget/?steamId=<ID>" > dom.html
```

```python
from PIL import Image, ImageChops
diff = ImageChops.difference(Image.open(a).convert("RGB"), Image.open(b).convert("RGB"))
print(diff.getbbox())  # None: identical. Otherwise: the box that changed.
```

### Deployment

- If the Pages source is "GitHub Actions", nothing is served until a workflow deploys. With this source and no workflow, every path returned 404.
- `actions/upload-pages-artifact` leaves out `.git`, `.github` and dotfiles by default. `.nojekyll` has no effect with this source.
- Minimal workflow for a static site with no build step (`.github/workflows/pages.yml`). [[GitHub-Vault]] uses the same pattern with a Quartz build added.

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v5
```

- Check the live site, not only the run status. Compare the served files with the commit, and check that removed paths return 404.

```bash
for p in index.html 404.html assets/css/style.css; do
  curl -s "https://brushnit.github.io/$p?cb=$(date +%s)" | cmp -s - <(git show "HEAD:$p") \
    && echo "ok $p" || echo "DIFF $p"
done
curl -s -o /dev/null -w '%{http_code}\n' https://brushnit.github.io/no-such-page  # expect 404
```

### Git

- Fetch and compare before a push. Here the remote had commits that the local clone did not have.

```bash
git fetch origin
git rev-list --left-right --count main...origin/main  # prints: ahead behind
```

- To publish the local tree, keep the remote commits in history and avoid a force push, merge with the `ours` strategy. Then check that the tree did not change.

```mermaid
flowchart LR
    B["Common base"] --> L["Local commits (tested)"]
    B --> R["Remote commits"]
    L --> M["merge -s ours: tree = local tree"]
    R --> M
    M --> P["Normal push (fast-forward)"]
```

```bash
TESTED=$(git rev-parse HEAD)
git merge -s ours origin/main -F msg.txt  # merge cannot read the message from stdin (-F -)
git diff --stat "$TESTED" HEAD            # must print nothing
git push origin main
```

## Concepts

- [[GitHub Pages]]

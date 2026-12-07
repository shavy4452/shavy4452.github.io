# Sarvesh Singh — portfolio

A single-page portfolio for SOAR, security automation and AI security engineering
roles. It is plain HTML, CSS and JavaScript in one file: no build step, framework,
dependencies, trackers or external requests.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: content, styles and scripts |
| `Sarvesh_Singh_Resume.pdf` | Downloadable resume (phone number removed) |
| `assets/headshot.webp` | Profile photo |
| `assets/og.png` | Link-preview image for LinkedIn, X, Slack and others (1200x630) |
| `assets/favicon.svg` | Browser tab icon |
| `assets/projects/*.svg` | Illustrative project diagrams shown on each card and in its case study (generic flows, no real data) |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Publish on GitHub Pages (https://shavy4452.github.io)

1. Sign in to GitHub as **shavy4452**.
2. Create a **public** repository named exactly **`shavy4452.github.io`**
   (or rename the existing `sarveshsingh.github.io` repository to that name in
   Settings → General). If it already exists, review its contents before
   replacing anything.
3. Upload the **contents** of this folder to the repository root (not inside a
   subfolder). Keep the `assets` folder. Make sure `.nojekyll` is included; if
   the web uploader hides it, add an empty file with that name.
4. Commit to the `main` branch.
5. Open **Settings → Pages → Build and deployment**, choose **Deploy from a
   branch**, select **main** and **/(root)**, then **Save**.
6. Wait for the deployment (Actions tab) to finish, then open
   **https://shavy4452.github.io/**.

Using Git instead of the web uploader:

```bash
git clone https://github.com/shavy4452/shavy4452.github.io.git
# copy every file from this folder into the clone, then:
cd shavy4452.github.io
git add -A
git commit -m "Publish portfolio"
git push
```

### Hosting under a different address

If the site lives at another URL (for example a project repository such as
`https://shavy4452.github.io/portfolio/` or a custom domain), every page link
still works because paths are relative. Update the absolute URLs used by search
engines and link previews:

- `index.html`: `canonical`, `og:url`, `og:image`, `twitter:image` and the
  JSON-LD `url` and `image`.
- `robots.txt` and `sitemap.xml`.

## Preview locally

Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Editing content

All text lives in `index.html`, grouped by section with comments
(`Hero`, `Impact`, `Work`, `Experience`, `Skills`, `Recognition`, `Education`,
`Contact`). Case-study details are in the `<template id="case-...">` blocks near
the end of the file; each card's button points to one with `data-case`.

- Impact numbers: the visible value and the `data-count` attribute must match.
- Filters: each card's `<li data-tags="...">` uses `soar`, `ai`, `detection`
  or `intel`.
- Resume: replace `Sarvesh_Singh_Resume.pdf` with a new export. **Remove the
  phone number before exporting**; this file is public.
- Link preview: replace `assets/og.png` with any 1200x630 image.

## Built-in behaviour

- Dark theme by default; follows the visitor's light-mode preference; the
  toggle remembers the choice.
- Animated threat-graph background, decrypting text, terminal typing, count-up
  metrics, card tilt, scroll reveal and animated flow diagrams. They play by
  default (many work laptops have Windows animation effects switched off, which
  would otherwise hide them); the pause/play button in the header turns them
  off or on and remembers the choice. All text is in the HTML,
  so it remains readable without JavaScript.
- Case studies open in an accessible modal: keyboard focus is kept inside, Esc
  closes it and focus returns to the card.
- The contact form opens the visitor's email app; nothing is sent or stored by
  the site.

## Confidentiality

Projects are described generically. Do not add client names, internal
hostnames, ticket numbers, screenshots of real dashboards, real data or
internal configuration.

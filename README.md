# Brand Proposal Sheet Builder

A single-page tool for filling in the TagPro brand-proposal template. Drop logo files
onto the dashed zones (or click to browse), set the game name and proposer, and
download the populated sheet as a 1920×1080 PNG.

Everything runs client-side in the browser — no server, no uploads. Images never
leave the visitor's machine.

## Slots

- **Primary mark** — the mark on its own, on dark
- **Vertical lockup** — icon over wordmark, portrait
- **Alternate mark** — simplified mark, badge, or monogram
- **Horizontal lockup** — icon + wordmark, full width
- **Light check** — dark-on-light version
- **Small size** — one master icon rendered at 16 / 32 / 64 px
  (use the *upload small-size icon* button to fill all three at once)

Accepted formats: PNG, SVG, JPEG, WebP, AVIF.

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo: **Settings → Pages → Source: Deploy from a branch**, pick
   `main` and `/ (root)`, save.
3. The site goes live at `https://<user>.github.io/<repo>/`.

No build step — `index.html` is the whole app (the `html-to-image` export
library and the IBM Plex Mono font load from CDNs at runtime).

## Local preview

```bash
python3 -m http.server 8123
```

Then open <http://localhost:8123/>.

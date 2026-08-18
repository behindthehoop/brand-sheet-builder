# Brand Proposal Sheet Builder

A single-page tool for filling in the TagPro brand-proposal template. Drop logo files
onto the dashed zones (or click to browse), set the game name and proposer, and
download the populated sheet as a 1920×1080 PNG.

Everything runs client-side in the browser — no server, no uploads. Images never
leave the visitor's machine.

## Slots

- **Primary mark** — the mark on its own, on dark
- **Wordmark** — the name alone
- **Vertical lockup** — auto-built from primary (60%) stacked over wordmark (40%),
  or upload a complete lockup of your own
- **Horizontal lockup** — auto-built from primary + wordmark side by side at equal
  height, or upload a complete lockup of your own
- **Light check** — dark-on-light version
- **Small size** — the primary mark at 16 / 32 / 64 px by default; drop onto a
  box (or click it) to override a size

Hover a filled zone and hit **×** to remove an upload — lockups fall back to the
auto-built version.

## Auto-trim

Uploads are cropped to their artwork on the way in, so logos exported with wide
margins don't float in their zone or blow out the lockup spacing. Transparent
padding is trimmed on alpha; a fully opaque image is trimmed against a uniform
border color sampled from its corners. Images without a clear border (full-bleed
art, gradients) are left untouched. Uncheck **auto-trim padding** in the toolbar
to use files exactly as uploaded.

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

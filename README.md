# Jakob Schlusche — personal website

Minimal personal site. Plain HTML/CSS, no build step, no dependencies. Font: DM Mono (self-hosted, SIL Open Font License — see `OFL.txt`).

## Files

- `index.html` — landing page: name + title on the left, INFO / CV / CONTACT on the right, vertically centered; hovering the name shows `photo.jpg` in the center of the page
- `info.html` — info page (placeholder text, edit me); the INFO link shows blue here
- `styles.css` — all styling (font, sizes, gaps, colors in `:root`)
- `dm-mono-latin.woff2`, `dm-mono-latin-ext.woff2` — DM Mono font files, loaded by `styles.css`
- `OFL.txt` — font license
- `photo.jpg` — photo shown when hovering the name on the home page
- `cv.pdf` — served when clicking CV (currently a placeholder — replace with the real PDF, keep the file name `cv.pdf`)
- `favicon.svg` — browser tab icon

On screens narrower than 768px everything stacks into one left-aligned column, each element on its own line.

## Edit

- **Info text:** edit the paragraph in `info.html`
- **CV:** replace `cv.pdf` with your own PDF (same file name). On github.com: open `cv.pdf`, delete it, then *Add file → Upload files* and upload your PDF named `cv.pdf`
- **Photo:** replace `photo.jpg` with another image (same file name) to change the hover photo
- **Contact email:** search for `hello@jakobschlusche.com` in `index.html` and `info.html`
- **Name / title:** edit the left-hand group in `index.html` and `info.html`
- **Font:** change `--font` in `styles.css` (`:root`), or replace the woff2 files and update the `@font-face` blocks at the top of `styles.css`
- **Sizes / spacing / colors:** `--fs` (font size), `--gap`, `--sides`, `--hover` in `styles.css`; the narrow-screen column layout is the `@media (max-width: 768px)` block at the bottom of `styles.css`

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit <http://localhost:8000>.

## Hosting

Live at `https://jakobschlusche.com` via GitHub Pages (repo **Settings → Pages**, custom domain `jakobschlusche.com`, source branch `main` / `(root)` — pushes to `main` rebuild automatically). DNS is managed at Cloudflare (A records → GitHub Pages IPs, `www` CNAME, DNS only). Email `hello@jakobschlusche.com` is forwarded to Gmail via Cloudflare Email Routing (MX + SPF records at Cloudflare).

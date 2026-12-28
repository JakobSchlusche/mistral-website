# Jakob Schlusche — personal website

Minimal personal site. Plain HTML/CSS, no build step, no dependencies. Font: DM Mono (self-hosted, SIL Open Font License — see `fonts/OFL.txt`).

## Files

- `index.html` — landing page: name + title on the left, INFO / CV / CONTACT on the right, vertically centered
- `info.html` — info page (placeholder text, edit me)
- `styles.css` — all styling (font, sizes, gaps, colors in `:root`)
- `fonts/` — DM Mono woff2 files + OFL license
- `cv.pdf` — served when clicking CV (currently a placeholder — replace with the real PDF, keep the file name `cv.pdf`)
- `favicon.svg` — browser tab icon
- `CNAME` — custom domain for GitHub Pages

## Edit

- **Info text:** edit the paragraph in `info.html`
- **CV:** replace `cv.pdf` with your own PDF (same file name). On github.com: open `cv.pdf`, delete it, then *Add file → Upload files* and upload your PDF named `cv.pdf`
- **Contact email:** search for `hello@jakobschlusche.com` in `index.html` and `info.html`
- **Name / title:** edit the left-hand group in `index.html` and `info.html`
- **Font:** change `--font` in `styles.css` (`:root`), or drop new woff2 files into `fonts/` and update the `@font-face` blocks at the top of `styles.css`
- **Sizes / spacing / colors:** `--fs` (font size), `--gap`, `--sides`, `--hover` in `styles.css`

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit <http://localhost:8000>.

## Deploy with GitHub Pages (free)

1. Repo **Settings → Pages → Build and deployment → Source: "Deploy from a branch" → Branch: `main` / `(root)` → Save**
2. The `CNAME` file already points Pages at `jakobschlusche.com`
3. At your domain registrar, set DNS for `jakobschlusche.com`:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` → `jakobschlusche.com`
4. Back in **Settings → Pages**, set the custom domain to `jakobschlusche.com` and enable **Enforce HTTPS** (DNS + certificate can take up to 24h)

Until the domain is connected, the site is live at `https://jakobschlusche.github.io/mistral-website/`.

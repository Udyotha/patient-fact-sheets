# Fact sheets – QR code site

Each fact sheet PDF gets a short link and a QR code. Scanning a code opens that PDF.

- Site: https://district-general-hospital-horana.pages.dev
- Link format: `https://district-general-hospital-horana.pages.dev/fs/<slug>` → redirects to `/pdfs/<slug>.pdf`

## What's in here

| Path | What it is | Published? |
|---|---|---|
| `public/pdfs/` | The PDFs, renamed to `<slug>.pdf` | Yes |
| `public/_redirects` | Short link → PDF mapping (generated) | Yes |
| `public/_headers` | Keeps PDFs out of search engines | Yes |
| `public/index.html` | Searchable list of all sheets (generated) | Yes |
| `factsheets.csv` | **Master list**: slug, title, original filename | No |
| `qr/svg/` | Plain QR codes (best for print / design tools) | No |
| `qr/png/` | QR codes with the title underneath, ready to print | No |
| `qr/all-qr-codes-A4.pdf` | All codes on A4 sheets, for testing and cutting out | No |
| `scripts/build.mjs` | Regenerates `_redirects`, `index.html` and SVG QR codes from the CSV | No |
| `site.config.json` | The base URL baked into the QR codes | No |

## Deploy (first time)

1. Push this folder to a **private** GitHub repo.
2. Cloudflare dashboard → **Workers & Pages** → Create → **Pages** → Connect to Git → pick the repo.
3. Project name: `district-general-hospital-horana`
   Framework preset: **None** · Build command: *(leave empty)* · Build output directory: **`public`**
4. Deploy, then open `https://district-general-hospital-horana.pages.dev/fs/ankle-sprain` to check.
5. Scan a few codes from `qr/all-qr-codes-A4.pdf` on an iPhone and an Android phone **before printing anything**.

> If Cloudflare gives the project a different address (e.g. with a random suffix), update `site.config.json`
> and regenerate the QR codes before printing.

## Updating a fact sheet

Replace `public/pdfs/<slug>.pdf` with the new version (same filename) and push. The QR code stays the same.
Cloudflare redeploys in about a minute; phones may show the old version for up to an hour because of caching.

## Adding a new fact sheet

1. Copy the PDF to `public/pdfs/<new-slug>.pdf` (lowercase letters, digits and hyphens only; must be under 25 MiB).
2. Add a row to `factsheets.csv`.
3. Run:
   ```
   npm install qrcode   # first time only
   node scripts/build.mjs
   ```
   This updates `_redirects` and `index.html` and writes the new QR code to `qr/svg/`.
4. Push.

**Never change or remove an existing slug** — it is printed inside a QR code somewhere.

## Printing tips

- Print QR codes at least **3 cm** wide; use the SVG files for the sharpest result.
- Keep the white border around the code.
- Black on white only — no low-contrast colours behind the code.

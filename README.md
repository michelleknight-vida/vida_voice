# The Vida Voice — internal newsletter (August 2026)

Static one-page site. No build step, no dependencies.

## Contents
- `index.html` — the entire newsletter (all styling inline)
- `logos/` — images used by the page (competitor logos, section icons, header graphic)
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Publish on GitHub Pages

1. **Create the repo.** github.com → **+** (top right) → **New repository**. Name it `vida-voice`. On the free plan the repo must be **Public** for Pages to work (Pages on private repos requires a paid plan).
2. **Upload the files.** On the new empty repo page click **uploading an existing file**. Unzip this package and drag in `index.html`, `.nojekyll`, `README.md`, **and the `logos` folder itself** — drag the folder, not the loose files, so the `logos/` path is preserved. Click **Commit changes**.
3. **Turn on Pages.** Repo → **Settings** → **Pages**. Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)** → **Save**.
4. **Wait ~1 minute**, reload Settings → Pages. It shows your live URL: `https://<your-username>.github.io/vida-voice/`

## Embed in Google Sites
Google Sites → **Insert** → **Embed** → **By URL** → paste the Pages URL. Set the embed to full width and a tall height (~3000 px) so it doesn't scroll inside a small frame.

## Monthly updates
Open `index.html` in the repo → pencil icon (**Edit this file**) → change copy → **Commit changes**. Pages redeploys in under a minute.
To swap an image, upload a new file with the **same filename** into `logos/` (Add file → Upload files) and commit.

## Troubleshooting
- **Images missing:** the `logos` folder didn't upload as a folder — repo → **Add file → Upload files** → drag the folder in again.
- **404:** Pages isn't enabled yet, or the branch/folder in Settings → Pages is wrong (must be `main` / root).
- **Fonts look off:** Poppins and Inter load from Google Fonts, so the page needs internet access.

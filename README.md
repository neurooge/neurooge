# Neurooge — Landing Site

Single-page website for **Neurooge**, an AI/LLM company working on early detection of Alzheimer's disease through speech and language analysis.

## What's in here

- `index.html` — the entire site. HTML, CSS, and JS in one file, zero build step, zero dependencies beyond Google Fonts.
- `.nojekyll` — tells GitHub Pages to serve files as-is without Jekyll processing.

## Sections

1. **Hero** — interactive neural network canvas + core thesis
2. **Problem** — the silent pre-clinical phase, with three stats
3. **Approach** — 4-step pipeline (Listen → Embed → Detect → Improve)
4. **Vision / Roadmap** — near / medium / long term milestones
5. **Why Now** — founding thesis card
6. **Contact** — placeholder (coming soon)

## Deploy to GitHub Pages in 3 steps

1. **Create a new GitHub repository** (e.g. `neurooge` or `neurooge.github.io`).

2. **Push these files to the `main` branch:**
   ```bash
   git init
   git add .
   git commit -m "Initial Neurooge site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

3. **Enable Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Under *Source*, pick **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Save. Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/` within a minute.

## Using a custom domain (e.g. `neurooge.com`)

1. Add a file called `CNAME` in the repo root containing just your domain:
   ```
   neurooge.com
   ```
2. At your domain registrar, point DNS to GitHub Pages:
   - `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - or `CNAME` for `www` → `YOUR_USERNAME.github.io`
3. In repo Settings → Pages, enter the custom domain and tick *Enforce HTTPS* once the cert provisions.

## Customizing

- **Add a contact email or form** when ready: search `Contact · Coming Soon` in `index.html`.
- **Tweak the accent color:** change `--accent: #d4ff3a` at the top of the `<style>` block.
- **Update stats/milestones/copy:** all content lives in plain HTML — search and replace.

## License

© 2026 Neurooge. All rights reserved.

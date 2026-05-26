# MergedX HVAC Command Center

Single-file web app for manual HVAC contractor lead scoring used by the MergedX BDR team. Zero backend, localStorage persistence, full CSV/JSON round-trip, per-prospect GTM strategy engine driven by the verified MergedX HVAC deep-research playbook.

**Current version:** v5.1

## What's inside

Everything is in one file — `index.html` — including all CSS and JS inline. No build step, no dependencies, no install.

- 19-signal scoring across three axes (Affordability / Intent / Need)
- Three-tier classification (T1 Ads-active / T2 GMB-strong / T3 Local SEO) with composite pitches
- Per-prospect GTM strategy engine (state intelligence for NY/FL/GA/PA/NC/VA, live calling-window detection, shoulder-season scoring, ICP fit, 5 ranked messaging angles, 12 verified objection responses, voicemail/SMS/email templates, 7-touch Hatch cadence)
- Service-recommendation synergy algorithm cross-referencing aff/int/need axes
- Lossless CSV + JSON round-trip with dedup, merge, and import-review modal
- Per-prospect quick-note editor without entering full edit mode
- Floating GTM playbook bubble + sizable modal (Compact / Default / XL) with 70 collapsible plain-language explanations
- Theme: light / dark / auto with persistence
- Accessibility: keyboard navigation, reduced-motion respect, ARIA labels

## Deploy to Vercel

### Option A — drag and drop (fastest)
1. Go to https://vercel.com/new
2. Drag this folder onto the page (or zip it and upload)
3. Vercel auto-detects it as a static site, deploys in ~10 seconds
4. Done — you get a URL like `your-project.vercel.app`

### Option B — from GitHub (recommended for ongoing edits)
1. Push this folder to a GitHub repo (instructions below)
2. Go to https://vercel.com/new
3. Click **Import Git Repository** and pick the repo
4. Framework preset: **Other** (Vercel auto-detects static)
5. Root directory: **./** (leave default)
6. Build command: **leave empty**
7. Output directory: **./** (leave default)
8. Click **Deploy**

Every `git push` to `main` redeploys automatically.

### Option C — Vercel CLI
```bash
npm install -g vercel
cd hvac-deploy
vercel             # first deploy (preview)
vercel --prod      # production deploy
```

## Push to GitHub

```bash
cd hvac-deploy
git init
git add .
git commit -m "Initial commit — MergedX HVAC Command Center v5.1"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Replace `YOUR_USERNAME/YOUR_REPO` with your actual GitHub path.

If you don't have a repo yet:
1. Go to https://github.com/new
2. Name it (e.g. `mergedx-hvac-cc`)
3. **Don't** initialize with a README (you already have one)
4. Click **Create repository**
5. Run the commands above

## Local preview before deploying

Any static-file server works. Pick one:

```bash
# Python (most likely already installed)
python3 -m http.server 8000
# → open http://localhost:8000

# Node (if installed)
npx serve

# Or just open the file directly
open index.html
```

The app uses `localStorage` so opening as a `file://` URL works for personal use — Vercel deployment is for sharing with the team.

## Data persistence

All prospect data is stored in your browser's `localStorage`. Each team member has their own local queue. To share prospects between team members, use the **Export queue** button to generate a CSV or JSON file, then **Import queue** on the other side. The importer dedups, surfaces conflicts in a review modal, and merges intelligently.

There is no backend; nothing leaves the browser unless you explicitly export.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app — CSS, JS, HTML in one file (~314 KB) |
| `vercel.json` | Vercel deployment config (static, security headers, cache rules) |
| `.gitignore` | Ignores OS junk, editor files, Vercel cache |
| `README.md` | This file |

## Browser support

Tested against modern Chromium, Safari, and Firefox. Uses standard `<details>`, CSS grid, CSS custom properties, and `localStorage`. No polyfills needed for any browser shipped after early 2022.

## Updating

Edit `index.html`, commit, push — Vercel redeploys automatically.

For local development, just refresh the browser after editing — there's no build step.

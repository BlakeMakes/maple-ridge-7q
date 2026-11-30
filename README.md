# Life Planner (PWA)

Static files only: index.html, sw.js, manifest.webmanifest, three icons. No build step, no server.

## Deploy on GitHub Pages
1. Create a new repo (private repos need a paid plan for Pages; use public if you're on free, there is no personal data in these files).
2. Upload all files in this folder to the repo root.
3. Repo Settings > Pages > Deploy from a branch > `main` / `/ (root)` > Save.
4. After a minute your site is at `https://<username>.github.io/<repo>/`.

Cloudflare Pages or Netlify also work: drag the folder in, no settings needed.

## Keep it unlisted
- Name the repo (and the Pages project, if you use Cloudflare) something non-obvious, not "life-planner". The URL is the only thing keeping it out of sight.
- This package already tells search engines to skip it (a noindex tag in index.html and a robots.txt). That only stops indexing; anyone with the link can still open it.
- Never put `2027-plan-import.json` or any backup file in the repo. The app files hold no personal data; keep it that way.
- Your data stays on your phone. The host never receives it.

## Install on your Galaxy
1. Open the site in Chrome.
2. Menu (three dots) > Add to Home screen > Install.
3. Launch it from the home screen icon. It works offline from then on.

## Move your data from the Claude prototype
1. In the prototype: More > Copy all data as JSON.
2. In the installed app: More > Import data > paste > Check data > Replace my data.

## Load your 2027 plan
Save `2027-plan-import.json` to your phone, then in the app: More > Import data > Backup file > choose it > Check data > Replace my data.
It loads the goals, groups, counts, dated tasks, routines, category tiers and your year notes. Importing replaces whatever is in the app, so do it before you start entering real data (or export a backup first).

## Back up
More > Export backup (or the Back up button on the banner) opens a small sheet with three choices: Share or save to Drive, Download file, or Copy to clipboard. Each one tells you what happened. The app nags you after 7 days without a backup.
Your data lives in the app's storage on this phone only. Clearing Chrome's site data for this site, or uninstalling Chrome, deletes it.

## Updating
Edit index.html, then change `VERSION` in sw.js (for example `planner-v4`) and redeploy. Phones pick up the new version on the next open or two.

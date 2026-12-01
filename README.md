# GTA VI Radio by Nationality

A static page with no build step, no dependencies, no tracking, no cookies, and no external requests. The data is inside `index.html` (about 100 KB). `fonts/` holds the Inter typeface (SIL Open Font License, see `fonts/OFL.txt`). Keep the `fonts` folder next to `index.html` when you upload.

## Hosting (pick one)

### Option A: Netlify Drop (easiest, nothing to sign or commit)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You get a random `*.netlify.app` URL straight away. To keep it live beyond the trial window, claim it with a throwaway account. You can rename the site under Site settings, e.g. `gta6-radio-origins.netlify.app`.

### Option B: GitHub Pages (if you want a repo)
Your GitHub username appears in the Pages URL (`username.github.io`), so use a separate account if you want this kept apart from your own.

Before committing, set an anonymous identity **for this repo only**:

```bash
cd gta6-radio
git init
git config user.name  "gta6-radio"
git config user.email "gta6-radio@users.noreply.github.com"
git add index.html README.md fonts
git commit -m "GTA VI radio nationality breakdown"
git branch -M main
git remote add origin https://github.com/<account>/gta6-radio.git
git push -u origin main
```

Then go to **Settings > Pages > Deploy from branch > main / root**.

If you'd rather use GitHub's own private noreply address, it's shown under Settings > Emails ("Keep my email addresses private").

### Option C: Cloudflare Pages
Go to dash.cloudflare.com > Workers & Pages > Create > Pages > **Upload assets**, then drop this folder in.

## Updating the data
The data is the `const DATA = {...}` object near the bottom of `index.html`. Each track looks like:

```json
{"a":"Artist credit","t":"Title","y":"Year","l":"Lead artist","c":"Country","s":[stationIndex]}
```

To fix a nationality, change `"c"` on every track by that artist. The totals and charts recalculate automatically.

# Make 24 training camp

An interactive practice site that gets 4th graders ready for a 24 game competition. Students use four numbers and + − × ÷ to make 24.

It's a single web page with nothing to install, no server and no database. It works in any modern browser on Chromebooks, iPads, Windows, Mac and phones.

## What's inside

| Section | What students do |
|---|---|
| **Play rounds** | Five-card rounds: Warm-up (+ −), Builder (×), Thinker (÷) and Champion (numbers to 13), plus a 3-minute **Lightning** race. They earn points, hints and up to 3 stars. |
| **Tricks** | 24's "best friend" facts (3×8, 4×6, 25−1 …) and 12 strategies, each with a real example card |
| **Game-day plan** | A 7-step routine to run when a card flips, plus coach tips |
| **Advanced training** | For strong students: **Master** (cards that need fractions, like 3 3 8 8), **Targets** (make 36, 48, 60 …), the **Gauntlet** (10 hard cards, no hints, timed), a "24 or no way?" drill for spotting impossible cards, 8 expert tricks and 10 famous hard cards |
| **Partner Pop** | A 10-question speed drill (8 × ? = 24, 18 + ? = 24, 30 − ? = 24) |
| **Check a card** | Type any four numbers to see a solution, then play that card |
| **Practice sheet** | 10 new cards at any level with hidden answers, and a Copy button for worksheets |

Every card can be solved with whole numbers, except Master cards, which need fractions. Card sets are precomputed, so the page loads instantly.

## Files

```
make-24-training-camp/
├── index.html   ← the whole app (HTML, CSS and JavaScript in one file)
├── .nojekyll    ← tells GitHub Pages to serve the file as-is
└── README.md    ← this file
```

---

## Setup: put it on GitHub and publish it as a website

These steps give you a free link like `https://YOUR-ORG.github.io/make-24-training-camp/` to share with students. They take about 10 minutes.

### Option A: upload in the browser (no command line)

1. Sign in at <https://github.com>.
2. Click **+** (top right), then **New repository**.
   - **Repository name:** `make-24-training-camp`
   - **Owner:** your account, or your school's or department's organization
   - **Visibility:** **Public**. (GitHub Pages on a private repo needs a paid plan: Pro, Team or Enterprise.)
   - Leave "Add a README" **unchecked**.
   - Click **Create repository**.
3. On the new repo page, click the **uploading an existing file** link.
4. Unzip `make-24-training-camp.zip` on your computer, then drag **the files inside the folder** (`index.html`, `README.md`) into the upload box.
   - `.nojekyll` is a hidden file. If you can't see it, skip it. The site works without it.
5. Click **Commit changes**.
6. Go to **Settings → Pages** (left sidebar).
   - **Source:** *Deploy from a branch*
   - **Branch:** `main`, folder `/ (root)`, then **Save**.
7. Wait 1–2 minutes and refresh the Pages settings. Your live link appears at the top: **"Your site is live at …"**

### Option B: command line (git)

```bash
# 1. Create an empty repo named make-24-training-camp on github.com first (step 2 above).

# 2. From inside the unzipped folder:
cd make-24-training-camp
git init
git add .
git commit -m "Add Make 24 training camp"
git branch -M main
git remote add origin https://github.com/YOUR-ORG/make-24-training-camp.git
git push -u origin main
```

Then turn on Pages (step 6 above).

If you have the GitHub CLI (`gh`), steps 1 and 2 can be one command:

```bash
cd make-24-training-camp
git init && git add . && git commit -m "Add Make 24 training camp" && git branch -M main
gh repo create make-24-training-camp --public --source=. --push
```

---

## Sharing it with students

- Send the Pages link, or put it in Google Classroom, Canvas, Schoology or your LMS.
- **Managed Chromebooks/iPads:** if your web filter blocks it, allowlist `YOUR-ORG.github.io` and `fonts.googleapis.com` / `fonts.gstatic.com`. If the fonts are blocked, the page still works and falls back to system fonts.
- To make a short QR code for a classroom poster, use the QR option in Chrome's share menu on the page.

## Updating the game

Edit `index.html` (on GitHub, open the file and click the pencil icon), then commit. The live site updates within a couple of minutes. Students may need to refresh.

Common tweaks, all in the `<script>` at the bottom of `index.html`:

| Change | Look for |
|---|---|
| Lightning length (default 3 min) | `180000` (milliseconds) |
| Cards per round | `count` in the `MODES` list, and `makeList()` |
| Targets used in the Targets round | the list in `genTarget()` |
| Gauntlet skip penalty (default 60 s) | `G.pen+=60000` |
| Tricks text | the `TRICKS` and `ADV` lists |
| Scoring | the `win()` function |

## Privacy

- No accounts, no tracking, no analytics, and nothing is sent anywhere.
- Stars and best scores are saved only in that browser's `localStorage` on that device. Clearing browser data resets them, and scores don't move between devices.
- The only outside request is to Google Fonts for the lettering.

## Run it offline

Double-click `index.html` to open it in a browser. No internet is needed, apart from the fonts, which fall back if they can't load.

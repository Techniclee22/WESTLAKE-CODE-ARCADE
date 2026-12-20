# Westlake Code Arcade — standalone site

Nine classroom coding games in one static site: FILE SORT, BIT FLIP,
CHAR CODES, GATE KEEPER, TAG BUILDER, STYLE MATCH, PYTHON PIT,
COLOUR LAB, and STARCODE (block-code space racer) as the ninth game
in the same menu.

No build step, no server, no accounts. `index.html` plus
`assets/app.js` and `assets/app.css` is the whole site. It runs on
any static host, and opening `index.html` straight from disk
(`file://`) works too — routing is by URL hash (`#/`, `#/starcode`,
`#/levels/binary`, …), so no host rewrites are needed.

## Data

Everything saves in the browser's localStorage on each device:

- `westlake-arcade-v1` — the eight arcade games: profiles (optional
  PIN), points, stars, streaks, power-ups, leaderboard, transfer
  codes, and the Class Points approval queue.
- `starcode-classroom-v2` — STARCODE's own classroom store: pilot
  profiles (optional PIN), XP/points, stars, leaderboard, transfer
  codes, CSV, class config, and its Class Points reward queue.

The two stores are separate by design — STARCODE keeps its own
profiles and points, and its menu card shows the active pilot. Keys
are unchanged from the original games, so progress already on a
device carries over if the site is served from the same origin.
Clearing browser site data wipes progress; transfer codes and CSV
export are the backup/collection route.

Class Points auto-rewards are **off by default in both** (arcade
Teacher screen; STARCODE MENU → CLASS). Nothing is sent anywhere
unless the teacher turns them on, approves awards, and — for
STARCODE sending — pastes the Class Points publishable key and
enters the teacher passcode at send time. The arcade queue only
exports a CSV. No other network requests are made.

## Deploy

### Vercel

Import this folder as a project (or run `vercel` in it). Framework
preset: **Other**. No build command, no output directory change —
the folder root is served as-is.

### GitHub Pages

Push this folder to a repo, then Settings → Pages → deploy from the
branch/folder containing `index.html`. Hash routing means no
404-rewrite trick is needed.

### Custom domain: games.techniclee.co.nz

1. Add `games.techniclee.co.nz` as a domain in the host's project
   settings (Vercel: Project → Settings → Domains; GitHub Pages:
   Settings → Pages → Custom domain).
2. At the DNS provider for `techniclee.co.nz`, add a **CNAME**
   record: host/name `games`, target the host's address —
   `cname.vercel-dns.com` for Vercel, or `<username>.github.io`
   for GitHub Pages. Use the exact target the host shows you.
3. Wait for DNS to propagate; the host provisions HTTPS
   automatically. For GitHub Pages also tick "Enforce HTTPS" once
   it becomes available, and keep the `CNAME` file GitHub adds to
   the repo (it contains `games.techniclee.co.nz`).

Note: moving to a new domain means a new origin, so localStorage
progress from another address (or `file://`) does not follow
automatically — use transfer codes to move a profile.

## Rebuilding

The shipped files are a prebuilt bundle (React, minified). Sources
live with the original Westlake Code Arcade and STARCODE projects;
rebuild there and replace `assets/app.js` / `assets/app.css`.

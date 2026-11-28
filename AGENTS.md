# AGENTS.md — Sat Track

Instructions for any AI coding agent (Claude, Antigravity, Codex, Copilot…) working in this repo.

## What this project is
Track satellites in the sky from where you're standing: a sky map of satellites above the horizon, upcoming passes (flagged when visible), a camera view that labels satellites when you point the phone at the sky, and setup for location and satellite groups.

## Setup
- **A single page, no build step:** `index.html`. Hosted on **GitHub Pages** (`.nojekyll`). A push to `main` updates the live site.
- Orbits are computed with satellite.js 5.0.0 (from jsDelivr). Orbit data comes from CelesTrak (public catalog) and is cached in the browser for 2 hours.
- Location, camera and compass need HTTPS.

## Project rules
- Be gentle with CelesTrak: keep the 2-hour browser cache; don't download more often.
- Public catalog only (no classified satellites).
- Test the camera view on a real phone (iPhone and Android).

## Rules for all of Daniel's projects (the same in every repo)
- **Free only.** Use free plans and free services. Ask the owner before adding anything paid.
- **No secrets in the repo.** API keys, passwords and tokens go in Cloudflare or GitHub secrets.
- **Keep the owner's private email address out** of the code and the website.
- **Don't break links.** Keep existing URLs, page titles and sitemaps working (Google ranking).
- **`main` is live.** In most repos a push to `main` publishes the site or builds a new app release. Only push work that builds and has been checked.
- **Explain changes simply.** Give a short, plain-language summary of what changed and how to check it.
- **Keep this file current** when the setup changes. Claude reads it through `CLAUDE.md`. Antigravity, Codex and Copilot read `AGENTS.md` directly.

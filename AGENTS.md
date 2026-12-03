# AGENTS.md — Sat Track

Instructions for any AI coding agent (Claude, Antigravity, Codex, Copilot…) working in this repo.

## What this project is
Track satellites orbiting Earth in real time: a full-screen interactive 3D globe showing satellites moving at true speed and altitude (with clickable identification, mission/work, country of origin, 3D orbit path, and visibility footprint), plus a zenith sky map, upcoming passes (flagged when visible), a phone camera AR view, and setup for location and satellite groups.

## Setup
- **A single page, no build step:** `index.html`. Hosted on **GitHub Pages** (`.nojekyll`). A push to `main` updates the live site.
- Orbits are computed with satellite.js 5.0.0 and rendered in 3D with Three.js 0.169.0 (both from jsDelivr), with NASA Blue Marble / Black Marble imagery from jsDelivr (`three-globe@2.31.1`).
- Orbit data (TLE) comes from CelesTrak (public catalog) and is cached in the browser for 2 hours. Individual satellite metadata (SATCAT country/owner, launch date, launch site, RCS) is fetched on demand on click and cached locally for 30 days.
- Location, camera and compass need HTTPS.

## Project rules
- Be gentle with CelesTrak: keep the 2-hour TLE browser cache and on-demand SATCAT cache; don't download more often.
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

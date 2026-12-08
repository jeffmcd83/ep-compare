# HANDOFF — EP Ablation Catheter Comparison guide
Live: https://ep.cardiocrossreference.com/  ·  Written 2026-10-14

## STANDING DEPLOYMENT RULE (Jeff, 2026-12-07)

> STANDING DEPLOYMENT RULE (ALL 5 REPOS: crm, ep, coronary, structural, endovascular):
> - Never push or merge changes directly to `main` (live) unless I explicitly say "push live" or "merge to main" in that turn.
> - Always stage code, rule, and data updates on a feature branch or `/preview/` first, summarize the exact changes and row counts, and wait for my explicit go-ahead before deploying to production.
> - Record this rule in `HANDOFF.md` across all five repositories.

- This rule wins over any older note in this file or in release scripts that allows going live without Jeff's explicit "push live" / "merge to main".

## How it's built
- **Source data:** the EP xlsx (default path in `build.py`, EP Bot's store; copy in the backup repo) + `/workspace/ep/` FDA PDFs.
- **Build:** `python3 build.py [xlsx] [guides.json]` writes `index.html`, `data/ep.json`, `sw.js`, `manifest.webmanifest`.
- **Hosting:** GitHub Pages, branch `main`, folder `/`. Static files only.
- **Offline:** `sw.js` (network-first, cache fallback; cache name = build timestamp) + `manifest.webmanifest`.

## 2026-12-07 — Cross-guide layout + legal footer (Jeff)
- **Shared block** `<!-- XG-SHARED:BEGIN v1 (2026-12-07) … XG-SHARED:END -->` is byte-identical in all five guides (CRM, EP, Coronary, Structural Heart, Endovascular). It holds: full-width layout CSS (`main` width/max-width 100%, page padding 14px, 6px at ≤700px; `body{overflow-x:hidden}`; table wrapper `.xg-tw` overflow-x auto; sticky first Attribute column; device columns min-width 240px), the legal footer ("Catalog Verified: December 2026", Terms of Use, Privacy Policy, © line, Disclaimer), and the Terms of Use / Privacy Policy `<dialog>` modals (Esc, Close button, focus returns to the link, `#terms` / `#privacy` deep links). Edit it in all five repos together (master copy: `/workspace/xguide-layout/shared/xg_shared.html`, re-inject with `/workspace/xguide-layout/reinject.py`).
- **`FEATURES.altViews:false`** = one full-width Table view only: the View dropdown is hidden and Compact/Stacked are not reachable (old `&v=c|s` links fall back to Table); all Compact/Stacked code is kept. Flip to `true` in the source template, rebuild, release to restore the dropdown and the old phone default (Compact <600px).
- No device data, dropdown options or filter logic changed.
- EP: the shared block lives in `xg_shared.html` (repo root); `build.py` reads it into `XG_BLOCK` and puts it inside `<footer>` after the "Public sources only … Updated" stamp. Flag `const FEATURES={altViews:false};` is at the top of `SBS_JS` in `build.py` (line 327; built `index.html` line 333). Comparison table wrapper `.wrap.xg-tw#sbsw`. Hosting is Cloudflare (ep.cardiocrossreference.com) auto-deploying from `main`.

## Data rules
Verified sources only, naming the exact model/catalog number; every value links to its source; blanks stay blank; conflicts are logged, never overwritten. See STANDING_DECISIONS.md.

## How it's updated (deploy safety)
- `./publish.sh` — rebuild, then `tools/site_gate.py .` (headless Chrome: no JS errors, rows render desktop+mobile, data JSON valid, manifest valid, service worker registers). Gate failure/crash => build reverted, nothing pushed.

## How to roll back
See ROLLBACK.md. Tag `stable` = last known-good live state (2026-10-14).

## Backups
Off-box backup of working files (CSVs, scripts, logs, STANDING_DECISIONS, PDF manifest): private repo `jeffmcd83/device-guides-backup`, refreshed by `bash /workspace/backup_guides.sh`.

## If the bot is gone
The site keeps serving as-is from GitHub Pages. To maintain: clone this repo, restore working files from the backup repo into `/workspace/`, run the build + gate commands above (needs Python 3, openpyxl, playwright + Chrome).

## 2026-12-07 — Privacy Policy wording softened (Jeff: "Yes soften.")
- Shared block (all five guides, identical) Privacy Policy updated to be accurate today: the sites currently have no accounts or logins and collect no personal data, set no cookies, and use only privacy-friendly, cookie-free performance analytics (Cloudflare Web Analytics). Future accounts/team access would collect only minimal account/subscription data (e.g. email). Unchanged: no patient PHI/HIPAA data; does not sell personal information. Terms of Use and footer text unchanged.
- Source of the block: `/workspace/xguide-layout/shared/xg_shared.html` → `python3 /workspace/xguide-layout/reinject.py`. Previous block backup: `/workspace/xguide-layout/shared/xg_shared.pre-softprivacy.html`.

## 2026-12-08 — LIVE PUSH: internal files hidden from the public site (Jeff approved with "push live")
- **Jeff's approval (2026-12-08, his words):** "Push live the staged change hiding the internal and gap files (HANDOFF.md, the rules file, the script, and the gap-list CSV) from public access on cardiocrossreference.com (and its subdomains)."
- **What is hidden (still in git, no longer served at https://ep.cardiocrossreference.com):** `HANDOFF.md`, `ROLLBACK.md`, `build.py`, `base.css`, `xg_shared.html`, `publish.sh`, `tools/`, `.gitignore`, `.nojekyll`, `wrangler.*`, `.env*`, and any `*.py`, `*.sh`, `*.yaml/.yml`. NOT hidden (UI needs them): `index.html`, `data/ep.json`, `sw.js`, `manifest.webmanifest`, `favicon.svg`.
- **Mechanism:** EP is a **Cloudflare Workers static-assets** project (Workers Builds, project `ep-compare`, auto-generated config `assets.directory = "."`, no wrangler file in the repo). A root-level **`.assetsignore`** makes wrangler skip the listed paths at upload, so they return 404. Tested locally with wrangler 4.171 (`wrangler dev`) before merging. No Cloudflare dashboard/API access used. No change to index.html, data, sw.js or version (EP has no version string); content/data untouched.
- **Rollback:** `git revert <the hide commit>` (or delete `.assetsignore`) and push; the internal files become public again on the next deploy.
- Not covered: the legacy GitHub Pages copy (https://jeffmcd83.github.io/ep-compare/) still serves these files until Jeff unpublishes it in GitHub repo Settings → Pages.
- **Commits:** `145ae5b` (fast-forwarded to `main`; main was `e6e6dc9` before). Verified live after Workers Builds: HANDOFF.md, ROLLBACK.md, build.py, base.css, publish.sh, tools/site_gate.py, xg_shared.html, .gitignore, wrangler.jsonc -> 404; index, data/ep.json, sw.js -> 200.

## 2026-12-08 — GitHub Pages shutdown recorded (Jeff: "record the GitHub Pages shutdown in the CRM and EP `HANDOFF.md` files")
- **What happened:** GitHub Pages was disabled for `jeffmcd83/ep-compare` via `gh api -X DELETE repos/jeffmcd83/ep-compare/pages` (HTTP 204). I did not run that command; it was done outside this run. I confirmed the result on 2026-12-08: the Pages API returns 404 (no Pages site), and https://jeffmcd83.github.io/ep-compare/ and https://jeffmcd83.github.io/ep-compare/HANDOFF.md both return 404.
- **Live domain:** https://ep.cardiocrossreference.com is served by Cloudflare Workers static assets (200). `/HANDOFF.md` on it returns 404 because of `.assetsignore`.
- **Branches:** no branches were deleted. `main` and `ai/*` branches are intact in git.
- **To re-enable:** GitHub repo → Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`. Note that this would make HANDOFF.md public again on github.io.
- HANDOFF-only change; no site or data files touched.

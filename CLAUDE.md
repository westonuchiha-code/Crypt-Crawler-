# Crypt Crawler: instructions for Claude sessions

Read HANDOFF.md, then NOTES.md, before working on the game.

## GITHUB RULES (read every session; the owner's free account was suspended once, ~2026-12-06)

### What repos are for
- Source code, small text/data, and small art/audio we made or may redistribute. Nothing else.
- NOT for: file storage, backups, CDN/asset hosting, build output, video/photo dumps, game ROMs.
- Free plan: one personal account only. No bot/second accounts, no sharing tokens to dodge limits.
- GitHub may suspend "with or without notice" for excessive automated bulk activity or heavy load. Be boring and small.

### Limits (GitHub's real numbers; ours are stricter)
- OUR rule: no file over 5 MB. GitHub: warns at 50 MiB, blocks at 100 MiB, 25 MiB via browser.
- Repo: keep under 1 GB (GitHub's ideal); never past 5 GB. Single object recommended under 1 MB.
- Push: GitHub enforces 2 GB max; recommends under 6 pushes/min/repo. Ours: far fewer (below).
- Git LFS: 2 GB/file max on Free; we do not use LFS (small free quota, easy to burn).
- API: 5,000 requests/hour; secondary limits: 80 content-creating requests/min, 500/hour, 100 concurrent.
- PRs: 1 merge per minute; max 1,000 open PRs per branch. Don't mass-create PRs/issues/comments.

### Pushing and automation
- Push ONLY when necessary AND with the owner's explicit yes in this session.
- Max 1 push per repo per day, 3 pushes per day across ALL repos.
- Before pushing check last push time (git log -1 origin/<branch> / gh repo view). Pushed < 24 h ago = WAIT.
- Exception: Cross-Save and the Pokemon save syncs (Pokemon Box, Pokeville Ranch) may push often, but keep each sync tiny (changed save files only). These repos stay PRIVATE.
- Never: backup branches, force-pushes, pull/push loops, scheduled/auto pushes, commits meant to trigger CI, bulk scripted commits, bulk issues/PRs/stars/follows.
- Several sessions share one account: before pushing, check no other session pushed today. Count pushes across all sessions.
- No tokens in code, logs, or chat. Never share a token between tools to get around limits.

### Actions, Pages, Releases
- Actions: Free = ~2,000 min/month on private repos (public standard runners free); 500 MB artifacts+Packages; 10 GB cache/repo. Prefer NO workflows; never add cron or push-triggered workflows without the owner's yes.
- Actions must only build/test/deploy the project itself. Never crypto mining, CDN use, serverless backends, remote desktop.
- Pages: static project showcase only, site under 1 GB, ~100 GB/month soft bandwidth, 10 builds/hour soft. No shops, no logins/payments.
- Releases: up to 1,000 assets, each under 2 GiB, but we only attach small files with the owner's yes. No game builds or zips in git history.

### Content we must never commit
- ROMs, ISOs, BIOS files, console save states of commercial games, ripped game audio/art/models (e.g. Pokemon ripped/ folders), bought asset packs (license usually forbids redistribution), .env/keys/tokens/passwords, personal data (real names, emails, addresses, photos of people).
- No reference photos, builds, exports, zips, videos, caches, node_modules, .godot/, .import/, large PSD/blend files. Use .gitignore.
- Keep repos private if they hold anything not clearly ours. Private does not make infringing content OK.
- DMCA: a takedown can disable a whole repo in ~1 business day; repeat infringement can cost the account.

### Before every push (checklist)
1. Owner said yes to this push, this session.
2. Last push to this repo > 24 h ago (except save-sync repos); fewer than 3 pushes today overall.
3. git status: no file > 5 MB (git diff --stat, check new files), nothing from the "never commit" list.
4. No secrets: grep for key/token/password strings; .gitignore covers builds and caches.
5. Normal fast-forward push, no --force, one push (not a loop), no workflow triggered by it unless wanted.
6. If push is rejected or GitHub emails a warning: STOP and tell the owner. Do not retry.

### Commit messages
- No Claude/AI/Co-Authored-By lines in commit messages.

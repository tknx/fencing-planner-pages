# fencing-planner-pages

Two static pages served at https://fp.nagpal.info by GitHub Pages: a homepage (`index.html`) and a privacy policy
(`privacy.html`). They exist only because Google requires a homepage and a privacy-policy link on an owned domain before
it will publish the "Fencing planner" OAuth app (Google Cloud project strip-sheet-f48cec), which the owner's fencing
planner uses to put his son's registered tournaments on his Google Calendar (scope `calendar.events`).

**Keep them up as long as that OAuth app is published.** Taking them down (or deleting this repo) can get the app
pushed back to Testing, where its sign-in expires every 7 days.

Rules (sysadmin, 2026-12-11): no names, no emails, no analytics, no external scripts; HTTPS enforced. nagpal.info is a
GitHub Pages verified domain on the tknx account (TXT `_github-pages-challenge-tknx.nagpal.info`), so no one else can
claim fp.nagpal.info if this repo goes away. DNS (Cloudflare): `fp` CNAME `tknx.github.io`, DNS only.

---
name: verify
description: Check a Septer change before calling it done. Use after editing anything in js/, css/, data/, icons/, worker/, tests/, sw.js or index.html, and before any push or merge.
---

# Verify Septer

Run from the repo root and report the real output. If a check cannot run, say so instead of assuming it passes.

## Every change

    python3 tests/stamp_version.py            # restamp index.html and sw.js, then commit the result
    python3 tests/stamp_version.py --check    # must exit 0
    npm ci && npm run check                   # Prettier and ESLint
    python3 tests/run.py --fast               # the gate CI uses

Run the stamp check by name. The fast suite only checks the stamp in index.html, so a stale sw.js passes the suite.

The fast suite can take ten minutes or more in a cloud session, so run it in the background and read tests/out/report.txt.

## Before a merge to main

    python3 tests/run.py                      # full suite
    python3 tests/run.py --only pwa           # if sw.js, the manifest or caching changed

Main is the live site: GitHub Pages publishes it on push. Merge only after Tara says yes to the change.

If a test fails, run it again alone with --only, then run it on main. Report a failure that also happens on main as existing, and do not hide it.

## Anything visible

    python3 tests/shots_responsive.py         # phone and desktop screenshots

Look at the screenshots that cover the change, and check one phone width and one desktop width yourself.

## If worker/worker.js changed

    node tests/test_worker.mjs

Tara deploys the Worker by pasting it into Cloudflare. After she does, run python3 tests/live_smoke.py.

## What must stay true

- No invented live data. Scheduled and typical numbers are labelled that way.
- Saved places, starred routes and alert rules stay in the browser.
- Any new outside request is described in the README privacy section and in the page's privacy text.
- New polling stays inside the request budget in ARCHITECTURE.md section 2.

## After a merge

Load https://septer.tarapaigegordon.com/ with a cache-busting query string and confirm the change is there.

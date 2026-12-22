# Grant Hub
Save path: C:/MarvelApps/granthub/README.md

Live (once pushed): https://smarvel1963-ops.github.io/granthub/ - app #15 of the Marvel Corp Hub family (Scott 2026-12-21 picked the look "Design 3, light
green and tan" and said "Yes, build it"; plan and the approved pages: C:/MarvelApps/docs/new_apps/grant_hub/).

This repo is Grant Hub's OWN shell: index.html, manifest.json, icons, art.svg (his drawings), sw.js and privacy.html. The app itself is the shared Hub engine in
the Day Hub repo, run with window.DH_MODE = "grant" plus grant.js (data, the Grants.gov search, the rule check, taps), grantpages.js (every page) and
granttiles.css (the look, loaded only here).

- Grants: the free public Grants.gov search (api.grants.gov v1 search2 + fetchOpportunity, no key, no account). Their notice is shown, as their terms ask.
- Each rule is Confirmed, Needs your answer or Not met, with why. Never odds, percents or scores. It never says you qualify or will win.
- Own data on the phone (granthub.v1, S.gh); files in IndexedDB (granthub.files), never in the backup, emptied by Erase.
- No prices and no payment (Scott's call). Never asks for a bank or Social Security number. Never applies or sends anything to a sponsor.
- Icons and art.svg: made by C:/MarvelApps/docs/new_apps/grant_hub/make_grant_folder.py.
- Release order: push THIS repo first (and turn on GitHub Pages), then the Day Hub repo; then go_live_lists.py puts it on every list of our apps.
- Tests: the Day Hub repo (python tests/test_grant.py; plus tests/run_tests.py for the whole engine).

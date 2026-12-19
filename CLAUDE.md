# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# yize-c.github.io
Static portfolio site (plain HTML/CSS/JS, no framework). GitHub Pages serves the `main` branch as is: no build, no CI, no Actions.

## Commands
- Install: nothing for the site; dev tools `pip install -r requirements-dev.txt`.
- Test: `node --test` (one: `node --test --test-name-pattern "locks" tests/pg.test.js`); `python3 -m unittest discover -s tests` (one: `python3 -m unittest tests.test_sync_partials.SyncPartialsTests.<name>`)
- Lint/format: `ruff check . && ruff format --check .`; `npx stylelint@17.16.0 "css/*.css"`; `npx html-validate@11.16.2 "*.html" "projects/*.html"`; `python3 scripts/sync_partials.py --check`
- Security: `bandit -q -r .`; `pip-audit -r requirements-dev.txt`; `gitleaks detect`
- Run: `python3 -m http.server 8000`
- Nothing runs these automatically any more; run them before pushing to `main`.

## Structure
- Scripts share state through globals, so `<script>` order matters: `theme-init.js`, then `js/core/ui.js` (window.YC) before everything else; `js/logic/X.js` before its `demo-X.js`.
- `js/logic/*.js` work both in the browser and under `require()` (Node tests); keep page code out of them.

## Conventions
- Nav, footer and icons: edit `partials/*.html`, then run `sync_partials.py`; never edit between the `<!-- partial:... -->` markers. A new page needs a `PAGES` entry there.
- Build DOM with `YC.el` / `textContent`; no `innerHTML`, no inline scripts or styles (each page has a strict CSP).
- Everything committed to `main` is public on the site, so keep secrets and drafts out of the repo.
- Colours and sizes only as variables in `css/tokens.css`; use only the breakpoints listed there.
- Python: standard library only; `%`-formatting kept on purpose (ruff UP031 off).
- There are no environment variables or secrets; keep it that way (no `.env.example` needed).

## Don't
- Change behaviour: the CLI options and output of `sync_partials.py`, or what pages render.
- Add dependencies (Python, npm, CDN scripts) without asking.
- Put keys or tokens in code, logs or error messages.
- Unpin `requirements-dev.txt`; skip or weaken a test.

## Decisions and known limitations
- The Learner Space and all GitHub Actions (deploy, checks, Dependabot) were removed on purpose; don't add them back unasked.
- No cache-busting `?v=` on CSS/JS links; after a change, visitors may see the old file for a few minutes.
- The Node tests don't touch the DOM. After changing page code, check in a real browser (e.g. Playwright) that the rendered pages and demos still behave the same.
- `js/main.js` (~300 lines, five small features) and `createServer` in `js/logic/pg-logic.js` (a command table) are long on purpose; splitting would add requests or indirection.

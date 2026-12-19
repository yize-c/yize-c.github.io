# Maintaining this site

How to change the site and how it gets published. Setup and usage are in the [README](README.md).

## Checks to run before pushing

Nothing runs these automatically, so run them yourself:

```bash
node --test                                   # demo logic
python3 -m unittest discover -s tests         # sync_partials.py
python3 scripts/sync_partials.py --check      # every page matches partials/
npx stylelint@17.16.0 "css/*.css"             # CSS
npx html-validate@11.16.2 "*.html" "projects/*.html"
ruff check . && ruff format --check .         # Python lint and format (pyproject.toml)
bandit -q -r . && pip-audit -r requirements-dev.txt
```

The Node tests cover the demo logic: dependency risk levels, password rules, lockout and expiry, and the intrusion-detection counts. The Python tests cover how partials are copied into pages.

## The icons, nav and footer

They appear on every page, but each has one source: `partials/icons.html`, `partials/nav.html` and `partials/footer.html`. In each page the copy sits between markers like `<!-- partial:nav start -->` and `<!-- partial:nav end -->`.

1. Edit the partial.
2. Run `python3 scripts/sync_partials.py` to copy it into every page.
3. Commit the partial **and** the updated pages.

Don't edit between the markers in a page: the next sync overwrites it. Links in the partials use placeholders because pages live at different depths (see the top of `scripts/sync_partials.py`). A new page must be added to the `PAGES` list in that script.

## CSS and JavaScript

The CSS is split into five files, loaded in this order: `tokens.css`, `base.css`, `layout.css`, `components.css`, `pages.css`. Colours and sizes are variables in `tokens.css` (dark theme included); use `var(--...)` instead of new hard-coded colours. Only three breakpoints are used: phones `max-width: 600px`, tablets `min-width: 721px`, desktops `min-width: 901px`.

Each demo keeps its logic in `js/logic/*.js` (no page code, so Node can test it) and its drawing in `js/demo-*.js`. Build elements with `YC.el` (it sets text with `textContent`), never with `innerHTML`.

## Publishing

GitHub Pages is set to **Deploy from a branch** (`main`, root folder). A push to `main` is live within a minute or two; there is no build step and no workflow. To roll back a bad change, revert the commit on `main`.

Everything in the repository is published, so never commit anything private. `.nojekyll` stops GitHub from running Jekyll over the files.

## Security

Each page has a strict Content-Security-Policy `<meta>` tag: scripts, styles and data only from this site, no inline scripts or styles. External links open in a new tab with `rel="noopener noreferrer"`.

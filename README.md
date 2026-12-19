# yize-c.github.io

My personal portfolio site, live at <https://yize-c.github.io/>: an about page and one explainer page per project, each with a small in-browser demo.

## Why

I wanted one place that shows what I have built in a form a reader can try, not only describe.

The site is plain HTML, CSS and JavaScript with no framework, trackers or analytics. There is no build step: GitHub Pages serves the `main` branch exactly as it is.

## Install

Needs Python 3.10+ and Node 18+ (Node only for the tests). There is nothing to install for the site itself.

```bash
git clone https://github.com/yize-c/yize-c.github.io
cd yize-c.github.io
```

For the lint and security tools: `python3 -m pip install -r requirements-dev.txt`.

## Usage

Serve the folder and open <http://localhost:8000/>:

```console
$ python3 -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```

Run the tests:

```console
$ node --test
...
# tests 24
# pass 24
# fail 0
$ python3 -m unittest discover -s tests
.......
----------------------------------------------------------------------
Ran 7 tests in 0.011s

OK
```

Editing pages and the checks to run are described in [CONTRIBUTING.md](CONTRIBUTING.md).

## Configuration

There are no environment variables, keys or secrets. The only setting is one command-line option:

| Script | Option | Meaning |
|---|---|---|
| `sync_partials.py` | `--check` | only check that every page matches `partials/`; exit 1 if not |

## Project structure

```
index.html, 404.html        the main page and "page not found"
projects/                   one explainer page per project
partials/                   the icons, nav and footer copied into every page
css/                        tokens, base, layout, components, pages (loaded in that order)
js/core/ui.js               helpers shared by every script (window.YC)
js/main.js, js/water.js     theme toggle, the duck, bubbles, the water in the top bar
js/demo-*.js, js/logic/     each project demo: page code, and its testable logic
scripts/sync_partials.py    copies the partials into every page
tests/                      Node tests (demo logic) and Python tests (sync_partials.py)
assets/                     images and the self-hosted font
```

## Known limitations

- Every file in the repository is public on the site, including tests, scripts and these docs.
- Nothing checks a push automatically; run the checks in CONTRIBUTING.md before pushing to `main`.
- CSS and JS links have no version in them, so after a change a visitor may get the old file for a few minutes.
- The demos use made-up data and simplified logic; they show the idea of each project, not the real tool. The SecureText demo needs the Web Crypto API (HTTPS or localhost).

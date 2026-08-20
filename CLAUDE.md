# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

SpiderFoot is an open source intelligence (OSINT) automation tool written in Python 3. It runs 200+ plugin
modules in a publisher/subscriber pipeline to enumerate information about a target (domain, IP, email,
person, etc.), storing results in SQLite and exposing them via a web UI, a CLI client, and a scriptable
`sf.py` entry point.

## Commands

Install dependencies (runtime + test):
```
pip3 install -r requirements.txt
pip3 install -r test/requirements.txt
```

Run the app:
```
python3 ./sf.py -l 127.0.0.1:5001      # web UI
python3 ./sfcli.py                      # CLI client (talks to the web UI's API)
python3 ./sf.py -s TARGET -u all -o tab # headless CLI scan, no web server
```

Run the full standard test suite (flake8 + pytest, excludes module integration tests), from repo root:
```
./test/run
```
This is what CI runs on every PR. Equivalent manual invocation:
```
python3 -m flake8 . --count --show-source --statistics
python3 -m pytest -n auto --dist loadfile --ignore=test/integration/modules/ --durations=5 --cov-report html --cov=. .
```

Run a single test file / test:
```
python3 -m pytest test/unit/spiderfoot/test_spiderfootplugin.py
python3 -m pytest test/unit/spiderfoot/test_spiderfootplugin.py::test_setup_should_set_opts -v
python3 -m pytest test/unit/modules/test_sfp_template.py
```

Run module integration tests (hit real third-party APIs, excluded from `test/run`):
```
python3 -m pytest -n auto --dist loadfile --durations=5 --cov-report html --cov=. test/integration/modules/
```

Run acceptance tests (headless-browser, exercises the web UI end-to-end):
```
pip3 install -r test/acceptance/requirements.txt
python3 ./sf.py -l 127.0.0.1:5001 &     # server must be running on 5001 first
cd test/acceptance
robot --variable BROWSER:Firefox --outputdir results scan.robot
```

Lint only:
```
python3 -m flake8 .
```
Flake8 config lives in `setup.cfg` (max line length 120, google docstring convention, per-file ignores for
`modules/*`, `sfwebui.py`, `sfcli.py`, `test/*`, etc.).

## Architecture

### Module (plugin) system
Every scanner module lives in `modules/sfp_*.py` and subclasses `SpiderFootPlugin`
(`spiderfoot/plugin.py`). `modules/sfp_template.py` is the canonical annotated example to copy when
writing a new module or understanding the contract — read it first for anything module-related.

Core module contract:
- `meta` dict — name, summary, flags (`apikey`/`slow`/`errorprone`/`invasive`/`tool`), `useCases`
  (Passive/Footprint/Investigate), `categories`, and `dataSource`/`toolDetails` info used to render the UI.
- `opts` / `optdescs` — user-configurable options and their descriptions.
- `setup(self, sfc, userOpts)` — receives a `SpiderFoot` helper instance and merges user options.
- `watchedEvents()` — event types (strings) this module subscribes to as input.
- `producedEvents()` — event types this module may emit.
- `handleEvent(event)` — receives a `SpiderFootEvent`, does work (usually via a `query()` helper that
  calls `self.sf.fetchUrl(...)`), and calls `self.notifyListeners(SpiderFootEvent(...))` to emit new
  events, chaining the source event so the discovery graph stays traceable.

Modules never call each other directly — they only communicate through the event bus
(`watchedEvents`/`producedEvents`/`notifyListeners`), which is what lets 200+ independently-authored
modules compose into pipelines. `sfp__stor_db.py` and `sfp__stor_stdout.py` are the special "sink"
modules that persist/print every event. Event type names are the shared vocabulary between modules —
check `spiderfoot/db.py` (`eventDetails`/schema) or the SQLite `tbl_event_types` seed data for the full
list before inventing a new one.

`SpiderFootHelpers.loadModulesAsDict()` (`spiderfoot/helpers.py`) dynamically discovers/loads everything
in `modules/` at startup for both `sf.py` and `sfwebui.py`.

### Scanning pipeline
- `sf.py` — process entry point; parses CLI args, starts either the aiohttp/CherryPy-style web server
  (`sfwebui.py`) or a headless scan, and can also list modules/event types or run correlations
  (`-M`, `-T`, `-C`).
- `sfscan.py` (`SpiderFootScanner` / `startSpiderFootScanner`) — orchestrates a single scan: instantiates
  the enabled modules, wires up the event listener graph, and drives them via
  `spiderfoot/threadpool.py` (`SpiderFootThreadPool`) for concurrency.
- `sflib.py` (`SpiderFoot` class) — the shared utility/helper object (`self.sf` inside modules) providing
  things like `fetchUrl()`, DNS resolution, config normalization, etc. Passed into every module's `setup()`.
- `spiderfoot/event.py` (`SpiderFootEvent`) — the event object passed between modules; carries type, data,
  originating module, and a link to its source event (parent), forming a discovery chain per scan.
- `spiderfoot/db.py` (`SpiderFootDb`) — all SQLite persistence (scan results, config, events, correlation
  results). This is the schema/source of truth for event types and result storage.
- `spiderfoot/target.py` (`SpiderFootTarget`) — parses/normalizes/validates the scan target and determines
  which target-derived event types apply.

### Correlation engine
`spiderfoot/correlation.py` (`SpiderFootCorrelator`) evaluates YAML rules in `correlations/*.yaml` against
a completed scan's stored events to surface higher-level findings (e.g. "multiple malicious", "outlier
country"). Rule authoring is documented in `correlations/README.md`, with `correlations/template.yaml` as
the annotated starting point; the existing rule files are the best real-world examples.

### Interfaces
- `sfwebui.py` — the embedded web server/UI and its REST-ish API (scan management, results browsing,
  visualizations, settings).
- `sfcli.py` — a standalone CLI client that talks to the web UI's API (not the same as `sf.py -s` headless
  mode, which runs a scan directly in-process).

### Tests
`test/unit/` mirrors the source layout (`test/unit/modules/` for module tests, `test/unit/spiderfoot/` for
core lib tests). `test/integration/` covers cross-component behavior, with `test/integration/modules/`
specifically for tests that hit live third-party APIs (excluded from the default `./test/run`).
`test/acceptance/` holds Robot Framework browser tests. New modules should generally get a corresponding
`test/unit/modules/test_sfp_<name>.py`.

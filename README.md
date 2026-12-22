# voltia-calculator-public

Built files of an older web calculator that compares the total cost of electric and diesel vans.

**Status:** Legacy (successor UNKNOWN) · **Authority:** `NONE` · **Owner:** UNKNOWN

![Animated diagram in 3 steps: 1 a visitor picks an electric and a diesel van, 2 they set how the van will be used, 3 the page compares the total cost of both](docs/assets/how-it-works.svg)

<details><summary>The steps as text</summary><ol><li>A visitor picks an electric and a diesel van</li><li>They set how the van will be used</li><li>The page compares the total cost of both</li></ol></details>

## In 30 seconds

- **What:** a finished React app, already compiled. Open the page, pick vans, compare costs.
- **Why it matters:** old web pages may still load these files.
- **What it is not:** it is not the source code. You cannot change the calculator here.

## Agent card

```yaml
repo: VoltiaSK/voltia-calculator-public
status: Legacy (successor UNKNOWN)
authority: NONE
visibility: public
canonical_repo: VoltiaSK/voltia-calculator-public
stack: [compiled React, static files]
entrypoints:
  - index.html
run: serve this folder with any static web server
test: none
deploy: UNKNOWN
merge_to_default_deploys: unknown
config: []
consumes: []
produces:
  - static web page
ask_first:
  - deleting or renaming files; other pages may load them
never:
  - edit files in static/ by hand; they are compiled
  - use its prices or subsidies as current facts; the files are from 2022
  - send changes to the parent repository of this fork
read_next:
  - index.html
  - asset-manifest.json
```

## Quick start

There is nothing to install or build. Serve the folder with any static web server and open `index.html`, for example:

```bash
python3 -m http.server
```

This command is a suggestion, not from the repo, and was not run. What a merge to `main` causes is UNKNOWN.

## Key concepts

- **Mount point:** the app starts inside the element `voltia-tco-calculator`. [`index.html`](index.html)
- **File list:** names of all compiled files. [`asset-manifest.json`](asset-manifest.json)
- **TCO:** total cost of ownership: everything a van costs over its life, not only the price. The formula is inside the compiled files

## Repo structure

```text
├── index.html             The page
├── asset-manifest.json    List of compiled files
└── static/
    ├── js/                Compiled code
    ├── css/               Compiled styles
    └── media/             Pictures
```

## Where it fits in the Wattiva ecosystem

An older tool from Voltia, a company for electric fleets. It works alone and shares no code with the Wattiva products.

```mermaid
flowchart LR
  U["Visitor"] --> SELF["voltia-calculator-public"]
  SELF --> R["Cost comparison"]
  classDef self fill:#5B21B6,color:#fff
  class SELF self
```

| Repo | Direction | Contract | Evidence |
|---|---|---|---|
| none | none | Works alone in the browser | `index.html` |

## Open TODOs

| Action | Size | Source |
|---|---|---|
| Find out if any page still uses these files | S | `index.html` |
| Set a page title; it still says React App | S | `index.html` |
| Add the icon and manifest files that the page asks for | S | `index.html` |

## Roadmap

**Now:** nothing in progress found (0 open issues, 0 open pull requests).

**Next:** nothing documented.

**Later:** nothing documented.

<sub>Verified against 52cac54 on 2026-12-22.</sub>

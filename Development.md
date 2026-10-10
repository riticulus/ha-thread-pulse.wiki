# Development

## Code layout

| File | Content |
|---|---|
| `src/core.js` | Everything that loads, draws and updates the map – shared by the page and the card |
| `src/standalone.html` | Shell of the standalone page (iframe) |
| `src/card.js` | Shell of the dashboard card `custom:thread-pulse-card` |
| `build.py` | Builds the outputs from `src/` |
| `thread-pulse.html` | Generated standalone page |
| `dist/ha-thread-pulse.js` | Generated dashboard card (HACS file) |
| `dist/thread-pulse-vis-network.js`, `thread-pulse-vis-network.js` | Graph library (vis-network 9.1.9, unmodified, readable build) |

## Building

```bash
python3 build.py
```

Edit only the files in `src/`; never edit the generated files by hand.

## Trying changes

- Open `thread-pulse.html?demo` in a browser (served from a local web server, e.g. `python3 -m http.server`) – no Home Assistant needed.
- In Home Assistant: copy `thread-pulse.html` to `/config/www/` under another name and open it in an iframe card, or replace the card file of a manual installation.

## Checks

A GitHub action runs on every pull request:

- **HACS validation** of the repository
- **Build check:** `build.py` is run and the generated files must match `src/`
- **Syntax check** of the card and the page

## Workflow

- One branch and one pull request per issue (`feature/<number>-<name>`, `fix/<number>-<name>`); pull requests are squash-merged.
- New entries go to `CHANGELOG.md` under *Unreleased*.
- Between releases the version is `<last release>+dev`.
- A release sets the version, moves the changelog section, gets a tag `vX.Y.Z` and a GitHub release **without attachments** – HACS would otherwise download the attachment instead of the card.

## Contributing

Issues and pull requests are welcome. Please describe your setup (Home Assistant version, border router, number and type of devices) when reporting a problem.

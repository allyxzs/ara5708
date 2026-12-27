# Old Photographs Guide · ARA 5708

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5708/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5708/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Old Photographs Guide logo">

**Interactive old photographs guide with educational guidance, myths and truths and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive old photographs guide with educational guidance, myths and truths and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Teach the first careful step, not the whole archive: beginners learn by finishing one box well, with the guide open beside the table.
- Old photographs fade from the edges: handle by the borders, note names on a separate card, and scan before the last person who remembers is gone.
- Progress is information, not pressure: a slower archive week is data for the plan, and care with fragile originals comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your archive, names, dates or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:57080> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (old photographs)** = `14.0`
- **Topics already covered** = `3.5`
- **Topics per week** = `1.0`
- **Weeks of study** = `7.0`

Outputs:

- **Topics left**: `10.5`
- **Needed per week**: `1.5`
- **Projected covered**: `10.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5708 demo
Old Photographs Guide
{"agent": "ara5708", "name": "Old Photographs Guide", "inputs": [14.0, 3.5, 1.0, 7.0], "result": [10.5, 1.5, 10.5, 25.0]}
$ ./bin/ara5708 calculate 14.0 3.5 1.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5708","port":57080}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your archive, names and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Personal and family archives stay only on this device: names, dates, scans and notes are never uploaded. Share only what is yours to share, with consent from living people named. Old photographs fade from the edges: handle by the borders, note names on a separate card, and scan before the last person who remembers is gone.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (57xx · Memory, Archives & Digital Preservation).

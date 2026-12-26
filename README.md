# Game Collection Curator · ARA 4559

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4559/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4559/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Game Collection Curator logo">

**game collection curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

game collection curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the night you actually have: player count, minutes and mood beat any global top-ten list.
- A collection is a menu, not a trophy wall: if a game has not hit the table in a year, lend it to someone who will play it.
- Progress is information, not pressure: a slower week is data for the plan, and the table is for people first.
- Everything stays on this device: export a local JSON backup you control; nothing about your games or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:45590> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (shelf audits)** = `32.0`
- **Already ranked** = `8.0`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `7.0`

Outputs:

- **Still to rank**: `24.0`
- **Needed per week**: `3.43`
- **Projected ranked**: `22.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4559 demo
Game Collection Curator
{"agent": "ara4559", "name": "Game Collection Curator", "inputs": [32.0, 8.0, 2.0, 7.0], "result": [24.0, 3.43, 22.0, 25.0]}
$ ./bin/ara4559 calculate 32.0 8.0 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4559","port":45590}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your game data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no betting and no real money, no accounts and no tracking. Dice and luck content teaches probability only and never recommends a wager. A collection is a menu, not a trophy wall: if a game has not hit the table in a year, lend it to someone who will play it.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (45xx · Board Games, RPG & Analog Games).

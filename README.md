# Landscape Photography Shoot Planner · ARA 3545

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a landscape frames session: total time with buffer, frames per setup and shooting pace.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a landscape frames session: total time with buffer, frames per setup and shooting pace. The demo is offline and deterministic: same input, same output, every time.

- Plan setups, not just frames: changing light and place eats the clock.
- The buffer is for the shot you did not expect; protect it.
- Frames per hour tells you if the plan is calm or frantic.
- End the session list with one frame made only for you.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:35450> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Frames planned** = `70.0`
- **Setups / scenes** = `6.0`
- **Minutes per setup** = `18.0`
- **Buffer (%)** = `20.0`

Outputs:

- **Session minutes (with buffer)**: `129.6`
- **Frames per setup**: `11.67`
- **Buffer minutes**: `21.6`
- **Frames per hour**: `32.41`

```console
$ ./bin/ara3545 demo
Landscape Photography Shoot Planner
{"agent": "ara3545", "name": "Landscape Photography Shoot Planner", "inputs": [70.0, 6.0, 18.0, 20.0], "result": [129.6, 11.67, 21.6, 32.41]}
$ ./bin/ara3545 calculate 70.0 6.0 18.0 20.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3545","port":35450}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a light meter: exposure math is exact for the model (EV, stops, equivalent pairs), but real scenes, metering and taste decide the frame. Storage and print figures are estimates - verify backups and test prints. Your photos never leave this machine.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).

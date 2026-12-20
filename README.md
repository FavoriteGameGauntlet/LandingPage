# Favorite Game Gauntlet — Landing Page

Landing page for the **Favorite Game Gauntlet (FGG)** — a private gaming event where participants compete across their favorite games across multiple seasons.

Built with **Vue 3**, **TypeScript**, and **Vite**.

## Features

- **Glitch intro screen** — animated logo with CSS glitch effects on entry
- **Rules** — season rules written in Markdown, rendered in-app
- **Tools** — randomizer widgets for use during the event:
  - Dice roller, coin flip, spinning wheel
  - Random movie picker, card deck, fortune ball
  - Tarot card draw, hash-based image generator, game cover generator
- **Games** — catalog of all games that have participated in the event
- **Seasons** — history and rosters of all past seasons

## Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Environment

| Variable | Description |
|---|---|
| `VITE_S3_BASE_URL` | Base URL for S3-hosted assets (posters, logos, images, game rules Markdown) |
| `VITE_TMDB_API_KEY` | TMDB API key for the random movie picker |

Game cover generation uses the public [Z-Image-Turbo Space](https://huggingface.co/spaces/mrfakename/Z-Image-Turbo) and shares the [anonymous ZeroGPU quota](https://huggingface.co/docs/hub/spaces-api-endpoints#zerogpu-spaces).

## Wheel presets

Upload a UTF-8 JSON file to `tools/wheel-presets.json` under `VITE_S3_BASE_URL`.
Use `application/json` and the same browser read access and CORS settings as the rules.
Only include information intended for site visitors.

```json
[
  { "name": "Игроки", "items": ["Игрок 1", "Игрок 2"] },
  { "name": "Характеристики", "items": ["Интеллект", "Внимательность", "Ловкость", "Ближний бой", "Владение оружием"] }
]
```

Names must be unique and nonempty. Each set contains 1–20 nonempty strings of up
to 30 characters. Repeated entries create separate sectors. Use `[]` to hide all
sets. The wheel checks the file when first opened after a page load. Replace the
object and refresh the page to pick up changes without rebuilding the site.
An invalid file disables presets until a successful retry. Manual entry still works.

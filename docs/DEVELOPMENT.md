# Wanderlust: developer notes

Build, run and deploy details moved here from the README.

## What is in here

| Path | Contents |
|---|---|
| `app/index.html` | The whole app: one HTML file, no framework, no build step. |
| `docs/` | Screenshots, thumbnails and the cover image. |
| `site/case-page.html` | The portfolio case study page. |
| `scripts/shoot.py` | Playwright script that renders the screenshots. |

## Running

Open `app/index.html` in a browser. URL options:

- `?screen=explore` (also `map`, `trips`, `profile`, `create`, `chat`, `detail`, `inbox`, `notif`) opens a given screen
- `?embed` for use inside an iframe, `?bare` for a full-bleed phone view

All content is sample data and nothing is saved. Photos are from [Unsplash](https://unsplash.com).

Designed and directed by Wendel de Freitas; written with Claude.

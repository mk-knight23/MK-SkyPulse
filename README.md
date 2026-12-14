![MK-SkyPulse — project banner](assets/banner.svg)

# MK SkyPulse

**Weather & activity planning dashboard**

Current conditions, forecast, saved locations and an activity planner in one screen.

**Live:** https://18-web-atmospheric-dashboard.vercel.app

## What it does

- Current weather and forecast from OpenWeatherMap
- Saved locations with quick switching
- Activity planner that reacts to conditions
- Settings panel with persisted preferences
- Keyboard shortcuts and optional audio feedback
- Local usage statistics

## Stack

Angular 21 · TypeScript · Tailwind CSS 4 · RxJS · Lucide icons

## Getting started

```bash
npm install
npm start          # Angular dev server (ng serve)
npm run build      # production bundle
```

## Scripts

| Script | Runs |
|---|---|
| `production` | npm run build && npm start |
| `ng` | ng |
| `start` | ng serve |
| `build` | ng build && mkdir -p dist/output && cp -r dist/weather-pwa/browser/* dist/output/ |
| `watch` | ng build --watch --configuration development |
| `test` | ng test |
| `lint` | eslint . |
| `lint:fix` | eslint . --fix |
| `format` | prettier --write . |
| `format:check` | prettier --check . |
| `type-check` | tsc --noEmit |
| `test:coverage` | vitest run --coverage |
| `test:ui` | vitest --ui |

## Testing

```bash
npm test           # unit tests (Vitest + jsdom)
npm run test:coverage
```

## Why this is here

A small, focused Angular app: a good demonstration of typed services (weather, settings, stats, audio, keyboard) with signals-style state and a settings panel that persists locally.

## License

MIT — see [LICENSE](LICENSE).

---

Built by **Kazi Musharraf** — [mkazi.live](https://mkazi.live) · [AI engineering portfolio](https://devtools.mkazi.live) · [GitHub](https://github.com/mk-knight23)

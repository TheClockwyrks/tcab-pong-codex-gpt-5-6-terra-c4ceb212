# Carom

Carom is a neon top-down paddle duel. Curve shots with paddle motion, bank them off walls, and steer around the central obstacles.

## Run

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
```

This writes the static site to `dist/`. Serve that directory with any static file server.

## Controls

- Menu: `W`/`S` or arrows, `Enter`/`Space`; `Esc` goes back
- Solo: left paddle `W`/`S` or arrows
- Versus: left paddle `W`/`S`, right paddle arrows
- `P` or `Esc`: pause; `M`: mute; backtick: debug overlay

The browser console also exposes `window.__carom`, a deterministic stepping and inspection API.

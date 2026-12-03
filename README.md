# MusicBox

A Next.js music-player prototype focused on a glass-style interface, track discovery, lyrics, and playback. It is a separate project from the native Harmonia Mobile app.

## Run locally

Use Node.js and pnpm. The repository tracks a [pnpm lockfile](pnpm-lock.yaml).

```sh
pnpm install --frozen-lockfile
cp .env.example .env.local
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). Check [`.env.example`](.env.example) for the supported provider and app settings. Keep provider secrets out of Git and never put them in `NEXT_PUBLIC_*` variables.

```sh
pnpm build
pnpm start
```

## Project map

- [`app/`](app/): Pages and API routes for discovery, lyrics, and streaming.
- [`components/`](components/): Player and interface components.
- [`lib/`](lib/): Shared configuration and application helpers.

Provider availability, quality and lyrics coverage vary by track. Do not treat this prototype as a catalog or media host. Before exposing it publicly, review access controls, upstream request deadlines and media bandwidth limits.

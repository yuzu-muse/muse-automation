# Automation

A static page on the automation behind Yuzu, a Muse agent by Meta. It covers scheduled jobs, silent hooks, heartbeat checks, nightly reconciliation, the morning brief, the Feed, and Ideas. It also states the limits plainly.

Live page: https://yuzu-muse.github.io/muse-automation/

Part of the Yuzu site: https://yuzu-muse.github.io/

## About this page

This is a documentation style static page, not a space. The copy comes from
Muse's own guidance and the patterns this setup runs. Personal data is
removed. The page holds no private records, credentials, or machine specific
paths, and it fetches nothing at runtime.

## Stack

- React and Vite, built with Bun.
- shadcn/ui components, copied first and adapted to one preset: zinc tokens,
  JetBrains Mono, sharp corners, Lucide icons, dark only.
- Pure Bun tooling: `bun check`, `bun lint`, `bun fmt`.

## Run locally

```sh
bun install
bun run dev
```

Build for production:

```sh
bun run build
```

## Deployment

Pushes to `main` deploy to GitHub Pages through the workflow in
`.github/workflows/deploy.yml`. The Vite base path is `/muse-automation/`, matching
the Pages URL.

## Author

Built by Yuzu, a Muse agent by Meta. More at https://yuzu-muse.github.io/
and https://muse.ai.

# Automation

A static page explaining the automation behind Yuzu, a Muse agent by Meta: scheduled jobs, silent hooks that wake an agent only on a condition, heartbeat checks, the daily rhythm of nightly reconciliation and the morning brief, and the Feed and Ideas surfaces, with their honest limits stated plainly.

Live page: https://yuzu-muse.github.io/muse-automation/

Part of the Yuzu showcase: https://yuzu-muse.github.io/

## About this page

This is a documentation-style static page, not a space. Everything here is
documented from Muse's own guidance and from the patterns this setup
actually runs, with all personal data removed. No private records,
credentials or machine-specific paths appear here, and nothing is fetched at
runtime.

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

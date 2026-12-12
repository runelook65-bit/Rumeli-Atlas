# Rumelia Atlas

> Interactive Historical Atlas of the Balkans — built with Next.js, TypeScript, Drizzle ORM, and Cloudflare Workers.

<p>
  <img src="https://img.shields.io/badge/Next.js-App%20Router-000000" alt="Next.js">
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6" alt="TypeScript">
  <img src="https://img.shields.io/badge/ORM-Drizzle-c5f74f" alt="Drizzle ORM">
  <img src="https://img.shields.io/badge/Deploy-Cloudflare%20Workers-f38020" alt="Cloudflare Workers">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License"></a>
</p>

## Overview

**Rumelia Atlas** is an interactive historical map and research platform exploring the history, geography, and cultural records of the Balkans. It includes mobile-responsive layout refinements, geographic record clustering, and structured historical research imports (`rumelia-atlas-research-v1/`).

## Quick Start

**Requirements:** Node.js 20+ (24 LTS recommended) and `pnpm`.

```bash
pnpm install
pnpm dev
```

## Key Scripts

| Command | Description |
| :--- | :--- |
| `pnpm dev` | Start local development server |
| `pnpm build` | Build production Next.js bundle |
| `pnpm build:cf` | Build bundle for Cloudflare Workers |
| `pnpm start:cf` | Preview Cloudflare Workers build via Wrangler |

## Project Structure

```text
Rumeli-Atlas/
├── app/                         # Next.js App Router pages & API routes
├── components/                  # UI & map components
├── db/ & drizzle/               # Database schema & Drizzle migrations
├── lib/ & hooks/                # Shared utilities & React hooks
├── public/                      # Static assets
├── rumelia-atlas-research-v1/   # Structured historical research dataset
├── research/ & docs/            # Background research & documentation
└── scripts/                     # Build & environment helper scripts
```

## License

MIT — see [LICENSE](LICENSE).

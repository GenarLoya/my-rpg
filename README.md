# my-rpg

Minimal Bun + Hono starter.

## Setup

Copy the env template and install dependencies:

```sh
cp .env.example .env
bun install
```

## Develop

```sh
bun run db:up      # start the Postgres container
bun run prisma:generate
bun run dev        # http://localhost:3000
```

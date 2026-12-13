---
title: Connectors
description: Pick a db0 connector, or one per environment.
sidebar:
  order: 2
---

Connectors come from db0 (`db0/connectors/<name>`) and each returns a `Connector` ready to pass to the plugin. Every db0 connector is supported: `better-sqlite3`, `sqlite3`, `node-sqlite`, `libsql`, `mysql2`, `postgresql`, `neon`, `planetscale`, `pglite`, `cloudflare-d1`, and the rest.

```ts
import sqlite from 'db0/connectors/better-sqlite3'

const connector = sqlite({ path: 'data.db' })
```

The same choice applies to every entrypoint — plain db0, Drizzle, and Kysely all take the connector as their second constructor argument.

## One connector per environment

Every entrypoint takes a `{ prod, dev }` pair in place of a single connector, and picks the one the session runs with — development runs `dev`, production and staging run `prod`. Each slot takes the connector itself or a factory that builds it, so only the connector the bot actually runs with is ever constructed:

```ts
import { DB0Plugin } from 'seedcord-plugin-db0'
import postgresql from 'db0/connectors/postgresql'

seedcord.attach('db', DB0Plugin, {
    prod: () => postgresql({ url: process.env.DATABASE_URL }),
    dev: () => postgresql({ url: 'postgres://localhost:5432/dev' }),
})
```

A few details worth knowing:

- Both slots hold the same connector type — the dialect decides things like the Drizzle client's type, so dev and prod vary their options, not their dialect.
- When no mode is set at all, production is the default, so a bot started with no environment runs the `prod` value.
- A plain connector — anything without `prod`/`dev` slots — passes through as it is, whatever the environment.

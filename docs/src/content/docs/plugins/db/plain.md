---
title: Plain db0
description: Raw SQL through db0's Database interface.
sidebar:
  order: 3
---

Import the class from the root `seedcord-plugin-db0` entrypoint and `getDatabase()` gives you db0's `Database`: `exec`, `prepare`, and the `sql` tagged template for typed queries.

```ts
import { DB0Plugin } from 'seedcord-plugin-db0'
import sqlite from 'db0/connectors/better-sqlite3'

seedcord.attach('db', DB0Plugin, sqlite({ path: 'data.db' }))
```

```ts mark={6-7}
import { SlashHandler, SlashRoute } from '@seedcord/gateway'

@SlashRoute('tag')
export class Tag extends SlashHandler<'tag'> {
    override async execute(): Promise<void> {
        const db = this.core.db.getDatabase()
        const result = await db.sql`SELECT * FROM tags WHERE name = ${this.options.getString('name')}`
        await this.reply(result.rows?.[0]?.value ?? 'Tag not found.')
    }
}
```

See [Connectors](/plugins/db/connectors/) for the full connector list and the `{ prod, dev }` environment form — both work with this entrypoint too.

## API

All three classes are named `DB0Plugin` — the entrypoint you import from decides which one you get.

```ts
new DB0Plugin(host, connector)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `host` | `CoreBase` | Passed by `attach()`. |
| `connector` | `Connector \| EnvironmentPair<Connector>` | The db0 connector, or a `{ prod, dev }` pair picked per environment. |

| Method | Returns | Description |
| --- | --- | --- |
| `getDatabase()` | `Database<TConnector>` | The db0 instance. Available after `init()`. |
| `init()` | `Promise<void>` | Creates the database instance. |
| `dispose()` | `Promise<void>` | Disposes the database instance. |

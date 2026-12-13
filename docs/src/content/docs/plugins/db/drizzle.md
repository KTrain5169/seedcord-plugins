---
title: Drizzle
description: A Drizzle client typed to your connector's dialect.
sidebar:
  order: 4
---

Import the class from `seedcord-plugin-db0/drizzle` and attach it with the same connector. The plugin detects the connector's dialect and builds the matching Drizzle client, so `getDatabase()` returns `DrizzleSQLiteDatabase`, `DrizzlePgDatabase`, or `DrizzleMySqlDatabase` depending on what you attached.

```ts
import { DB0Plugin } from 'seedcord-plugin-db0/drizzle'
import sqlite from 'db0/connectors/better-sqlite3'

seedcord.attach('db', DB0Plugin, sqlite({ path: 'data.db' }), { schema })
```

```ts mark={6-6}
import { SlashHandler, SlashRoute } from '@seedcord/gateway'

@SlashRoute('tag')
export class Tag extends SlashHandler<'tag'> {
    override async execute(): Promise<void> {
        const drizzle = this.core.db.getDatabase()
        const row = await drizzle.query.tags.findFirst({
            where: eq(tags.name, this.options.getString('name')),
        })
        await this.reply(row?.value ?? 'Tag not found.')
    }
}
```

Supported dialects are `sqlite`, `libsql`, `postgresql`, and `mysql` — `init()` throws on anything else. The third constructor argument is the config db0's Drizzle integration takes (`DB0DrizzleSQLiteConfig`, `DrizzlePgConfig`, or `DrizzleMySqlConfig` depending on dialect) and is optional.

`getRawDatabase()` still returns the underlying db0 `Database` when you need a raw query next to your ORM code. See [Connectors](/plugins/db/connectors/) for the full connector list and the `{ prod, dev }` environment form — both work with this entrypoint too.

## API

All three classes are named `DB0Plugin` — the entrypoint you import from decides which one you get.

```ts
new DB0Plugin(host, connector, drizzleConfig?)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `host` | `CoreBase` | Passed by `attach()`. |
| `connector` | `Connector \| EnvironmentPair<Connector>` | The db0 connector, or a `{ prod, dev }` pair picked per environment. `sqlite`, `libsql`, `postgresql`, and `mysql` dialects only. |
| `drizzleConfig` | dialect config (optional) | Passed straight to db0's Drizzle integration. |

| Method | Returns | Description |
| --- | --- | --- |
| `getDatabase()` | `DrizzleSQLiteDatabase` / `DrizzlePgDatabase` / `DrizzleMySqlDatabase` | The Drizzle client for your connector's dialect. |
| `getRawDatabase()` | `Database<TConnector>` | The underlying db0 instance. |
| `init()` | `Promise<void>` | Creates the db0 instance and the Drizzle client. Throws on an unsupported dialect. |
| `dispose()` | `Promise<void>` | Disposes the Drizzle client. |

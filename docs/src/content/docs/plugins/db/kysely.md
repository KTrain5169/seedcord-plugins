---
title: Kysely
description: A Kysely instance typed to your tables.
sidebar:
  order: 5
---

Import the class from `seedcord-plugin-db0/kysely`. Its first type parameter is your table definitions, and `getDatabase()` returns a fully typed `Kysely` instance.

```ts
import { DB0Plugin } from 'seedcord-plugin-db0/kysely'
import sqlite from 'db0/connectors/better-sqlite3'

interface DatabaseTables {
    tags: { id: number; name: string; value: string }
}

seedcord.attach('db', DB0Plugin<DatabaseTables>, sqlite({ path: 'data.db' }))
```

```ts mark={6-10}
import { SlashHandler, SlashRoute } from '@seedcord/gateway'

@SlashRoute('tag')
export class Tag extends SlashHandler<'tag'> {
    override async execute(): Promise<void> {
        const kysely = this.core.db.getDatabase()
        const row = await kysely
            .selectFrom('tags')
            .select('value')
            .where('name', '=', this.options.getString('name'))
            .executeTakeFirst()
        await this.reply(row?.value ?? 'Tag not found.')
    }
}
```

The third constructor argument takes Kysely's `KyselyConfig` minus `dialect` — db0 supplies the dialect from your connector — and is optional.

`getRawDatabase()` returns the underlying db0 `Database` when you need a raw query next to your ORM code. See [Connectors](/plugins/db/connectors/) for the full connector list and the `{ prod, dev }` environment form — both work with this entrypoint too.

## API

All three classes are named `DB0Plugin` — the entrypoint you import from decides which one you get.

```ts
new DB0Plugin<DatabaseTables>(host, connector, kyselyConfig?)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `DatabaseTables` | type parameter | Your table definitions. Types everything `getDatabase()` returns. |
| `host` | `CoreBase` | Passed by `attach()`. |
| `connector` | `Connector \| EnvironmentPair<Connector>` | The db0 connector, or a `{ prod, dev }` pair picked per environment. |
| `kyselyConfig` | `Omit<KyselyConfig, 'dialect'>` (optional) | Passed straight to db0's Kysely integration. |

| Method | Returns | Description |
| --- | --- | --- |
| `getDatabase()` | `Kysely<DatabaseTables>` | The Kysely instance. |
| `getRawDatabase()` | `Database<TConnector>` | The underlying db0 instance. |
| `init()` | `Promise<void>` | Creates the db0 instance and the Kysely instance. |
| `dispose()` | `Promise<void>` | Disposes the db0 instance. |

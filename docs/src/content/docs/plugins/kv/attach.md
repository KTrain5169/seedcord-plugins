---
title: Attach
description: Choose a driver for the KV plugin, or one per environment.
sidebar:
  order: 2
---

Pass the driver as the second constructor argument. seedcord forwards everything after the host to your constructor, so the driver simply follows the class:

```ts
import { UnstorageClass } from 'seedcord-plugin-unstorage'
import redisDriver from 'unstorage/drivers/redis'

seedcord.attach('storage', UnstorageClass<string>, redisDriver({
    base: 'redis://localhost:6379/0',
}))
```

Omit the driver and Unstorage falls back to its in-memory driver — the storage works, but everything is lost on restart.

Any [Unstorage driver](https://unstorage.unjs.io/drivers) works the same way: `fs`, `http`, `cloudflare-kv-binding`, `libsql`, and the rest are imported from `unstorage/drivers/<name>`.

## One driver per environment

Pass a `{ prod, dev }` pair instead of a single driver and the plugin picks the one the session runs with — development runs `dev`, production and staging run `prod`. Each slot takes the driver itself or a factory that builds it, so only the driver the bot actually runs with is ever constructed:

```ts
import { UnstorageClass } from 'seedcord-plugin-unstorage'
import fsDriver from 'unstorage/drivers/fs'
import memoryDriver from 'unstorage/drivers/memory'

seedcord.attach('storage', UnstorageClass<string>, {
    prod: () => fsDriver({ base: './storage' }),
    dev: () => memoryDriver(),
})
```

When no mode is set at all, production is the default, so a bot started with no environment runs the `prod` value. A plain driver — anything without `prod`/`dev` slots — passes through as it is, whatever the environment.

:::tip
The `OverrideUnstorage` decorator accepts the same two forms, per handler or middleware. See [Per-handler overrides](/plugins/kv/overrides/).
:::

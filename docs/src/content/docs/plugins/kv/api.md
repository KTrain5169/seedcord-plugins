---
title: API
description: Lifecycle and class reference for the KV plugin.
sidebar:
  order: 4
---

## Lifecycle

seedcord calls the plugin like any other:

| Method | When | What it does |
| --- | --- | --- |
| `init()` | `StartupPhase.Configuration` | Creates the `Storage` instance with the driver (or the environment's pick) you passed. |
| `dispose()` | `ShutdownPhase.Disconnect` | Calls `storage.dispose()`, closing driver connections, then closes every storage an `OverrideUnstorage` decorator built. |

## `class UnstorageClass<TValueType>`

Imported from `seedcord-plugin-unstorage`.

```ts
new UnstorageClass(host, driver?)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `host` | `CoreBase` | Passed by `attach()`. |
| `driver` | `Driver \| EnvironmentPair<Driver>` (optional) | The Unstorage driver, or a `{ prod, dev }` pair picked per environment. Defaults to in-memory storage. |

| Method | Returns | Description |
| --- | --- | --- |
| `getStorage()` | `Storage<TValueType>` | The Unstorage instance. Available after `init()`. |
| `init()` | `Promise<void>` | Creates the storage instance. |
| `dispose()` | `Promise<void>` | Disposes the storage instance, then every overridden one. |

## `OverrideUnstorage<TValueType>`

Imported from `seedcord-plugin-unstorage/decorators`. See [Per-handler overrides](/plugins/kv/overrides/) for usage.

```ts
@OverrideUnstorage<TValueType>(settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `TValueType` | type parameter | The stored value type. Declare `this.unstorage` as `Storage<TValueType>`. |
| `settings` | `Driver \| EnvironmentPair<Driver>` | The driver for this class, or a `{ prod, dev }` pair picked per environment. |

Decorates one handler or middleware class. The class reads its own storage through `this.unstorage`, built on first read and shared by every instance. The attached plugin disposes it when the bot stops.

---
title: Per-handler overrides
description: Give one handler or middleware a storage of its own with OverrideUnstorage.
sidebar:
  order: 3
---

Import `OverrideUnstorage` from `seedcord-plugin-unstorage/decorators` and decorate a handler or middleware class. The decorated class gets its own storage through `this.unstorage`, built from whatever you passed the decorator — while every other handler keeps the driver the plugin was attached with:

```ts
import { SlashHandler, SlashRoute } from '@seedcord/gateway'
import { OverrideUnstorage } from 'seedcord-plugin-unstorage/decorators'
import fsDriver from 'unstorage/drivers/fs'
import memoryDriver from 'unstorage/drivers/memory'
import type { Storage } from 'unstorage'

@SlashRoute('override_storage')
@OverrideUnstorage<string>({
    prod: () => fsDriver({ base: './logs/override-storage' }),
    dev: () => memoryDriver(),
})
export class OverrideStorage extends SlashHandler<'override_storage'> {
    declare unstorage: Storage<string>;

    override async execute(): Promise<void> {
        await this.unstorage.setItem(this.options.getString('key'), this.options.getString('value'))
        await this.reply(`The override storage holds "${await this.unstorage.getItem(this.options.getString('key'))}".`)
    }
}
```

The decorator's settings accept the same two forms as the plugin's constructor: a single driver, or a `{ prod, dev }` pair picked per environment (see [Attach](/plugins/kv/attach/#one-driver-per-environment)). A middleware gets the same treatment:

```ts
import { InteractionMiddleware, RegisterInteractionMiddleware } from '@seedcord/gateway'
import { OverrideUnstorage } from 'seedcord-plugin-unstorage/decorators'
import memoryDriver from 'unstorage/drivers/memory'
import type { Storage } from 'unstorage'

@RegisterInteractionMiddleware()
@OverrideUnstorage<string>(memoryDriver())
export class DispatchCounter extends InteractionMiddleware {
    declare unstorage: Storage<string>;

    override async execute(): Promise<void> {
        const seen = Number(await this.unstorage.getItem('dispatches')) + 1
        await this.unstorage.setItem('dispatches', String(seen))
        this.logger.debug(`dispatch ${seen}: ${this.dispatch.routeId}`)
    }
}
```

A few details worth knowing:

- The `declare unstorage: Storage<...>` line types `this.unstorage`. TypeScript's legacy decorators can't add members to the class they decorate, so the declaration is yours to write. The decorator is a legacy one for the `experimentalDecorators` setting — the TC39 decorator syntax isn't supported.
- The storage is built the first time the class reads it and is shared by every instance of that class.
- The plugin at `this.core.<your-attach-key>` is unaffected and keeps serving every other handler. Keep it attached even when every handler overrides: its `dispose()` is also what closes the storages the decorator built when the bot stops.

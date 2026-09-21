# Scripting with KubeJS

MCPSkins ships an optional KubeJS integration. With KubeJS installed you get a `MCPSkins` binding for reading and changing skin ownership, and an `MCPSkinsEvents` group for reacting to (and blocking) unlocks, equips and fusions.

This is what you want if you'd like skins to be earned rather than handed out: unlock a skin after a quest, reward a completed collection, add a pity rule to fusing, or stop players changing skins in an arena.

KubeJS is genuinely optional. Without it, MCPSkins behaves exactly as it always has and none of the integration code is even loaded.

Scripts go in `kubejs/server_scripts/`. Everything on this page is server side.

> **Registry timing.** Skin data only exists after a datapack load. Call the lookup methods from inside an event, not at the top level of a script, or you'll read an empty registry and wonder why nothing matches.

> **One shared scope.** Every file in `server_scripts/` shares a single scope, so a top-level `const TAG` in two files is a redeclaration error that stops the second file loading. Give top-level names a per-file prefix.

## The `MCPSkins` binding

### Ownership

| Method | Returns | Notes |
|---|---|---|
| `MCPSkins.has(player, skinId)` | boolean | Stock `default:` entries are never owned |
| `MCPSkins.unlock(player, skinId)` | result | Fires the unlock events |
| `MCPSkins.revoke(player, skinId)` | boolean | True if the player had it |
| `MCPSkins.getUnlocked(player)` | list of string | Every id the player owns |

`unlock` returns one of `UNLOCKED`, `ALREADY_OWNED`, `UNKNOWN_SKIN`, `UNAVAILABLE` or `CANCELLED`. Test it with `.succeeded()`, or compare `.name()` against one of those strings.

`UNAVAILABLE` means the skin is defined by a pack, but TACZ hasn't loaded the gun or attachment it paints, so granting it would hand out something the player could never see. See [Skins for guns you don't have](#skins-for-guns-you-dont-have).

`unlock` and `revoke` change saved data, so they need a real server player and must run on the server thread. They throw otherwise.

### Looking skins up

| Method | Returns |
|---|---|
| `MCPSkins.exists(skinId)` | boolean |
| `MCPSkins.getSkin(skinId)` | a skin, or null |
| `MCPSkins.getAllSkinIds()` | list of string |
| `MCPSkins.getSkinsFor(baseId)` | list of skins |
| `MCPSkins.getSkinsByRarity(rarityId)` | list of skins |

A skin has `id`, `name`, `baseId`, `attachment`, `target`, `rarityId`, `collection`, `description` and `isNew`. `baseId` is the item it belongs to, such as `tacz:m4a1` or `lrtactical:karambit`, and `target` names its family: `GUN`, `ATTACHMENT`, `MELEE`, `THROWABLE` or `CONSUMABLE`.

> **Read these with a call, not a dot.** Skins and collection progress come back as Java records, so it's `skin.id()`, not `skin.id`. Event fields are ordinary getters, so `event.player` and `event.skinId` work the way you'd expect. Getting this backwards gives you `undefined` rather than an error, which is an annoying five minutes to debug.

### Collections

| Method | Returns |
|---|---|
| `MCPSkins.getCollections()` | list of string |
| `MCPSkins.getSkinsInCollection(name)` | list of skins |
| `MCPSkins.getCollectionProgress(player, name)` | progress |

Progress has `collection()`, `owned()`, `total()` and `complete()`. A `total()` of 0 means no loaded pack declares that collection. Collection names are free text and are matched exactly, capitalisation included.

### Item stacks

| Method | Returns |
|---|---|
| `MCPSkins.getSkinOn(stack)` | skin id, or null if the item is stock |
| `MCPSkins.applySkin(stack, skinIdOrNull)` | a new stack wearing that skin |
| `MCPSkins.createUnlockItem(skinId)` | the unlock item, or an empty stack |
| `MCPSkins.createSkinnedGun(gunId, skinId)` | a gun already wearing a skin |

`applySkin` is a pure stack operation. It doesn't check ownership, doesn't add the owner lore line, and doesn't fire events, which makes it right for loot tables, kits and shop rewards. If you want a change to behave exactly as though the player did it themselves, let them equip it through the UI instead.

The creator methods return an empty stack for an unknown id, and `applySkin` hands back the stack unchanged if it isn't a skinnable TACZ item.

## Events

| Handler | Cancellable | Fires |
|---|---|---|
| `MCPSkinsEvents.unlock` | yes | Before one skin is granted |
| `MCPSkinsEvents.unlocked` | no | After a skin was granted, once per skin |
| `MCPSkinsEvents.revoked` | no | After a skin was taken away, once per skin |
| `MCPSkinsEvents.collectionCompleted` | no | When a player completes a collection |
| `MCPSkinsEvents.equip` | yes | Before a held item's skin changes |
| `MCPSkinsEvents.fuse` | yes | After the roll, before anything is spent |
| `MCPSkinsEvents.fused` | no | After a fuse completed |

### `unlock`

Fields: `player`, `skinId`, `source`, `skin`. The `source` is `COMMAND`, `UNLOCK_ITEM` or `API`.

It fires only for single unlocks, and only once the skin is known to exist and to not already be owned, so you never have to re-check either. Bulk grants (`/mcpskins give all`, starter skins) deliberately don't reach it: cancelling per skin across a whole registry isn't a useful hook, and it would fire hundreds of times.

Cancelling leaves ownership untouched, makes the unlock report `CANCELLED`, does **not** consume the unlock item the player clicked, and makes the command report failure.

### `unlocked`

Fields: `player`, `skinId`, `source`, `skin`. Here `source` can additionally be `UNLOCK_ALL` or `DEFAULT_GRANT`, because this one does fire for bulk grants, once per skin actually gained.

### `revoked`

Fields: `player`, `skinId`, `source`, where `source` is `COMMAND` or `API`. Clearing a player's skins with `/mcpskins take skins` fires one of these per skin they had.

### `collectionCompleted`

Fields: `player`, `collection`.

Only the transition from incomplete to complete fires it, so later unlocks inside an already full collection stay quiet, and a player can't farm the reward by having a skin revoked and re-granted in bulk. A bulk grant is evaluated once after the whole batch, so completing five collections with one `/mcpskins give all` fires five events, not one per skin. Stock `default:` entries carry no collection and never count toward one.

### `equip`

Fields: `player`, `hand`, `baseId`, `previousSkinId`, `newSkinId`, `unequip`.

`previousSkinId` is null when the item was bare, and `newSkinId` is null when the player is taking a skin off. Cancelling leaves the item exactly as it was, and never touches ownership.

There's deliberately no way to change `newSkinId`. Ownership is checked before this event fires, so letting a script swap the target afterwards would be a way around that check.

### `fuse`

Fields: `player`, `rarityId`, `heldSkinId`, `rolledSkinId`, `resultSkinId`, plus `setResultSkinId(id)`.

It fires after every check has passed and the result has been rolled, but before any item is consumed, which is what makes it usable for pity rules: you can see what the player was about to get and change your mind. An override naming an unknown or stock skin is refused with a warning in the log and the original roll stands, so a typo costs you the override rather than handing out a broken skin.

Cancelling consumes nothing, grants nothing, and tells the player the fuse was blocked.

### `fused`

Fields: `player`, `consumedSkinIds`, `resultSkinId`. `consumedSkinIds` has one entry per item spent, so the same id can appear more than once.

## Examples

### Unlock a skin when a condition is met

```js
// Kill 50 zombies, get the skin.
EntityEvents.death('minecraft:zombie', event => {
  const player = event.source.player
  if (!player || !player.isPlayer()) return

  const kills = (player.persistentData.getInt('zombieKills') || 0) + 1
  player.persistentData.putInt('zombieKills', kills)

  if (kills === 50 && MCPSkins.unlock(player, 'm4a1_cobra').succeeded()) {
    player.tell(Text.gold('50 zombies down. The Cobra skin is yours.'))
  }
})
```

### Reward a completed collection

```js
MCPSkinsEvents.collectionCompleted(event => {
  if (event.collection !== 'Snake Pack') return

  event.player.tell(Text.green(`Collection complete: ${event.collection}`))
  event.player.give('minecraft:diamond_block')
})
```

### A pity rule on fusing

```js
// Every 10th fuse is guaranteed to be a legendary the player is missing.
MCPSkinsEvents.fuse(event => {
  const player = event.player
  const count = (player.persistentData.getInt('fuseCount') || 0) + 1
  player.persistentData.putInt('fuseCount', count)

  if (count % 10 !== 0) return

  const wanted = MCPSkins.getSkinsByRarity('legendary')
    .filter(skin => !MCPSkins.has(player, skin.id()))

  if (wanted.length > 0) {
    event.setResultSkinId(wanted[0].id())
    player.tell(Text.gold('Pity bonus: a skin you were missing.'))
  }
})
```

### Block equipping under a condition

```js
// No skins in the arena.
MCPSkinsEvents.equip(event => {
  if (event.unequip) return

  if (event.player.stages.has('in_arena')) {
    event.player.tell(Text.red('Skins are disabled in the arena.'))
    event.cancel()
  }
})
```

## Skins for guns you don't have

A skin pack can declare skins for a gun you haven't installed. Those skins are hidden rather than shown broken: they're left out of the Armory, the refit carousel, fusion roll pools, `/mcpskins give all`, command suggestions, and every lookup method on this page. Explicit grants refuse them, and `MCPSkins.unlock` returns `UNAVAILABLE`.

Ownership is never touched by this. A player who already owns such a skin keeps it, quietly, and it comes back exactly as it was once the gunpack is installed again.

If you're authoring a pack against a gunpack you don't have installed and want to see everything anyway, turn off `content.hideUnavailableSkins` in the [server config](06-Configuration#server-settings).

## Using the API from a Java mod

The KubeJS layer is a thin wrapper over a plain Java API, so another mod can use the same contract with no KubeJS involved:

- `org.minechestplate.mcpskins.api.MCPSkinsAPI` is the facade, with the same methods as the binding above.
- `org.minechestplate.mcpskins.api.event` holds the events, posted on `NeoForge.EVENT_BUS`: `SkinUnlockEvent.Pre` and `.Post`, `SkinRevokedEvent`, `CollectionCompletedEvent`, `SkinEquipEvent`, and `SkinFuseEvent.Pre` and `.Post`. The cancellable ones implement `ICancellableEvent`.
- `SkinInfo`, `CollectionProgress`, `UnlockResult`, `UnlockSource` and `RevokeSource` are the supporting types.

```java
NeoForge.EVENT_BUS.addListener((SkinUnlockEvent.Pre event) -> {
    if (event.getSource() == UnlockSource.UNLOCK_ITEM && isBlocked(event.getPlayer())) {
        event.setCanceled(true);
    }
});
```

Everything the mod's own commands, items and UIs do goes through these same paths, so an unlock made from a script is indistinguishable from one made by a command.
# Scripting with KubeJS

MCPSkins ships an optional KubeJS integration. With KubeJS installed you get a `MCPSkins` binding for reading and changing skin ownership, and an `MCPSkinsEvents` group for reacting to (and blocking) unlocks, equips and fusions.

This is what you want if you'd like skins to be earned rather than handed out: unlock a skin after a quest, reward a completed collection, add a pity rule to fusing, or stop players changing skins in an arena.

KubeJS is genuinely optional. Without it, MCPSkins behaves exactly as it always has and none of the integration code is even loaded.

Scripts go in `kubejs/server_scripts/`. Everything on this page is server side.

> **Registry timing.** Skin data only exists after a datapack load. Call the lookup methods from inside an event, not at the top level of a script, or you'll read an empty registry and wonder why nothing matches.

> **One shared scope.** Every file in `server_scripts/` shares a single scope, so a top-level `const TAG` in two files is a redeclaration error that stops the second file loading. Give top-level names a per-file prefix.

## The `MCPSkins` binding

### Ownership

| Method | Returns | Notes |
|---|---|---|
| `MCPSkins.has(player, skinId)` | boolean | Stock `default:` entries are never owned |
| `MCPSkins.unlock(player, skinId)` | result | Fires the unlock events |
| `MCPSkins.revoke(player, skinId)` | boolean | True if the player had it |
| `MCPSkins.getUnlocked(player)` | list of string | Every id the player owns |

`unlock` returns one of `UNLOCKED`, `ALREADY_OWNED`, `UNKNOWN_SKIN`, `UNAVAILABLE` or `CANCELLED`. Test it with `.succeeded()`, or compare `.name()` against one of those strings.

`UNAVAILABLE` means the skin is defined by a pack, but TACZ hasn't loaded the gun or attachment it paints, so granting it would hand out something the player could never see. See [Skins for guns you don't have](#skins-for-guns-you-dont-have).

`unlock` and `revoke` change saved data, so they need a real server player and must run on the server thread. They throw otherwise.

### Looking skins up

| Method | Returns |
|---|---|
| `MCPSkins.exists(skinId)` | boolean |
| `MCPSkins.getSkin(skinId)` | a skin, or null |
| `MCPSkins.getAllSkinIds()` | list of string |
| `MCPSkins.getSkinsFor(baseId)` | list of skins |
| `MCPSkins.getSkinsByRarity(rarityId)` | list of skins |

A skin has `id`, `name`, `baseId`, `attachment`, `target`, `rarityId`, `collection`, `description` and `isNew`. `baseId` is the item it belongs to, such as `tacz:m4a1` or `lrtactical:karambit`, and `target` names its family: `GUN`, `ATTACHMENT`, `MELEE`, `THROWABLE` or `CONSUMABLE`.

> **Read these with a call, not a dot.** Skins and collection progress come back as Java records, so it's `skin.id()`, not `skin.id`. Event fields are ordinary getters, so `event.player` and `event.skinId` work the way you'd expect. Getting this backwards gives you `undefined` rather than an error, which is an annoying five minutes to debug.

### Collections

| Method | Returns |
|---|---|
| `MCPSkins.getCollections()` | list of string |
| `MCPSkins.getSkinsInCollection(name)` | list of skins |
| `MCPSkins.getCollectionProgress(player, name)` | progress |

Progress has `collection()`, `owned()`, `total()` and `complete()`. A `total()` of 0 means no loaded pack declares that collection. Collection names are free text and are matched exactly, capitalisation included.

### Item stacks

| Method | Returns |
|---|---|
| `MCPSkins.getSkinOn(stack)` | skin id, or null if the item is stock |
| `MCPSkins.applySkin(stack, skinIdOrNull)` | a new stack wearing that skin |
| `MCPSkins.createUnlockItem(skinId)` | the unlock item, or an empty stack |
| `MCPSkins.createSkinnedGun(gunId, skinId)` | a gun already wearing a skin |

`applySkin` is a pure stack operation. It doesn't check ownership, doesn't add the owner lore line, and doesn't fire events, which makes it right for loot tables, kits and shop rewards. If you want a change to behave exactly as though the player did it themselves, let them equip it through the UI instead.

The creator methods return an empty stack for an unknown id, and `applySkin` hands back the stack unchanged if it isn't a skinnable TACZ item.

## Events

| Handler | Cancellable | Fires |
|---|---|---|
| `MCPSkinsEvents.unlock` | yes | Before one skin is granted |
| `MCPSkinsEvents.unlocked` | no | After a skin was granted, once per skin |
| `MCPSkinsEvents.revoked` | no | After a skin was taken away, once per skin |
| `MCPSkinsEvents.collectionCompleted` | no | When a player completes a collection |
| `MCPSkinsEvents.equip` | yes | Before a held item's skin changes |
| `MCPSkinsEvents.fuse` | yes | After the roll, before anything is spent |
| `MCPSkinsEvents.fused` | no | After a fuse completed |

### `unlock`

Fields: `player`, `skinId`, `source`, `skin`. The `source` is `COMMAND`, `UNLOCK_ITEM` or `API`.

It fires only for single unlocks, and only once the skin is known to exist and to not already be owned, so you never have to re-check either. Bulk grants (`/mcpskins give all`, starter skins) deliberately don't reach it: cancelling per skin across a whole registry isn't a useful hook, and it would fire hundreds of times.

Cancelling leaves ownership untouched, makes the unlock report `CANCELLED`, does **not** consume the unlock item the player clicked, and makes the command report failure.

### `unlocked`

Fields: `player`, `skinId`, `source`, `skin`. Here `source` can additionally be `UNLOCK_ALL` or `DEFAULT_GRANT`, because this one does fire for bulk grants, once per skin actually gained.

### `revoked`

Fields: `player`, `skinId`, `source`, where `source` is `COMMAND` or `API`. Clearing a player's skins with `/mcpskins take skins` fires one of these per skin they had.

### `collectionCompleted`

Fields: `player`, `collection`.

Only the transition from incomplete to complete fires it, so later unlocks inside an already full collection stay quiet, and a player can't farm the reward by having a skin revoked and re-granted in bulk. A bulk grant is evaluated once after the whole batch, so completing five collections with one `/mcpskins give all` fires five events, not one per skin. Stock `default:` entries carry no collection and never count toward one.

### `equip`

Fields: `player`, `hand`, `baseId`, `previousSkinId`, `newSkinId`, `unequip`.

`previousSkinId` is null when the item was bare, and `newSkinId` is null when the player is taking a skin off. Cancelling leaves the item exactly as it was, and never touches ownership.

There's deliberately no way to change `newSkinId`. Ownership is checked before this event fires, so letting a script swap the target afterwards would be a way around that check.

### `fuse`

Fields: `player`, `rarityId`, `heldSkinId`, `rolledSkinId`, `resultSkinId`, plus `setResultSkinId(id)`.

It fires after every check has passed and the result has been rolled, but before any item is consumed, which is what makes it usable for pity rules: you can see what the player was about to get and change your mind. An override naming an unknown or stock skin is refused with a warning in the log and the original roll stands, so a typo costs you the override rather than handing out a broken skin.

Cancelling consumes nothing, grants nothing, and tells the player the fuse was blocked.

### `fused`

Fields: `player`, `consumedSkinIds`, `resultSkinId`. `consumedSkinIds` has one entry per item spent, so the same id can appear more than once.

## Examples

### Unlock a skin when a condition is met

```js
// Kill 50 zombies, get the skin.
EntityEvents.death('minecraft:zombie', event => {
  const player = event.source.player
  if (!player || !player.isPlayer()) return

  const kills = (player.persistentData.getInt('zombieKills') || 0) + 1
  player.persistentData.putInt('zombieKills', kills)

  if (kills === 50 && MCPSkins.unlock(player, 'm4a1_cobra').succeeded()) {
    player.tell(Text.gold('50 zombies down. The Cobra skin is yours.'))
  }
})
```

### Reward a completed collection

```js
MCPSkinsEvents.collectionCompleted(event => {
  if (event.collection !== 'Snake Pack') return

  event.player.tell(Text.green(`Collection complete: ${event.collection}`))
  event.player.give('minecraft:diamond_block')
})
```

### A pity rule on fusing

```js
// Every 10th fuse is guaranteed to be a legendary the player is missing.
MCPSkinsEvents.fuse(event => {
  const player = event.player
  const count = (player.persistentData.getInt('fuseCount') || 0) + 1
  player.persistentData.putInt('fuseCount', count)

  if (count % 10 !== 0) return

  const wanted = MCPSkins.getSkinsByRarity('legendary')
    .filter(skin => !MCPSkins.has(player, skin.id()))

  if (wanted.length > 0) {
    event.setResultSkinId(wanted[0].id())
    player.tell(Text.gold('Pity bonus: a skin you were missing.'))
  }
})
```

### Block equipping under a condition

```js
// No skins in the arena.
MCPSkinsEvents.equip(event => {
  if (event.unequip) return

  if (event.player.stages.has('in_arena')) {
    event.player.tell(Text.red('Skins are disabled in the arena.'))
    event.cancel()
  }
})
```

## Skins for guns you don't have

A skin pack can declare skins for a gun you haven't installed. Those skins are hidden rather than shown broken: they're left out of the Armory, the refit carousel, fusion roll pools, `/mcpskins give all`, command suggestions, and every lookup method on this page. Explicit grants refuse them, and `MCPSkins.unlock` returns `UNAVAILABLE`.

Ownership is never touched by this. A player who already owns such a skin keeps it, quietly, and it comes back exactly as it was once the gunpack is installed again.

If you're authoring a pack against a gunpack you don't have installed and want to see everything anyway, turn off `content.hideUnavailableSkins` in the [server config](06-Configuration#server-settings).

## Using the API from a Java mod

The KubeJS layer is a thin wrapper over a plain Java API, so another mod can use the same contract with no KubeJS involved:

- `org.minechestplate.mcpskins.api.MCPSkinsAPI` is the facade, with the same methods as the binding above.
- `org.minechestplate.mcpskins.api.event` holds the events, posted on `NeoForge.EVENT_BUS`: `SkinUnlockEvent.Pre` and `.Post`, `SkinRevokedEvent`, `CollectionCompletedEvent`, `SkinEquipEvent`, and `SkinFuseEvent.Pre` and `.Post`. The cancellable ones implement `ICancellableEvent`.
- `SkinInfo`, `CollectionProgress`, `UnlockResult`, `UnlockSource` and `RevokeSource` are the supporting types.

```java
NeoForge.EVENT_BUS.addListener((SkinUnlockEvent.Pre event) -> {
    if (event.getSource() == UnlockSource.UNLOCK_ITEM && isBlocked(event.getPlayer())) {
        event.setCanceled(true);
    }
});
```

Everything the mod's own commands, items and UIs do goes through these same paths, so an unlock made from a script is indistinguishable from one made by a command.
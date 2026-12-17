[Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Helper)

# KubeJSCuriosHelper and CuriosApi

`KubeJSCuriosHelper` adds `curios()` to players and other living entities. `player.curios()` returns a `CuriosAccess` object for that player. KubeJSCurios also exposes `CuriosApi` as a global class through `registerBindings`, so scripts can call its static methods directly. Both entry points work without `Java.loadClass`.

## Finding an equipped charm

This example uses the snow charm and the `snow` slot from [Curio Capabilities](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Items-EN). When a player logs in, the server records the slot capacity and whether the player is wearing the charm.

`kubejs/server_scripts/snow_equipment.js`

```js
PlayerEvents.loggedIn(event => {
  let gear = event.player.curios()
  let id = 'kubejs:snow_charm'
  console.info('snow slots = ' + gear.getSlotCount('snow'))
  console.info('Equipped = ' + gear.isEquippedItem(id))
  gear.findFirstByItem(id).ifPresent(result => {
    let slot = result.slotContext()
    console.info(slot.identifier() + '/' + slot.index())
  })
})
```

| At login | `snow slots` | `Equipped` | Position logged |
| --- | --- | --- | --- |
| Charm in the regular inventory | `1` | `false` | None |
| Charm equipped in the snow charm slot | `1` | `true` | `snow/0` |

`isEquippedItem` checks all equipped positions. `findFirstByItem` returns the first match, and `ifPresent` runs only when the player is wearing the charm. The `0` in `snow/0` identifies the first position. For a living entity without a Curios inventory, the slot count is `0` and the equipment check returns `false`.

## From a slot definition to a specific position

`kubejs/server_scripts/snow_slots.js`

```js
PlayerEvents.loggedIn(event => {
  let player = event.player
  let stack = Item.of('kubejs:snow_charm')
  console.info('Registered = ' + CuriosApi.getSlot('snow', player.level).isPresent())
  console.info('Assigned = ' + CuriosApi.getEntitySlots(player.getType(), player.level).containsKey('snow'))
  console.info('Candidate = ' + CuriosApi.getItemStackSlots(stack, player.level).containsKey('snow'))
  CuriosApi.getCuriosInventory(player).ifPresent(inventory => {
    inventory.findCurio('snow', 0).ifPresent(result => {
      console.info('snow/0 = ' + result.stack().id)
    })
  })
})
```

`Item.of` creates a sample stack and leaves the player's inventory untouched. With the example configuration, the first three checks all print `true` even before the player obtains a charm. `Registered` means the world defines `snow`, `Assigned` means the player has that slot type, and `Candidate` means the charm matches it. Capacity, `canEquip` and [Events and Death Drops](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Events-EN) can still restrict equipping.

The last part reads the first `snow` position. Logging in with the charm equipped prints `snow/0 = kubejs:snow_charm`. The outer `ifPresent` runs when the player has a Curios inventory. The inner one handles the item found there.

On Forge, Rhino can have trouble choosing between the single-argument `getEntitySlots` overloads for living entities and entity types. Passing `player.getType()` and `player.level` selects the overload for an entity type and a world.

## Matching the two APIs

Here `gear` is `player.curios()` and `stack` is the item stack being checked.

| Query | `CuriosAccess` | `CuriosApi` |
| --- | --- | --- |
| Registered slot types | `gear.getRegisteredSlotTypes()` | `CuriosApi.getSlots(player.level)` |
| Types assigned to the player | `gear.getEntitySlotTypes()` | `CuriosApi.getEntitySlots(player.getType(), player.level)` |
| Candidate types for an item | `gear.getSlotTypesForStack(stack)` | `CuriosApi.getItemStackSlots(stack, player.level)` |
| Curio capability | `gear.findCapability(stack)` | `CuriosApi.getCurio(stack)` |
| Player's Curios inventory | `gear.findInventory()` | `CuriosApi.getCuriosInventory(player).resolve()` |

On Forge, `CuriosApi.getCuriosInventory(player)` returns a `LazyOptional` that supports `ifPresent` directly. `gear.findInventory()` calls `resolve()` to return a Java `Optional`. Given a slot name and an index, `gear.findAt('snow', 0)` returns an `Optional<SlotResult>` directly.

Older scripts may use the deprecated methods `player.isCuriosEquipped(id)` and `player.getCuriosSlotCount('snow')`. Their 2.0 equivalents are `gear.isEquippedItem(id)` and `gear.getSlotCount('snow')`. [Curios Inventory](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory-EN) covers filtering equipped items and changing slot capacity.

---

← [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index-EN) · [Curios Inventory](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory-EN) →

[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Inventory)

# Curios Inventory

`entity.curios()` provides access to a living entity's inventory, equipped items and slot modifiers. [KubeJSCuriosHelper and CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper-EN) maps these calls to the native Curios API. These examples run on the server.

## Slot types and capacity

`kubejs/server_scripts/inventory.js`

```js
PlayerEvents.loggedIn(event => {
  let gear = event.player.curios()
  if (!gear.hasInventory()) {
    console.info('Player has no Curios inventory')
    return
  }
  console.info('Registered slots = ' + gear.getRegisteredSlotTypes().keySet())
  console.info('Assigned slots = ' + gear.getEntitySlotTypes().keySet())
  console.info('Visible/total = ' + gear.getVisibleSlotCount() + '/' + gear.getTotalSlotCount())
  console.info('Crystal slots = ' + gear.getSlotCount('crystal'))
  if (gear.getSlotCount('crystal') > 0) {
    let first = gear.getEquippedStack('crystal', 0)
    console.info(first.isEmpty() ? 'First slot is empty' : 'First slot = ' + first.id)
  }
})
```

In [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Start-EN), `getRegisteredSlotTypes()` lists every slot type in the world. `getEntitySlotTypes()` lists the types assigned to this player. `getSlotCount('crystal')` returns 2 for indices 0 and 1. A missing slot type has a count of zero.

## Finding equipped items

```js
PlayerEvents.loggedIn(event => {
  let gear = event.player.curios()
  let id = 'minecraft:amethyst_shard'
  let gem = s => s.id === id || s.id === 'minecraft:diamond'
  if (gear.isEquippedItem(id)) console.info('Amethyst equipped')
  if (gear.isEquippedWhere(gem)) console.info('At least one gem equipped')
  if (gear.isEquippedItem(id) && gear.isEquippedItem('minecraft:diamond')) {
    console.info('Both gems equipped')
  }
  gear.findFirstByItem(id).ifPresent(hit => {
    let pos = hit.slotContext()
    console.info('First amethyst at ' + pos.identifier() + '/' + pos.index())
  })
  let hits = gear.findWhere(gem)
  for (let i = 0; i < hits.size(); i++) {
    console.info(hits.get(i).stack().id)
  }
  console.info('Matches in selected slots = ' + gear.findInSlots('crystal', 'pack_ring').size())
})
```

The `gem` predicate matches amethyst shards and diamonds. Two equipped shards produce two results from `findWhere(gem)`. The set bonus message appears only when both item types are present.

| Query | Result |
| --- | --- |
| `isEquippedItem(id)`, `isEquippedWhere(filter)` | A boolean indicating whether any equipped item matches |
| `findFirstByItem(id)`, `findFirstWhere(filter)` | The first match as `Optional<SlotResult>`. `ifPresent` runs only on a match |
| `findByItem(id)`, `findWhere(filter)`, `findInSlots(...names)` | A list of matching positions. Each entry provides `stack()` and `slotContext()` |
| `findAt(name, index)`, `getEquippedStack(name, index)` | An optional result, or a stack that is empty when no item is present, respectively |
| `getSlotTypesForStack(stack)` | Candidate slots for a stack. Equipment checks still apply |
| `findCapability(stack)` | An `Optional` whose `isPresent()` reports whether the stack has a curio capability |

`findRegisteredSlotType`, `findSlotHandler`, `findInventory` and `findEquipmentHandler` return optional values. `getSlotHandlers()` lists current handlers. `requireInventory()` and `requireEquipmentHandler()` throw if the inventory is missing.

For NeoForge transfers, `gear.findResourceHandler().ifPresent(handler => console.info(handler.size()))` logs the total number of functional positions. `requireResourceHandler()` returns a `ResourceHandler<ItemResource>` or throws if unavailable. Query the handler again after the slots change.

## A slot reward for one player

```js
function grantRing(player) {
  let gear = player.curios()
  if (!gear.hasInventory() || !gear.findSlotHandler('pack_ring').isPresent()) return
  gear.addPermanentSlotModifier('pack_ring', 'kubejs:quest/first_ring', 1, 'add_value')
}

function revokeRing(player) {
  let gear = player.curios()
  if (!gear.hasInventory()) return
  gear.removeSlotModifier('pack_ring', 'kubejs:quest/first_ring')
}
```

A quest completion handler can call `grantRing(event.player)` to add one position to the player's existing `pack_ring` slots. `revokeRing(event.player)` removes that specific reward using the same ID. Defining the functions alone leaves capacity unchanged.

Permanent modifiers persist across saves. `addTransientSlotModifier` takes the same arguments but does not persist or expire on a timer. `gear.slotId('pouch', 0)` and `gear.slotId('pouch', 1)` distinguish two equipment sources.

`getSlotModifiers`, `getPermanentSlotModifiers` and `getSlotModifiersByOperation` query one slot type. `getAllSlotModifiers()` returns all modifiers. The batch operations `addPermanentSlotModifiers`, `addTransientSlotModifiers` and `removeSlotModifiers` accept a `Multimap`. `clearSlotModifiers()` also clears bonuses from unrelated sources.

## Filling an empty position

```js
function placeTestCrystal(player) {
  let gear = player.curios()
  if (!gear.hasInventory() || gear.getSlotCount('crystal') < 1) return false
  if (!gear.getEquippedStack('crystal', 0).isEmpty()) return false
  gear.setEquippedStack('crystal', 0, Item.of('minecraft:amethyst_shard'))
  return gear.getEquippedStack('crystal', 0).id === 'minecraft:amethyst_shard'
}
```

When a debug command calls `placeTestCrystal(player)`, the function creates an amethyst shard only if the first position exists and is empty. It reads the result back and returns `true` on success.

`setEquippedStack` writes directly to the target position. It neither consumes a held item nor returns a displaced item to the player. The empty-stack check preserves existing equipment.

---

← [KubeJSCuriosHelper and CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [Events and Death Drops](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Events-EN) →

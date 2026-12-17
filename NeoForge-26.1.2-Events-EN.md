[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Events)

# Events and Death Drops

`CuriosJSEvents` lets several items share a rule. These events run in `kubejs/server_scripts/curio_events.js`. The final example defines one item's behavior at startup.

## Equip and unequip checks

```js
CuriosJSEvents.canEquip(event => {
  let pos = event.slotContext
  if (pos.identifier() !== 'pack_ring' || pos.index() !== 1) return
  if (event.stack.id === 'minecraft:diamond') event.setResult('false')
})
```

The second `pack_ring` position rejects diamonds. All other items and positions retain their previous result. `CuriosJSEvents.canUnequip` handles removal. Both events use `setResult` to set the outcome.

| `TriState` argument | Effect |
| --- | --- |
| `'false'` | Denies the action |
| `'true'` | Allows the action |
| `'default'` | Restores the default check |

`'false'` is the enum value passed to `setResult`. Returning a boolean from the callback leaves the event result unchanged. Curios may check a single action several times. `change` reports actual changes to equipment.

## Equipment and capacity changes

```js
CuriosJSEvents.change(event => {
  if (event.slotType !== 'pack_ring') return
  let before = event.oldStack
  let now = event.newStack
  if (before.isEmpty() && !now.isEmpty()) {
    console.info('Equipped ' + now.id)
  } else if (!before.isEmpty() && now.isEmpty()) {
    console.info('Unequipped ' + before.id)
  } else if (!before.isEmpty() && !now.isEmpty() && before.id !== now.id) {
    console.info('Replaced ' + before.id + ' -> ' + now.id)
  }
})

CuriosJSEvents.slotModifiersUpdated(event => {
  if (event.getTypes().contains('pack_ring')) {
    console.info('Ring slots = ' + event.entity.curios().getSlotCount('pack_ring'))
  }
})
```

When a diamond enters an empty slot, `oldStack` is empty. When an emerald replaces the diamond, both stacks contain items. This example compares item IDs, so it skips replacements that only change stack data. Curios 15 reports both item replacements and changes to the same item’s state. Use `onStateChange` on the capability to handle state changes alone.

`slotModifiersUpdated` lists affected slot types in `getTypes()`. Equipping the pouch in [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Attributes-EN) logs the new ring capacity. Modifying that slot again inside the callback can trigger the event repeatedly.

## Attribute queries

```js
CuriosJSEvents.attributeModifier(event => {
  if (event.stack.id !== 'minecraft:gold_ingot') return
  event.clearModifiers()
})
```

In the item tag event, `event.addCurioTag('pack_ring', 'minecraft:gold_ingot')` allows gold ingots in ring slots. `clearModifiers()` removes all attribute bonuses from gold ingots across all positions. Tick callbacks still run.

The alternative below removes only attack speed from gold ingots in any position.

```js
let $Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')

CuriosJSEvents.attributeModifier(event => {
  if (event.stack.id !== 'minecraft:gold_ingot') return
  event.removeAttribute($Attributes.ATTACK_SPEED)
})
```

In Curios 15, `attributeModifier` runs for an item stack. `event.stack` holds that stack, and `getImmutableModifiers()` lists modifiers with their slot types. `addModifier(attribute, modifier, 'pack_ring')` limits a bonus to ring slots. Pass `'pack_ring', 'crystal'` to allow either slot type, or omit the names to allow all slots. `replaceModifier` updates the bonus and its slot types for the same attribute and ID. `removeModifier(attribute, id)` removes it from all those slots at once. The event has no wearer or slot index. [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Attributes-EN) shows how to define default modifiers by slot type.

## Death rules and dropped items

```js
CuriosJSEvents.dropRules(event => {
  event.addOverride(stack => stack.id === 'minecraft:heart_of_the_sea', 'always_keep')
  event.addOverride(stack => stack.id === 'minecraft:flint', 'always_drop')
})

CuriosJSEvents.drops(event => {
  console.info('Curio item entities to drop = ' + event.drops.size())
})
```

The heart of the sea stays with its wearer on death. Flint always drops. The `dropRules` predicate receives an item stack, while `drops` exposes item entities awaiting spawn. Each entity's `getItem()` returns its stack. Canceling the spawn alone does not guarantee that items stay in the inventory.

`change`, `dropRules` and `drops` run on the server. Equipment checks, attribute queries and capacity updates run on the corresponding logical side. [Belt Lanterns](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Lanterns-EN) covers client-side renderer registration.

## A drop rule for one item

`kubejs/startup_scripts/relic.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:heart_of_the_sea', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .dropRule((ctx, source, recentlyHit, stack) => {
        return ctx.identifier() === 'relic' ? 'always_keep' : 'default'
      }))
  })
})
```

This alternative to the previous heart of the sea rule keeps the item only in the `relic` slot. Other positions follow their default rules.

`canDrop((ctx, source, recentlyHit, stack) => false)` always keeps the item. A `true` result always drops it. `canDrop` and `dropRule` set the same callback, so the last declaration takes effect. `destroy` deletes the item.

---

← [Curios Inventory](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Inventory-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [Belt Lanterns](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Lanterns-EN) →

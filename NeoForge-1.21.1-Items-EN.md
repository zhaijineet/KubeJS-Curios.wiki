[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)

# Curio Capabilities

`CurioCapability.create()` defines how an item behaves when equipped, removed or ticked. `setCurioCapability` replaces the existing capability. `wrapCurioCapability` preserves callbacks the script leaves unchanged.

## Snow charm

`kubejs/startup_scripts/snow_charm.js`

```js
StartupEvents.registry('item', event => {
  event.create('snow_charm').displayName('Snow Charm')
    .texture('minecraft:item/snowball').maxStackSize(1)
    .setCurioCapability(CurioCapability.create()
      .canEquipFromUse(() => true)
      .canWalkOnPowderedSnow(() => true)
      .onEquip((ctx, before, now) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) {
          console.info('Equipped ' + now.id + ' in ' + ctx.identifier() + '/' + ctx.index())
        }
      })
      .onUnequip((ctx, old, replacement) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('Unequipped ' + old.id)
      })
    )
})
```

`kubejs:snow_charm` uses the snowball texture and stacks to one. `canWalkOnPowderedSnow` lets the wearer walk on powder snow. Freezing damage still follows its own rules.

`kubejs/server_scripts/snow_charm.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('snow').size(1)
  event.addCurioEntity('snow_players').player().slots('snow')
})
ServerEvents.tags('item', event => {
  event.addCurioTag('snow', 'kubejs:snow_charm')
})
```

The `curios:snow` tag assigns the charm to the `snow` slot. `/give @s kubejs:snow_charm` gives the player a charm. The server logs the incoming stack on equip and the outgoing stack on removal.

Both callbacks receive `(ctx, oldStack, newStack)`. `ctx.entity()` returns the wearer. `ctx.identifier()` and `ctx.index()` give the slot name and zero-based index. `ctx.cosmetic()` identifies a cosmetic slot and `ctx.visible()` reports visibility.

## Periodic healing

`kubejs/startup_scripts/clock.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:clock', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .afterEquip((ctx, before, now) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('Clock started')
      })
      .afterTick((ctx, stack) => {
        const wearer = ctx.entity()
        if (!wearer || wearer.level.isClientSide()) return
        if (wearer.tickCount % 100 !== 0) return
        if (wearer.getHealth() < wearer.getMaxHealth()) wearer.heal(1)
      })
      .afterUnequip((ctx, old, next) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('Clock stopped')
      }))
  })
})
```

The clock fits the `keepsake` slot in [Slots and Tags](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots-EN). `afterTick` runs after the original tick logic. Whenever `wearer.tickCount` is a multiple of 100, a wearer below maximum health recovers one health point, or half a heart. This happens about every five seconds. The counter starts when the entity spawns, so the first heal can occur sooner. Each equipped clock runs independently.

| Callback | Effect on a wrapped curio |
| --- | --- |
| `afterTick`, `afterEquip`, `afterUnequip` | Run additional logic after the corresponding action |
| `curioTick`, `onEquip`, `onUnequip` | Replace the corresponding action |
| `clearCurioTick()`, `clearOnEquip()`, `clearOnUnequip()` | Replace the corresponding action with an empty callback |

Setting the same action twice on a builder keeps the last callback. A later `setCurioCapability` clears earlier wrappers.

## Equipment restrictions

`kubejs/startup_scripts/emerald.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:emerald', item => {
    item.setCurioCapability(CurioCapability.create()
      .canEquip((ctx, stack) => ctx.identifier() === 'pack_ring' &&
        ctx.index() === 0 && stack.getCount() === 1)
      .canUnequip((ctx, stack) => {
        const wearer = ctx.entity()
        return !wearer || wearer.isShiftKeyDown() || wearer.isCreative()
      })
      .canEquipFromUse(() => true))
  })
})
```

A player can equip a single emerald in the first `pack_ring` position. Removal requires sneaking or creative mode. `canEquipFromUse` permits an equip attempt on right-click. Item tags and equipment checks still apply.

`.hasCurioCapability(stack => stack.getCount() === 1)` controls whether the stack exposes the entire capability. `canEquip` controls the equip check alone.

## Passive effects and tooltips

`kubejs/startup_scripts/gold.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:gold_ingot', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .makesPiglinsNeutral(() => true)
      .isEnderMask((ctx, enderman, stack) => ctx.identifier() === 'head')
      .modifySlotsTooltip((lines, tooltipContext, stack) => {
        const List = Java.loadClass('java.util.ArrayList')
        const result = new List(lines)
        result.add(Text.of('Keeps piglins neutral while equipped'))
        return result
      }))
  })
})
```

For players with a `head` slot, `event.addCurioTag('head', 'minecraft:gold_ingot')` in the item tag event makes gold ingots wearable there. An equipped gold ingot keeps piglins neutral. The `isEnderMask` callback prevents eye contact from provoking endermen only in the `head` slot. `modifySlotsTooltip` and `modifyAttributesTooltip` both receive `(lines, tooltipContext, stack)` and return a list of text components. Tooltip changes leave the actual attributes intact.

## Other callbacks

| Callback | Purpose |
| --- | --- |
| `onEquipFromUse`, `modifyEquipSound` | Handle equipping from use and supply an `ICurio.SoundInfo` for the sound |
| `modifyFortuneLevel((ctx, loot, stack) => 1)` | Supply a Fortune level to loot calculations that query Curios |
| `modifyLootingLevel((ctx, loot, stack) => 1)` | Supply a Looting level. The `loot` argument can be null |
| `curioBreak` | Handle breakage. The item controls durability loss |
| `canSync`, `writeSyncData`, `readSyncData` | Control extra synchronization. The writer returns a `CompoundTag` and the reader receives `(ctx, data, stack)` |
| `dropRule`, `canDrop` | Set the item rules covered in [Events and Death Drops](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events-EN) |

---

← [Slot Names and Icons](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes-EN) →

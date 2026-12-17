[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)

# Curio Capabilities

`CurioCapability.create()` defines how an item behaves when equipped, removed or ticked. The choice between the two methods depends on which existing Curios behaviors the item should keep.

| Goal | Method | Callbacks left unspecified |
| --- | --- | --- |
| Define the first capability or replace it entirely | `setCurioCapability` | Use Curios defaults instead of the original implementation |
| Extend an existing curio or replace selected behaviors | `wrapCurioCapability` | Call the original implementation |

Slots and tags determine where an item fits. An item can be wearable without implementing any custom Curios callbacks.

## Snow charm

`kubejs/startup_scripts/snow_charm.js`

```js
StartupEvents.registry('item', event => {
  event.create('snow_charm')
    .texture('minecraft:item/snowball').maxStackSize(1)
    .setCurioCapability(CurioCapability.create()
      .canEquipFromUse(() => true)
      .canWalkOnPowderedSnow(() => true)
      .onEquip((ctx, before, now) => {
        let wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) {
          console.info('Equipped ' + now.id + ' in ' + ctx.identifier() + '/' + ctx.index())
        }
      })
      .onUnequip((ctx, old, replacement) => {
        let wearer = ctx.entity()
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

The `curios:snow` tag assigns the charm to the `snow` slot. After a restart, `/give @s kubejs:snow_charm` gives the player a charm. The server logs the incoming stack on equip and the outgoing stack on removal. The examples in [KubeJSCuriosHelper and CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Helper-EN) use this charm to check what a player is wearing.

Both callbacks receive `(ctx, oldStack, newStack)`. `ctx.entity()` returns the wearer. `ctx.identifier()` and `ctx.index()` give the slot name and zero-based index. `ctx.cosmetic()` identifies a cosmetic slot and `ctx.visible()` reports visibility.

## Extending the Fire Gauntlet from Artifacts

Artifacts 13.2.5 supplies the Fire Gauntlet's right-click equip check. This script uses `wrapCurioCapability` to add 30% of base attack speed while keeping the original `canEquipFromUse` callback.

`kubejs/startup_scripts/fire_gauntlet.js`

```js
ItemEvents.modification(event => {
  event.modify('artifacts:fire_gauntlet', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:generic.attack_speed', 'kubejs:fire_gauntlet_speed', 0.3, 'add_multiplied_base'))
  })
})
```

With Artifacts installed and its Curios integration enabled, the gauntlet still equips on right-click or by hand in a functional `hands` slot. With empty hands and no other attack speed modifiers, `/attribute @s minecraft:generic.attack_speed get` shows 4 before equipping one gauntlet, 5.2 while wearing it and 4 after removal.

Changing only `wrapCurioCapability` to `setCurioCapability` still raises attack speed to 5.2, but `canEquipFromUse` changes from `true` to `false`. Melee hits still ignite targets in both cases because Artifacts handles ignition in its own attack event.

To disable only right-click equipping, the same wrapper can include `.canEquipFromUse(() => false)` before `addAttribute`. Artifacts still handles the other Curios callbacks.

| Callback | Effect on a wrapped curio |
| --- | --- |
| `afterTick`, `afterEquip`, `afterUnequip` | Run additional logic after the corresponding action |
| `curioTick`, `onEquip`, `onUnequip` | Replace the corresponding action |
| `clearCurioTick()`, `clearOnEquip()`, `clearOnUnequip()` | Replace the corresponding action with an empty callback |

Setting the same callback twice on one builder keeps the last definition. A later `setCurioCapability` discards previous script definitions and wrappers for that item.

## Periodic healing with a clock

The `keepsake` slot in [Slots and Tags](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots-EN) accepts a clock. A vanilla clock has no custom Curios behavior, so this script uses `setCurioCapability` to define `curioTick`.

`kubejs/startup_scripts/clock.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:clock', item => {
    item.setCurioCapability(CurioCapability.create()
      .curioTick((ctx, stack) => {
        let wearer = ctx.entity()
        if (!wearer || wearer.level.isClientSide()) return
        if (wearer.tickCount % 100 !== 0) return
        if (wearer.getHealth() < wearer.getMaxHealth()) wearer.heal(1)
      }))
  })
})
```

Whenever `wearer.tickCount` is a multiple of 100, a wearer below maximum health recovers one health point, or half a heart. This happens about every five seconds. The counter starts when the entity spawns, so the first heal can occur sooner. Each equipped clock runs independently.

## Translating item names and tooltips

The default translation key for `kubejs:snow_charm` is `item.kubejs.snow_charm`. The empty slot uses `curios.identifier.snow`. The gold ingot example below uses a custom key, `tooltip.kubejs.gold_ingot.piglins`. These entries belong in the same JSON object as `curios.identifier.crystal` from [Slot Names and Icons](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources-EN).

`kubejs/assets/kubejs/lang/zh_cn.json`

```json
{
  "item.kubejs.snow_charm": "雪地护符",
  "curios.identifier.snow": "雪地护符槽",
  "tooltip.kubejs.gold_ingot.piglins": "佩戴后可使猪灵保持中立"
}
```

`kubejs/assets/kubejs/lang/en_us.json`

```json
{
  "item.kubejs.snow_charm": "Snow Charm",
  "curios.identifier.snow": "Snow Charm Slot",
  "tooltip.kubejs.gold_ingot.piglins": "Keeps piglins neutral while equipped"
}
```

`F3 + T` reloads the language files on the client. In US English the item reads “Snow Charm” and the empty slot reads “Snow Charm Slot”. Switching languages changes both labels while the item and slot IDs stay the same.

## Equipment restrictions

`kubejs/startup_scripts/emerald.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:emerald', item => {
    item.setCurioCapability(CurioCapability.create()
      .canEquip((ctx, stack) => ctx.identifier() === 'pack_ring' &&
        ctx.index() === 0 && stack.getCount() === 1)
      .canUnequip((ctx, stack) => {
        let wearer = ctx.entity()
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
let $ArrayList = Java.loadClass('java.util.ArrayList')

ItemEvents.modification(event => {
  event.modify('minecraft:gold_ingot', item => {
    item.setCurioCapability(CurioCapability.create()
      .makesPiglinsNeutral(() => true)
      .isEnderMask((ctx, enderman, stack) => ctx.identifier() === 'head')
      .modifySlotsTooltip((lines, tooltipContext, stack) => {
        let result = new $ArrayList(lines)
        result.add(Text.translatable('tooltip.kubejs.gold_ingot.piglins'))
        return result
      }))
  })
})
```

For players with a `head` slot, `event.addCurioTag('head', 'minecraft:gold_ingot')` in the item tag event makes gold ingots wearable there. An equipped gold ingot keeps piglins neutral. The `isEnderMask` callback prevents eye contact from provoking endermen only in the `head` slot. `modifySlotsTooltip` and `modifyAttributesTooltip` both receive `(lines, tooltipContext, stack)` and return a list of text components. Tooltip changes leave the actual attributes intact.

`Text.translatable('tooltip.kubejs.gold_ingot.piglins')` lets each client display the tooltip in its selected language.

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

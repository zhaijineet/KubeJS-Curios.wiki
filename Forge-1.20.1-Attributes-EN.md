[Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes)

# Attribute and Slot Modifiers

An equipped diamond adds 4 maximum health and 30% of base attack speed. The diamond fits the `pack_ring` slots defined in [Slots and Tags](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Slots-EN).

## Attribute bonuses

`kubejs/startup_scripts/gem_stats.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:diamond', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:generic.max_health', 'kubejs:diamond_health', 4, 'addition')
      .addAttribute('minecraft:generic.attack_speed', 'kubejs:diamond_speed', 0.3, 'multiply_base'))
  })
})
```

Four extra points of maximum health give the wearer room for two more hearts. Current health stays the same. With a base attack speed of 4, one diamond raises attack speed to 5.2. A diamond in each slot brings it to `4 × (1 + 0.3 + 0.3) = 6.4`.

| Operation | Amount | Calculation |
| --- | --- | --- |
| `addition` | `4` | Adds 4 |
| `multiply_base` | `0.3` | Adds 30% of the value after flat bonuses. Bonuses of this type add together |
| `multiply_total` | `0.3` | Multiplies the current result by 1.3. Each independent modifier applies in turn |

## Modifier identity

The second argument to `addAttribute` is a display name. Curios derives a UUID from the slot type and index. Different positions have independent modifiers. Reusing a UUID for the same attribute in one position updates the existing modifier.

`kubejs/startup_scripts/quartz.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:quartz', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttributeWithUuid('minecraft:generic.attack_speed',
        'b56fe24f-b85a-48d5-8fa3-8308f9e5446c', 1, 'addition'))
  })
})
```

`addAttributeWithUuid` gives every piece of quartz the same modifier UUID. These bonuses cannot stack independently, and removing one piece may affect the others. Equipment checks control how many pieces a player can wear.

## Limiting a bonus to one position

`kubejs/startup_scripts/crystal_effect.js`

```js
let $Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')

ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      let slot = c.slotContext
      if (slot.identifier() !== 'crystal' || slot.index() !== 0) return
      c.modifyForSlot($Attributes.ATTACK_SPEED, 'kubejs:first_crystal', 1, 'addition')
    }))
  })
})
```

This script replaces the attack speed example in [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start-EN). The `crystal` index starts at zero. A shard in the first position adds attack speed. The second position still accepts a shard.

`modifyForSlot` uses the current `c.uuid`. `modifyWithUuid` accepts an explicit UUID. `removeByUuid` matches a UUID and `remove` matches a name. `c.stack` and `c.modifiers` expose the current stack and modifier collection.

`removeAttribute('minecraft:generic.attack_speed')` removes every attack speed modifier from the current result. `clearAttributes()` clears all attributes. Changes run in declaration order and can affect modifiers supplied by the wrapped curio.

## A pouch with extra ring slots

In this standalone example, a piece of leather acts as a pouch. The player starts with one `pack_ring` slot, gains two more while wearing the pouch and returns to one after removing it.

`kubejs/server_scripts/pouch.js`

```js
ServerEvents.highPriorityData(event => {
  event.addCurioSlot('pouch').size(1)
  event.addCurioSlot('pack_ring').size(1)
  event.addCurioEntity('pouch_players').player().slots('pouch', 'pack_ring')
})
ServerEvents.tags('item', event => {
  event.addCurioTag('pouch', 'minecraft:leather')
  event.addCurioTag('pack_ring', 'minecraft:diamond')
})
```

`kubejs/startup_scripts/pouch.js`

```js
let $SlotAttribute = Java.loadClass('top.theillusivec4.curios.api.SlotAttribute')

ItemEvents.modification(event => {
  event.modify('minecraft:leather', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      if (c.slotContext.identifier() !== 'pouch') return
      c.modifyForSlot($SlotAttribute.getOrCreate('pack_ring'), 'kubejs:pouch', 2, 'addition')
    }))
  })
})
```

The leather occupies `pouch`. `$SlotAttribute.getOrCreate('pack_ring')` identifies the slot type that gains capacity. The pouch keeps its own position when the bonus ends. Removing the pouch also removes both extra ring positions, which can displace any items still in them.

---

← [Curio Capabilities](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Items-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index-EN) · [KubeJSCuriosHelper and CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Helper-EN) →

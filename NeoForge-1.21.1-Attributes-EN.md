[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes)

# Attribute and Slot Modifiers

An equipped diamond adds 4 maximum health and 30% of base attack speed. The diamond fits the `pack_ring` slots defined in [Slots and Tags](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots-EN).

## Attribute bonuses

`kubejs/startup_scripts/gem_stats.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:diamond', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:generic.max_health', 'kubejs:diamond_health', 4, 'add_value')
      .addAttribute('minecraft:generic.attack_speed', 'kubejs:diamond_speed', 0.3, 'add_multiplied_base'))
  })
})
```

Four extra points of maximum health give the wearer room for two more hearts. Current health stays the same. With a base attack speed of 4, one diamond raises attack speed to 5.2. A diamond in each slot brings it to `4 × (1 + 0.3 + 0.3) = 6.4`.

| Operation | Amount | Calculation |
| --- | --- | --- |
| `add_value` | `4` | Adds 4 |
| `add_multiplied_base` | `0.3` | Adds 30% of the value after flat bonuses. Bonuses of this type add together |
| `add_multiplied_total` | `0.3` | Multiplies the current result by 1.3. Each independent modifier applies in turn |

## Modifier identity

The second argument to `addAttribute` is a resource ID. The builder appends the slot name and index. The two diamonds use `kubejs:diamond_speed/pack_ring/0` and `kubejs:diamond_speed/pack_ring/1`, so removing one leaves the other bonus in place.

Reusing the same attribute and ID in one position updates the existing modifier. Different IDs can contribute independent bonuses in the same position.

## Limiting a bonus to one position

`kubejs/startup_scripts/crystal_effect.js`

```js
let $Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')

ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      let slot = c.getSlotContext()
      if (slot.identifier() !== 'crystal' || slot.index() !== 0) return
      c.modify($Attributes.ATTACK_SPEED, 'kubejs:first_crystal', 1, 'add_value')
    }))
  })
})
```

This script replaces the attack speed example in [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start-EN). The `crystal` index starts at zero. A shard in the first position adds attack speed. The second position still accepts a shard.

`modify` takes a `Holder<Attribute>` and a resource ID. If the collection already contains the ID with this slot's suffix, `modify` updates that entry. Otherwise it uses the supplied ID directly. `remove` follows the same lookup rule. `getStack()` and `getModifiers()` expose the current stack and modifier collection.

`removeAttribute('minecraft:generic.attack_speed')` removes every attack speed modifier from the current result. `clearAttributes()` clears all attributes. Changes run in declaration order and can affect modifiers supplied by the wrapped curio.

## A pouch with extra ring slots

In this standalone example, a piece of leather acts as a pouch. The player starts with one `pack_ring` slot, gains two more while wearing the pouch and returns to one after removing it.

`kubejs/server_scripts/pouch.js`

```js
ServerEvents.generateData('after_mods', event => {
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
      if (c.getSlotContext().identifier() !== 'pouch') return
      c.modify($SlotAttribute.getOrCreate('pack_ring'), c.getIdentifier(), 2, 'add_value')
    }))
  })
})
```

The leather occupies `pouch`. `$SlotAttribute.getOrCreate('pack_ring')` identifies the slot type that gains capacity. The pouch keeps its own position when the bonus ends. Removing the pouch also removes both extra ring positions, which can displace any items still in them.

---

← [Curio Capabilities](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [KubeJSCuriosHelper and CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Helper-EN) →

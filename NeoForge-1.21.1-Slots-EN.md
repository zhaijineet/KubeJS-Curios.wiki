[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots)

# Slots and Tags

A slot type defines capacity and display settings. Entity assignments give the slots to specific entities. The default validator, `curios:tag`, checks item tags when an item enters a slot.

`kubejs/server_scripts/slots.js`

## Entity assignments

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('pack_ring').size(2).order(20)
  event.addCurioSlot('pack_bell').size(1).order(30)
    .addCosmetic(true).renderToggle(true)

  event.addCurioEntity('players_accessories')
    .entities('minecraft:player').slots('pack_ring', 'pack_bell')
  event.addCurioEntity('farm_bells')
    .entities('minecraft:cow', 'minecraft:sheep').slots('pack_bell')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('pack_ring', 'minecraft:diamond', 'minecraft:emerald')
    .add('minecraft:gold_nugget')
  event.addCurioTag('pack_bell', 'minecraft:bell')
})
```

Players receive two ring slots and one bell slot. Cows and sheep receive one bell slot each. The `farm_bells` assignment leaves the slot empty and provides no inventory screen for these animals.

`.player()` is shorthand for `.entities('minecraft:player')`. Repeated calls to `entities`, `slots` and `validators` on the same builder combine unique entries. Listing `pack_ring` twice gives the entity one slot type. Its `size` determines the number of positions.

### Entity type tags

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioEntity('raider_bells')
    .entityTags('minecraft:raiders').slots('pack_bell')
})
```

Every entity type in `minecraft:raiders` receives the `pack_bell` slot. `entityTags` takes the tag ID and writes `#minecraft:raiders` to the generated JSON.

## Resizing an existing slot type

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('ring').size(2)
  event.addCurioEntity('pack_extra_rings').player().slots('ring')
})
```

Curios provides the `ring` slot type. The default `SET` operation keeps the highest size declared across data packs. A pack with four ring slots still has four after `.size(2)`.

| Method chain after `addCurioSlot('ring')` | Effect |
| --- | --- |
| `.size(2)` | Sets a minimum base size of two |
| `.operation('add').size(1)` | Adds one to the base size |
| `.operation('remove').size(1)` | Subtracts one using a positive amount |
| `.replace(true).size(1)` | Replaces lower-priority definitions with a size of one and may reset other settings |

Two calls to `addCurioSlot('ring')` in the same generation phase target the same file. The last definition wins. Within one chain, `.size(1).size(2)` writes 2. Reducing capacity can displace items in the affected positions.

## Display and drop rules

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('keepsake')
    .size(1).order(15).validators('curios:tag')
    .dropRule('always_keep').renderToggle(true)
    .addCosmetic(true).useNativeGui(true)
  event.addCurioEntity('keepsake_players').player().slots('keepsake')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('keepsake', 'minecraft:clock')
})
```

The `keepsake` slot accepts a clock and keeps it on death by default. The tag makes the clock wearable. The healing effect comes from the script in [Curio Capabilities](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items-EN) and only works in a functional slot.

| Method | Effect |
| --- | --- |
| `order(15)` | Lower values appear earlier in the Curios inventory |
| `icon('kubejs:slot/keepsake')` | Sets the empty slot icon. [Slot Names and Icons](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources-EN) covers the texture path |
| `validators('curios:tag')` | Selects the registered item tag validator |
| `renderToggle(true)` | Shows a visibility toggle. The item renderer draws the model |
| `addCosmetic(true)` | Adds a cosmetic slot |
| `useNativeGui(false)` | Hides the slot from the native Curios screen |
| `dropRule(...)` | `default` follows the default rule, `always_keep` retains the item, `always_drop` drops it and `destroy` deletes it |

`addCurioEntity(...).replace(true)` affects entity assignments. Items and events can also define their own rules as shown in [Events and Death Drops](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events-EN).

## Item tags

```js
ServerEvents.tags('item', event => {
  event.add('kubejs:gem_candidates', ['minecraft:quartz', 'minecraft:lapis_lazuli'])
  event.addCurioTag('pack_ring', '#kubejs:gem_candidates').add('minecraft:amethyst_shard')
})
```

`addCurioTag` takes a slot name and at least one item or tag in an item tag event. It returns KubeJS's `TagWrapper`, so `.add()` can extend the same tag. `pack_ring` now accepts quartz, lapis lazuli and amethyst shards. `event.remove('curios:pack_ring', 'minecraft:diamond')` removes a direct entry. Nested tags may still include diamonds.

## JSON definitions

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('relic', {
    size: 1, operation: 'SET', validators: ['curios:tag'],
    render_toggle: true, drop_rule: 'ALWAYS_KEEP'
  })
  event.addCurioEntity('relic_players', {
    entities: ['minecraft:player'], slots: ['relic']
  })
})

ServerEvents.tags('item', event => {
  event.addCurioTag('relic', 'minecraft:heart_of_the_sea')
})
```

The two-argument forms write Curios fields directly and return no builder. KubeJSCurios converts `conditions` to `neoforge:conditions`. The two keys are mutually exclusive. Slot names and assignment filenames accept lowercase letters, digits, periods, underscores and hyphens. A leading `_`, a trailing `.json`, and the names `.` and `..` are invalid.

---

← [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [Slot Names and Icons](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources-EN) →

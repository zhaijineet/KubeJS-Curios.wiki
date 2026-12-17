[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start)

# An Amethyst Curio

Players have two `crystal` slots. Each slot holding an amethyst shard adds 1 to attack speed.

> **Use `let` instead of `const` in KubeJS scripts.** In the Rhino engine used by KubeJS, a variable declared with `const` inside a loop can keep its value from the first iteration.

## Slots and item tags

`kubejs/server_scripts/crystal_slots.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('crystal').size(2)
  event.addCurioEntity('crystal_players').player().slots('crystal')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('crystal', 'minecraft:amethyst_shard')
})
```

`.size(2)` sets the number of slots. `crystal_players` names the assignment file, and `.player()` selects the entity type. `addCurioTag` adds the shard to the `curios:crystal` item tag, so players can place a shard in either slot.

[Slot Names and Icons](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources-EN) adds localized names and an empty slot icon to these two positions.

## Attack speed

`kubejs/startup_scripts/crystal_effect.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.setCurioCapability(
      CurioCapability.create()
        .canEquipFromUse(() => true)
        .addAttribute('minecraft:generic.attack_speed', 'kubejs:crystal_speed', 1, 'add_value')
    )
  })
})
```

`setCurioCapability` gives the vanilla amethyst shard its curio behavior. `canEquipFromUse` allows right-click equipping. `addAttribute` gives each equipped position its own attack speed modifier. [Curio Capabilities](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items-EN) shows how to extend a curio from another mod.

With a base attack speed of 4 and no other modifiers, a shard in each slot raises the value to 6. Removing one shard brings it down to 5. Removing both restores 4. The command `/attribute @s minecraft:generic.attack_speed get` reports the current value.

The bonus applies wherever the shard can be equipped. The amethyst example in [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes-EN) limits it to the first `crystal` slot.

## Script loading

| Directory | Contents | Loaded on |
| --- | --- | --- |
| `kubejs/startup_scripts/` | Item registration and curio capabilities | Game or server startup |
| `kubejs/server_scripts/` | Slots, tags and server events | World load or `/reload` |
| `kubejs/client_scripts/` | Curio renderers | Each client's startup or client script reload |

KubeJSCurios 2.0.0 requires at least NeoForge `21.1.265`, KubeJS `2101.7.2-build.381`, Rhino `2101.2.7-build.81`, and Curios `9.6.1+1.21.1` on both the client and the server. Optional editor support is covered in [Completions and Troubleshooting](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Troubleshooting-EN).

---

[Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [Slots and Tags](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots-EN) →

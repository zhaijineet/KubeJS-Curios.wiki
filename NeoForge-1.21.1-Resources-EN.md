[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources)

# Slot Names and Icons

Both `crystal` slots from [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start-EN) share a name and an icon. Hovering over either empty slot shows “Crystal Slot” in US English. Switching the game to Simplified Chinese changes the tooltip. Placing a shard in the slot replaces the outline with the item icon.

## Slot definition

`kubejs/server_scripts/crystal_slots.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('crystal').size(2).icon('kubejs:slot/empty_crystal_slot')
  event.addCurioEntity('crystal_players').player().slots('crystal')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('crystal', 'minecraft:amethyst_shard')
})
```

This version adds `.icon(...)` after `.size(2)` in the existing slot definition. The ID stays `crystal`, so the player assignment, item tag and attack speed bonus still apply. Only the slot definition line changes in an existing script.

## Language files

Curios looks up `curios.identifier.<slot ID>` to display a slot name. Both language files use the same key.

`kubejs/assets/kubejs/lang/zh_cn.json`

```json
{
  "curios.identifier.crystal": "水晶槽"
}
```

`kubejs/assets/kubejs/lang/en_us.json`

```json
{
  "curios.identifier.crystal": "Crystal Slot"
}
```

In an existing file, the new key belongs in the same JSON object as the other translations. Curios supplies translations for preset slots such as `ring`. If the selected language lacks a translation, Minecraft checks `en_us`. If both are missing, the default empty slot tooltip capitalizes the first letter of the ID. For example, `crystal` becomes `Crystal` and `pack_ring` becomes `Pack_ring`.

## Empty slot icon

![Crystal slot icon](https://raw.githubusercontent.com/wiki/zhaijineet/KubeJS-Curios/images/empty_crystal_slot.png) The [crystal slot PNG](https://raw.githubusercontent.com/wiki/zhaijineet/KubeJS-Curios/images/empty_crystal_slot.png) is a 16×16 image with a transparent background. It contains only the crystal outline. The inventory screen draws the slot border.

| Resource ID in the script | Image path on the client |
| --- | --- |
| `kubejs:slot/empty_crystal_slot` | `kubejs/assets/kubejs/textures/slot/empty_crystal_slot.png` |

The namespace `kubejs` selects the directory under `assets`. The path after the colon is relative to `textures/` and omits `.png`. Curios already includes `slot/` in the texture atlas. A custom PNG at the same location replaces the sample icon.

## Reloading resources

`/reload` updates the slot definition on the server. `F3 + T` reloads language files and textures on the client. Each player in a multiplayer game needs the client resources. Reopening the Curios inventory shows the outline in both empty slots. Switching languages changes the tooltip.

---

← [Slots and Tags](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [Curio Capabilities](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items-EN) →

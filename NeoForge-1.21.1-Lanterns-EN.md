[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns)

# Belt Lanterns

This example extends the belt lantern from [issue #3](https://github.com/zhaijineet/KubeJS-Curios/issues/3) with a block model on each side of the belt. Both slots accept regular lanterns and soul lanterns. The slot index determines the side, and the equipped item determines the model.

## Belt slots

`kubejs/server_scripts/belt_lanterns.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('belt').size(2).renderToggle(true)
  event.addCurioEntity('lantern_wearers').player().slots('belt')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('belt', 'minecraft:lantern', 'minecraft:soul_lantern')
})
```

Both lanterns belong to `curios:belt`. `.size(2)` gives players at least two belt positions and preserves a larger existing capacity. The alternative `.operation('add').size(1)` adds one position to the existing count.

## Block models

`kubejs/client_scripts/belt_lanterns.js`

```js
let HumanoidModel = Java.loadClass('net.minecraft.client.model.HumanoidModel')
let BlockItem = Java.loadClass('net.minecraft.world.item.BlockItem')

CuriosJSEvents.registerRenderer(event => {
  function drawLantern(c) {
    let pos = c.slotContext
    if (pos.identifier() !== 'belt' || !pos.visible()) return
    let item = c.stack.getItem()
    let model = c.renderLayerParent.getModel()
    if (!(item instanceof BlockItem) || !(model instanceof HumanoidModel)) return

    let pose = c.matrixStack
    let side = pos.index() % 2 === 0 ? 1 : -1
    let row = Math.floor(pos.index() / 2)
    pose.pushPose()
    model.body.translateAndRotate(pose)
    pose.translate(side * 0.32, 0.73 + row * 0.32, -0.08)
    pose.scale(-0.60, -0.60, 0.60)
    pose.translate(-0.5, -0.5, -0.5)
    Client.getBlockRenderer().renderSingleBlock(
      item.getBlock().defaultBlockState(), pose, c.renderTypeBuffer,
      c.light, OverlayTexture.NO_OVERLAY
    )
    pose.popPose()
  }

  event.register('minecraft:lantern', drawLantern)
  event.register('minecraft:soul_lantern', drawLantern)
})
```

`event.register` maps both item IDs to `drawLantern`. The callback draws visible belt items on humanoid models. `item.getBlock().defaultBlockState()` supplies the block state for the equipped lantern.

`model.body.translateAndRotate(pose)` attaches the lantern to the torso. The lantern stays at the waist when the player looks down and tilts with the body when the player sneaks.

| Index | X | Y | Z |
| --- | --- | --- | --- |
| `0` | `0.32` | `0.73` | `-0.08` |
| `1` | `-0.32` | `0.73` | `-0.08` |
| `2` | `0.32` | `1.05` | `-0.08` |

`side` mirrors each pair of lanterns. `row` starts a new row every two positions. Adding `if (pos.index() > 1) return` after the declaration of `pos` limits the display to two lanterns.

`scale(-0.60, -0.60, 0.60)` turns the model half a turn around Z and scales it to 60%. A block model starts at a corner. Translating it by half a block along each axis places its center at the attachment point. `pushPose()` saves the current transform. `popPose()` restores it after drawing. All slot, visibility and model checks run before `pushPose()`.

`c.light` supplies the ambient light level. Drawing the model leaves nearby blocks at their existing light levels.

## Matching modded lanterns by name

Both lantern scripts load the classes and define `eachBeltLantern` at the top of the file. The helper scans the item registry during tag generation on the server and renderer registration on the client.

```js
let Registry = Java.loadClass('net.minecraft.core.registries.BuiltInRegistries')
let LanternBlockItem = Java.loadClass('net.minecraft.world.item.BlockItem')

function eachBeltLantern(accept) {
  Registry.ITEM.keySet().forEach(key => {
    let path = String(key.getPath())
    if (!/(^|_)lantern(_|$)/.test(path)) return
    if (path === 'jack_o_lantern') return
    if (Registry.ITEM.get(key) instanceof LanternBlockItem) accept(String(key))
  })
}
```

Both `ruby_lantern` and `iron_bulb_lantern_white` match the pattern. The helper excludes jack o'lanterns and items without blocks. These calls replace the explicit lists of item IDs in the two scripts.

| Location | Call |
| --- | --- |
| `ServerEvents.tags('item', …)` | `eachBeltLantern(id => event.addCurioTag('belt', id))` |
| `CuriosJSEvents.registerRenderer` | `eachBeltLantern(id => event.register(id, drawLantern))` |

`eachBeltLantern(id => console.info(id))` logs the matches. Decorative blocks can match too, and registration replaces any existing renderer for those items. Custom block entities may need additional rendering logic. [Head and Back Accessories](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering-EN) uses `renderStatic` for items without block models.

---

← [Events and Death Drops](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index-EN) · [Head and Back Accessories](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering-EN) →

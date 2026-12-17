[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Rendering)

# Head and Back Accessories

An amethyst shard follows the player's head while a compass stays on their back. The two items share `renderPin` and use different model parts and local coordinates.

## Display slots

`kubejs/server_scripts/display_slots.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('brow').size(1).renderToggle(true)
  event.addCurioSlot('cape_pin').size(1).renderToggle(true)
  event.addCurioEntity('display_players').player().slots('brow', 'cape_pin')
})
ServerEvents.tags('item', event => {
  event.addCurioTag('brow', 'minecraft:amethyst_shard')
  event.addCurioTag('cape_pin', 'minecraft:compass')
})
```

The `brow` slot accepts an amethyst shard and `cape_pin` accepts a compass. Each slot has its own visibility toggle.

## Item models

Use `$` followed by the Java class name for classes loaded with `Java.loadClass`. If you combine the lantern and head accessory examples, declare `$HumanoidModel` once at the top of the script and reuse it in both renderers.

`kubejs/client_scripts/display_items.js`

```js
let $HumanoidModel = Java.loadClass('net.minecraft.client.model.HumanoidModel')

CuriosJSEvents.registerRenderer(event => {
  function renderPin(c, slot, onHead, x, y, z, size) {
    let ctx = c.slotContext
    if (ctx.identifier() !== slot || !ctx.visible()) return
    let entity = ctx.entity()
    let model = c.renderLayerParent.getModel()
    if (!entity || !(model instanceof $HumanoidModel)) return
    let pose = c.matrixStack
    pose.pushPose()
    let part = onHead ? model.head : model.body
    part.translateAndRotate(pose)
    pose.translate(x, y, z)
    pose.scale(-size, -size, size)
    c.submitItem(c.stack, 'fixed')
    pose.popPose()
  }

  event.register('minecraft:amethyst_shard', c => {
    renderPin(c, 'brow', true, 0, -0.32, -0.29, 0.25)
  })
  event.register('minecraft:compass', c => {
    renderPin(c, 'cape_pin', false, 0, 0.32, 0.18, 0.40)
  })
})
```

When `onHead` is `true`, the item follows `model.head`. When it is `false`, the item follows `model.body`. `translateAndRotate` applies the part's current pose. The following `translate` moves the item in that part's local coordinates.

`c.submitItem(c.stack, 'fixed')` submits the item model at the current pose. `'fixed'` selects the display transform. Slot names such as `belt` belong in the `ctx.identifier()` check. Both `submitItem` and `submitBlock` default to `c.light` and `OverlayTexture.NO_OVERLAY`.

| Position | Model part | Example offset |
| --- | --- | --- |
| Crown | `model.head` | Y at `-0.55`, Z near zero |
| Brooch | `model.body` | Y at `0.25`, Z at `-0.17` |
| Back | `model.body` | Positive Z points toward the back. Increasing it gives armor more clearance |
| Wrist | `model.rightArm` or `model.leftArm` | Positive Y runs down the arm. The item follows the arm swing |
| Shoulder | `model.body` | X toward one side, Y near zero |

These offsets assume a standard humanoid model. Its parts already follow the sneaking pose. Applying `CuriosRenderer.translateIfSneaking` or `rotateIfSneaking` again may double the offset.

## Floating animation

This registration replaces the amethyst entry in the same callback as `renderPin`.

```js
event.register('minecraft:amethyst_shard', c => {
  let bob = Math.sin(c.renderState.ageInTicks * 0.12) * 0.025
  renderPin(c, 'brow', true, 0, -0.60 + bob, -0.05, 0.30)
})
```

`renderState.ageInTicks` drives the animation. `0.12` controls speed and `0.025` controls amplitude. With `Math.sin(c.renderState.walkAnimationPos) * c.renderState.walkAnimationSpeed * 0.04` as the offset, the item bobs only while walking.

## Render context

| Field | Value |
| --- | --- |
| `stack`, `slotContext` | Displayed stack, wearer, slot and visibility |
| `matrixStack`, `renderLayerParent` | Current pose stack and parent renderer |
| `collector`, `light` | Render node collector and packed light value |
| `renderState` | Entity state for this frame, including `renderState.ageInTicks`, `walkAnimationPos` and `walkAnimationSpeed` |
| `rendererContext` | Context used to construct the entity renderer |
| `yRotation`, `xRotation` | Relative yaw and pitch |

## Removing a renderer

```js
CuriosJSEvents.registerRenderer(event => {
  event.remove('minecraft:compass')
})
```

This standalone script removes the compass curio renderer. Both `register` and `remove` use the item as the key. One callback can branch on `slotContext.identifier()` to draw different models in different slots. Returning early skips drawing entirely, including the original renderer.

Reloading client scripts in a world restores entries still controlled by scripts before running the current registration code. Removing the `remove` call allows the previous renderer to return. Entries taken over by other mods remain intact.

---

← [Belt Lanterns](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Lanterns-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [Completions and Troubleshooting](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Troubleshooting-EN) →

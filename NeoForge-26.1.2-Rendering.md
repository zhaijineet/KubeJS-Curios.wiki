[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Rendering-EN)

# 头饰与背饰

紫水晶碎片随头部转动，指南针固定在背上。两个物品共用`renderPin`，区别在于跟随的模型部位和局部坐标。

## 展示槽位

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

`brow`接纳紫水晶碎片，`cape_pin`接纳指南针。两个槽位都有独立的显隐开关。

## 物品模型

用`Java.loadClass`加载的类统一命名为`$`加类名。合并腰灯和头饰示例时，在脚本顶部声明一次`$HumanoidModel`即可，两个渲染器都能复用它。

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

`onHead`为`true`时，挂点跟随`model.head`。为`false`时，挂点跟随`model.body`。`translateAndRotate`应用该部位当前的姿势，随后的`translate`在局部坐标中移动物品。

`c.submitItem(c.stack, 'fixed')`在当前姿态下提交物品模型。`'fixed'`指定物品的显示变换。`belt`这类Curios槽位名用于`ctx.identifier()`判断。`submitItem`和`submitBlock`默认沿用`c.light`，覆盖层为`OverlayTexture.NO_OVERLAY`。

| 位置 | 模型部位 | 局部坐标示例 |
| --- | --- | --- |
| 头冠 | `model.head` | Y为`-0.55`，Z接近0 |
| 胸针 | `model.body` | Y为`0.25`，Z为`-0.17` |
| 背饰 | `model.body` | 正Z朝向背部，增大Z可避开胸甲 |
| 手腕 | `model.rightArm`或`model.leftArm` | 正Y沿手臂向下，挂件随手臂摆动 |
| 肩饰 | `model.body` | X偏向一侧，Y接近0 |

这些坐标以标准人形模型为例。部件姿势已包括潜行动作，再调用`CuriosRenderer.translateIfSneaking`或`rotateIfSneaking`可能产生重复偏移。

## 悬浮效果

这段注册代码替代上例中紫水晶的`event.register`，与`renderPin`位于同一个回调中。

```js
event.register('minecraft:amethyst_shard', c => {
  let bob = Math.sin(c.renderState.ageInTicks * 0.12) * 0.025
  renderPin(c, 'brow', true, 0, -0.60 + bob, -0.05, 0.30)
})
```

`renderState.ageInTicks`决定动画进度，`0.12`控制速度，`0.025`控制振幅。将偏移量改为`Math.sin(c.renderState.walkAnimationPos) * c.renderState.walkAnimationSpeed * 0.04`后，饰品只在行走时摆动。

## 渲染上下文

| 字段 | 含义 |
| --- | --- |
| `stack`、`slotContext` | 展示物品、佩戴者、槽位和显隐状态 |
| `matrixStack`、`renderLayerParent` | 当前姿态矩阵和父渲染器 |
| `collector`、`light` | 接收渲染节点的收集器和打包光照值 |
| `renderState` | 当前帧的实体渲染状态，包含`renderState.ageInTicks`、`walkAnimationPos`和`walkAnimationSpeed` |
| `rendererContext` | 创建实体渲染器时使用的上下文 |
| `yRotation`、`xRotation` | 相对偏航角和俯仰角 |

## 移除渲染器

```js
CuriosJSEvents.registerRenderer(event => {
  event.remove('minecraft:compass')
})
```

这段独立脚本移除指南针的饰品渲染器。`register`和`remove`都以物品为键。同一物品在不同槽位使用不同外观时，同一个回调根据`slotContext.identifier()`选择模型。提前返回会跳过绘制，原渲染器不会自动运行。

在世界内重载客户端脚本时，KubeJSCurios恢复仍由脚本控制的条目，再执行当前注册代码。删去移除语句后，原先的渲染器可以恢复，其他模组后来接管的条目保持不变。

---

← [腰间灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Lanterns) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [补全与排错](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Troubleshooting) →

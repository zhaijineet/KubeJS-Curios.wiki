[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · KubeJSCurios 2.0

# 进阶：头饰和背饰

这页把紫水晶碎片显示在额前，把指南针显示在背后。适合没有方块模型的饰品。想挂一盏立体灯笼，请先看[实战：腰间双灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns)。

## 准备两个独立槽位

`kubejs/server_scripts/display_slots.js`：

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

## 一个绘制函数，两个挂点

`kubejs/client_scripts/display_items.js`：

```js
CuriosJSEvents.registerRenderer(event => {
  const Humanoid = Java.loadClass('net.minecraft.client.model.HumanoidModel')

  function renderPin(c, slot, onHead, x, y, z, size) {
    const ctx = c.slotContext
    if (ctx.identifier() !== slot || !ctx.visible()) return
    const entity = ctx.entity()
    const model = c.renderLayerParent.getModel()
    if (!entity || !(model instanceof Humanoid)) return
    const pose = c.matrixStack
    pose.pushPose()
    try {
      const part = onHead ? model.head : model.body
      part.translateAndRotate(pose)
      pose.translate(x, y, z)
      pose.scale(-size, -size, size)
      Client.getItemRenderer().renderStatic(
        entity, c.stack, 'fixed', false, pose, c.renderTypeBuffer,
        Client.level, c.light, OverlayTexture.NO_OVERLAY, entity.getId()
      )
    } finally {
      pose.popPose()
    }
  }

  event.register('minecraft:amethyst_shard', c => {
    renderPin(c, 'brow', true, 0, -0.32, -0.29, 0.25)
  })
  event.register('minecraft:compass', c => {
    renderPin(c, 'cape_pin', false, 0, 0.32, 0.18, 0.40)
  })
})
```

在这个版本中，使用`renderStatic`可以让游戏按物品栈选择模型，不要拼接物品模型资源名。 这里选的是带实体参数的重载。`false`表示不使用左手变换，最后一个参数是稳定的模型种子。模型材质、显示变换或其他模组仍可能改变最终朝向和尺寸。

**怎么测：** 第三人称正面看额饰，点头时应跟头转；背面看指南针，转头时它应留在背上。如果装备了披风、鞘翅或盔甲，先脱掉它们定位，再逐一穿回去调整。仅在第一人称看不到自身头饰，不代表注册失败。

## 做一个轻微悬浮的额饰

把上例紫水晶的`event.register`替换成下面这一段。它仍要放在同一个`registerRenderer`回调中，复用`renderPin`。

```js
event.register('minecraft:amethyst_shard', c => {
  const bob = Math.sin(c.ageInTicks * 0.12) * 0.025
  renderPin(c, 'brow', true, 0, -0.60 + bob, -0.05, 0.30)
})
```

`0.12`控制速度，`0.025`控制幅度。不要每帧向全局计数器加1，否则帧率、场景中玩家数量都会影响速度。若只在走路时摆动，可把`bob`换成`Math.sin(c.limbSwing) * c.limbSwingAmount * 0.04`。

## 想画在手腕、胸前或肩上？

先选择对应的`ModelPart`，调用一次`translateAndRotate`，再调该部位的局部坐标。

| 目标 | 挂点 | 先尝试的调整 |
| --- | --- | --- |
| 头冠 | `model.head` | Y改到约`-0.55`，Z靠近0；不要再重复应用`headPitch` |
| 胸针 | `model.body` | Y约`0.25`，Z约`-0.17`；穿胸甲时往前挪 |
| 背饰 | `model.body` | Z改成正数；必要时按物品模型旋转朝向 |
| 手腕 | `model.rightArm`或`model.leftArm` | Y沿手臂向下移，左右镜像；走路测试是否跟随摆臂 |
| 肩饰 | `model.body` | X移向一侧，Y靠近0；想跟手臂抬起再选手臂挂点 |

这是标准人形模型下的起点。非人形模型不保证有这些字段，所以先判断模型类型。`CuriosRenderer.translateIfSneaking`和`rotateIfSneaking`适用于需要自己补偿姿势的方案；已经跟随部件时不要重复补偿。

## 回调参数速查

| 字段 | 用处 |
| --- | --- |
| `stack`、`slotContext` | 当前展示的栈、佩戴者、槽名、下标、外观位与显隐状态 |
| `matrixStack`、`renderLayerParent` | 本次的姿态矩阵与父渲染器；从后者的`getModel()`选部位 |
| `renderTypeBuffer`、`light` | 共享的绘制缓冲和打包光照；覆盖贴图用`OverlayTexture.NO_OVERLAY` |
| `limbSwing`、`limbSwingAmount` | 行走相位与幅度 |
| `partialTicks`、`ageInTicks` | 帧间插值与动画时间；不要对已经插值的时间再加一次插值 |
| `netHeadYaw`、`headPitch` | 头部相对偏航与俯仰；手算旋转时注意角度和弧度区别 |

## 暂时禁用某件饰品的渲染

```js
CuriosJSEvents.registerRenderer(event => {
  event.remove('minecraft:compass')
})
```

把它当作独立方案，不要和指南针注册示例同时运行。`register`和`remove`的键是**物品**，不是槽位。同一物品需要在多个槽显示时，在一个渲染回调里根据`slotContext.identifier()`分支，不能指望多次注册叠加。只想替换时直接`register`即可。

脚本覆盖某件物品后，在其他槽位提前`return`也不会自动绘制原模组的外观。想恢复原状，删掉对应注册或移除语句，在世界内重新加载客户端脚本。模组只恢复仍由脚本控制的条目；其他模组之后另行接管的条目不会被强制覆盖。仍有异常时完全重启客户端，并逐个排除资源包和渲染模组。

---

[上一页：实战：腰间双灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：补全与排错](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Troubleshooting)

[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns-EN)

# 腰间灯笼

这个示例沿用[Issue #3](https://github.com/zhaijineet/KubeJS-Curios/issues/3)的腰灯场景，用方块模型在腰带两侧各显示一盏灯。槽位下标决定左右位置，佩戴的物品决定显示普通灯笼还是灵魂灯笼。

## 腰带槽位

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

两种灯笼都属于`curios:belt`。`.size(2)`使玩家至少拥有两个腰带位，已有的更大容量会保留。另一种配置`.operation('add').size(1)`在原有容量上增加一格。

## 方块模型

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

`event.register`将两个物品ID关联到同一个`drawLantern`。回调只绘制人形模型上可见的腰带饰品。`item.getBlock().defaultBlockState()`取得对应灯笼的默认方块状态。

`model.body.translateAndRotate(pose)`让灯笼跟随躯干。玩家低头时，灯笼留在腰间。潜行时，灯笼随身体倾斜。

| 下标 | X | Y | Z |
| --- | --- | --- | --- |
| `0` | `0.32` | `0.73` | `-0.08` |
| `1` | `-0.32` | `0.73` | `-0.08` |
| `2` | `0.32` | `1.05` | `-0.08` |

`side`让相邻两盏灯左右对称，`row`每两格增加一行。`pos`声明后的`if (pos.index() > 1) return`可将显示数量限制为两盏。

`scale(-0.60, -0.60, 0.60)`将模型绕Z轴旋转半圈并缩小到60%。方块原点在角上，沿三轴各移动半格后，中心与挂点重合。`pushPose()`保存当前矩阵，绘制结束后的`popPose()`恢复矩阵。槽位、可见性和模型检查都在`pushPose()`之前完成。

`c.light`提供环境光照。模型本身不会照亮周围的方块。

## 按名称匹配模组灯笼

服务端和客户端的灯笼脚本各自在文件开头加载类并定义`eachBeltLantern`。标签生成和渲染器注册时，该函数遍历物品注册表。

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

`ruby_lantern`和`iron_bulb_lantern_white`都符合匹配规则。函数排除了南瓜灯和没有方块的物品。下面两处调用分别替代示例中列出的两个物品ID。

| 位置 | 调用 |
| --- | --- |
| `ServerEvents.tags('item', …)` | `eachBeltLantern(id => event.addCurioTag('belt', id))` |
| `CuriosJSEvents.registerRenderer` | `eachBeltLantern(id => event.register(id, drawLantern))` |

`eachBeltLantern(id => console.info(id))`列出匹配结果。名称相符的装饰方块也可能入选，已有的渲染器会被覆盖。依赖方块实体的特殊外观可能需要额外的渲染逻辑。纯物品饰品可使用[头饰与背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering)中的`renderStatic`。

---

← [事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [头饰与背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering) →

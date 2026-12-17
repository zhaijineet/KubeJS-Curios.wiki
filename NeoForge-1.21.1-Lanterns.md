[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · KubeJSCurios 2.0

# 实战：腰间双灯笼

这个例子来自[Issue #3：如何把灯笼挂在玩家身上？](https://github.com/zhaijineet/KubeJS-Curios/issues/3)。目标是**两个腰带位，普通灯笼和灵魂灯笼可以混戴，左右各一盏**。先做成能戴，再做成能看见。无需新模型或自定义物品贴图。

## 第一步：让灯笼能放进腰带

`kubejs/server_scripts/belt_lanterns.js`：

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('belt').size(2).renderToggle(true)
  event.addCurioEntity('lantern_wearers').player().slots('belt')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('belt', 'minecraft:lantern', 'minecraft:soul_lantern')
})
```

`belt`是公共槽。已有更多腰带位时，这里不强制缩减。要在现有数量上额外加一格，把第一行配置改成`event.addCurioSlot('belt').operation('add').size(1).renderToggle(true)`，不要在同一生成事件里再定义一次。

执行`/reload`，拿两种灯笼各一盏，**手动拖入**腰带。此时没有外观是正常的。若放不进去，先看[补全与排错](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Troubleshooting)。如果想右键快速佩戴，再看[新物品与现有饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)；灯笼对方块使用时仍可能优先放置。

## 第二步：画出方块模型

`kubejs/client_scripts/belt_lanterns.js`，每个想看到外观的玩家都需要这一份：

```js
CuriosJSEvents.registerRenderer(event => {
  const Humanoid = Java.loadClass('net.minecraft.client.model.HumanoidModel')
  const BlockItem = Java.loadClass('net.minecraft.world.item.BlockItem')

  function drawLantern(c) {
    const pos = c.slotContext
    if (pos.identifier() !== 'belt' || !pos.visible()) return
    const item = c.stack.getItem()
    const model = c.renderLayerParent.getModel()
    if (!(item instanceof BlockItem) || !(model instanceof Humanoid)) return

    const pose = c.matrixStack
    const side = pos.index() % 2 === 0 ? 1 : -1
    const row = Math.floor(pos.index() / 2)
    pose.pushPose()
    try {
      model.body.translateAndRotate(pose)
      pose.translate(side * 0.32, 0.73 + row * 0.32, -0.08)
      pose.scale(-0.60, -0.60, 0.60)
      pose.translate(-0.5, -0.5, -0.5)
      Client.getBlockRenderer().renderSingleBlock(
        item.getBlock().defaultBlockState(), pose, c.renderTypeBuffer,
        c.light, OverlayTexture.NO_OVERLAY
      )
    } finally {
      pose.popPose()
    }
  }

  event.register('minecraft:lantern', drawLantern)
  event.register('minecraft:soul_lantern', drawLantern)
})
```

进入世界切到第三人称。先单独戴第一盏，再换另一种到第二格，转身、走动、潜行，最后测试显隐按钮。两个位置根据**下标**镜像，模型根据**实际佩戴物品**选择。每隔两格向下另排一行；如果只希望最多显示两盏，在`drawLantern`开头增加`if (pos.index() > 1) return`，放在`pos`声明之后。

### 这几行为什么这样写？

- `model.body.translateAndRotate(pose)`使用当前帧躯干的姿势，包括模型已经做过的潜行动作。不要再叠加头部偏航，低头时腰灯不应该转到脸上。使用其他模型或姿势模组时先测站立再微调。
- `0.32`是离身体中线的距离，`0.73`是向下的偏移，`-0.08`让它稍向前。穿甲后穿模先增大横向距离；第三人称看反了就交换正负号。数值是人形模型的起点，不是所有皮肤或模型的通用尺寸。
- `scale(-0.60, -0.60, 0.60)`同时反转X、Y轴，相当于绕Z轴转半圈再等比缩小。方块模型从角落开始，因此再移半格让中心对准挂点。物品模型不照抄这一步。
- `pushPose()`与`finally`中的`popPose()`保证每盏灯的变换只作用于自己。不要在回调里结束共享缓冲区。
- `c.light`沿用环境光。**画出灯笼不等于照亮周围方块**。动态光源需要额外的照明实现，不能靠改变模型亮度解决。

## 加入更多模组的灯笼

如果只有少数物品，首选明确列出ID：服务端的`addCurioTag`增加同一批ID，客户端在注册事件里为每个ID调用一次`event.register(id, drawLantern)`。只装客户端渲染脚本不能让服务端接纳物品。没有安装对应模组时，不要直接注册不存在的ID。

如果整合包经常换模组，可以按路径筛选。把下面的**同一个函数分别放在两个文件顶层**。它只遍历注册表一次调用所需的候选，不要放进每帧调用的`drawLantern`里。

```js
function eachBeltLantern(accept) {
  const Registry = Java.loadClass('net.minecraft.core.registries.BuiltInRegistries')
  const BlockItem = Java.loadClass('net.minecraft.world.item.BlockItem')
  Registry.ITEM.keySet().forEach(key => {
    const path = String(key.getPath())
    if (!/(^|_)lantern(_|$)/.test(path)) return
    if (path === 'jack_o_lantern') return
    if (Registry.ITEM.get(key) instanceof BlockItem) accept(String(key))
  })
}
```

- 在服务端保留原来的数据事件，把标签回调里的手写名单**换成**`eachBeltLantern(id => event.addCurioTag('belt', id))`。
- 在客户端保留`drawLantern`，把末尾两条`event.register(...)`**换成**`eachBeltLantern(id => event.register(id, drawLantern))`。
- 首次调试可在标签事件中执行`eachBeltLantern(id => console.info(id))`查看名单。这个正则能覆盖`ruby_lantern`和`iron_bulb_lantern_white`，但它是名称筛选，不知道哪些是装饰方块或已经有原生渲染器。检查后再给整合包发布，必要时限定命名空间。

纯物品灯笼不是`BlockItem`，上例有意跳过。需要物品模型，或需要保留附魔光效、物品专属模型时，改看[进阶：头饰和背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering)。某些依赖方块实体的特殊模型也不能只靠默认方块状态还原。

## 为什么报`'belt' is not a valid enum constant`？

`belt`是Curios槽位名，只用于槽位、标签和`pos.identifier()`判断。Minecraft物品渲染器接收的是`ItemDisplayContext`，例如`'fixed'`、`'ground'`、`'gui'`。它不认识腰带或项链。方块渲染器`renderSingleBlock`甚至不接收这个参数：**画在哪里靠矩阵，画什么靠模型**。

---

[上一页：事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：进阶：头饰和背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering)

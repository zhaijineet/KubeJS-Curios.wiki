[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · KubeJSCurios 2.0

# 事件与死亡掉落

用`CuriosJSEvents`写跨物品规则。只改一个物品时，通常用[新物品与现有饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)的能力回调更直观。除特别说明外，本页代码放在`kubejs/server_scripts/`。

| 事件 | 发生时机 | 主要信息 |
| --- | --- | --- |
| `canEquip`、`canUnequip` | 检查能否佩戴、取下 | `entity`、`stack`、`slotContext`、`result` |
| `change` | 内容已经变化 | `entity`、`slotType`、`index`、`oldStack`、`newStack` |
| `attributeModifier` | 构造属性结果 | `stack`、`slotContext`、`id`、`getModifiers()` |
| `slotModifiersUpdated` | 容量修饰符更新 | `entity`、`getTypes()` |
| `dropRules` | 决定如何处理死亡掉落 | `addOverride`、`source`、`recentlyHit`、`curioHandler` |
| `drops` | 查看待掉落物品实体 | `drops`、`source`、`recentlyHit`、`curioHandler` |
| `registerRenderer` | 客户端注册外观 | `register`、`remove`，仅放`client_scripts`，见[实战：腰间双灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns) |

`change`、`dropRules`和`drops`走服务端。判定、属性和容量更新会按逻辑端分发；涉及背包和奖励的决定应由服务端负责。若客户端预览和服务端不同步，检查两边相关脚本；不要让两边各发一次奖励。

## 判定不是通知：禁止第二格再戴钻石

```js
CuriosJSEvents.canEquip(event => {
  const pos = event.slotContext
  if (pos.identifier() !== 'pack_ring' || pos.index() !== 1) return
  if (event.stack.id === 'minecraft:diamond') event.setResult('false')
})
```

判定使用NeoForge的TriState。`'false'`拒绝，`'true'`明确允许，`'default'`重置为默认判定。不关心的物品应直接`return`，以保留其他监听器已有的结果。这里的`'false'`是枚举字符串，不能把`return false`当作设置结果。取下用`CuriosJSEvents.canUnequip`，同样通过`setResult`。判定可能被重复询问，不能在里面扣费或发道具。

## 装备变化：区分戴上、取下和替换

```js
CuriosJSEvents.change(event => {
  if (event.slotType !== 'pack_ring') return
  const before = event.oldStack
  const now = event.newStack
  if (before.isEmpty() && !now.isEmpty()) {
    console.info('戴上：' + now.id)
  } else if (!before.isEmpty() && now.isEmpty()) {
    console.info('取下：' + before.id)
  } else if (!before.isEmpty() && !now.isEmpty() && before.id !== now.id) {
    console.info('替换：' + before.id + ' -> ' + now.id)
  }
})

CuriosJSEvents.slotModifiersUpdated(event => {
  if (event.getTypes().contains('pack_ring')) {
    console.info('戒指格数：' + event.entity.curios().getSlotCount('pack_ring'))
  }
})
```

同ID不同数据的替换不会被上面的简化日志记录。需要精确区分时再比较栈数据。不要在`change`里无条件写回同一位置，也不要在更新通知里不断添加修饰符，否则可能触发循环。

## 让第二格的某件物品只保留外观与回调

```js
CuriosJSEvents.attributeModifier(event => {
  if (event.stack.id !== 'minecraft:gold_ingot') return
  const pos = event.slotContext
  if (pos.identifier() === 'pack_ring' && pos.index() === 1) {
    event.clearModifiers()
  }
})
```

`clearModifiers()`清空这次查询的全部修饰符，包括其他来源的属性，**不等于禁用每刻回调**。想只移除攻速，用以下替代示例：

```js
CuriosJSEvents.attributeModifier(event => {
  if (event.stack.id !== 'minecraft:gold_ingot') return
  const Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')
  event.removeAttribute(Attributes.ATTACK_SPEED)
})
```

更细的控制可用`addModifier(attribute, modifier)`和`removeModifier(attribute, modifier)`，传入原生修饰符对象。不要直接修改`getModifiers()`的视图。属性还可能用于物品提示，此时佩戴者可能为空；需要用`event.entity`时先判空。

## 死亡时保留指定物品

```js
CuriosJSEvents.dropRules(event => {
  event.addOverride(stack => stack.id === 'minecraft:heart_of_the_sea', 'always_keep')
  event.addOverride(stack => stack.id === 'minecraft:flint', 'always_drop')
})

CuriosJSEvents.drops(event => {
  console.info('本次待掉落的饰品实体数：' + event.drops.size())
})
```

`dropRules`中的谓词收到物品栈，`drops`里则是物品实体；要看物品栈，读取对应实体的`getItem()`。不要用取消整批掉落替代`always_keep`，取消生成掉落物并不等于把物品放回背包。避免让多个规则同时命中同一件物品。

## 只为一种物品设置条件规则

这是**替代方案**，放`kubejs/startup_scripts/`，不要再给同一物品叠加上一段事件规则。

```js
ItemEvents.modification(event => {
  event.modify('minecraft:heart_of_the_sea', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .dropRule((ctx, source, recentlyHit, stack) => {
        return ctx.identifier() === 'relic' ? 'always_keep' : 'default'
      }))
  })
})
```

只需二选一时可用`.canDrop((ctx, source, recentlyHit, stack) => false)`，`false`对应保留，`true`对应强制掉落。它和`dropRule`设置的是同一个回调，最后一次设置生效。`destroy`会销毁物品，先在备份世界中用无价值物品测试，并分别检查开启和关闭`keepInventory`的情况。

---

[上一页：查询和修改背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Inventory) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：实战：腰间双灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns)

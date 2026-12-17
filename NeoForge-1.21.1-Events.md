[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events-EN)

# 事件与死亡掉落

`CuriosJSEvents`可以为多种物品定义共同规则。以下事件示例使用`kubejs/server_scripts/curio_events.js`。最后一个示例在启动时定义单件物品的行为。

## 佩戴与取下判定

```js
CuriosJSEvents.canEquip(event => {
  const pos = event.slotContext
  if (pos.identifier() !== 'pack_ring' || pos.index() !== 1) return
  if (event.stack.id === 'minecraft:diamond') event.setResult('false')
})
```

`pack_ring`的第二格拒绝钻石。其他位置和物品保留原有判定。取下判定使用`CuriosJSEvents.canUnequip`，两种事件都通过`setResult`写回结果。

| `TriState`参数 | 结果 |
| --- | --- |
| `'false'` | 拒绝操作 |
| `'true'` | 允许操作 |
| `'default'` | 恢复默认判定 |

`'false'`是传给`setResult`的枚举字符串。直接从回调返回布尔值不会修改事件结果。一次操作可能触发多次判定。实际物品变化由`change`报告。

## 物品变化与容量变化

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

空格放入钻石时，`oldStack`为空。钻石换成绿宝石时，两个栈都有物品。此处只比较物品ID，同种物品的数据变化不会记为替换。

`slotModifiersUpdated`通过`getTypes()`列出受影响的槽位类型。佩戴[属性与槽位修饰符](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes)中的腰包时，日志会显示戒指位的新容量。回调中再次修改同一槽位可能重复触发事件。

## 属性查询

```js
CuriosJSEvents.attributeModifier(event => {
  if (event.stack.id !== 'minecraft:gold_ingot') return
  const pos = event.slotContext
  if (pos.identifier() === 'pack_ring' && pos.index() === 1) {
    event.clearModifiers()
  }
})
```

物品标签事件中的`event.addCurioTag('pack_ring', 'minecraft:gold_ingot')`允许将金锭放入戒指位。金锭位于第二格时，`clearModifiers()`清除它的全部属性加成，每刻回调仍会运行。

下面的独立示例只移除攻速，适用于所有位置的金锭。

```js
CuriosJSEvents.attributeModifier(event => {
  if (event.stack.id !== 'minecraft:gold_ingot') return
  const Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')
  event.removeAttribute(Attributes.ATTACK_SPEED)
})
```

`event.id`是本次查询的修饰符标识。`getModifiers()`提供当前结果，`addModifier`和`removeModifier`操作单个原生修饰符。生成物品提示时，`event.entity`可能为空。

## 死亡规则与掉落物

```js
CuriosJSEvents.dropRules(event => {
  event.addOverride(stack => stack.id === 'minecraft:heart_of_the_sea', 'always_keep')
  event.addOverride(stack => stack.id === 'minecraft:flint', 'always_drop')
})

CuriosJSEvents.drops(event => {
  console.info('本次待掉落的饰品实体数：' + event.drops.size())
})
```

死亡时保留海洋之心，燧石始终掉落。`dropRules`用物品栈匹配规则，`drops`提供待生成的物品实体，实体的`getItem()`返回对应物品栈。取消掉落物生成无法保证物品留在背包中。

`change`、`dropRules`和`drops`只在服务端触发。装备判定、属性查询和容量更新按逻辑端分发。渲染器在客户端的[腰间灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns)示例中注册。

## 单件物品的死亡规则

`kubejs/startup_scripts/relic.js`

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

这是上文海洋之心规则的另一种写法。只有装备在`relic`时才保留，其他位置沿用默认规则。

`canDrop((ctx, source, recentlyHit, stack) => false)`始终保留物品，返回`true`则始终掉落。`canDrop`和`dropRule`设置同一个回调，最后一次设置生效。`destroy`会直接销毁物品。

---

← [饰品背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Inventory) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [腰间灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns) →

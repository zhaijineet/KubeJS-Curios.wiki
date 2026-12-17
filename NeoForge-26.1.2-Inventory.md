[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Inventory-EN)

# 饰品背包

`entity.curios()`提供当前生物的Curios背包、已装备物品和槽位修饰符。[KubeJSCuriosHelper与CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper)介绍了它与Curios原生接口的对应关系。以下示例在服务端运行。

## 槽位与容量

`kubejs/server_scripts/inventory.js`

```js
PlayerEvents.loggedIn(event => {
  let gear = event.player.curios()
  if (!gear.hasInventory()) {
    console.info('此玩家没有Curios背包')
    return
  }
  console.info('已注册：' + gear.getRegisteredSlotTypes().keySet())
  console.info('已分配：' + gear.getEntitySlotTypes().keySet())
  console.info('可见/总数：' + gear.getVisibleSlotCount() + '/' + gear.getTotalSlotCount())
  console.info('水晶格数：' + gear.getSlotCount('crystal'))
  if (gear.getSlotCount('crystal') > 0) {
    let first = gear.getEquippedStack('crystal', 0)
    console.info(first.isEmpty() ? '第一格为空' : '第一格：' + first.id)
  }
})
```

以[紫水晶饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Start)为例，`getRegisteredSlotTypes()`列出世界中的所有槽位类型，`getEntitySlotTypes()`只列出分配给这名玩家的类型。`getSlotCount('crystal')`返回2，两个位置的下标分别是0和1。没有该槽位时，结果为0。

## 物品查询

```js
PlayerEvents.loggedIn(event => {
  let gear = event.player.curios()
  let id = 'minecraft:amethyst_shard'
  let gem = s => s.id === id || s.id === 'minecraft:diamond'
  if (gear.isEquippedItem(id)) console.info('已戴紫水晶')
  if (gear.isEquippedWhere(gem)) console.info('至少戴了一颗宝石')
  if (gear.isEquippedItem(id) && gear.isEquippedItem('minecraft:diamond')) {
    console.info('双色套装已集齐')
  }
  gear.findFirstByItem(id).ifPresent(hit => {
    let pos = hit.slotContext()
    console.info('首个紫水晶在' + pos.identifier() + '/' + pos.index())
  })
  let hits = gear.findWhere(gem)
  for (let i = 0; i < hits.size(); i++) {
    console.info(hits.get(i).stack().id)
  }
  console.info('指定槽内结果数：' + gear.findInSlots('crystal', 'pack_ring').size())
})
```

`gem`匹配紫水晶碎片或钻石。玩家佩戴两个紫水晶碎片时，`findWhere(gem)`返回两个结果。只有两种物品各佩戴至少一件，才会记录套装已集齐。

| 查询 | 返回值 |
| --- | --- |
| `isEquippedItem(id)`、`isEquippedWhere(filter)` | 是否存在匹配的装备 |
| `findFirstByItem(id)`、`findFirstWhere(filter)` | 第一项`Optional<SlotResult>`。有结果时才执行`ifPresent` |
| `findByItem(id)`、`findWhere(filter)`、`findInSlots(...names)` | 匹配位置的列表。每项提供`stack()`和`slotContext()` |
| `findAt(name, index)`、`getEquippedStack(name, index)` | 前者返回可选结果，后者在没有物品时返回空栈 |
| `getSlotTypesForStack(stack)` | 物品可用的候选槽位，实际佩戴仍受事件限制 |
| `findCapability(stack)` | `Optional`，`isPresent()`表示物品具备饰品能力 |

`findRegisteredSlotType`、`findSlotHandler`、`findInventory`和`findEquipmentHandler`返回可选值。`getSlotHandlers()`列出当前处理器。`requireInventory()`和`requireEquipmentHandler()`在对应背包缺失时抛出异常。

面向NeoForge传输接口的脚本可用`gear.findResourceHandler().ifPresent(handler => console.info(handler.size()))`查看功能格总数。`requireResourceHandler()`直接返回`ResourceHandler<ItemResource>`，处理器缺失时抛出异常。槽位变化后重新查询处理器。

## 单个玩家的槽位奖励

```js
function grantRing(player) {
  let gear = player.curios()
  if (!gear.hasInventory() || !gear.findSlotHandler('pack_ring').isPresent()) return
  gear.addPermanentSlotModifier('pack_ring', 'kubejs:quest/first_ring', 1, 'add_value')
}

function revokeRing(player) {
  let gear = player.curios()
  if (!gear.hasInventory()) return
  gear.removeSlotModifier('pack_ring', 'kubejs:quest/first_ring')
}
```

任务完成回调调用`grantRing(event.player)`时，玩家已有的`pack_ring`多出一格。`revokeRing(event.player)`使用相同的标识撤销这一格。定义这两个函数本身不会发放奖励。

永久修饰符随存档保存。`addTransientSlotModifier`接受相同参数，效果不写入存档，也没有自动倒计时。`gear.slotId('pouch', 0)`和`gear.slotId('pouch', 1)`可区分两个来源位置。

`getSlotModifiers`、`getPermanentSlotModifiers`和`getSlotModifiersByOperation`按槽位查询。`getAllSlotModifiers()`返回全部修饰符。批量增删方法`addPermanentSlotModifiers`、`addTransientSlotModifiers`和`removeSlotModifiers`接收`Multimap`。`clearSlotModifiers()`会同时清除其他来源的加成。

## 向空格写入物品

```js
function placeTestCrystal(player) {
  let gear = player.curios()
  if (!gear.hasInventory() || gear.getSlotCount('crystal') < 1) return false
  if (!gear.getEquippedStack('crystal', 0).isEmpty()) return false
  gear.setEquippedStack('crystal', 0, Item.of('minecraft:amethyst_shard'))
  return gear.getEquippedStack('crystal', 0).id === 'minecraft:amethyst_shard'
}
```

调试命令调用`placeTestCrystal(player)`时，函数仅在第一格存在且为空时创建一个紫水晶碎片。它读取写入结果，成功时返回`true`。

`setEquippedStack`直接设置目标格。它不会扣除玩家手里的物品，也不会自动返还被覆盖的物品。示例中的空格检查保留了已有装备。

---

← [KubeJSCuriosHelper与CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Events) →

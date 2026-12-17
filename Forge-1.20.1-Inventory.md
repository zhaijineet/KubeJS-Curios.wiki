[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start) · KubeJSCurios 2.0

# 查询和修改背包

`entity.curios()`适用于生物实体，包括玩家。下面用`kubejs/server_scripts/`演示；`player`和`entity`来自事件，不是无处不在的全局变量。

## 登录时诊断：有槽吗？戴上了吗？

```js
PlayerEvents.loggedIn(event => {
  const gear = event.player.curios()
  if (!gear.hasInventory()) {
    console.info('此玩家没有Curios背包')
    return
  }
  console.info('已注册：' + gear.getRegisteredSlotTypes().keySet())
  console.info('已分配：' + gear.getEntitySlotTypes().keySet())
  console.info('可见/总数：' + gear.getVisibleSlotCount() + '/' + gear.getTotalSlotCount())
  console.info('水晶格数：' + gear.getSlotCount('crystal'))
  if (gear.getSlotCount('crystal') > 0) {
    const first = gear.getEquippedStack('crystal', 0)
    console.info(first.isEmpty() ? '第一格为空' : '第一格：' + first.id)
  }
})
```

已注册不等于分配给玩家，已分配也不等于有可用容量。`getSlotCount('不存在的名称')`返回0。下标范围是0到数量减1，不要把整个背包总格数当成某类槽的上限。

## 查询同名物品、任意匹配和套装

```js
PlayerEvents.loggedIn(event => {
  const gear = event.player.curios()
  const id = 'minecraft:amethyst_shard'
  const gem = s => s.id === id || s.id === 'minecraft:diamond'
  if (gear.isEquippedItem(id)) console.info('已戴紫水晶')
  if (gear.isEquippedWhere(gem)) console.info('至少戴了一颗宝石')
  if (gear.isEquippedItem(id) && gear.isEquippedItem('minecraft:diamond')) {
    console.info('双色套装已集齐')
  }
  gear.findFirstByItem(id).ifPresent(hit => {
    const pos = hit.slotContext()
    console.info('首个紫水晶在' + pos.identifier() + '/' + pos.index())
  })
  const hits = gear.findWhere(gem)
  for (let i = 0; i < hits.size(); i++) {
    console.info(hits.get(i).stack().id)
  }
  console.info('指定槽内结果数：' + gear.findInSlots('crystal', 'pack_ring').size())
})
```

| 问题 | 方法与结果 |
| --- | --- |
| 只关心是否有？ | `isEquippedItem(id)`或`isEquippedWhere(predicate)`返回布尔值 |
| 只找第一件？ | `findFirstByItem(id)`、`findFirstWhere(predicate)`返回`Optional<SlotResult>`；先`isPresent()`或直接`ifPresent` |
| 要遍历多件？ | `findByItem(id)`、`findWhere(predicate)`、`findInSlots(...names)`返回Java列表；`size()`统计命中的位置数，不是物品总件数 |
| 知道槽名和下标？ | `findAt(name, index)`返回可选结果；`getEquippedStack`在无结果时返回空栈 |
| 某物品可用于哪些槽？ | `getSlotTypesForStack(Item.of('minecraft:diamond'))`查看候选类型；最终能否装备还受当前玩家和事件约束 |
| 查能力？ | `findCapability(stack)`返回`LazyOptional`，用`isPresent()`判断；存在能力不代表已经装备 |
| 对接原生API？ | `findRegisteredSlotType`、`findSlotHandler`、`findInventory`、`findEquipmentHandler`为可选值；`getSlotHandlers()`列出处理器；`requireInventory()`和`requireEquipmentHandler()`在缺失时抛错 |

## 只给特定玩家一个奖励格

在任务完成回调里调用`grantRing(event.player)`，撤销时调`revokeRing(event.player)`。这是两个工具函数，**不会在加载脚本时自动给全服发奖励**。前提是已经分配`pack_ring`。用你自己的固定奖励标识，发放和撤销必须一致。

```js
function grantRing(player) {
  const gear = player.curios()
  if (!gear.hasInventory() || !gear.findSlotHandler('pack_ring').isPresent()) return
  gear.addPermanentSlotModifier('pack_ring', UUID.fromString('a5e49bba-70d8-49eb-aaab-ddbaa72ae624'), 'First ring', 1, 'addition')
}

function revokeRing(player) {
  const gear = player.curios()
  if (!gear.hasInventory()) return
  gear.removeSlotModifier('pack_ring', UUID.fromString('a5e49bba-70d8-49eb-aaab-ddbaa72ae624'))
}
```

- 永久修饰符会保存；临时需求改用同签名的`addTransientSlotModifier`。临时不是倒计时，结束时仍要撤销，重登后按规则重新计算。任务系统应自己记录已领取状态，不要在每个游戏刻重复发放。
- 如果加成来源于一个实际槽位，用`gear.slotUuid('pouch', 0)`和`gear.slotUuid('pouch', 1)`区分两个来源。装备自身提供的容量，优先用[属性与扩容装备](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes)的槽位属性，让Curios管理移除。
- 用`getSlotModifiers('pack_ring')`、`getPermanentSlotModifiers('pack_ring')`、`getSlotModifiersByOperation('pack_ring', 'addition')`或`getAllSlotModifiers()`查来源。批量接口`addPermanentSlotModifiers`、`addTransientSlotModifiers`、`removeSlotModifiers`接受原生`Multimap`。不要用`clearSlotModifiers()`撤销自己的奖励，它也会波及别的来源。

## 管理员测试：只向空格写入一件样品

仅在测试服的受控命令或调试回调里调用`placeTestCrystal(player)`。先按[快速上手](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start)完成槽位和物品配置。

```js
function placeTestCrystal(player) {
  const gear = player.curios()
  if (!gear.hasInventory() || gear.getSlotCount('crystal') < 1) return false
  if (!gear.getEquippedStack('crystal', 0).isEmpty()) return false
  gear.setEquippedStack('crystal', 0, Item.of('minecraft:amethyst_shard'))
  return gear.getEquippedStack('crystal', 0).id === 'minecraft:amethyst_shard'
}
```

这里是在**创建**物品，不会从玩家手里扣除。直接设置不是一次玩家拖放操作，不应依赖它替你校验装备条件、返还旧物品或完成原子交换。生存服优先让玩家正常佩戴，不要把这段绑定到高频事件或每次登录。

---

[上一页：属性与扩容装备](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Events)

[Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Helper-EN)

# KubeJSCuriosHelper与CuriosApi

`KubeJSCuriosHelper`给玩家和其他生物提供了`curios()`方法。`player.curios()`返回一个与该玩家关联的`CuriosAccess`对象。`CuriosApi`是`registerBindings`暴露给脚本的全局类，可以直接调用它的静态方法。两种入口都无需`Java.loadClass`。

## 查找玩家戴着的护符

示例沿用[饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Items)中的雪地护符和`snow`槽。玩家登录时，服务端记录槽位容量和佩戴状态。

`kubejs/server_scripts/snow_equipment.js`

```js
PlayerEvents.loggedIn(event => {
  let gear = event.player.curios()
  let id = 'kubejs:snow_charm'
  console.info('snow slots = ' + gear.getSlotCount('snow'))
  console.info('Equipped = ' + gear.isEquippedItem(id))
  gear.findFirstByItem(id).ifPresent(result => {
    let slot = result.slotContext()
    console.info(slot.identifier() + '/' + slot.index())
  })
})
```

| 登录时的状态 | `snow slots` | `Equipped` | 位置日志 |
| --- | --- | --- | --- |
| 护符放在普通背包内 | `1` | `false` | 无 |
| 护符戴在雪地护符槽内 | `1` | `true` | `snow/0` |

`isEquippedItem`检查所有佩戴位置。`findFirstByItem`返回第一个匹配结果，`ifPresent`只在找到护符时执行。`snow/0`中的`0`表示第一格。生物缺少Curios背包时，容量为`0`，佩戴检查返回`false`。

## 从槽位定义查到具体位置

`kubejs/server_scripts/snow_slots.js`

```js
PlayerEvents.loggedIn(event => {
  let player = event.player
  let stack = Item.of('kubejs:snow_charm')
  console.info('Registered = ' + CuriosApi.getSlot('snow', player.level).isPresent())
  console.info('Assigned = ' + CuriosApi.getEntitySlots(player.getType(), player.level).containsKey('snow'))
  console.info('Candidate = ' + CuriosApi.getItemStackSlots(stack, player.level).containsKey('snow'))
  CuriosApi.getCuriosInventory(player).ifPresent(inventory => {
    inventory.findCurio('snow', 0).ifPresent(result => {
      console.info('snow/0 = ' + result.stack().id)
    })
  })
})
```

`Item.of`创建一个用于查询的物品栈，玩家的背包不会变化。按上述配置，前三项均为`true`，即使玩家还没有护符。`Registered`表示世界中定义了`snow`，`Assigned`表示玩家分到了该槽位，`Candidate`表示护符匹配这个槽位类型。实际佩戴还受容量、`canEquip`和[事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Events)限制。

最后一段读取玩家的`snow`第一格。戴着护符登录时，日志显示`snow/0 = kubejs:snow_charm`。外层`ifPresent`处理背包存在的情况，内层处理查询到的物品。

在Forge上，Rhino可能无法区分`getEntitySlots`接收生物和接收实体类型的两个单参数重载。示例传入`player.getType()`和`player.level`，明确指定实体类型和世界。

## 两种写法的对应关系

下表中`gear`是`player.curios()`，`stack`是待查询的物品栈。

| 查询内容 | `CuriosAccess` | `CuriosApi` |
| --- | --- | --- |
| 世界中注册的槽位 | `gear.getRegisteredSlotTypes()` | `CuriosApi.getSlots(player.level)` |
| 分配给玩家的槽位 | `gear.getEntitySlotTypes()` | `CuriosApi.getEntitySlots(player.getType(), player.level)` |
| 物品的候选槽位 | `gear.getSlotTypesForStack(stack)` | `CuriosApi.getItemStackSlots(stack, player.level)` |
| 物品的饰品能力 | `gear.findCapability(stack)` | `CuriosApi.getCurio(stack)` |
| 玩家的饰品背包 | `gear.findInventory()` | `CuriosApi.getCuriosInventory(player).resolve()` |

Forge的`CuriosApi.getCuriosInventory(player)`返回`LazyOptional`，可以直接调用`ifPresent`。`gear.findInventory()`会调用`resolve()`，返回Java的`Optional`。已知槽位和下标时，`gear.findAt('snow', 0)`可以直接取得`Optional<SlotResult>`。

旧脚本中的`player.isCuriosEquipped(id)`和`player.getCuriosSlotCount('snow')`已弃用。2.0中对应的写法是`gear.isEquippedItem(id)`和`gear.getSlotCount('snow')`。[饰品背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory)还演示了按条件查找饰品和调整槽位容量。

---

← [属性与槽位修饰符](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index) · [饰品背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory) →

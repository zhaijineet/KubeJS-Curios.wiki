[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · KubeJSCurios 2.0

# 新物品与现有饰品

**决定用哪种方法：** 新物品通常用`setCurioCapability`。给另一个模组的饰品加效果，优先用`wrapCurioCapability`。只想放进某个格子，先看[槽位、实体与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots)，不需要复制全部回调。

## 制作一枚雪地护符

`kubejs/startup_scripts/snow_charm.js`：

```js
StartupEvents.registry('item', event => {
  event.create('snow_charm').displayName('雪地护符')
    .texture('minecraft:item/snowball').maxStackSize(1)
    .setCurioCapability(CurioCapability.create()
      .canEquipFromUse(() => true)
      .canWalkOnPowderedSnow(() => true)
      .onEquip((ctx, before, now) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) {
          console.info('已佩戴：' + now.id + '，位置：' + ctx.identifier() + '/' + ctx.index())
        }
      })
      .onUnequip((ctx, old, replacement) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('已取下：' + old.id)
      })
    )
})
```

`kubejs/server_scripts/snow_charm.js`：

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('snow').size(1)
  event.addCurioEntity('snow_players').player().slots('snow')
})
ServerEvents.tags('item', event => {
  event.addCurioTag('snow', 'kubejs:snow_charm')
})
```

完整重启后执行`/give @s kubejs:snow_charm`，手动放进`snow`。在安全的测试区，对比佩戴前后走上细雪的表现。不要把行走能力理解为免疫一切冰冻伤害。

## 给已有物品追加行为，不抹掉原效果

下列例子均放在`startup_scripts`，假定物品已经能放进目标槽。将示例ID换成整合包中实际存在的饰品。

```js
ItemEvents.modification(event => {
  event.modify('minecraft:clock', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .afterEquip((ctx, before, now) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('时钟开始工作')
      })
      .afterTick((ctx, stack) => {
        const wearer = ctx.entity()
        if (!wearer || wearer.level.isClientSide()) return
        if (wearer.tickCount % 100 !== 0) return
        if (wearer.getHealth() < wearer.getMaxHealth()) wearer.heal(1)
      })
      .afterUnequip((ctx, old, next) => {
        const wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('时钟停止工作')
      }))
  })
})
```

每100个游戏刻检查一次，在正常速度下约5秒；回复1点生命即半颗心。检查按佩戴者的游戏刻计数对齐，刚戴上时可能不到5秒就触发。每个装备实例都运行一次，佩戴多个可能叠加。不要在每个游戏刻扫描所有玩家或发聊天消息。

| 目标 | 选用的写法 |
| --- | --- |
| 替换整套能力 | `setCurioCapability(...)`会舍弃之前的脚本层，不再委托给原饰品 |
| 保留原逻辑后再做事 | `wrapCurioCapability(...)`配`afterTick`、`afterEquip`、`afterUnequip` |
| 只替换某个回调 | 包装时指定`curioTick`、`onEquip`或`onUnequip`，未指定的仍可委托 |
| 禁用原来某个动作 | 包装时用`clearCurioTick()`、`clearOnEquip()`或`clearOnUnequip()`；其他动作不受影响 |
| 多次修改同一物品 | 注意声明顺序，后面的`set`会清掉前面的包装；同一构建器重复设同一动作以最后一次为准 |

**参数顺序：** 两个装备回调都是`(槽位, 旧栈, 新栈)`。戴上时自己的物品是第三个参数，取下时是第二个。空位对应空栈。`ctx.entity()`是佩戴者，`ctx.identifier()`是槽名，`ctx.index()`从0起，`ctx.cosmetic()`和`ctx.visible()`用于区分外观和可见状态。

## 只准单个放入、只准第一格、潜行才能取下

```js
ItemEvents.modification(event => {
  event.modify('minecraft:emerald', item => {
    item.setCurioCapability(CurioCapability.create()
      .canEquip((ctx, stack) => ctx.identifier() === 'pack_ring' &&
        ctx.index() === 0 && stack.getCount() === 1)
      .canUnequip((ctx, stack) => {
        const wearer = ctx.entity()
        return !wearer || wearer.isShiftKeyDown() || wearer.isCreative()
      })
      .canEquipFromUse(() => true))
  })
})
```

这段假定`pack_ring`只分配给玩家。测试取下限制时先用空白存档，保留创造模式出口；如果背包界面不传潜行状态，删掉限制并重启再取下。`canEquipFromUse`只允许尝试右键佩戴，不能替代物品标签，也不保证胜过方块放置等原有交互。

要动态决定物品栈是否提供能力，可用`.hasCurioCapability(stack => stack.getCount() === 1)`。它控制的是**整条能力链是否可用**，不是拒绝装备的同义词。要禁止佩戴，请用`canEquip`或[事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events)。

## 工具提示和常见被动能力

```js
ItemEvents.modification(event => {
  event.modify('minecraft:gold_ingot', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .makesPiglinsNeutral(() => true)
      .isEnderMask((ctx, enderman, stack) => ctx.identifier() === 'head')
      .modifySlotsTooltip((lines, tooltipContext, stack) => {
        const List = Java.loadClass('java.util.ArrayList')
        const result = new List(lines)
        result.add(Text.of('佩戴后可使猪灵保持中立'))
        return result
      }))
  })
})
```

`modifyAttributesTooltip`与`modifySlotsTooltip`参数相同，都要返回文本列表。只改提示不会改变真实属性。`isEnderMask`处理注视末影人，不保证已被激怒的生物停止攻击。

## 其他回调速查

- `onEquipFromUse((ctx, stack) => …)`处理使用物品装备的动作；`modifyEquipSound((ctx, stack) => …)`应返回Curios的`ICurio.SoundInfo`，不是声音ID字符串。
- `modifyFortuneLevel((ctx, loot, stack) => 1)`与`modifyLootingLevel((ctx, loot, stack) => 1)`分别设置该饰品在相关计算中返回的时运、抢夺值；先确认目标掉落逻辑会查询Curios。抢夺计算中的`loot`可能为空。
- `curioBreak((ctx, stack) => …)`接收损坏回调，不会自动消耗耐久。`dropRule`和`canDrop`见[事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events)。
- `canSync((ctx, stack) => …)`、`writeSyncData((ctx, stack) => …)`与`readSyncData((ctx, data, stack) => …)`用于Curios额外同步。写回调返回`CompoundTag`，读取端按相同键和类型解析。只为渲染现有物品栈通常不需要自定义同步。

---

[上一页：槽位、实体与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：属性与扩容装备](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes)

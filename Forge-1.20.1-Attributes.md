[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start) · KubeJSCurios 2.0

# 属性与扩容装备

**先选对加成类型。** 提高攻速是改实体属性，增加格子是改Curios槽位容量。永久多一格、穿上才多一格、给某个玩家奖励一格，是三种不同需求。

## 普通属性：固定值、百分比与叠加

`kubejs/startup_scripts/gem_stats.js`。假定钻石已经通过[槽位、实体与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Slots)中的`pack_ring`标签允许佩戴。

```js
ItemEvents.modification(event => {
  event.modify('minecraft:diamond', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:generic.max_health', 'kubejs:diamond_health', 4, 'addition')
      .addAttribute('minecraft:generic.attack_speed', 'kubejs:diamond_speed', 0.3, 'multiply_base'))
  })
})
```

4点最大生命值相当于2颗心的容量，不会立即补满生命。`0.3`表示30%，不要写30。两个饰品都提供30%基础攻速时，基础值4、没有其他修饰符，结果是6.4，而不是6.76。

| 操作 | 示例 | 含义 |
| --- | --- | --- |
| `addition` | `4` | 固定增加4 |
| `multiply_base` | `0.3` | 按基础阶段的数值计算，同类倍率相加 |
| `multiply_total` | `0.3` | 在总量阶段乘以1.3，独立修饰符可连乘 |

**Forge的第二个参数是名称。** `addAttribute`自动使用Curios给当前槽位的UUID。同一槽、同一属性重复调用时，改名称不能创造第二个UUID。两格佩戴同物品则能分别生效。需要显式指定UUID时改用下面这个独立示例，适合明确不希望同一加成按位置独立叠加的情况：

```js
ItemEvents.modification(event => {
  event.modify('minecraft:quartz', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttributeWithUuid('minecraft:generic.attack_speed',
        'b56fe24f-b85a-48d5-8fa3-8308f9e5446c', 1, 'addition'))
  })
})
```

固定UUID不是“只准戴一个”的规则。多个来源共用标识会影响卸下时的移除；需要限制装备数量请用装备判定。不要每次回调都随机生成UUID。

## 限定槽位：只有第一格有效

`startup_scripts`，作为[快速上手](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start)中紫水晶能力的**替代**写法。使用原生属性对象，避免把属性注册名与修饰符标识混淆。

```js
ItemEvents.modification(event => {
  const Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')
  event.modify('minecraft:amethyst_shard', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      const slot = c.slotContext
      if (slot.identifier() !== 'crystal' || slot.index() !== 0) return
      c.modifyForSlot(Attributes.ATTACK_SPEED, 'kubejs:first_crystal', 1, 'addition')
    }))
  })
})
```

`modifyForSlot`跟随当前槽位；`modifyWithUuid`指定UUID；`removeByUuid`按UUID删除，`remove`按名称删除。`c.uuid`、`c.stack`、`c.modifiers`分别是本次标识、物品栈和可编辑集合。

`.removeAttribute('minecraft:generic.attack_speed')`移除此能力结果中该属性的全部修饰符，`.clearAttributes()`清空全部属性。包装时也会影响原有结果。清除、添加和`modifyAttribute`按声明顺序执行，想先清空再重建时不要把顺序写反。

## 实战：戴上腰包多两个戒指位，卸下自动撤销

这里用皮革模拟腰包，来源槽`pouch`和目标槽`pack_ring`分开，避免卸下时删除它自己所在的格子。请单独测试，不要再用事件手动加一次。

`kubejs/server_scripts/pouch.js`：

```js
ServerEvents.highPriorityData(event => {
  event.addCurioSlot('pouch').size(1)
  event.addCurioSlot('pack_ring').size(1)
  event.addCurioEntity('pouch_players').player().slots('pouch', 'pack_ring')
})
ServerEvents.tags('item', event => {
  event.addCurioTag('pouch', 'minecraft:leather')
  event.addCurioTag('pack_ring', 'minecraft:diamond')
})
```

`kubejs/startup_scripts/pouch.js`：

```js
ItemEvents.modification(event => {
  const SlotAttribute = Java.loadClass('top.theillusivec4.curios.api.SlotAttribute')
  event.modify('minecraft:leather', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      if (c.slotContext.identifier() !== 'pouch') return
      c.modifyForSlot(SlotAttribute.getOrCreate('pack_ring'), 'kubejs:pouch', 2, 'addition')
    }))
  })
})
```

重启后观察：基础一格，戴上皮革变三格，**先清空额外格子**再取下皮革，回到一格。若整合包已定义同名槽，以实测基础数为准，比较增量是否为2。修饰符的标识来自腰包所在的位置，不是目标槽名。只想让所有人常驻三格请直接改[槽位、实体与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Slots)，只给某位玩家奖励则看[查询和修改背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory)。

---

[上一页：新物品与现有饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Items) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：查询和修改背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory)

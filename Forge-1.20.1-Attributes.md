[Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes-EN)

# 属性与槽位修饰符

佩戴钻石时，玩家的最大生命值增加4点，基础攻击速度提高30%。示例中的钻石可以戴在[槽位与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Slots)定义的`pack_ring`槽位中。

## 属性加成

`kubejs/startup_scripts/gem_stats.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:diamond', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:generic.max_health', 'kubejs:diamond_health', 4, 'addition')
      .addAttribute('minecraft:generic.attack_speed', 'kubejs:diamond_speed', 0.3, 'multiply_base'))
  })
})
```

最大生命值增加4点，相当于多出两颗心的容量，当前生命值保持不变。基础攻速为4时，一颗钻石将攻速提高到5.2。两格各戴一颗时，两个30%的加成相加，攻速为`4 × (1 + 0.3 + 0.3) = 6.4`。

| 操作 | 数值 | 计算方式 |
| --- | --- | --- |
| `addition` | `4` | 加上4 |
| `multiply_base` | `0.3` | 基于固定加成后的数值计算，同类比例相加 |
| `multiply_total` | `0.3` | 当前结果乘以1.3，多个独立修饰符依次相乘 |

## 修饰符标识

`addAttribute`的第二个参数是显示名称。Curios根据槽名和下标提供UUID。不同格子的加成各自生效。同一格内，同一属性使用相同UUID时，后一次设置会更新原值。

`kubejs/startup_scripts/quartz.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:quartz', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttributeWithUuid('minecraft:generic.attack_speed',
        'b56fe24f-b85a-48d5-8fa3-8308f9e5446c', 1, 'addition'))
  })
})
```

`addAttributeWithUuid`让所有佩戴位置共用指定的UUID。多颗石英的这项加成无法按格独立叠加，取下一颗也可能影响其余来源。物品的佩戴数量由装备判定控制。

## 限定生效位置

`kubejs/startup_scripts/crystal_effect.js`

```js
let $Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')

ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      let slot = c.slotContext
      if (slot.identifier() !== 'crystal' || slot.index() !== 0) return
      c.modifyForSlot($Attributes.ATTACK_SPEED, 'kubejs:first_crystal', 1, 'addition')
    }))
  })
})
```

这段脚本替代[紫水晶饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start)中的攻速配置。`crystal`的下标从0开始，只有第一格的碎片增加攻速。第二格仍然可以佩戴碎片。

`modifyForSlot`使用当前槽位的`c.uuid`，`modifyWithUuid`接受指定的UUID。`removeByUuid`按UUID移除修饰符，`remove`按名称移除。`c.stack`和`c.modifiers`分别提供当前物品栈和修饰符集合。

`removeAttribute('minecraft:generic.attack_speed')`移除当前结果中的全部攻速修饰符。`clearAttributes()`清空所有属性修饰符。移除和添加按声明顺序执行，也会影响被包装饰品提供的属性。

## 腰包与额外戒指位

在这个独立示例中，皮革充当腰包。玩家原有一个`pack_ring`格，戴上腰包后有三个，取下后恢复为一个。

`kubejs/server_scripts/pouch.js`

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

`kubejs/startup_scripts/pouch.js`

```js
let $SlotAttribute = Java.loadClass('top.theillusivec4.curios.api.SlotAttribute')

ItemEvents.modification(event => {
  event.modify('minecraft:leather', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      if (c.slotContext.identifier() !== 'pouch') return
      c.modifyForSlot($SlotAttribute.getOrCreate('pack_ring'), 'kubejs:pouch', 2, 'addition')
    }))
  })
})
```

`pouch`是腰包所在的位置，`$SlotAttribute.getOrCreate('pack_ring')`指定增加容量的目标。两者分开后，移除加成不会影响腰包本身所在的格子。取下腰包时，额外的两格会消失，仍放在其中的戒指可能被移出。

---

← [饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Items) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index) · [KubeJSCuriosHelper与CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Helper) →

[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Attributes-EN)

# 属性与槽位修饰符

佩戴钻石时，玩家的最大生命值增加4点，基础攻击速度提高30%。示例中的钻石可以戴在[槽位与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Slots)定义的`pack_ring`槽位中。

## 属性加成

`kubejs/startup_scripts/gem_stats.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:diamond', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:max_health', 'kubejs:diamond_health', 4, 'add_value')
      .addAttribute('minecraft:attack_speed', 'kubejs:diamond_speed', 0.3, 'add_multiplied_base'))
  })
})
```

最大生命值增加4点，相当于多出两颗心的容量，当前生命值保持不变。基础攻速为4时，一颗钻石将攻速提高到5.2。两格各戴一颗时，两个30%的加成相加，攻速为`4 × (1 + 0.3 + 0.3) = 6.4`。

| 操作 | 数值 | 计算方式 |
| --- | --- | --- |
| `add_value` | `4` | 加上4 |
| `add_multiplied_base` | `0.3` | 基于固定加成后的数值计算，同类比例相加 |
| `add_multiplied_total` | `0.3` | 当前结果乘以1.3，多个独立修饰符依次相乘 |

## 修饰符标识

`addAttribute`的第二个参数是资源ID。Curios 15应用属性时在ID后附加槽名和下标。两颗钻石分别使用`kubejs:diamond_speed/pack_ring/0`和`kubejs:diamond_speed/pack_ring/1`，因此取下一颗时，另一颗的加成仍然生效。

同一格内，同一属性和ID的后一次设置会更新原值。不同ID可以在同一格中提供独立加成。

## 限定生效的槽位类型

`kubejs/startup_scripts/crystal_effect.js`

```js
let $Attributes = Java.loadClass('net.minecraft.world.entity.ai.attributes.Attributes')

ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.wrapCurioCapability(CurioCapability.create().modifyAttribute(c => {
      let slot = c.getSlotContext()
      if (slot.identifier() !== 'crystal') return
      c.modify($Attributes.ATTACK_SPEED, 'kubejs:crystal_speed', 1, 'add_value')
    }))
  })
})
```

这段脚本替代[紫水晶饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Start)中的攻速配置。只有`crystal`类型的槽位会提供加成，两个格子均生效。碎片放在其他类型的槽位时不加攻速。

Curios 15生成默认属性时只知道槽位类型，`c.getSlotContext().index()`为`-1`，佩戴者为空。`modify`和`remove`按属性和原始ID操作，ID无需拼接下标。为不同槽位设置不同数值时，每种加成使用独立ID。`getStack()`和`getModifiers()`返回当前物品栈和修饰符集合。需要限制物品能放在哪一格时，可参考[饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Items)的绿宝石示例。

`removeAttribute('minecraft:attack_speed')`移除当前结果中的全部攻速修饰符。`clearAttributes()`清空所有属性修饰符。移除和添加按声明顺序执行，也会影响被包装饰品提供的属性。

## 腰包与额外戒指位

在这个独立示例中，皮革充当腰包。玩家原有一个`pack_ring`格，戴上腰包后有三个，取下后恢复为一个。

`kubejs/server_scripts/pouch.js`

```js
ServerEvents.generateData('after_mods', event => {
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
      if (c.getSlotContext().identifier() !== 'pouch') return
      c.modify($SlotAttribute.getOrCreate('pack_ring'), c.getIdentifier(), 2, 'add_value')
    }))
  })
})
```

`pouch`是腰包所在的位置，`$SlotAttribute.getOrCreate('pack_ring')`指定增加容量的目标。两者分开后，移除加成不会影响腰包本身所在的格子。取下腰包时，额外的两格会消失，仍放在其中的戒指可能被移出。

---

← [饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Items) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [KubeJSCuriosHelper与CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper) →

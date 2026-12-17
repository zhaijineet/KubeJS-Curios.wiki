[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Items-EN)

# 饰品能力

`CurioCapability.create()`定义物品在佩戴、取下和每个游戏刻的行为。选择绑定方式的依据是物品有没有需要保留的Curios行为。

| 用途 | 方法 | 未指定的回调 |
| --- | --- | --- |
| 首次定义饰品能力，或替换整套能力 | `setCurioCapability` | 使用Curios默认行为，不再调用原饰品的实现 |
| 扩展已有饰品，或只替换部分行为 | `wrapCurioCapability` | 继续调用原饰品的实现 |

槽位和标签决定物品能戴在哪里。能放进槽位的物品不一定有自定义的Curios回调。

## 雪地护符

`kubejs/startup_scripts/snow_charm.js`

```js
StartupEvents.registry('item', event => {
  event.create('snow_charm')
    .texture('minecraft:item/snowball').maxStackSize(1)
    .setCurioCapability(CurioCapability.create()
      .canEquipFromUse(() => true)
      .canWalkOnPowderedSnow(() => true)
      .onEquip((ctx, before, now) => {
        let wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) {
          console.info('已佩戴：' + now.id + '，位置：' + ctx.identifier() + '/' + ctx.index())
        }
      })
      .onUnequip((ctx, old, replacement) => {
        let wearer = ctx.entity()
        if (wearer && !wearer.level.isClientSide()) console.info('已取下：' + old.id)
      })
    )
})
```

`kubejs:snow_charm`使用雪球贴图，每组最多一件。`canWalkOnPowderedSnow`允许佩戴者在细雪上行走。这个效果不提供通用的冰冻伤害免疫。

`kubejs/server_scripts/snow_charm.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('snow').size(1)
  event.addCurioEntity('snow_players').player().slots('snow')
})
ServerEvents.tags('item', event => {
  event.addCurioTag('snow', 'kubejs:snow_charm')
})
```

`curios:snow`标签将护符关联到`snow`槽。重启后，`/give @s kubejs:snow_charm`给予玩家一个护符。戴上和取下时，服务端日志分别记录新物品和旧物品。[KubeJSCuriosHelper与CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper)用这个护符演示如何查询佩戴状态。

两个回调的参数顺序都是`(ctx, oldStack, newStack)`。`ctx.entity()`返回佩戴者，`ctx.identifier()`和`ctx.index()`分别返回槽名和从0开始的下标。`ctx.cosmetic()`表示外观格，`ctx.visible()`表示当前可见状态。

## 扩展Baubley Heart Canisters的腰带

Baubley Heart Canisters 1.7.3的Red Heartpulse Belt通过`onEquip`提高移速，取下时通过`onUnequip`移除加成。下面的脚本用`wrapCurioCapability`增加30%基础攻速，保留这两个回调。

`kubejs/startup_scripts/heartpulse_belt.js`

```js
ItemEvents.modification(event => {
  event.modify('bhc:red_heartpulse_belt', item => {
    item.wrapCurioCapability(CurioCapability.create()
      .addAttribute('minecraft:attack_speed', 'kubejs:heartpulse_belt_speed', 0.3, 'add_multiplied_base'))
  })
})
```

安装Baubley Heart Canisters后，将一条腰带放入`belt`功能格。空手且没有其他攻速加成时，`/attribute @s minecraft:attack_speed get`显示的攻速从4提高到5.2，腰带原有的移速加成也会生效。取下后，两项属性都恢复原值。

只把脚本中的`wrapCurioCapability`改成`setCurioCapability`，攻速仍会提高到5.2，但腰带不再增加移速。保留包装时，用`afterEquip`记录佩戴日志会保留移速加成，用`onEquip`记录日志则会替换原佩戴回调。

作为对照，Artifacts 15.1.3的烈火手套也能戴在`hands`槽，但未加脚本时`CuriosApi.getCurio(stack)`返回`Optional.empty()`。近战点燃由Artifacts自行处理，没有对应的Curios回调可供替换。

| 回调 | 包装已有饰品时的行为 |
| --- | --- |
| `afterTick`、`afterEquip`、`afterUnequip` | 在对应动作之后追加逻辑 |
| `curioTick`、`onEquip`、`onUnequip` | 替换对应动作 |
| `clearCurioTick()`、`clearOnEquip()`、`clearOnUnequip()` | 将对应动作替换为空操作 |
| `onStateChange((ctx, oldStack, newStack) => …)`、`clearOnStateChange()` | 同一物品的数量或组件变化时替换或清空状态回调 |

同一构建器重复设置同一个回调时，最后一次生效。对同一物品再次调用`setCurioCapability`会清除先前的脚本能力和包装。

## 时钟的周期回血效果

[槽位与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Slots)中的`keepsake`槽允许佩戴时钟。原版时钟没有自定义的Curios行为，这里用`setCurioCapability`定义`curioTick`。

`kubejs/startup_scripts/clock.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:clock', item => {
    item.setCurioCapability(CurioCapability.create()
      .curioTick((ctx, stack) => {
        let wearer = ctx.entity()
        if (!wearer || wearer.level.isClientSide()) return
        if (wearer.tickCount % 100 !== 0) return
        if (wearer.getHealth() < wearer.getMaxHealth()) wearer.heal(1)
      }))
  })
})
```

每当`wearer.tickCount`是100的倍数，生命值未满的佩戴者回复1点生命，约每5秒半颗心。计时从实体生成时开始，因此第一次回复可能更早。多件时钟分别生效。

## 物品名称与提示的翻译

`kubejs:snow_charm`的默认物品翻译键是`item.kubejs.snow_charm`。`curios.identifier.snow`控制空槽的名称。下文的金锭提示使用自定义键`tooltip.kubejs.gold_ingot.piglins`。这三个键和[槽位名称与图标](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Resources)里的`curios.identifier.crystal`可以放在同一个JSON对象中。

`kubejs/assets/kubejs/lang/zh_cn.json`

```json
{
  "item.kubejs.snow_charm": "雪地护符",
  "curios.identifier.snow": "雪地护符槽",
  "tooltip.kubejs.gold_ingot.piglins": "佩戴后可使猪灵保持中立"
}
```

`kubejs/assets/kubejs/lang/en_us.json`

```json
{
  "item.kubejs.snow_charm": "Snow Charm",
  "curios.identifier.snow": "Snow Charm Slot",
  "tooltip.kubejs.gold_ingot.piglins": "Keeps piglins neutral while equipped"
}
```

客户端按`F3 + T`重新加载语言文件。切换到美式英语后，护符名从“雪地护符”变为“Snow Charm”，空槽名从“雪地护符槽”变为“Snow Charm Slot”。物品ID和槽位ID保持不变。

## 佩戴条件

`kubejs/startup_scripts/emerald.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:emerald', item => {
    item.setCurioCapability(CurioCapability.create()
      .canEquip((ctx, stack) => ctx.identifier() === 'pack_ring' &&
        ctx.index() === 0 && stack.getCount() === 1)
      .canUnequip((ctx, stack) => {
        let wearer = ctx.entity()
        return !wearer || wearer.isShiftKeyDown() || wearer.isCreative()
      })
      .canEquipFromUse(() => true))
  })
})
```

玩家只能将单颗绿宝石放在`pack_ring`的第一格。取下时要求玩家潜行或处于创造模式。`canEquipFromUse`允许右键尝试佩戴，物品标签和装备判定仍然生效。

`.hasCurioCapability(stack => stack.getCount() === 1)`控制整个物品栈是否提供能力。`canEquip`只控制佩戴判定。

## 金锭的被动效果与提示

`kubejs/startup_scripts/gold.js`

```js
let $ArrayList = Java.loadClass('java.util.ArrayList')

ItemEvents.modification(event => {
  event.modify('minecraft:gold_ingot', item => {
    item.setCurioCapability(CurioCapability.create()
      .makesPiglinsNeutral(() => true)
      .isEnderMask((ctx, enderman, stack) => ctx.identifier() === 'head')
      .modifySlotsTooltip((lines, tooltipContext, stack) => {
        let result = new $ArrayList(lines)
        result.add(Text.translatable('tooltip.kubejs.gold_ingot.piglins'))
        return result
      }))
  })
})
```

`head`槽已分配给玩家时，物品标签事件中的`event.addCurioTag('head', 'minecraft:gold_ingot')`允许玩家将金锭戴在头部。佩戴的金锭使猪灵保持中立。只有戴在`head`槽时，`isEnderMask`才会阻止注视行为激怒末影人。`modifySlotsTooltip`和`modifyAttributesTooltip`都接收`(lines, tooltipContext, stack)`并返回文本列表。修改提示不会改变实际属性。

`Text.translatable('tooltip.kubejs.gold_ingot.piglins')`让客户端按当前语言显示这行提示。

## 其他回调

| 回调 | 用途 |
| --- | --- |
| `onEquipFromUse`、`modifyEquipSound` | 处理右键佩戴，声音回调返回`ICurio.SoundInfo` |
| `modifyFortuneLevel((ctx, loot, stack) => 1)` | 为查询Curios的掉落逻辑提供时运等级 |
| `modifyLootingLevel((ctx, loot, stack) => 1)` | 提供抢夺等级，`loot`可能为空 |
| `curioBreak` | 响应损坏事件，耐久消耗由物品逻辑处理 |
| `canSync`、`writeSyncData`、`readSyncData` | 控制额外同步，写回调返回`CompoundTag`，读回调接收`(ctx, data, stack)` |
| `dropRule`、`canDrop` | 设置[事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Events)中的物品死亡规则 |

---

← [槽位名称与图标](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Resources) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [属性与槽位修饰符](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Attributes) →

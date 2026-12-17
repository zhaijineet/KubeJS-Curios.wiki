[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots-EN)

# 槽位与标签

槽位定义指定容量和显示方式，实体分配决定哪些生物拥有该槽位。默认校验器`curios:tag`按物品标签判断物品能否放入。

`kubejs/server_scripts/slots.js`

## 实体分配

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('pack_ring').size(2).order(20)
  event.addCurioSlot('pack_bell').size(1).order(30)
    .addCosmetic(true).renderToggle(true)

  event.addCurioEntity('players_accessories')
    .entities('minecraft:player').slots('pack_ring', 'pack_bell')
  event.addCurioEntity('farm_bells')
    .entities('minecraft:cow', 'minecraft:sheep').slots('pack_bell')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('pack_ring', 'minecraft:diamond', 'minecraft:emerald')
    .add('minecraft:gold_nugget')
  event.addCurioTag('pack_bell', 'minecraft:bell')
})
```

玩家有两个戒指位和一个铃铛位，牛和羊各有一个铃铛位。`farm_bells`只分配槽位，牛羊身上不会自动出现铃铛或背包界面。

`.player()`等价于`.entities('minecraft:player')`。同一条链上的`entities`、`slots`和`validators`会合并并去重。重复列出`pack_ring`只分配一种槽位，格数由`size`决定。

### 实体类型标签

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioEntity('raider_bells')
    .entityTags('minecraft:raiders').slots('pack_bell')
})
```

`minecraft:raiders`标签内的生物都获得`pack_bell`。`entityTags`接收标签ID，生成的JSON中对应`#minecraft:raiders`。

## 现有槽位的容量

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('ring').size(2)
  event.addCurioEntity('pack_extra_rings').player().slots('ring')
})
```

`ring`是Curios预设槽位。默认的`SET`取各数据包声明的最大值。已有四格时，`.size(2)`仍保留四格。

| `addCurioSlot('ring')`后续调用 | 效果 |
| --- | --- |
| `.size(2)` | 基础容量至少为2 |
| `.operation('add').size(1)` | 基础容量增加1 |
| `.operation('remove').size(1)` | 基础容量减少1，参数仍为正数 |
| `.replace(true).size(1)` | 替换低优先级定义，重新设为1格，其他选项也可能重置 |

同一生成阶段两次调用`addCurioSlot('ring')`会写入同一个文件，后一次覆盖前一次。在一条链中，`.size(1).size(2)`最终写入2。缩减容量可能影响多出的格子里已有的物品。

## 显示与掉落规则

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('keepsake')
    .size(1).order(15).validators('curios:tag')
    .dropRule('always_keep').renderToggle(true)
    .addCosmetic(true).useNativeGui(true)
  event.addCurioEntity('keepsake_players').player().slots('keepsake')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('keepsake', 'minecraft:clock')
})
```

`keepsake`接纳时钟，默认在死亡后保留。物品标签只决定时钟能否放入槽位。[饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)中的脚本为时钟添加回血效果，只有放在功能格中才会生效。

| 方法 | 作用 |
| --- | --- |
| `order(15)` | 数值越小，在Curios界面中越靠前 |
| `icon('kubejs:slot/keepsake')` | 指定空槽图标，资源路径见[槽位名称与图标](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources) |
| `validators('curios:tag')` | 通过已注册的校验器检查物品标签 |
| `renderToggle(true)` | 显示渲染开关，物品外观由渲染器绘制 |
| `addCosmetic(true)` | 添加外观格 |
| `useNativeGui(false)` | 在Curios原生界面中隐藏该槽位 |
| `dropRule(...)` | `default`沿用默认规则，`always_keep`保留，`always_drop`掉落，`destroy`销毁 |

`addCurioEntity(...).replace(true)`作用于实体分配。[事件与死亡掉落](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events)还包括按物品和佩戴位置设置死亡规则的示例。

## 物品标签

```js
ServerEvents.tags('item', event => {
  event.add('kubejs:gem_candidates', ['minecraft:quartz', 'minecraft:lapis_lazuli'])
  event.addCurioTag('pack_ring', '#kubejs:gem_candidates').add('minecraft:amethyst_shard')
})
```

`addCurioTag`在物品标签事件中接收槽名和至少一个物品或标签，返回KubeJS的`TagWrapper`。这里的`pack_ring`接纳石英、青金石和追加的紫水晶碎片。`event.remove('curios:pack_ring', 'minecraft:diamond')`移除直接加入的钻石，其他嵌套标签仍可能包含它。

## JSON形式

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('relic', {
    size: 1, operation: 'SET', validators: ['curios:tag'],
    render_toggle: true, drop_rule: 'ALWAYS_KEEP'
  })
  event.addCurioEntity('relic_players', {
    entities: ['minecraft:player'], slots: ['relic']
  })
})

ServerEvents.tags('item', event => {
  event.addCurioTag('relic', 'minecraft:heart_of_the_sea')
})
```

双参数形式直接写入Curios字段，返回值不能继续链式调用。`conditions`会转换为`neoforge:conditions`，两者互斥。槽位名和分配文件名可包含小写字母、数字、点、下划线和连字符。名称不能以`_`开头或以`.json`结尾，`.`和`..`也无效。

---

← [紫水晶饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [槽位名称与图标](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources) →

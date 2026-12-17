[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · KubeJSCurios 2.0

# 槽位、实体与标签

本页所有代码放在`kubejs/server_scripts/`。先想好是要让所有玩家多一格，还是只在某件装备生效时多一格。前者用本页的数据事件，后者看[属性与扩容装备](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes)。下列是独立方案；同名定义不要直接重复粘贴。

## 方案一：新建两种槽，给不同生物使用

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

玩家有戒指位和铃铛位。牛羊得到铃铛位，但不会因此生成一个能右键打开的玩家背包，也不会自动得到铃铛。可用[查询和修改背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Inventory)中的查询确认实际容量。

**按实体类型标签批量分配：** 给原例的数据事件增加下面这组分配，或单独放一段。需要先有`pack_bell`。链式`.entityTags()`传标签ID，不带`#`；写原生JSON时则用`#minecraft:raiders`。

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioEntity('raider_bells')
    .entityTags('minecraft:raiders').slots('pack_bell')
})
```

`.player()`等同于`.entities('minecraft:player')`。同一条链的`.slots()`、`.entities()`、`.validators()`可以多次使用，重复条目只保留一次。`.size(1).size(2)`则以最后的2为准，不需要`.build()`。

## 方案二：调整整合包已有的戒指位

下面只选**一种**写法。`ring`是槽位名，不是`curios:ring`。如果玩家还没有分配这个槽，保留第二行。

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('ring').size(2)
  event.addCurioEntity('pack_extra_rings').player().slots('ring')
})
```

| 想要的结果 | 替换上面的第一行配置 | 注意 |
| --- | --- | --- |
| 至少两格 | `event.addCurioSlot('ring').size(2)` | 默认`SET`合并一般取较大的数量，已有四格不会缩成两格 |
| 在基础数量上多一格 | `event.addCurioSlot('ring').operation('add').size(1)` | 参数是增量，不是总数 |
| 在基础数量上减一格 | `event.addCurioSlot('ring').operation('remove').size(1)` | 传正数，不能用负的`size` |
| 在本层重新定义为一格 | `event.addCurioSlot('ring').replace(true).size(1)` | 可能重置低优先级定义的其他选项，后续数据和装备还可改变容量 |

缩容前先取出可能受影响的物品，备份世界。**重复写同一个文件名**和**让Curios合并不同数据包**是两回事。前者在同一生成阶段会覆盖，例如两次`addCurioSlot('ring')`不能作为两次累加。给两组生物分别分配时选不同文件名，或合并到一条链。

## 方案三：外观、死亡保留和可见性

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

| 方法 | 何时改 |
| --- | --- |
| `order(15)` | 调整在界面中的顺序，不是槽位下标 |
| `icon('kubejs:slot/keepsake')` | 指向已提供的槽位图标资源。它不是物品ID；没有对应资源时先省略 |
| `validators('curios:tag')` | 默认按标签检查。传入的是已注册校验器ID，不是想佩戴的物品名 |
| `renderToggle(true)` | 提供显隐开关，不负责画模型 |
| `addCosmetic(true)` | 加外观位，不等于再给一个属性位 |
| `useNativeGui(false)` | 不走Curios原生界面展示；调试找不到格子时先删去这一项 |
| `dropRule(...)` | `default`遵循默认规则，`always_keep`保留，`always_drop`掉落，`destroy`销毁。物品或事件也可另设规则 |
| 分配链上的`replace(true)` | 用于实体分配数据，不是调整数量；只想追加时保留默认值 |

## 给一批物品加标签

`addCurioTag`必须在物品标签事件里使用，至少传一个物品或物品标签。它返回原生`TagWrapper`，可继续`.add()`。下面假定已分配`pack_ring`：

```js
ServerEvents.tags('item', event => {
  event.add('kubejs:gem_candidates', ['minecraft:quartz', 'minecraft:lapis_lazuli'])
  event.addCurioTag('pack_ring', '#kubejs:gem_candidates').add('minecraft:amethyst_shard')
})
```

要排除一件物品，可在同一回调中用`event.remove('curios:pack_ring', 'minecraft:diamond')`。别误删整个公共标签；如果物品还来自嵌套标签或其他数据包，请检查最终结果。

## 高级：直接写Curios的JSON字段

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

双参数形式不返回构建器，字段用原生下划线命名。条件可用`conditions`，本模组会转为`neoforge:conditions`，两个键不要同时写。 槽位名和分配文件名只能是单段小写字母、数字、点、下划线或连字符；不能以`_`开头、不能以`.json`结尾，也不能用`.`、`..`或路径。

---

[上一页：快速上手](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：新物品与现有饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)

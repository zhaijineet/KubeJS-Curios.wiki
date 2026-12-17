[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Start-EN)

# 紫水晶饰品

玩家有两个`crystal`槽位。每格放入一个紫水晶碎片，攻击速度增加1。

> **为避免不必要的问题，请使用`let`而非`const`。** 在KubeJS使用的Rhino引擎中，循环体内用`const`声明的变量可能一直保留第一次迭代的值。

## 槽位与物品标签

`kubejs/server_scripts/crystal_slots.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('crystal').size(2)
  event.addCurioEntity('crystal_players').player().slots('crystal')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('crystal', 'minecraft:amethyst_shard')
})
```

`.size(2)`决定格数。`crystal_players`是分配文件名，`.player()`指定玩家。`addCurioTag`把紫水晶碎片加入`curios:crystal`物品标签，玩家可以将碎片放入任一格。

[槽位名称与图标](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Resources)沿用这两个槽位，为它们添加中文名称和空槽图标。

## 攻击速度

`kubejs/startup_scripts/crystal_effect.js`

```js
ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.setCurioCapability(
      CurioCapability.create()
        .canEquipFromUse(() => true)
        .addAttribute('minecraft:attack_speed', 'kubejs:crystal_speed', 1, 'add_value')
    )
  })
})
```

`setCurioCapability`给原版紫水晶碎片定义饰品能力。`canEquipFromUse`允许右键佩戴，`addAttribute`为每个佩戴位置添加独立的攻速加成。扩展其他模组已有能力的例子见[饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Items)。

基础攻速为4且没有其他修饰符时，两格各放一个，攻速为6。取下一个后为5，全部取下后恢复为4。`/attribute @s minecraft:attack_speed get`显示当前值。

这项加成随物品生效。[属性与槽位修饰符](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Attributes)中的紫水晶示例将加成限定在`crystal`类型的槽位。

## 脚本加载

| 目录 | 内容 | 加载时机 |
| --- | --- | --- |
| `kubejs/startup_scripts/` | 物品注册与饰品能力 | 游戏或服务端启动时 |
| `kubejs/server_scripts/` | 槽位、标签、服务端事件 | 世界加载时或执行`/reload`后 |
| `kubejs/client_scripts/` | 饰品渲染 | 各客户端启动或重载客户端脚本时 |

KubeJSCurios 2.0.0的最低依赖版本为NeoForge `26.1.2.130`、KubeJS `26.1.2-8.0.9`、Rhino `2101.2.8-build.91`、Curios `15.0.0+26.1.2`。多人游戏的客户端和服务端都需要这些依赖。游戏使用Java 25。[补全与排错](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Troubleshooting)介绍了手动填写槽位名的方法和ProbeJS适配进度。

---

[目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index) · [槽位与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Slots) →

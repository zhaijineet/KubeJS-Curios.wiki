[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · NeoForge 1.21.1 · KubeJSCurios 2.0

# 快速上手

**目标：** 打开Curios背包，能看到两个专用槽。把紫水晶碎片分别拖进去，攻击速度依次增加1、2，取下一颗后只剩1。全程用原版物品，不需要先画贴图。

## 1. 准备环境

这一页只适用于**NeoForge 1.21.1**。KubeJSCurios 2.0.0声明的最低依赖为NeoForge `21.1.265`、KubeJS `2101.7.2-build.381`、Rhino `2101.2.7-build.81`、Curios `9.6.1+1.21.1`。还要满足这些模组自身的依赖。多人游戏请在服务端和每位玩家的客户端安装匹配版本。ProbeJS（验证版本8.0.3）只用于辅助写脚本，不是佩戴饰品的前提。

首次启动游戏让KubeJS生成目录。以下文件都以游戏实例目录为起点，文件名可以换，目录不能换。

| 位置 | 放什么 | 怎么生效 |
| --- | --- | --- |
| `kubejs/startup_scripts/` | 注册物品、修改现有物品的饰品能力 | 完全重启游戏；多人环境也要重启服务端 |
| `kubejs/server_scripts/` | 槽位、实体分配、物品标签、服务端事件 | 进世界时加载，修改后用有权限的账号执行`/reload`；槽位布局不刷新时重新进入世界 |
| `kubejs/client_scripts/` | 第三人称外观 | 每台客户端各放一份；进世界后重新加载客户端脚本，或重启客户端 |

## 2. 让玩家拥有两个能放紫水晶的格子

新建`kubejs/server_scripts/crystal_slots.js`：

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('crystal').size(2)
  event.addCurioEntity('crystal_players').player().slots('crystal')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('crystal', 'minecraft:amethyst_shard')
})
```

三行配置分别回答：有几个格子、谁能用、可以放什么。`crystal_players`是本次分配的文件名，真正选择玩家的是`.player()`。`crystal`是自定义槽位名；如果整合包已经用了这个名字，三处一起改成`my_pack_crystal`。

**只需要能佩戴？** 可以先停在这里。手动拖放测试，不要用右键是否能戴来判断标签是否生效。

## 3. 让每个槽位独立加攻速

新建`kubejs/startup_scripts/crystal_effect.js`：

```js
ItemEvents.modification(event => {
  event.modify('minecraft:amethyst_shard', item => {
    item.wrapCurioCapability(
      CurioCapability.create()
        .canEquipFromUse(() => true)
        .addAttribute('minecraft:generic.attack_speed', 'kubejs:crystal_speed', 1, 'add_value')
    )
  })
})
```

这里用`wrapCurioCapability`保留其他模组未被覆盖的逻辑。效果针对这件物品，不只针对`crystal`；如果别的槽也接纳紫水晶，想限定位置请看[属性与扩容装备](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes)。

## 4. 验证效果

1. 保存两个文件，彻底重启。进入测试世界，打开按键设置，搜索Curios，找到饰品背包按键。
2. 拿两颗紫水晶碎片，**拆成两份**。手里留空，先用`/attribute @s minecraft:generic.attack_speed get`记录基准值。
3. 第一格放一颗，再查一次；第二格再放一颗。没有其他倍率干扰时，结果依次为基准值、基准值+1、基准值+2。两颗堆在同一格不代表两个修饰符。
4. 取下第一颗，第二颗仍应生效。都取下后再看基准值。若只看到空槽，先查标签；若能佩戴但数值没变，先查启动日志。

**接下来：** 想做新物品读[新物品与现有饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items)；想在玩家身上看到模型读[实战：腰间双灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns)。遇到问题先看[补全与排错](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Troubleshooting)。也可以查看[此分支的自动化测试脚本](https://github.com/zhaijineet/KubeJS-Curios/tree/1.21.1/src/gameTest/kubejs)，它们用于验证行为，不要整套装进生存服。

---

[目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [下一页：槽位、实体与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots)

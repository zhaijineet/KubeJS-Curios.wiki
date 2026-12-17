[NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Resources-EN)

# 槽位名称与图标

[紫水晶饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start)中的两个`crystal`槽位共用一个名称和一张图标。鼠标悬停在空槽上时，简体中文客户端显示“水晶槽”，英文客户端显示“Crystal Slot”。放入碎片后，物品图标会盖住空槽图标。

## 槽位定义

`kubejs/server_scripts/crystal_slots.js`

```js
ServerEvents.generateData('after_mods', event => {
  event.addCurioSlot('crystal').size(2).icon('kubejs:slot/empty_crystal_slot')
  event.addCurioEntity('crystal_players').player().slots('crystal')
})

ServerEvents.tags('item', event => {
  event.addCurioTag('crystal', 'minecraft:amethyst_shard')
})
```

与原脚本相比，只有槽位定义一行多了`.icon(...)`。槽位ID仍为`crystal`，玩家分配、物品标签和攻速加成都沿用原来的配置。

## 语言文件

Curios按`curios.identifier.<槽位ID>`查找显示名称。同一个键在两个语言文件中分别对应简体中文和美式英语。

`kubejs/assets/kubejs/lang/zh_cn.json`

```json
{
  "curios.identifier.crystal": "水晶槽"
}
```

`kubejs/assets/kubejs/lang/en_us.json`

```json
{
  "curios.identifier.crystal": "Crystal Slot"
}
```

已有的语言文件可以在同一个JSON对象里添加新键。`ring`等预设槽位自带译名。

自定义槽位缺少当前语言的译名时，客户端会查找`en_us`。两者都没有时，Curios的空槽提示会将ID的首字母大写，例如`crystal`显示为`Crystal`，`pack_ring`显示为`Pack_ring`。

## 空槽图标

![水晶槽图标](https://raw.githubusercontent.com/wiki/zhaijineet/KubeJS-Curios/images/empty_crystal_slot.png) [水晶槽PNG原图](https://raw.githubusercontent.com/wiki/zhaijineet/KubeJS-Curios/images/empty_crystal_slot.png)为16×16像素，背景透明。图片只包含水晶轮廓，槽位边框由背包界面绘制。

| 脚本中的资源ID | 客户端的图片路径 |
| --- | --- |
| `kubejs:slot/empty_crystal_slot` | `kubejs/assets/kubejs/textures/slot/empty_crystal_slot.png` |

冒号前的`kubejs`对应`assets`下的命名空间目录。冒号后的路径从`textures/`开始计算，省略`.png`。Curios已将`slot/`目录加入图集。自绘图标使用相同路径即可替换示例图片。

## 资源重载

`/reload`更新服务端的槽位定义。客户端用`F3 + T`重新加载语言文件和PNG。多人游戏中，每位玩家的客户端都需要这些资源。重新打开Curios背包后，空槽显示水晶轮廓，切换游戏语言会改变悬停提示。

---

← [槽位与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Index) · [饰品能力](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items) →

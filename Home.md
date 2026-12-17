# KubeJSCurios 2.0 · 脚本指南

想让紫水晶戴上就加攻速？让腰包多给两个戒指位？还是把灯笼挂到玩家腰上？先选**正在运行的游戏版本**。每一列都有完整示例，不需要来回对照。

| 我想做什么 | Forge 1.20.1 | NeoForge 1.21.1 |
| --- | --- | --- |
| **快速上手**：让紫水晶碎片变成攻速饰品，验证两个槽位能否叠加 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) |
| **槽位、实体与标签**：添加、扩容或缩减槽位，给生物分配，批量接入物品 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Slots) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots) |
| **新物品与现有饰品**：新建护符、包装模组饰品、右键佩戴、限制与周期效果 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Items) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Items) |
| **属性与扩容装备**：固定值与百分比、同名冲突、佩戴腰包增加戒指位 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes) |
| **查询和修改背包**：查玩家、按条件找饰品、设置物品和单独奖励槽位 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Inventory) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Inventory) |
| **事件与死亡掉落**：拦截、监听、修改属性结果、按物品保留或丢弃 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Events) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Events) |
| **实战：腰间双灯笼**：普通灯笼与灵魂灯笼，跟随身体、左右分位、支持更多模组 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Lanterns) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns) |
| **进阶：头饰和背饰**：物品模型、摆动、位置调试、覆盖与恢复渲染器 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Rendering) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering) |
| **补全与排错**：ProbeJS、脚本加载、专服、联机、重载、常见异常 | [Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Troubleshooting) | [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Troubleshooting) |

## 先分清三个问题

1. **谁有空位？** 槽位定义决定容量，实体分配决定哪些生物拥有它。
2. **什么能戴？** 默认规则按物品标签匹配。只想让现有物品能放进去，不必注册新物品。
3. **戴上以后做什么？** 属性和回调用饰品能力，跨物品规则用事件，外观在客户端单独注册。服务端脚本不能替其他玩家安装渲染器。

建议在测试世界试验。各章节默认是不同方案，重复定义同一槽位、物品或渲染器之前，请先看章节中的合并说明。

[问题反馈](https://github.com/zhaijineet/KubeJS-Curios/issues) · [Forge源码](https://github.com/zhaijineet/KubeJS-Curios/tree/1.20.1) · [NeoForge源码](https://github.com/zhaijineet/KubeJS-Curios/tree/1.21.1)

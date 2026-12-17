[首页](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home) · [NeoForge 1.21.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start) · KubeJSCurios 2.0

# 补全与排错

先复制[快速上手](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start)的最小例子到测试世界，只保留一个槽位和一件原版物品。**先确认有格，再确认能放，之后查效果，最后排查外观。** 不要同时改四份脚本。

## ProbeJS：让槽位名以带引号的形式插入

1. 安装与NeoForge 1.21.1匹配的ProbeJS（验证版本8.0.3）。没有它也能运行本模组。
2. 进入世界，等Curios加载数据。如果刚改了槽位，先`/reload`并确认脚本无错，再执行ProbeJS的导出命令（通常为`/probejs dump`），等导出结束。
3. 用VS Code打开包含生成配置的实例工作区，而不是只打开某一个脚本文件。在`.slots(`之后、**引号之外**输入`@CurioSlots`，从建议里选择片段，再选择一个槽位。必要时手动触发编辑器补全。
4. 看到的结果应类似`.slots("crystal")`。多槽时输入逗号，再插入下一次。片段已经带引号，不要再套一层。

候选取自**导出当时**Curios已注册的槽位，按名称排序，不只包含玩家拥有的槽。新写了一行脚本但世界还没读到，就不会进菜单。槽位集为空时不生成空菜单。链式方法补全和槽位片段是两件事：有前者没有后者时，先查工作区片段设置和导出时机，不要手改每次导出都会覆盖的文件。

## 一张表定位问题

| 现象 | 先检查 | 下一步 |
| --- | --- | --- |
| 数据事件或方法不存在 | 本页只适用于NeoForge 1.21.1；数据事件第一行是`ServerEvents.generateData('after_mods', event => {` | 用[槽位、实体与标签](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Slots)核对事件和物品标签事件有没有写反 |
| 能补全槽名，玩家却没有格 | 注册槽位不等于分配给玩家 | 查`.player()`、`.slots(...)`、数量和`useNativeGui`，运行[查询和修改背包](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Inventory)的登录诊断 |
| 自定义格数量没变 | 另一个数据包已有更大值，或脚本重复写了同名文件 | 明确区分`.size(2)`、增量与替换。检查装备、永久奖励和临时修饰符 |
| 看得见但拖不进去 | 用的是物品标签事件吗？传的是`ring`还是`curios:ring`？ | `addCurioTag`只传`ring`，原生`event.add`才写`curios:ring`，再查`canEquip`和其他校验器 |
| `标识符不合法` | 大写、斜杠、冒号、开头下划线、文件后缀 | 槽位和分配文件用`my_ring`，具体物品才用`minecraft:diamond` |
| 拖进去可以，右键不行 | 是否设置`canEquipFromUse`？ | 试着对空气使用。食物、工具、方块可能有自己的使用行为 |
| 能戴却没效果 | 修改的是`startup_scripts`吗？只执行了`/reload`吗？ | 重启两端；检查是否戴在外观格、是否被后一个`set`覆盖 |
| 加成不叠或取下后遗留 | 两件是否在不同下标？修饰符标识是否共用了？ | 先查[属性与扩容装备](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Attributes)，不要通过随机标识或清空全服属性补救 |
| 一次动作执行了多次 | 判定回调会被多次询问，装备回调还可能在两端运行 | 用`change`观察结果，在服务端处理状态变更，确认没有多个相同饰品 |
| 取不下来 | 能力或`canUnequip`一直拒绝？ | 备份世界，移除限制并重启，不要直接向有物品的格子写空栈 |
| 死后没有保留 | 是否只取消了掉落物生成？ | 先只保留一条`dropRules`，用便宜物品分别测试游戏规则和死亡处理模组 |
| 单人正常，专服报客户端类错误 | `Client`、模型或矩阵代码被放进服务端或启动脚本 | 将渲染代码及其客户端类加载一起移至`client_scripts` |
| 只有自己能看见外观 | 其他玩家本地是否有相同的客户端脚本和资源？ | 每台客户端安装，检查显隐按钮、外观格和第三人称视角 |
| `belt`不是有效枚举 | 把槽名传给了物品渲染器 | 看[实战：腰间双灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Lanterns)的方块方案或[进阶：头饰和背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering)的`'fixed'`物品方案 |
| 潜行时偏移两次或其他物品一起旋转 | 姿势补偿叠加、矩阵不成对 | 只选一种跟随方式，确保`finally`中`popPose()` |

## 最小排查脚本

放在`kubejs/server_scripts/check_crystal.js`，先按[快速上手](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Start)配置。执行`/reload`后重新登录，再测试佩戴和取下。排查结束删掉日志脚本。

```js
PlayerEvents.loggedIn(event => {
  const a = event.player.curios()
  const stack = Item.of('minecraft:amethyst_shard')
  console.info('槽位已注册：' + a.findRegisteredSlotType('crystal').isPresent())
  console.info('玩家已分配：' + a.getEntitySlotTypes().containsKey('crystal'))
  console.info('格数：' + a.getSlotCount('crystal'))
  console.info('物品候选槽：' + a.getSlotTypesForStack(stack).keySet())
  console.info('存在饰品能力：' + a.findCapability(stack).isPresent())
})
CuriosJSEvents.change(event => {
  if (event.slotType === 'crystal') {
    console.info('crystal/' + event.index + ': ' + event.oldStack.id + ' -> ' + event.newStack.id)
  }
})
```

## 提交问题时带什么？

在`logs/latest.log`和`logs/kubejs/`下查对应阶段最早出现的异常。贴出游戏版本、加载器、KubeJSCurios、KubeJS、Curios和Rhino的版本号，说明是单人还是专服、脚本所在目录、最小代码、复现步骤、期望与实际结果。外观问题最好分别截图站立、潜行和穿甲状态。先移除令牌、服务器地址和个人路径等隐私信息，再[创建Issue](https://github.com/zhaijineet/KubeJS-Curios/issues/new)。

---

[上一页：进阶：头饰和背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-1.21.1-Rendering) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Home)

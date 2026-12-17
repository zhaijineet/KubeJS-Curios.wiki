[Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index) · [English](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Troubleshooting-EN)

# 补全与排错

## 槽位补全

原版ProbeJS和ProbeJS Legacy都能导出类型声明。KubeJSCurios在Forge 1.20.1上通过Legacy提供额外的`@CurioSlots`槽位片段。

| 已安装的模组 | 手动导出 | 填写槽位名 |
| --- | --- | --- |
| 原版ProbeJS `6.0.0`、`7.0.0` | 在世界中执行`/probejs dump` | 直接填写`.slots("crystal")` |
| ProbeJS Legacy `6.3.0` | 执行`/probejs`打开**ProbeJS Dump**界面，点击**Start Dump** | 直接填写或使用`@CurioSlots` |

原版ProbeJS `7.0.0`启用后，进入世界时如果检测到注册表发生变化，会自动导出。已有的类型声明和槽位列表仍是最新时，无需重复导出。

### Legacy槽位补全

例如，新增`crystal`槽位后，`/reload`让Curios加载新定义。如果VS Code的候选列表中还没有`crystal`，通过`/probejs`打开界面并点击**Start Dump**即可更新片段。

VS Code以包含`kubejs`目录的游戏实例文件夹为工作区。在`.slots(`后展开`@CurioSlots`并选中`crystal`，结果为`.slots("crystal")`，引号由片段提供。

候选项按名称排列，包含导出时Curios已注册的所有槽位，包括未分配给玩家的槽位。没有已注册的槽位时，KubeJSCurios不会生成该片段。链式方法补全由类型声明提供。

## 诊断日志

`kubejs/server_scripts/check_crystal.js`

```js
PlayerEvents.loggedIn(event => {
  let a = event.player.curios()
  let stack = Item.of('minecraft:amethyst_shard')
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

使用[紫水晶饰品](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start)的完整配置时，登录日志显示`crystal`已注册、已分配，格数为2，紫水晶的候选槽位包含`crystal`。佩戴和取下时，`change`分别记录旧物品和新物品。

## 常见现象

| 现象 | 相关设置 |
| --- | --- |
| 数据事件中没有槽位方法 | 此版本的槽位事件为`ServerEvents.highPriorityData(…)`。物品标签在`ServerEvents.tags('item', …)`中生成 |
| 补全中有槽位，背包中没有 | `.player().slots(...)`负责分配，`useNativeGui(false)`会隐藏原生界面中的槽位 |
| 数量没有减少 | `SET`取较大的容量。装备或永久奖励也会增加容量 |
| 物品无法拖入 | `addCurioTag`接收`ring`，原生`event.add`接收`curios:ring`。校验器和装备判定也会限制佩戴 |
| 拖放正常，右键无效 | `canEquipFromUse`控制右键佩戴。对方块使用灯笼时，放置操作可能先触发 |
| 物品能戴，属性不变 | 启动脚本在重启后生效。外观格只负责显示，后续`setCurioCapability`会替换先前的能力 |
| 多件装备的加成互相影响 | 共享修饰符标识会影响叠加和移除，详见[属性与槽位修饰符](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes) |
| 同一次操作触发多条日志 | 判定回调可以执行多次，`change`记录实际变化 |
| 无法取下 | `canUnequip`和`CuriosJSEvents.unequip`都能拒绝取下。移除限制后重新加载相应脚本可恢复操作 |
| 死亡后物品消失 | `always_keep`指定保留。取消物品实体生成与保留物品是两个独立操作 |
| 专用服务端报客户端类错误 | `Client`和渲染类只在`client_scripts`中可用 |
| 其他玩家看不到外观 | 每台客户端都需要渲染脚本和资源。显隐开关和外观格也会影响显示 |
| `belt`枚举错误 | 物品渲染器接收`'fixed'`等显示变换，方块渲染示例见[腰间灯笼](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Lanterns) |
| 潜行时偏移过大 | 模型部位已包含潜行姿势，再次补偿会叠加偏移 |

`logs/kubejs/`记录各阶段脚本错误，`logs/latest.log`包含模组加载信息。[问题报告](https://github.com/zhaijineet/KubeJS-Curios/issues/new)中的版本号、脚本目录、最小示例和首条异常有助于定位问题。

---

← [头饰与背饰](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Rendering) · [目录](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index)

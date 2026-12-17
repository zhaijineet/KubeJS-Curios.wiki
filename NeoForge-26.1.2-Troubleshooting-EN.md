[NeoForge 26.1.2](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Troubleshooting)

# Completions and Troubleshooting

## ProbeJS and slot names

ProbeJS has no release for 26.1.2 yet. The `@CurioSlots` snippet is disabled. Slot names work directly in `.slots("crystal")`. In a server script, `CuriosSlotTypes.getSlotTypes(false).keySet()` lists the registered slot names as described in [KubeJSCuriosHelper and CuriosApi](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Helper-EN).

**TODO** When ProbeJS supports 26.1.2, verify snippet registration, the export command and editor completion, then update this section.

## Diagnostic logs

`kubejs/server_scripts/check_crystal.js`

```js
PlayerEvents.loggedIn(event => {
  let a = event.player.curios()
  let stack = Item.of('minecraft:amethyst_shard')
  console.info('Slot registered = ' + a.findRegisteredSlotType('crystal').isPresent())
  console.info('Assigned to player = ' + a.getEntitySlotTypes().containsKey('crystal'))
  console.info('Slot count = ' + a.getSlotCount('crystal'))
  console.info('Candidate slots = ' + a.getSlotTypesForStack(stack).keySet())
  console.info('Has curio capability = ' + a.findCapability(stack).isPresent())
})
CuriosJSEvents.change(event => {
  if (event.slotType === 'crystal') {
    console.info('crystal/' + event.index + ': ' + event.oldStack.id + ' -> ' + event.newStack.id)
  }
})
```

With the complete configuration from [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Start-EN), the login log shows `crystal` as registered and assigned, with a capacity of two. The shard's candidate slots include `crystal`. Equipping or removing a shard logs both the incoming and outgoing stacks through `change`.

## Common symptoms

| Symptom | Relevant behavior |
| --- | --- |
| Slot methods are missing | The slot event for this version is `ServerEvents.generateData('after_mods', …)`. Item tags use `ServerEvents.tags('item', …)` |
| A registered slot is missing from the inventory | `.player().slots(...)` assigns the slot. `useNativeGui(false)` hides it from the Curios screen |
| Slot count stays high | `SET` keeps the larger capacity. Equipment and permanent rewards can add more positions |
| A slot rejects the item | `addCurioTag` takes `ring`, while `event.add` takes `curios:ring`. Validators and equipment checks can also restrict placement |
| Dragging works but right-clicking fails | `canEquipFromUse` controls equipping on use. Clicking a block with a lantern may place it first |
| An equipped item gives no bonus | Startup scripts reload on restart. Cosmetic slots only affect appearance. A later `setCurioCapability` replaces earlier behavior |
| Equipping or removing one item affects another | Shared modifier IDs can affect stacking and removal, as shown in [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Attributes-EN) |
| A single action produces multiple log entries | Checks can run several times. `change` records actual changes |
| An item cannot be removed | Both `canUnequip` and `CuriosJSEvents.canUnequip` can deny removal. Lifting the restriction takes effect when the relevant scripts reload |
| An item disappears on death | `always_keep` retains the item. Canceling the spawn of an item entity is a separate operation |
| A dedicated server fails to load a client class | Client renderers and `Client` belong in `client_scripts` |
| Other players cannot see an accessory | Each client needs the renderer and its resources. Visibility toggles and cosmetic slots also affect the result |
| Invalid `belt` enum value | The item renderer expects a display context such as `'fixed'`. [Belt Lanterns](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Lanterns-EN) uses the block renderer |
| An accessory moves too far while sneaking | Model parts already include the sneaking pose. Additional transforms can apply the offset twice |

`logs/kubejs/` records script errors by phase. `logs/latest.log` includes mod loading details. A useful [issue report](https://github.com/zhaijineet/KubeJS-Curios/issues/new) includes version numbers, the script directory, a minimal example and the first error.

---

← [Head and Back Accessories](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Rendering-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/NeoForge-26.1.2-Index-EN)

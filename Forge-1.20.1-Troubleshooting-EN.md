[Forge 1.20.1](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index-EN) · [简体中文](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Troubleshooting)

# Completions and Troubleshooting

## Slot completion

Both the original ProbeJS and ProbeJS Legacy export type declarations. On Forge 1.20.1, KubeJSCurios also provides the `@CurioSlots` snippet through Legacy.

| Installed mod | Manual export | Slot names |
| --- | --- | --- |
| Original ProbeJS `6.0.0` or `7.0.0` | Run `/probejs dump` in a world | Enter `.slots("crystal")` directly |
| ProbeJS Legacy `6.3.0` | Run `/probejs` to open **ProbeJS Dump**, then click **Start Dump** | Enter the name directly or use `@CurioSlots` |

When enabled, the original ProbeJS `7.0.0` automatically exports on joining a world if it detects registry changes. An existing export is sufficient while the declarations and slot list are up to date.

### Slot completion with Legacy

For example, after adding a `crystal` slot, `/reload` loads its definition into Curios. If `crystal` is still missing from VS Code suggestions, opening `/probejs` and clicking **Start Dump** refreshes the snippet.

The VS Code workspace is the game instance folder containing `kubejs`. Expanding `@CurioSlots` after `.slots(` and selecting `crystal` produces `.slots("crystal")`, including the quotes.

The list contains all slots registered with Curios at export time, sorted by name, including slots the player does not have. KubeJSCurios skips the snippet when the registry is empty. Method completion uses the type declarations independently.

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

With the complete configuration from [An Amethyst Curio](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Start-EN), the login log shows `crystal` as registered and assigned, with a capacity of two. The shard's candidate slots include `crystal`. Equipping or removing a shard logs both the incoming and outgoing stacks through `change`.

## Common symptoms

| Symptom | Relevant behavior |
| --- | --- |
| Slot methods are missing | The slot event for this version is `ServerEvents.highPriorityData(…)`. Item tags use `ServerEvents.tags('item', …)` |
| A slot appears in completions but is missing from the inventory | `.player().slots(...)` assigns the slot. `useNativeGui(false)` hides it from the Curios screen |
| Slot count stays high | `SET` keeps the larger capacity. Equipment and permanent rewards can add more positions |
| A slot rejects the item | `addCurioTag` takes `ring`, while `event.add` takes `curios:ring`. Validators and equipment checks can also restrict placement |
| Dragging works but right-clicking fails | `canEquipFromUse` controls equipping on use. Clicking a block with a lantern may place it first |
| An equipped item gives no bonus | Startup scripts reload on restart. Cosmetic slots only affect appearance. A later `setCurioCapability` replaces earlier behavior |
| Equipping or removing one item affects another | Shared modifier IDs can affect stacking and removal, as shown in [Attribute and Slot Modifiers](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Attributes-EN) |
| A single action produces multiple log entries | Checks can run several times. `change` records actual changes |
| An item cannot be removed | Both `canUnequip` and `CuriosJSEvents.unequip` can deny removal. Lifting the restriction takes effect when the relevant scripts reload |
| An item disappears on death | `always_keep` retains the item. Canceling the spawn of an item entity is a separate operation |
| A dedicated server fails to load a client class | Client renderers and `Client` belong in `client_scripts` |
| Other players cannot see an accessory | Each client needs the renderer and its resources. Visibility toggles and cosmetic slots also affect the result |
| Invalid `belt` enum value | The item renderer expects a display context such as `'fixed'`. [Belt Lanterns](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Lanterns-EN) uses the block renderer |
| An accessory moves too far while sneaking | Model parts already include the sneaking pose. Additional transforms can apply the offset twice |

`logs/kubejs/` records script errors by phase. `logs/latest.log` includes mod loading details. A useful [issue report](https://github.com/zhaijineet/KubeJS-Curios/issues/new) includes version numbers, the script directory, a minimal example and the first error.

---

← [Head and Back Accessories](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Rendering-EN) · [Contents](https://github.com/zhaijineet/KubeJS-Curios/wiki/Forge-1.20.1-Index-EN)

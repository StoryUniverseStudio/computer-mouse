# Computer mouse: notes for AI agents

One adjustable computer mouse for Blender, with two buttons and a wheel. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Computer mouse.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Computer mouse.blend", link=False) as (src, dst):
    dst.objects = ["Computer mouse"]
mouse = dst.objects[0]
bpy.context.scene.collection.objects.link(mouse)

modifier = mouse.modifiers["Computer mouse"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Length"]).value = 0.1
mouse.update_tag()
```

## What to rely on

- **Origin:** under the middle. The buttons and the cable are towards -Y.
- **Material slots:** `Top`, `Base`, `Wheel`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The cable is separate.** [Computer cable](https://github.com/StoryUniverseStudio/computer-cable) fits.
- **The underside** only has its pads, with no ball or light.

## Change it

The script is `computer-mouse/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from the front, the side and above, at all three detail levels.

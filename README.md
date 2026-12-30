# Computer mouse

One adjustable computer mouse for Blender, with two buttons and a wheel.

![A black, a white and a small silver mouse](images/preview.jpg)

- **Smooth, rounded shape** with real gaps between the buttons
- **Real wheel** in its slot
- **Any size,** down to a small one for a laptop
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Computer mouse.blend`, or append the **Computer mouse** object to your scene. Select it and change the settings in its **Computer mouse** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: All three go with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It lies on the table, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | The length |
| Width | Side to side |
| Height | The height |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Top, Base, Wheel | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Mouse | 62 mm × 126 mm × 38 mm | Full size |
| Mouse small | 52 mm × 103 mm × 32 mm | For a laptop |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

It's a common kind from the 2000s. The sizes are estimates. It isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version

---
layout: default
title: BlendBoss Documentation
---

[Home](./) · [API reference](api.html) · Support: [Discord](https://discord.gg/VNmNpzVAEB)

Version 1.0.1 · Unreal Engine 5.6, 5.7 and 5.8 · Windows (Win64)

---

Soft, seamless transitions where meshes intersect: rocks in terrain, cliff pieces into each other, boulders and debris
into the ground.

**No setup required. No asset modification.**

## Quick start
1. Install BlendBoss from Fab, or copy the `BlendBoss` folder into your project's `Plugins` folder. Enable it and restart the editor.
2. That's it. Rocks, cliffs and other natural shapes blend where they touch each other or the landscape, in the editor
   viewport, in PIE and in the game. Walls, crates and other built shapes usually keep their edges.

## Which meshes blend
Project Settings > Plugins > BlendBoss > **Which Meshes Blend**, also in the BlendBoss toolbar menu:

| Mode | What blends |
|---|---|
| Automatic (default) | BlendBoss guesses from the mesh's name, then its folder, then its shape: rough, uneven surfaces blend; flat, sharp or smoothly rounded ones do not. By shape alone, meshes under 50 cm (unscaled) do not blend either |
| Only What I Pick | Only what you picked or tagged |
| Everything | Every mesh that touches another one |

You never have to, but you can choose for yourself. Your choice counts in every mode:
- **Right-click a static mesh or a folder** in the Content Browser, or an object in the level, and open **BlendBoss**: Always
  Blend, Never Blend, and a blend width. It counts for every copy of the mesh in every level. A choice for a mesh beats one
  for its folder. It is kept in your project settings; the asset and the level are not changed.
- **For a single object**, give the actor or component the tag `Blend` or `NoBlend`.

Both sides must blend: a rock that leans against a wall that does not blend keeps its edge there. The landscape always
counts as blending. `BlendBoss.ListMeshes` in the console writes to the log which meshes of the level blend, and why. It
looks at meshes only, not at tags, movable or very small objects, or excluded classes.

## How it works
- BlendBoss finds the blending meshes that touch each other or the landscape and gives each a custom stencil value, so the
  renderer can tell them apart. Touching neighbours get different values.
- These values are set at runtime and are **never saved**. Before a level or actor is saved, the original values are put
  back; BlendBoss applies its own again right after.
- A mesh with Nanite displacement gets its value through a hidden copy without the displacement, because that is much cheaper to
  draw. The copy exists at runtime only and is never saved; your mesh and its material stay as they are.
- A render pass finds the seams between objects and mirrors the other object's surface (base colour, normal,
  roughness, metallic, emissive) across them **before lighting**, so the blended band is lit like the rest of the
  surface. The smaller object blends into the larger one; the landscape is always the base.
- A second, wide layer spreads the average colour and roughness of each surface well past the seam: soil on the foot of a
  rock, a little rock colour on the ground. Its width follows the size of the object, it starts in cracks, and the surface
  keeps its own detail.
- Where that is not possible (see Render paths), BlendBoss blends the lit image instead, before depth of field and
  before the temporal upscaler.

## Settings
Project Settings > Plugins > BlendBoss. The defaults work for most projects.

| Setting | Default | What it does |
|---|---|---|
| Enabled | on | Master switch |
| Editor Preview | on | Blend in editor viewports too |
| Quality | Auto | Auto follows the post-process scalability level: Low/Medium use Low, High/Epic use Medium, Cinematic uses High |
| Raise Custom Depth Setting | on | Sets `r.CustomDepth` to 3 (with stencil) for the session if your project has it lower |
| Stencil Base | 222 | BlendBoss uses this value and the next 32 (222-254). Move it if your project uses those values |
| Blend Width Tiny/Small/Medium/Large | 6/15/30/60 cm | Blend width per object size |
| Size Limit Tiny/Small/Medium | 50/150/500 cm | Bounds radius limits between the size classes |
| Min Blend Pixels | 2 | Smallest blend on screen |
| Edge Noise | 0.6 | How ragged the blend edge is, and how patchy the wide layer (0 = smooth) |
| Detail Blend | 0.5 | Before-lighting path only: how much cracks and ridges of the surface shape the blend edge (0 = smooth fade) |
| Strength | 1 | Overall blend strength |
| Shading Match | 0.5 | Lit-image path only: how much the blended colour keeps the brightness of the surface it lands on |
| Spread | Medium | Before-lighting path only: the wide layer of soil and rock colour around a seam. Off, Subtle, Medium or Strong |
| Bleed | 0 | Mesh against mesh: how much the larger object also takes from the smaller one. The landscape only changes through Spread |
| Fade Start/End Distance | 60 m / 200 m | Blend fades out with distance |
| Which Meshes Blend | Automatic | See above |
| Your Picks | none | Meshes and folders you chose for. The right-click menu fills this list |
| Include Tag | `Blend` | Actors or components with this tag blend, whatever is chosen for their mesh. Movable, very small and excluded objects still do not |
| Touch Margin | 10 cm | Objects this close count as touching |
| Min Object Radius | 5 cm | Smaller objects are ignored |
| Include Landscape | on | Landscape is the base surface |
| Include Movable | off | Also blend Movable static meshes |
| Exclude Tag | `NoBlend` | Actors or components with this tag are left alone. Beats everything else |
| Excluded Actor Classes | foliage | Classes left alone |
| Extra Blend Words / Extra Leave Words | none | More words the Automatic mode looks for in mesh and folder names. They beat the built-in ones (rock, cliff, wall, crate and so on) |
| Refresh Delay | 0.2 s | Wait after a level change before updating, so a burst of edits costs one update |

| Console variable | Values |
|---|---|
| `r.BlendBoss.Enable` | 0 off, 1 on |
| `r.BlendBoss.Quality` | -1 project setting, 0 off, 1 Low, 2 Medium, 3 High |
| `r.BlendBoss.BeforeLighting` | 1 blend surfaces before lighting where possible, 0 always blend the lit image |
| `r.BlendBoss.Spread` | -1 project setting, 0 off, 1 Subtle, 2 Medium, 3 Strong |
| `r.BlendBoss.StandIns` | 1 mark meshes with Nanite displacement through a plain hidden copy, 0 mark the mesh itself: exact, much slower. Switch blending off and on after a change |
| `r.BlendBoss.Debug` | 0 off, 1 object ids, 2 seam tiles, 3 blend weight, 4 distance to seam |

The editor's play toolbar has a **BlendBoss** menu with the on/off switch, the strength (Spread), the mode, quality and debug
views. Strength and mode are saved in the project settings; the rest lasts until you close the editor.

## Render paths
Blending before lighting needs a GBuffer and custom depth drawn before the base pass. BlendBoss blends the lit image
instead when:
- the project uses forward shading;
- Substrate uses its adaptive GBuffer format, as the automotive and architecture templates do (the blendable format, the
  default for new game projects since 5.7, is fine);
- custom depth is drawn after the base pass: `r.CustomDepth.Order` is 1, or it is 2 (the default) and DBuffer decals are
  off. Setting `r.CustomDepth.Order` to 0 gives you the before-lighting path.

The log names the path in use, and the reason, in the `LogBlendBoss` category.

## Blueprint and C++
World subsystem `BlendBossWorldSubsystem`. You need none of it for normal use.

| Function | What it does |
|---|---|
| Set Blend Enabled / Is Blend Enabled | On or off for this world. Off restores every component |
| Request Refresh | Check the level again after the refresh delay |
| Refresh Now | Check the level at once, for example after spawning many meshes |
| Set Component Excluded | Keep one component out, or allow it again. Not saved; use the `NoBlend` tag for a lasting choice |
| Get Component Stencil Value | The value a component got, or -1 |
| Get Flagged Component Count | How many components are blended |
| Get Colour Conflict Count | Touching pairs of the same size class that share a value, so their seam does not blend |

## Cost
Measured on an RTX 4060 Ti in Unreal Engine 5.8 with the settings of a new project (Nanite, Lumen, virtual shadow maps,
Substrate), Spread on Medium, three views filled with rocks and cliffs, TSR at its default. GPU time, lowest and highest view:

| | 2560x1440 | 3840x2160 |
|---|---|---|
| Low | 0.50 to 0.66 ms | 0.64 to 0.83 ms |
| Medium | 0.56 to 0.75 ms | 0.73 to 1.00 ms |
| High | 0.69 to 0.96 ms | 0.97 to 1.39 ms |
| Custom depth for the blended meshes, on top | 0.33 to 0.39 ms | 0.40 to 0.49 ms |

**Nanite displacement (tessellation).** Drawing displaced meshes into custom depth a second time is expensive, so BlendBoss draws a
plain hidden copy there instead. A heavy test scene, a displaced Nanite landscape of 12 cm with 400 displaced rocks, Medium
quality, everything BlendBoss adds, custom depth included:

| | near view | far view |
|---|---|---|
| 2560x1440 | 1.4 ms | 1.6 ms |
| 3840x2160 | 1.8 ms | |

Without these copies (version 1.0.0, or `r.BlendBoss.StandIns 0`) the same views cost 7.7 and 6.9 ms at 2560x1440. The copies
are not drawn in scene captures.

**Tessellated landscape and still 7 ms or more?** Check whether the landscape material uses World Position Offset or Pixel Depth
Offset. If it does, BlendBoss cannot use its cheap copy and draws the ground in full. The landscape weather function of Ultra Dynamic Sky
(`Dynamic_Landscape_Weather_Effects_V2`) adds both unless its input "For Nanite Tessellation" is True. With that input on, it gives
footprints and the height of snow and dust only as Displacement: connect that output to your material, or they may be missing.

In a test level of our own game, with a tessellated Nanite landscape and selected cliffs set to blend (Only What I Pick), this took the GPU
passes of blending, custom depth included, from 7.5 to 13.0 ms down to 1.2 to 1.9 ms across eight views (Medium quality, RTX 4060 Ti,
1797x1085, play mode in the editor, one GPU profile per view). The eight still views looked the same; we did not compare footprints, and we did not measure
Automatic mode in that level.

Game thread, level with 4000 touching meshes that all appear in one frame: the work is spread over about 75 frames, usually at most
1.7 ms in one frame; in most runs a single frame took about 5 ms. One mesh added or removed in that level: 0.5 to 0.9 ms, after the
refresh delay.

## Your own custom stencil
- **If your project already uses stencil values from 222 to 254, move Stencil Base before you open your levels.** BlendBoss
  treats values in its range as its own and clears them, also when you save.
- BlendBoss only takes meshes with no custom depth setup of their own. A mesh with a write mask of its own, or a stencil value
  outside the range, is never touched and never blended, even while its custom depth is off.
- If your game highlights a mesh that BlendBoss already blends: when it sets its own stencil value, BlendBoss lets go of the
  mesh. To end the highlight, set the value back to 0 as well as switching custom depth off; then the mesh blends again.
- A mesh that BlendBoss blends already has custom depth on. A highlight that sets its value long before it switches custom
  depth on shows at once: set both together, or tag such meshes `NoBlend`.
- BlendBoss only writes values inside its range (default 222-254). Value 255 stays free.
- Meshes BlendBoss blends now render into custom depth. If one of your post-process effects treats *every* custom
  depth pixel as a mask (for example an outline on everything in custom depth), test for its stencil value instead, or
  move the effect's objects to values outside BlendBoss's range.

## Limits
- Nanite displacement: the seam is estimated from the plain copy. Close up, single darker pixels can stay along a seam, and they can
  flicker a little in motion. `r.BlendBoss.StandIns 0` is exact and much slower.
- An object that does not blend, but is closer to a displaced surface than the height of the displacement (at most 50 cm), for example a
  foot on the ground, can be taken for that surface. The same can happen at a plain mesh that shares its value with a displaced one.
- Movable meshes, and displaced materials that are masked, two-sided, move their vertices (World Position Offset) or use Pixel
  Depth Offset, get no plain copy and are still drawn in full into custom depth, at the cost of version 1.0.0. The same goes for a
  landscape with such a material; see [Cost](#cost).
- Screen space: the blend fades when something hides the other side of the seam, or at the screen edge.
- The lit-image path looks weaker, and a strong lighting difference across the seam can show.
- In a packaged game the Automatic mode reads a mesh's shape from its collision triangles. A mesh without them (for example
  with "Use Simple Collision As Complex") whose name and folder say nothing blends in the editor but not in the game. Choose
  Always Blend for it, or for its folder.
- The shape measured in a packaged game differs slightly from the editor, so a mesh near the limit can be decided differently.
  `BlendBoss.ListMeshes` shows the values; the limit is 0.25.
- Low-poly rocks measure less rough than scanned ones. Without a telling name or folder they may need Always Blend.
- A mesh that you rename or move loses the choice you made for it.
- Seams with unlit materials are not blended on the before-lighting path.
- Baked lighting is not blended, so an edge in a lightmap can stay visible at the seam.
- Translucent surfaces are not blended.
- The wide layer sees only what is on screen: when something passes in front of a seam, the colour above it can recede.
- The wide layer is off in orthographic views, and seams of meshes with Nanite displacement are less exact there.
- Real shadows under overhanging rocks stay dark; BlendBoss does not change lighting.
- Instances inside one instanced static mesh (ISM/HISM, PCG output) share one value: they blend with other objects,
  not with each other.
- Skeletal meshes and particles are not blended.
- At most 8 objects of the same size class that all touch each other get different values. In denser piles some seams do
  not blend; Get Colour Conflict Count tells you how many.
- TSR and TAA are tested. DLSS and FSR are not tested.
- Platform: Windows (Win64). Unreal Engine 5.6, 5.7 and 5.8.

## Support
Discord: https://discord.gg/VNmNpzVAEB

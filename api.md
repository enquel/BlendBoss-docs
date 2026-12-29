---
layout: default
title: BlendBoss API reference
---

[Home](./) · [API reference](api.html) · Support: [Discord](https://discord.gg/VNmNpzVAEB)

---
Normal use needs none of these calls. They are for games that switch the effect or change many meshes at runtime.

## UBlendBossWorldSubsystem

World subsystem, one per world. In Blueprint: **Get BlendBossWorldSubsystem**. In C++: `World->GetSubsystem<UBlendBossWorldSubsystem>()`, header `BlendBossWorldSubsystem.h`, module `BlendBoss`.

| Function | What it does |
|---|---|
| `void SetBlendEnabled(bool bInEnabled)` | Turns blending on or off for this world. Off restores every component BlendBoss changed |
| `bool IsBlendEnabled() const` | Whether blending is on for this world |
| `void RequestRefresh()` | Checks the level again after the Refresh Delay. Cheap to call often |
| `void RefreshNow()` | Checks the level at once, for example after spawning many meshes |
| `void SetComponentExcluded(UPrimitiveComponent* Component, bool bExcluded)` | Keeps one component out, or allows it again. Not saved; use the `NoBlend` tag for a lasting choice |
| `int32 GetComponentStencilValue(const UPrimitiveComponent* Component) const` | The stencil value a component got, or -1 if it is not blended |
| `int32 GetFlaggedComponentCount() const` | How many components are blended |
| `int32 GetColourConflictCount() const` | Touching pairs of the same size that had to share a value, so their seam does not blend |

## UBlendBossSettings

Project settings, read-only access through `UBlendBossSettings::Get()`, header `BlendBossSettings.h`. Every property is listed under [Settings](./#settings).

| Function | What it does |
|---|---|
| `float GetBlendWidth(int32 SizeClass) const` | Width in cm of the strip for a size: 0 Tiny, 1 Small, 2 Medium, 3 Large |
| `int32 GetSizeClass(float BoundsRadius) const` | Size of an object from its bounds radius |
| `FFloatInterval GetSizeClassLimits(int32 SizeClass) const` | Smallest and largest bounds radius of a size |

Enums: `EBlendBossQuality` (Auto, Low, Medium, High), `EBlendBossSpread` (Off, Subtle, Medium, Strong), `EBlendBossSelection` (Automatic, Picked, Everything), `EBlendBossPick` (None, Always, Never) and `EBlendBossWidth` (FromSize, Tiny, Small, Medium, Large).

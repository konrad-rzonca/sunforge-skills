---
name: sun-forge
description: Bakes 3D models into lit 2D sprite prefabs and lights 2D scenes in a Unity project that has Sun Forge or Sun Forge 2D Lighting installed. Use it when a request names Sun Forge, a bake, a bake preset, an archetype, a baked prefab, a Lighting Setup, a lighting style, a Light Source or a cast shadow, when a baked sprite or a scene lit by Sun Forge looks wrong, and when moving a 3D game to 2D or a 2D game onto Sun Forge lighting.
metadata:
  version: "1.0.0"
---

# Sun Forge

Sun Forge bakes a 3D model or prefab into a 2D sprite prefab: a sprite sheet for each direction the model faces, animations, lighting textures, shadows, a collider and gameplay components. Sun Forge 2D Lighting lights 2D sprites, baked or drawn by hand: a sun, a sky and weather, Light Sources, cast shadows and lighting styles. Both are Unity packages.

## The Packages

`com.konradrzonca.sunforge.core` is Sun Forge, and `com.konradrzonca.sunforge.lighting` is Sun Forge 2D Lighting. `Packages/manifest.json` or `Packages/packages-lock.json` lists what the project has. A package's folder is `Packages/<id>`, or the folder under `Library/PackageCache` whose name starts with the id.

- With neither installed, this skill has nothing to work with. Tell the user that it needs the Sun Forge packages, which are sold on the Unity Asset Store.
- A project with the lighting alone has no bake. `references/baking.md` and `references/moving-3d-to-2d.md` do not apply there, nor do the pages of Sun Forge itself.
- When `version` in Sun Forge's `package.json`, or the lighting's where it is alone, differs from `metadata.version` above, this skill is a copy from another release. Tell the user once to update the skill the way they installed it, such as from Sun Forge's Agent Skills sample. Where the skill and an installed page disagree, the page is right.

## Where The Facts Are

The packages document themselves, and this skill does not repeat them. Read the smallest source that answers the question:

| To learn | Read |
| --- | --- |
| What the project must have, and a first bake or a first lit scene | `README.md` in each package's folder |
| How a feature behaves, what a bake writes, and code for scripts | The pages in each package's `Documentation~` folder. Its `index.md` lists them |
| What one setting does | Its tooltip, the text in the attribute above the field in the package's C# source. Search the source for the label's words |
| What a public type or member does, and how it fails | Its XML doc comment in the source |
| The order of a task, and what goes wrong when an agent does it | The references below |

A reference names a section of a page by the page's file name and the section's heading.

## Working In The Project

You change the project, and ask it what is wrong, by running editor C# that calls the packages' public API, as the user's own editor script would. `references/running-editor-code.md` says how to get code to run in the editor and what a bake needs from it. Read it before the first run.

- **Change assets through the API.** An open editor holds its own copy of each scene, prefab, material and other asset it has loaded, and can save that copy over a file edited as text.
- **Call public members only.** Most public types' names start with SunForge. They are in `KonradRzonca.SunForge` (what a scene or a player uses, such as a component, a baked asset or a lighting style), `KonradRzonca.SunForge.Gameplay` (the gameplay components) and `KonradRzonca.SunForge.Editor` (what only the editor has, such as a bake preset, an archetype and the calls that bake or set up a scene). An internal member reached by reflection, or a field set by its serialized name, breaks in an update with no error.
- **Two assets are shared.** An archetype holds the settings of every bake that uses it, and a lighting style the look of every scene that uses it. A request about one model or one scene is met where it reaches only that, which `references/baking.md` and `references/styles.md` say how to do. Otherwise say what else the change reaches before you make it.
- **Sun Forge says what is wrong.** A bake's check, a bake's result and a scene's check return findings. Show the user a finding as it is worded. Its text follows the editor's language, so log or show it, and never match it against text in your code.
- **A request changes what it names.** Leave every setting the request does not name as the user has it, however unusual it looks. They may have set it on purpose.

## Steps That Need The User

These have no public call. Do the rest of the request first, then tell the user what to select and what to click:

| Step | The click |
| --- | --- |
| A finding the fix-all call leaves | **Fix** beside the finding in the Lighting Setup's Inspector, where it has one (`references/scene-lighting.md`) |
| A bake whose output folder holds another bake's files | **Replace them** on the Bake Window's **Bake** tab, once the user has read the finding |
| A sprite's own glow, metal and rounded edges | **Write Textures** on the sprite's Lighting Style Renderer (`Lighting.md`, Sprite Textures) |
| Trimmed frames of one sheet that each stand on their own feet | **Each frame to its own feet** under the sheet's pivots, in the window that **Change Setup** on a frame's Lighting Style Renderer opens |
| A baked prefab's hitbox, collider, health bar, VFX box, overhead anchor or glow point put back where its bake placed it | **Reset** under it in **Anchors** on the Baked Prefab's Inspector (`Output-Reference.md`, Adjusting A Prefab) |
| A new, copied, renamed or removed archetype | The Bake Window's **Archetypes** tab, which keeps the archetype's name, its output folder and the bakes that use it in step |
| **Sun Forge Folder**, where presets and bakes are saved, and **Per-Pixel Prop Sorting** | **Project Settings > Sun Forge** |
| Judging a look | The user looks at the Bake Window's preview or the Game view. You see neither unless a tool of yours takes a screenshot. Say what you set, and ask the user to look |

## Where A Request Starts

| The user wants to | Start at |
| --- | --- |
| Bake a model or prefab, change a bake, bake again, or place a baked prefab | `references/baking.md` |
| Light a scene, add or change lights and shadows, or lower what the lighting costs | `references/scene-lighting.md` |
| Change how a lighting style looks | `references/styles.md` |
| Light sprites they drew, or give them normal, mask or emission textures | `references/drawn-sprites.md` |
| Know why a bake fails, or why a sprite or a scene looks wrong | `references/troubleshooting.md` |
| Move a 3D game, a level or a set of models to 2D | `references/moving-3d-to-2d.md` |
| Move a 2D game that has its own scenes and lights onto Sun Forge 2D Lighting | `references/moving-2d-onto-lighting.md`. One scene or a few sprites need only the scene lighting and drawn sprites references |
| Write gameplay code, an adapter or a bake extension | `Scripting.md` in Sun Forge's `Documentation~` |
| Write a shader that the lighting lights | `Custom-Shaders.md` in the lighting's `Documentation~` |

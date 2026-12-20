# Scene Lighting

One **Lighting Setup** lights a scene. It is a component on a GameObject in the scene: it names a lighting style, and it holds the scene's own sun, sky and weather. A Light Source adds a lamp or a fire, a Cast Shadow Field draws the shadows sprites cast, and a Canopy Shade shades what stands under trees. A component's class is its Inspector name with SunForge in front, and its properties have XML docs.

What the project and the camera must have is in Requirements in the lighting's `README.md`.

## Setting A Scene Up

The script is in `Lighting.md`, Setting Up From A Script. `SunForgeSceneLighting.SetUp` gives the open scene a Lighting Setup in a style, `SunForgeSceneLighting.Check` does what **Check Setup** does, and `SunForgeSceneLighting.FixAll` applies what **Fix All** applies, except a fix that opens a window. `SunForgeSceneLighting.SetUpSprites` sets up sprites the user drew (`drawn-sprites.md`).

- **The style** is the one the user named, or else Regular's Outdoor, as the README's first steps use. Say which you used.
- **A scene that has a Lighting Setup keeps it**, and the set-up call changes its style. A check or a repair of such a scene leaves that call out.
- **The checks read the scene's camera**, so a new scene needs one before the calls.
- **The fix-all call comes after the sprites.** It adds what the scene's sprites need, such as a Cast Shadow Field for a sprite that casts a shadow, so the baked prefabs are placed and the drawn sprites set up before it runs, and it runs again after a later change. The page's script lights an empty scene, which is why it calls set-up and fix-all together.
- **The fix-all call returns the findings it left.** Each one changes a choice of the user's, has no fix and says what to do by hand, or is fixed by setting the sprites up. Show it as it is worded and leave it. The page's script covers the one about sorting under the Universal Renderer. What it fixed, such as the Light Source it gave a Light 2D, is each finding the check returned before it and not after.

## Sun, Sky And Weather

`SunForgeLightingSetup.Values` holds them for this scene: the sun's direction, elevation, color and warmth, the sky, the clouds and the mist. Each is a public field of `SunForgeLightingValues` with a tooltip. To change one, record the Lighting Setup with `Undo.RecordObject`, set the field, and call `SunForgeLightingSetup.Publish` so the scene draws it. When `SunForgeLightingSetup.SunFromDirectionalLight` names a light, that light is the sun: change the light, because the sun's values here are not read.

`SunForgeLightingSetup.TimeOfDay` sets the scene's hour, and each value follows the style at that hour (`Lighting.md`, Time Of Day). A value set here apart from the style's value at that hour keeps it at every hour, and a value that follows the style keeps following when a write gives it the style's own value at that hour. Call `SunForgeLightingSetup.KeepValue` after such a write to keep it. For a change at some hours only, such as a warmer dusk, change the style's hours (`styles.md`).

For a brighter or darker scene at every hour, set `SunForgeLightingSetup.SunAndMoonBrightness`, which scales the sun and the moon, and `SunForgeLightingSetup.SkyBrightness`, which scales the sky. They are not values, so the values go on following the style.

A value set here changes this scene only. A style's default values, its look and its post-processing are shared by every scene on the style (`styles.md`).

## Lights

The steps to add and shape a light are in `Lighting.md`, Light Source. Each property of `SunForgeLightSource` says what it does in its XML doc.

- **A new light.** The items under **GameObject > Sun Forge > Light Source** each add a light of one shape or with one starting look, such as **GameObject > Sun Forge > Light Source > Fire > Torch**. Each item's path is in a `MenuItem` attribute in the lighting's editor source. An item only adds an object, so a script can run one with `EditorApplication.ExecuteMenuItem` and read the new object from the selection. An object the user has, such as a lamp, takes a `SunForgeLightSource` component instead.
- **Where it is.** A Light Source lights the ground below it. `SunForgeLightSource.PlaceAt` puts it over a point on the ground at a height.
- **The user's Light 2D lights.** The fix-all call gives each one that targets every sorting layer a Light Source that it drives. A light that leaves a sorting layer out is a finding it leaves for the user. A Global Light 2D drives none: the Lighting Setup holds the sun and the sky.

## Shadows And Shade

- `SunForgeCastShadowField.Mode` sets what cast shadows fall on, and `SunForgeCastShadowField.PixelsPerUnit` how sharp they are. How they behave is in `Lighting.md`, Cast Shadows.
- Shade under trees is in `Lighting.md`, Canopy Shade. `SunForgeSceneLighting.DrawCanopyShadeMap` does what **Draw Map** does.

## What The Lighting Costs

Each costly setting, where it is set and what it cost when measured are in `Lighting.md`, Performance. Set the ones the user's goal needs and say which you changed. Where the user names **Fastest**, **Balanced** or **Full**, `SunForgeSceneLighting.ApplyPerformance` presses that button and returns the settings it changed.

## Other Views

- A side view, such as a platformer's: `Lighting.md`, Side Views.
- A Pixel Perfect Camera: `Lighting.md`, Pixel Perfect Camera.
- A 3D scene, or a camera tilted toward the ground, takes the Unity Lights material instead of a style (`Lighting.md`, Materials).

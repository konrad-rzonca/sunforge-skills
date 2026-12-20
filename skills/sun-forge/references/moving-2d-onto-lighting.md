# Moving A 2D Game Onto Sun Forge 2D Lighting

The move changes how the game's sprites are drawn and lit. It keeps the art, the scenes, the sorting and the code. The setup saves sprites and prefabs across the project, and Undo cannot take that back. Some steps need the user's click. Tell the user both, and have them commit or back up the project before the first scene is set up.

## 1. Survey

What the project holds, written down for the user:

- **The renderer.** The lighting needs URP, with the 2D Renderer or the Universal Renderer, and the rest of Requirements in the lighting's `README.md`.
- **The camera.** A style's materials are for a camera that faces the sprites straight on. A perspective or a tilted camera limits what shows, as the same Requirements say.
- **The view of the art:** top-down, isometric or from the side. A side view is set up differently (`Lighting.md`, Side Views).
- **The sprites:** how many, in which scenes and prefabs, which are ground, which stand up, and which already have normal maps or other secondary textures.
- **The materials and shaders:** sprites on Unity's own materials, and sprites on shaders of the user's own, which need a change to take the light (`Custom-Shaders.md`, Shader Graph).
- **The lights:** each Light 2D, its type and its Target Sorting Layers, and any global light.
- **Post-processing:** the Volumes the scenes have. A style brings a profile of its own (`Lighting.md`, Tuning A Style).

## 2. The Target

These choices are the user's. Where the user leaves one to you, say what you chose before the work that depends on it, so they can stop work built on a choice they would not make:

- **The style**, and its Outdoor or Indoor variant for each scene (`Lighting.md`, Materials).
- **Which scene moves first.** One scene taken to the end is the pattern for the others.
- **Whether sprites get textures** to catch light across their surface, and who makes them (`Lighting.md`, Sprite Textures).
- **What happens to the Light 2D lights:** each can drive a Light Source, so scripts and animations that change it keep working.

## 3. One Scene, End To End

1. **The scene's sprites, prefabs and Tilemaps**, set up in the order `drawn-sprites.md` gives, with the scene's objects as the targets, so the other scenes' sprites are not set up yet. A pivot move still corrects and saves the art placed in them. Each Tilemap and floor takes the Ground role first, so it draws the style's Ground material (`Lighting.md`, Materials).
2. **The lights.** What the fix-all call did with each Light 2D is under Lights in `scene-lighting.md`. Tell the user about each light it left, and set each new Light Source's height above the ground (`Lighting.md`, Use Your Light 2D Lights).
3. **Post-processing.** Which of the user's Volumes the style's profile now overrides, and which still apply (`Lighting.md`, Tuning A Style).
4. **The user looks** at the scene in Play, by day and at night if the game has both. This scene's sun, sky and weather are tuned on its Lighting Setup. The style itself changes only if they ask (`styles.md`).

## 4. The Other Scenes

Each takes the same steps with the choices made in the first one. A prefab that was set up once is set up in every scene that uses it.

## 5. What Is Left

A list for the user:

- Sprites on shaders of their own that do not light yet.
- Light 2D lights that were left as they were, and why.
- Sprites that would gain from textures of their own.
- What the lighting costs on the user's target device, with the settings that lower it (`Lighting.md`, Performance).
- Code that sets a Light 2D keeps working where a Light Source follows it. Code that sets a Global Light 2D has to set the Lighting Setup's values instead (Lights in `scene-lighting.md`).

## 6. Check

`SunForgeSceneLighting.Check` over each scene once more, and a last message with what moved, what is left, and what was decided.

# Moving A 3D Game To 2D

Sun Forge carries over how each model looks and moves: its shape from every direction, its animations, its materials, its glow and its particles. It does not carry over 3D scenes, 3D physics, 3D lights or the game's code, and no call converts a scene. The user should hear that before the work starts.

The target comes first because it is costly to change after many bakes, and one accepted model is the pattern for the rest.

## 1. Survey

What the project holds, written down for the user:

- **What can be baked:** each model or prefab, with its animations and where they are (the model's own clips, an Animator Controller, separate clip files) and its particle effects.
- **What kind each one is:** a character the player or the game moves, a prop, a tree, an effect, a piece of ground. The starter archetypes are named for these kinds.
- **The view:** from where the game's camera looks, and whether it turns.
- **What the bake cannot carry:** scripts that use 3D physics, navigation or the 3D camera, shaders of the user's own, and the lighting of each scene.
- **What the project lacks**, such as URP or the Linear color space, from Requirements in the `README.md` of Sun Forge. Moving a project to URP is Unity's own procedure, and the user decides when to do it.

## 2. The Target

These choices are the user's. Where the user leaves one to you, say what you chose before the work that depends on it, so they can stop work built on a choice they would not make:

- **The view:** top-down or tilted, isometric, or from the side. It is the archetype's **Elevation Angle**, which every bake's lighting also uses. An isometric scene is in `Output-Reference.md`, Isometric Scenes. A side view is in `Output-Reference.md`, Side-View Bakes.
- **How many directions** each kind faces, **how large** each model stands in the world, which is its bake's **Target World Height**, and **how sharp** its sprites are, the archetype's **Pixels Per Unit**.
- **The lighting style** of the scenes (`Lighting.md`, Materials).
- **How far the move goes:** the whole game, one level, or the art alone.

## 3. One Model, End To End

One model that matters, such as the player's character, goes through every step of `baking.md` before any batch: a preset, the check, the bake, the prefab in a new lit scene, and a camera. The user looks at it in Play, and the target changes if they ask.

- A new bake of a model with clips gets the animation entries its clips suggest. Show the user which entries it got, and set each entry's mode as they want it.
- The view, the directions and the sharpness are set on the archetype of each kind, once the user has agreed to them.

## 4. The Rest, In Batches

- One saved preset for each model, so the user can change it and bake again later.
- One kind at a time, with what baked, what was refused and each warning listed after each batch, in the tool's words.
- The 3D sources stay where they are. A bake reads them every time it runs.

## 5. The Scenes

A 2D scene is built again from the baked prefabs.

- How a position in the 3D world maps onto the 2D scene is agreed before anything is placed. A top-down or isometric 2D scene lies in the XY plane, and a lower **Position** Y draws in front.
- The scene is lit as `scene-lighting.md` says once its prefabs are placed. A 3D light becomes a Light Source that you place and tune by hand.
- Ground is baked as tiles with the Ground Tile archetype (`Output-Reference.md`, Ground Tiles On A Tilemap).

## 6. What Is Left For The User's Code

A list for the user. Their code changes only where they ask:

- **Movement and physics.** A baked prefab that moves has a 2D collider and a Rigidbody 2D. Under a Physics World, each prefab with a collider also has a `SunForgePhysicsBody` (`Scripting.md`, Physics World). Code that moves a Rigidbody, casts 3D rays or reads 3D colliders has to be written again for 2D. The components that move and animate a baked actor are in `Scripting.md`, Writing A Behavior.
- **Animation calls.** Code plays a baked actor's animations through `SunForgeActorAnimation`, whichever player the bake uses (`Scripting.md`, Writing A Behavior).
- **Reading a model's parts.** A point on the model that code needs, such as a muzzle or a hand, is a marker in the bake. Baked data has the hitbox and the anchors (`Scripting.md`, Reading Baked Data).
- **What goes on every prefab**, such as a layer, a tag or a script of the game's: an adapter adds it at each bake (`Scripting.md`, Adapters).
- **Shaders of the user's own.** What a bake reads from a material is in `Output-Reference.md`, Your Source's Materials.

## 7. Check

The checks of `troubleshooting.md` over each scene, and a last message with what moved, what is left, and what was decided.

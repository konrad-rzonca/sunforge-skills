# Baking

A bake turns one 3D model or prefab, its source, into a folder with a sprite prefab and its textures. Two assets hold a bake's settings:

- A **bake preset** holds what is this bake's own: the source, the Output Name, the model's height in the world (**Target World Height**), the animation entries, the markers and the textures. The Bake Window's **Bake** tab shows it. In code it is a `SunForgeBakePreset`.
- An **archetype** holds what every bake of one kind of object shares: the directions, the camera's angle, how sharp the sprites are (**Pixels Per Unit**), the shadows, the collider and the output folder. The **Archetypes** tab shows it. In code it is a `SunForgeBakeArchetype` in the project's `SunForgeBakeArchetypeLibrary`. A new library has a starter archetype for each kind of object, such as Character, Prop and Tree, and `SunForgeBakeArchetypeLibrary.Archetypes` lists the ones the project has.

The code for each step below is in `Scripting.md`, Baking From Code. That section also says what to reload and mark dirty when a script changes a saved preset or library.

## The Order

1. **A saved preset comes first.** `AssetDatabase.FindAssets("t:SunForgeBakePreset")` finds the saved ones. When one has the user's source, or its `SunForgeBakedPaths.PrefabPath` is the baked prefab the user named, change and bake that one.
2. **Otherwise make one** with `SunForgeBakePreset.CreateWithDefaults`, which sets a preset up as the Bake Window sets up a new bake. Use the archetype the user named, or the starter that matches the model, and say which you picked.
3. **Save a new preset** with `AssetDatabase.CreateAsset`, beside the project's archetype library, under a name no file there has, ending in `_BakeSettings.asset`: the call replaces a file already at its path. The Bake Window lists a saved preset, and the next bake of this model starts from it.
4. **Set what the user asked for** (Where A Setting Is, below).
5. **Check it** with `SunForgeBakeRunner.Validate`, and show the user each finding's `SunForgeBakeDiagnostic.Message`. A finding with `SunForgeBakeDiagnostic.Blocks` refuses the bake: fix what the request covers, and ask about the rest.
6. **Bake** with `SunForgeBakeRunner.Run`, which returns when the bake ends. Read `SunForgeBakeResult.Status`, and show the result's errors and warnings.
7. **Place the prefab**, when the user asked for it in a scene. `SunForgeBakedPaths.FromConfig` takes the request's `SunForgeBakeRequest.BuildConfig()` and returns the paths a bake writes, the prefab's in its `SunForgeBakedPaths.PrefabPath` property. A copy added with `PrefabUtility.InstantiatePrefab` follows later bakes.
8. **Light the scene last**, when the user asked for a lit scene: the calls of `scene-lighting.md` run once the prefab is in the scene. When the user asked for the bake alone, tell them that in a scene with no Lighting Setup a baked sprite draws under plain daylight and casts no shadow.

## Where A Setting Is

| In the Bake Window | In code |
| --- | --- |
| The **Bake** tab | A public field of `SunForgeBakePreset` |
| An entry of the **ANIMATION** section | An item of `SunForgeBakePreset.ClipSettings`, a `SunForgeBakeClipSettings` |
| The **Archetypes** tab | A public field of `SunForgeBakeArchetype`, most of them inside a group such as `SunForgeBakeArchetype.Camera`, `SunForgeBakeArchetype.Shadow` or `SunForgeBakeArchetype.Physics` |

Each field's tooltip, in the file named for its type under the package's `Editor` folder, says what the setting does and which values it takes. Search the tooltips for the label's words, or for what the user described.

## What Goes Wrong

- **One bake's directions.** The count of directions is the archetype's. To change it for one bake, set `SunForgeBakePreset.RestPoseDirections`, and call `SunForgeBakeClipSettings.WithDirections` on each animation entry. For a setting with no such override, tell the user which other bakes the archetype has before you change it.
- **A project with no library gets one.** `SunForgeBakeArchetypeLibraryLocator.FindOrCreate` saves a new library when the project has none outside its imported samples, and `SunForgeBakeArchetypeLibraryLocator.Find` looks without writing. Tell the user when your script made a library, and where it is.
- **A preset pairs with the library that holds its archetype.** For a saved preset, load the library from the asset path of `SunForgeBakePreset.Archetype`. A sample's preset uses the library saved beside it.
- **Several bakes in one script.** Between bakes, do what the XML doc of `SunForgeBakeRunner` says.
- **The output folder is the bake's.** The next bake expects its files where it wrote them, and a file in it changed by hand stops following its bake (`Output-Reference.md`, Rebaking). Change what a bake drew in the preset or the archetype, and bake again. What a user adjusts on the prefab itself, such as its hitbox, collider and anchors, is in `Output-Reference.md`, Adjusting A Prefab.

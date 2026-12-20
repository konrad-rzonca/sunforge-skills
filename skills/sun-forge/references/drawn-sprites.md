# Sprites The User Drew

A baked sprite is lit as it comes. A sprite the user drew or bought needs setting up first: a material of the scene's lighting style, a pivot at its base, and, when it should catch light across its surface, textures of its own.

## The Order

1. **A Lighting Setup**, if the scene has none, from the set-up call alone (`scene-lighting.md`). The view decides how each sprite is set up, so for art drawn from the side, `ViewElevationDegrees` of the Lighting Setup is 0 before step 2 (`Lighting.md`, Setting Up From A Script).
2. **The sprites**, with `SunForgeSceneLighting.SetUpSprites` over the sprites, prefabs or folders the user named. The script is in `Lighting.md`, Setting Up From A Script.
3. **Fix and check**: the fix-all call, whose findings you show (`scene-lighting.md`).
4. **Textures**, when the user wants a sprite to catch light, glow or shine like metal. The ways to give a sprite its textures are in `Lighting.md`, Sprite Textures.

## Setting The Sprites Up

- **The call saves at once, and Undo cannot take it back.** It moves pivots to each sprite's base and saves the sprites, the prefabs, the scenes that are not open, and each open scene a pivot move changes, with every unsaved change in it. A request to light the sprites is the go-ahead for that. Where the user asked to keep the pivots, pass `keepPivots: true`. Where they asked to see the setup first, `SunForgeSceneLighting.PreviewSpriteSetup` takes the same arguments and changes nothing.
- **A sprite, a texture or a folder as a target brings every renderer that shows it**, in scenes that are not open too. A scene's object brings only the renderers under it.
- **The lines it returns are for the user.** They say what each sprite is set up as and why, and which pivots moved and what moved with them. Tell the user what they say.
- **A line that says a sprite may be ground** names one the call set up as Standing because it could not tell. Ask the user, and where it is ground, set it up again with `SunForgeSpriteRole.Ground` as the role.
- **A role the user named**, such as Ground for the floor, is set up first with a `SunForgeSpriteRole`, because the other sprites are set up around the ground.

## What You Can Do Yourself

- **Bring textures the user has.** Each PNG goes beside the sprite's texture under the name the table gives (`Lighting.md`, Sprite Textures), and the next sprite setup finds it. `AssetDatabase.MoveAsset` moves or renames a file that is already in the project and keeps everything that uses it.
- **Pick a sprite's role or material.** `SunForgeLightingStyleRenderer.Role` says which of the style's materials the sprite draws, and `SunForgeLightingStyleRenderer.Material` gives it one material under every style (`Lighting.md`, Materials).
- **Add lights, shadows and shade** (`scene-lighting.md`).

## What Stays With The User

- The colors that glow and the colors that shine like metal, which the user picks on the sprite's Lighting Style Renderer, under **Glow, Surfaces and Edges**, before **Write Textures**.
- Painting a texture. What a painted height texture needs is in `Lighting.md`, Painting A Geometry Texture.

## What Goes Wrong

- **A sprite draws black, flat or unlit.** The scene check names the cause (`troubleshooting.md`).
- **A normal map lights wrong.** It was drawn for another angle, or its texels outside the sprite are not the flat normal. What the map must be is in the Normal Map row of the table in `Lighting.md`, Sprite Textures.
- **A shader of the user's own takes no light.** A Shader Graph lights from a Sun Forge template or through the Sun Forge nodes (`Custom-Shaders.md`, Shader Graph), and a hand-written shader through the lighting's include (`Custom-Shaders.md`, Hand-Written Shaders).

# Lighting Styles

A lighting style is an asset that holds a look: a material for each role (Sprite, Ground and Ground Clutter), a post-processing profile, default sun, sky and weather values, and quality options. The shipped styles and their Indoor variants are in `Lighting.md`, Materials.

## The Scene's Or The Style's

A request about a look is about one of two things:

- **This scene's light**, such as a warmer or lower sun, more mist or cloud shadows: the Lighting Setup's values (`scene-lighting.md`). No style changes.
- **How sprites are shaded**, such as an outline, a rim, the night's look or the bloom: the style. Every scene whose Lighting Setup uses the style changes with it.

## Changing A Style

1. **A style of the user's own comes first.** A shipped style is read-only: its asset is in the package's folder. When `SunForgeLightingSetup.Style` is a shipped one, `SunForgeSceneLighting.SaveAsNewStyle` saves the scene's look as a new style with its own materials and post-processing profile, and puts the Lighting Setup on it, so the scene looks the same.
   - The save moves each value set on the Lighting Setup into the new style, so it comes before a change to the scene's own values.
   - The style goes where the user named, or else under `Assets/` beside their other lighting assets, and you tell them the path. A sample import replaces `Assets/Samples`, so a style saved there is lost.
   - The call refuses a path that holds a file. `overwrite` is for a style the user named.
2. **Tune the look.** `SunForgeLightingStyleEditing.EnsureOwnMaterials` returns the style's own materials, and each row of **Look** is a property set on them. The script, and the notes to read before you set a row, are in `Lighting.md`, Setting Up From A Script.
3. **Tune the post-processing** on the profile `SunForgeLightingStyleEditing.EnsureOwnProfile` returns, with Unity's Volume API. How the style's profile and the user's own Volumes combine is in `Lighting.md`, Tuning A Style.
4. **Change the hours** for a change at some hours of the day only, such as a warmer dusk. `SunForgeLightingStyle.Hours` holds the style's keys, and `SunForgeLightingHour.Set` marks which values a key sets (`Lighting.md`, Time Of Day).
5. **Set what draws at each quality level** through `SunForgeLightingStyle.Quality` (`Lighting.md`, Style Quality).

Do only the steps the request needs.

## What Goes Wrong

- **A row has no name in the user's words.** The user names a row by its label in **Look**. The notes under the script say how to read each row's label, and `SunForgeLightingStyleSettings.MaterialProperties` lists the rows. Match the label, then set the row's property.
- **A row is not on every style.** Skip a material that does not have the property, as the script does. The rows that need more than their tooltip says, and the styles each is for, are listed in `Lighting.md`, Tuning A Style.
- **A row can do nothing in the scene as it is**, such as a night row by day. Set it as asked, and tell the user why it does not show yet.
- **Some rows are not in Look.** The same section names them and says where each is set.
- **One sprite, not the style.** To change one sprite's material and leave the style alone, set the **Material** of its Lighting Style Renderer (`Lighting.md`, Materials).

# Finding What Is Wrong

Sun Forge's checks name causes. Run the check that covers the symptom in the editor before you read a scene, a prefab or a page for the cause. The bake's and the scene's checks change nothing, so run them when the user only asks why, too.

## The Checks

| The problem is in | Run | It returns |
| --- | --- | --- |
| A bake that fails, is refused or looks wrong | `SunForgeBakeRunner.Validate` on the preset's request, and read the `SunForgeBakeResult` of a bake you ran. For a bake the user ran, read the Console | Each finding's message, and whether it stops the bake |
| A scene's lighting, or a sprite in a lit scene | `SunForgeSceneLighting.Check` with the scene open | One message per finding in the project and the open scenes. An empty list means it found nothing |
| Anything that ran | The Console, or the editor's log | The lines Sun Forge's editor code writes open with `[Sun Forge]` |

A finding says what to do. When the fix is inside what the user asked for, apply it: `SunForgeSceneLighting.FixAll` applies the lighting's fixes and returns the findings it left (`scene-lighting.md`). Otherwise tell the user the finding and the fix.

## When The Checks Find Nothing

Compare the project and the camera with Requirements in the `README.md` of Sun Forge and in the lighting's. Then find the symptom in Sun Forge's `Troubleshooting.md`:

| The problem is in | Read |
| --- | --- |
| A bake, or a baked sprite in a scene | `Troubleshooting.md`, A Bake. |
| A scene's lighting, a light or a shadow | `Troubleshooting.md`, A Lit Scene. |

## What To Tell The User

- The finding or the page's sentence that names the cause, and the fix.
- What you checked when you found no cause, so they do not check it again.
- Only a cause you found. When nothing names one, say so, and say that support@sunforgetools.com takes reports.

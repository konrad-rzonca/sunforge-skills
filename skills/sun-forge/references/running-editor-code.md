# Running Editor Code

Sun Forge's API runs inside the Unity editor, on its main thread. Run it outside Play mode: a change made to a scene in Play mode is gone when Play ends.

## Ways To Run It

Use the first way your tools give you:

1. **A tool that reaches the open editor**: an MCP server for Unity among your tools, or Unity's command line tool, which no tool list shows. It is `unity` on the PATH where it is installed, so look for it. The user sees each change as it happens. The tool's own help says how it takes C# or runs a menu item. With several editors open, check that the one your tool reaches has the user's project before you change anything.
2. **Batch mode, while no editor has the project open.** A static method in an editor script runs with `-batchmode -executeMethod`. A bake draws with the graphics device, so leave `-nographics` out. Batch mode opens no scene: the method opens the one it changes. Do not close an editor the user has open: it may hold unsaved work.
3. **A menu item the user clicks.** Put `[MenuItem]` above the same method, and have it write what it did to a file you can read. A tool that can only run a menu item runs this one for you.

## The Script

- An `Editor` folder under `Assets` that no assembly definition covers compiles against every Sun Forge assembly with nothing to set up. Under an assembly definition of the user's, a script needs the references that `Scripting.md` lists in its first table.
- A script under `Assets` compiles into the user's project and keeps its menu item until it is deleted, with its `.meta` file. One written for a single task goes when the task is done.
- The lighting's calls cover every loaded scene. The check and the fix-all read and fix them all, and the set-up call changes the Lighting Setup in use among them, or adds one to the active scene. So load only the scenes you are changing. Opening one in place of a scene with unsaved changes discards them without asking: ask the user to save that scene first.
- Mark each object you change, with `Undo.RecordObject` before or `EditorUtility.SetDirty` after, then save the scenes you changed and the assets. A Sun Forge call that says it saves needs neither.

## Knowing It Ran

- A bake takes from a few seconds to several minutes, and setting a scene's sprites up can take minutes too, which is longer than many tools wait for a call. Run such a call the way your tool runs long work.
- A call that answers that it timed out may still be running, and what it would have returned is lost. So have your code also write what Sun Forge returned to a file in the project's `Logs` folder, and look for what a timed-out call wrote before you run it again.
- A compile reloads the editor and ends code that is still running. Compile a new script first, then start the long call.
- An editor that is importing, compiling or showing a dialog holds every later call until it is done or the dialog is answered.
- A call that ends is not a call that worked. Read whether the code compiled, a bake's status, errors and warnings, and the lighting's findings, and have your code return what it changed.

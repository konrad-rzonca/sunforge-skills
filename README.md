# Sun Forge Skills

One skill, `sun-forge`, in the Agent Skills format. It teaches a coding agent to work with [Sun Forge](https://sunforgetools.com/), the Unity tool that bakes 3D models into 2D sprite prefabs and lights 2D scenes in real time.

With the skill, your agent bakes models, lights scenes, tunes lighting styles, sets up sprites you drew, finds what is wrong, moves a 3D game to 2D, and moves a 2D game onto Sun Forge 2D Lighting. It tells you the few steps that need your click.

The skill needs Sun Forge in your Unity project. Sun Forge is a paid asset on the [Unity Asset Store](https://assetstore.unity.com/packages/tools/sun-forge-real-time-2d-lighting-and-shadows-3d-to-2d-sprite-sheet-baker-1675437). In a project without it, the skill says so and stops.

## Install

If you own Sun Forge, you already have the skill: it is the **Agent Skills** sample of the Sun Forge package. This repository holds the same files for your agent's own installer.

Run one of these in your Unity project's folder.

With the skills installer:

```
npx skills add konrad-rzonca/sunforge-skills
```

With the GitHub CLI:

```
gh skill install konrad-rzonca/sunforge-skills sun-forge
```

Claude Code, as a plugin:

```
claude plugin install sun-forge --marketplace konrad-rzonca/sunforge-skills --scope project
```

Gemini CLI, as an extension, which it installs for every project:

```
gemini extensions install https://github.com/konrad-rzonca/sunforge-skills
```

Or copy the `sun-forge` folder in `skills` into the folder your agent reads a project's skills from, such as `.claude/skills` or `.agents/skills`.

Then ask in your own words, such as "Bake this model as a character that faces 8 directions" or "Make the sun in this scene warmer".

## Updates

Each release of Sun Forge updates the skill, and the skill states the release it belongs to. When you update the packages, update the skill the way you installed it. When the skill and the installed packages are from different releases, the skill tells you so.

## Sun Forge

- [The website](https://sunforgetools.com/) shows what a bake writes and how the lighting looks.
- [The guide](https://sunforgetools.com/guide/sunforge/en/) has a first bake, a first lit scene and every setting.
- Support: support@sunforgetools.com

## License

The skill is under the MIT License. Sun Forge itself is under the Standard Unity Asset Store EULA.

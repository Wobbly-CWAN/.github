# Wobbly-CWAN

**Comprehensive Wobbly Archive Network**: an open mod ecosystem for [Wobbly Life](https://store.steampowered.com/app/1211020/Wobbly_Life/), built on [CKAN](https://github.com/KSP-CKAN/CKAN).

Wobbly Life's official mods only run as custom arcade modes. CWAN is for mods that change the main game, with a mod manager that handles dependencies, conflicts, game-version compatibility and clean uninstalls for you.

Everything here is open source, and the mod catalog is just a git repository. Nobody has to trust a hosting service: anyone can clone the catalog, mirror it, or point their client somewhere else.

## Repositories

| Repo | What it is |
|---|---|
| [CWAN](https://github.com/Wobbly-CWAN/CWAN) | The mod manager, based on CKAN, the Kerbal Space Program mod manager |
| [CWAN-meta](https://github.com/Wobbly-CWAN/CWAN-meta) | The catalog the client reads (bot-written) |
| [CWAN-NetKAN](https://github.com/Wobbly-CWAN/CWAN-NetKAN) | Where mods get submitted, as short spec files |
| [ModdingToolkit](https://github.com/Wobbly-CWAN/ModdingToolkit) | The base library every CWAN mod builds on |
| [mod-template](https://github.com/Wobbly-CWAN/mod-template) | Start a new mod from here |

## For players

Download the mod manager from the [CWAN releases](https://github.com/Wobbly-CWAN/CWAN/releases), point it at your Wobbly Life folder, and install mods. It installs BepInEx (the mod loader) for you.

## For modders

Create a repo from [mod-template](https://github.com/Wobbly-CWAN/mod-template), build your mod on top of [ModdingToolkit](https://github.com/Wobbly-CWAN/ModdingToolkit), publish a GitHub release, then open a pull request in [CWAN-NetKAN](https://github.com/Wobbly-CWAN/CWAN-NetKAN) to add it to the catalog.

CWAN is a community project and isn't affiliated with RubberBandGames.

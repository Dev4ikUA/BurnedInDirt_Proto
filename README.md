# Burned in Dirt: Eclipse

Developed with Unreal Engine 4

A story-driven post-apocalyptic psychological first-person shooter built with Unreal Engine 4.

After a global catastrophe, Earth is almost uninhabitable. Four people try to cross the devastated lands of Northern Europe: they start in Alta, Norway, and their final goal is the Murmansk Seed Vault, a seed storage that may help restore vegetation and, perhaps, human civilization.

> **Status:** early prototype (vertical slice). Everything below is subject to change.

## World

- Instead of the Sun there is a pulsar, and Earth is far from the Solar System. The world is lit by sharp, cold pulses of light.
- Four main characters, two of them the leads (one of them is named Yan).
- A constant sense of isolation: dark sky, ash, fog, abandoned cities and industrial complexes.
- Lamps developed by the team in the basement are resistant to the pulsar's electromagnetic field, but there were only a few of them, so they light just 6 floors of the building.
- On floors 15 and 16 the team built 4 searchlights from leftover material. They keep working during pulses because they are inside the building or on balconies that the pulsar's direct flux does not reach.
- Radiation panels on the roof are charged by the pulses and shielded from the pulsar's most destructive rays. The energy goes to the batteries in a large welded steel box.

## What is in the prototype

- A level with a 16-floor apartment block, a roof with solar panels, and a basement shelter.
- Pulsar flash: a random interval between pulses with a rising hum shortly before each one (Level Blueprint, Timeline).
- Flashlight on **F**.
- Crouch on **Left Ctrl**.
- Climbable ladder (**W/S** up and down inside the ladder zone).
- Default First Person template controls: **WASD**, mouse, **Space**, **LMB** (fire).
- Atmosphere: fog, muted lighting, PBR concrete and metal materials.

## Requirements and setup

- **Unreal Engine 4.27** (Epic Games Launcher). The project is Blueprint-only, so Visual Studio is not required.
- Windows, DirectX 11 recommended.

1. Clone or copy the repository.
2. Open `BurnedInDirt_Proto.uproject` with UE 4.27.
3. On the first launch the engine compiles shaders and builds its caches, which takes a while.
4. Main map: `Content/FirstPersonBP/Maps/1`.

## Structure

```
Config/                       project settings (ini)
Content/
  FirstPersonBP/
    Blueprints/               character, ladder, game mode, HUD
    Maps/                     levels
    Models/                   meshes, materials, textures (+ source FBX/PNG)
    Sounds/                   audio
credits.txt                   authors of third-party assets
```

## Git

- `Binaries`, `Intermediate`, `Saved` and `DerivedDataCache` are not committed (see `.gitignore`); the engine regenerates them.
- Run `git status` before committing and make sure no generated folders are in the list.

## Assets and credits

Some models were made by the project author, others come from third-party sources. See [`credits.txt`](credits.txt) for the full list of authors. Before any public release, the license of every asset must be checked separately.
# 🎓 ENGINEERING

A single-player 3D horror game made in **Unity**. You are a brilliant engineering student with terrible stamina. One normal morning at college turns into a fight to escape a building full of bodies, blood and a monster you can never fight.

> The whole world, player, monster, UI and sound are generated **in code**. No art or audio assets are needed, so the repo is tiny and easy to read.

## ✨ Features
- Cinematic intro: sunrise from your bedroom window, mom calling you back for your tiffin, the bus ride, and the college (canteen, park, smokers)
- Three connected 3-floor buildings with corridors, stairs, 45 rooms and lockers
- Class scene, dark clouds, sudden blackout, then a wrecked building with bodies and blood
- Limited stamina: sprinting drains it, and at zero you are exhausted and slow
- Stalker monster that patrols rooms, opens doors, hears noise and sees your torch
- Hiding lockers, torch with a draining battery, flickering emergency lights, random scares
- Long multi-step escape task that restarts if the monster catches you
- Procedural music, heartbeat, footsteps, creaks, thunder and screams

## 🚀 Getting started
**Download:** open `Engineering_Unity.zip` in this repo and tap *Download*, then unzip it.

**Requirements:** Unity 2021.3 LTS or newer (Unity 6 works too), 3D template (Built-in or URP).

1. Unzip `Engineering_Unity.zip`.
2. Create a new empty **3D** Unity project and copy the unzipped `Assets/Scripts` folder into its `Assets` folder.
   (Or open this folder as a project in Unity Hub; Unity will create the missing project files.)
3. **Edit > Project Settings > Player > Other Settings > Active Input Handling = Both**
4. In an empty scene, create an empty GameObject and add the `GameBootstrap` script.
5. **File > Build Settings > Add Open Scenes** (required for the restart-after-death feature).
6. Press **Play**.

## 🎮 Controls
| Key | Action |
|---|---|
| W A S D | Move |
| Mouse | Look |
| Shift | Run (drains stamina) |
| C / Ctrl | Crouch (quiet) |
| F | Torch on/off |
| E | Interact (doors, items, lockers, phone) |
| Q | Eat the tiffin (full stamina, once) |
| R | Play again (end screen) |

## 🧩 Objectives
**Task 1:** Find the phone in the Principal's Office (Building B, 1st floor) and call the police. The call fails, and the monster hears it.

**Task 2:**
1. Lab Key, in the Staff Room (Building C, top floor)
2. Fuse A, in the Chemistry Lab (Building C, 1st floor)
3. Library Key, in the Tool Store (Building B, ground floor)
4. Fuse B, in the Library (Building A, top floor)
5. Restore power in the Generator Room (Building B, ground floor). The alarm blares and the monster rages.
6. Run to the main entrance (Building A, ground floor)

## 🗂️ Project structure
```
Assets/Scripts/
  GameBootstrap.cs     entry point, creates everything
  GameManager.cs       story, tasks, phone call, power, death, win
  WorldBuilder.cs      house, campus, buildings, items, horror transformation, pathfinding
  PlayerController.cs  movement, stamina, torch, hiding, interaction
  MonsterAI.cs         patrol / investigate / chase / search AI
  Interactables.cs     doors, pickups, lockers, phone, generator, exit
  HorrorDirector.cs    random scares and flickering lights
  HUD.cs               UI built in code
  ProceduralAudio.cs   all sounds synthesized in code
```

## 🔧 Tuning
- Player speeds and stamina drain: `PlayerController.cs`
- Monster speeds and hunting behaviour: `MonsterAI.cs`
- Torch battery drain: `PlayerController.UpdateTorch`
- Item and room layout: `WorldBuilder.Items()` and `WorldBuilder.Room()`

## ⚠️ Notes
- Developed without opening the Unity editor, so please open an issue with the console message if you hit a compile error on your Unity version.
- For standalone builds, add the shaders you use (Standard or URP Lit, Sprites/Default) to **Always Included Shaders**.
- After first opening in Unity, commit the generated `.meta` files.

## 📄 License
MIT, see [LICENSE](LICENSE).

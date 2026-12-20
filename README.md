# Last Knight

**A top-down, story-driven hack-and-slash about timing, restraint, and surviving the fallen order.**

Last Knight is a 2D combat prototype built with C#, .NET 10, MonoGame DesktopGL, and JSON-defined game data. You play the last knight of a ruined kingdom, trading committed sword swings, blocks, parries, posture damage, and finishers against an undead enemy force.

> **Development status:** Last Knight is a pre-alpha vertical-slice prototype. The combat and arena systems are playable, while the hub, progression, dialogue, bosses, and final presentation are still in development.

## Playable Preview

The current build supports:

- Mouse, keyboard, and controller input
- A three-hit sword combo and charged heavy attacks
- Blocking, parrying, posture breaks, and enemy finishers
- Light and heavy skeleton archetypes
- Wall-aware movement, enemy sight, chasing, and investigation
- Fixed and follow-camera arenas
- JSON-defined enemies, weapons, arenas, and sound cues
- Hitstop, visual combat feedback, health/posture bars, and combat sound effects
- Arena restarts after victory or defeat

The default arena is a larger, follow-camera ruined courtyard populated with light and heavy skeletons.

## Download

A Windows build is available in the repository:

- [Download Last Knight (Windows)](bin/Release/net10.0/publish/LastKnight.zip)

The archive requires the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0). Extract the ZIP and run `LastKnight.exe`.

## Controls

| Action | Keyboard / Mouse | Controller |
| --- | --- | --- |
| Move | WASD | Left stick |
| Aim | Mouse | Right stick |
| Attack | Left mouse | Right trigger |
| Block / parry | Right mouse | Left trigger |
| Charged heavy / finisher | Space | Right bumper |
| Toggle debug overlays | F1 | Right-stick click |
| Reload arena *(Debug)* | F5 | - |
| Spawn enemy at cursor *(Debug)* | F6 | - |
| Toggle invulnerability *(Debug)* | F7 | - |
| Quit | Esc | Back |

## Combat

Combat rewards positioning and timing rather than rapid attacks.

- Every sword attack commits the knight for the duration of its animation.
- The first part of a block is a short parry window.
- A successful parry deals posture damage and interrupts the attacker.
- Filling an enemy's posture meter staggers it and opens a finisher.
- Enemy thrust attacks are unblockable and must be parried or avoided.
- Walls block both movement and attacks.

## Run From Source

### Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- A platform supported by MonoGame DesktopGL (Windows, Linux, or macOS)

### Build and run

```bash
git clone https://github.com/Gmmolly05/Project-Last-Knight.git
cd Project-Last-Knight
dotnet tool restore
dotnet run
```

## Project Documentation

- [Game design document](LK_DES_DOC.md)
- [Engineering notes](LK_ENG_DOC.md)
- [Coding standards](CODING_STANDARDS.md)
- [Maintainability backlog](MAINTAINABILITY_CHANGES.md)

## Technical Overview

- **Engine:** MonoGame DesktopGL
- **Language:** C# / .NET 10
- **Rendering:** 480x270 internal render target with point filtering and integer scaling
- **Architecture:** Entity/component systems with state machines and an event bus
- **Data:** JSON definitions for weapons, enemy archetypes, arenas, and sound cues
- **Arena layouts:** JSON walls and spawn points with fixed or follow cameras

## Current Limitations

- All characters and environments currently use placeholder art.
- Sound effects are placeholders; music is not yet implemented.
- Enemy separation is not yet implemented.
- No campaign hub, dialogue system, upgrades, boss, or arena progression exists yet.
- Forced-scroll arenas and Tiled map integration are planned.

## Feedback and Contributions

Bug reports and gameplay feedback are welcome through GitHub Issues. Before contributing code, review [CODING_STANDARDS.md](CODING_STANDARDS.md) and keep changes focused on the current systems.

## License and Assets

No software or asset license has been selected yet. Until a license is added, the repository should not be considered available for reuse or redistribution outside this project without permission.

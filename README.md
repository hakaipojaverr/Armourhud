# Armor HUD (Fabric 1.21.1)

A client-side Minecraft Java mod for Fabric 1.21.1.

## Features
- Displays the player's actual equipped armor item icons, so leather, chainmail, iron, gold, diamond, netherite and modded armor use the correct in-game texture.
- Compact panel positioned to the left of the hearts.
- Shows remaining durability percentage for each equipped piece.
- Durability colours: green (>75%), yellow (51–75%), orange (26–50%), red (0–25%).
- No chat messages or action-bar warnings.
- Press **O** in-game to open settings. Change panel background, accent colour, percentage visibility, and HUD visibility.
- Settings are saved in `config/armorhud.json`.

## Build
Requires JDK 21 and Gradle 8.8 or newer.

```bash
gradle build
```

The built mod will be at `build/libs/armorhud-1.0.0.jar`.

Install Fabric Loader for Minecraft 1.21.1 and place the JAR in the `.minecraft/mods` folder. Fabric API for 1.21.1 is required.

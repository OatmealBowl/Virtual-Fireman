# Install Virtual Fireman

**For Windows x64, Sailwind 1.0.7 and [BepInEx 5.4.23.5](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.5).** Use your own copy of the game. Virtual Fireman needs Steamwind 0.6.1. It works aboard compatible vessels and adds no vessel of its own.

## Before you start

Quit and wait for Steam to finish syncing. Back up `%USERPROFILE%\AppData\LocalLow\Raw Lion Workshop\Sailwind` and your current plugins, settings and ZIPs together, outside the game. Include every slot and companion file. Separate mod profiles can use the same saves.

In Steam, open **Manage → Browse local files** for Sailwind. This folder contains `Sailwind.exe`. If you already run a working BepInEx 5 installation, keep it. Otherwise extract `BepInEx_win_x64_5.4.23.5.zip` there, including `winhttp.dll` and `doorstop_config.ini`. Run to the menu once, quit and check for `BepInEx/LogOutput.log`.

## Choose one install path

- **Already have a compatible vessel?** Install [Steamwind-0.6.1.zip](https://github.com/OatmealBowl/Steamwind/releases) if needed. Add **VirtualFireman-0.1.0.zip** from the release assets.
- **Want the launch as well?** [Puffin-Complete-Bundle-0.6.2.zip](https://github.com/OatmealBowl/Puffin/releases) includes Puffin, Steamwind and Virtual Fireman. The standard Puffin Bundle leaves out Virtual Fireman.

Check each ZIP’s SHA-256 against its release. Extract the ZIP outside the game. Merge its **BepInEx** folder beside `Sailwind.exe`. Keep all notices and the illustrated guides. If using a managed profile, install in that profile only. Keep exactly one copy of each plugin.

```text
BepInEx/plugins/Steamwind/Steamwind.dll
BepInEx/plugins/VirtualFireman/VirtualFireman.dll
```

For Puffin, also check `BepInEx/plugins/Puffin/Puffin.dll` is version 0.6.2. The SDK and GitHub source archives are unnecessary for play.

## Check your log

Before opening a save, look in the current `BepInEx/LogOutput.log` for `Steamwind API 1 ready`, `Virtual Fireman 0.1.0` and your ship’s plugin. Check for errors after the loading lines. Stop if anything is missing. Once aboard, open **F9**. A new configuration starts in **Manual**.

[First departure](QuickStart.md) · [Updates, removal and rollback](Compatibility.md) · [Troubleshooting](Troubleshooting.md)

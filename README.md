# UT3VR

![Step into the arena. Two Enforcers in the foreground as a Link Gun exposes a rival's skeleton on DM-Deck](images/ut3vr-hero.webp)

**Your favorite arenas, at life size.** Raise the Shock Rifle with your own hands. Walk the corridors of Deck in room scale. Play the original Unreal Tournament 3 Black Edition campaign and Instant Action in stereoscopic PC VR.

[See what changes in VR](#your-hands-your-aim) · [Installation](#installation)

## Your hands. Your aim.

Aim one way and look another. Steady a rifle with your other hand or pick up a second Enforcer. Each trigger fires the pistol in that hand, and the muzzle flash follows the shot. Pull both triggers to fire both pistols at once.

![First-person view of a tracked Flak Cannon on DM-ShangriLa with the player body turned off](images/weapon-only.jpg)

*Weapon-only view on Shangri-La with the player body turned off.*

- **Keep the original tournament.** Play the campaign and offline bot matches with UT3's maps and mutators.
- **Get physical.** Swing your weapon for a close-range hit, feel shots through controller haptics and enable a tracked body if you want to see your arms and armor.
- **Take the wheel.** Drive vehicles, swap seats or ride the hoverboard with motion controls.
- **Make VR yours.** Choose smooth or snap turning, teleport, left-handed controls or a movement vignette. Adjust your height, world scale, HUD and aim marker in the VR menu.

## Before the first shot

Use your controller as a pointer in the original UT3 menus. The optional 3D menu room keeps the arena preview behind the menu as you choose game settings, mutators and bots. A lit 3D figure stands beside the menu during player and bot selection. Turn it with the right stick. The stock character editor keeps its own backdrop inside the menu panel. The previews also work with custom maps and characters that UT3 loads.

![A corridor inside CTF-Strident as seen in the arena preview](images/map-preview.jpg)

![An armored fighter in the 3D preview beside the English bot selection menu](images/character-preview.jpg)

See the [main-menu render resolution](images/main-menu-render-resolution.jpg) and the [pinned VR pause menu](images/in-match-vr-menu.jpg).

The images are in-engine captures. Stereo scenes are shown from one eye so they can be viewed on a regular display.

## Installation

**Steam is optional with UT3VR v0.7.** You need a working Windows installation of Unreal Tournament 3 and a PC VR headset with motion controllers through OpenXR. **Steam Black Edition build 7890077** is the tested reference. Other Windows builds use compatibility mode, and results vary by build. If your weapon files differ from the reference, the launcher may skip some supplemental model parts and log the details in `UT3VR/Runs/compatibility.log`.

1. Close UT3 and start the OpenXR runtime for your headset.
2. Extract the mod ZIP into your existing UT3 installation, next to `Binaries` and `UTGame`.
3. Double-click `Start UT3VR.cmd` and open **VR** in the UT3 main menu.

The current focus is offline play.

## VR graphics

Under **VR → VR resolution**, select a render preset from **720 × 720** to **3840 × 3840** per eye. Choose **Restart** in the main menu or **Apply and restart** in the VR pause menu. Applying from the pause menu ends the current match. Optional **SMAA 1x** smooths edges during matches at any listed resolution, applies immediately and is off by default.

v0.7 also fixes the missing terrain on the lower ramp in Ocean Relic and disables the depth-of-field effect that caused blur in one eye at the start of a match.

## Credits

The game and screenshots come from Unreal Tournament 3 by Epic Games. UT3VR is an independent fan project.

Built on the UE3 VR framework with DXVK for Direct3D 9 rendering. UT2004VR informed the motion-control design. [ue3-vr](https://github.com/univrsal/ue3-vr) · [DXVK](https://github.com/doitsujin/dxvk) · [UT2004VR](https://github.com/jmkokko/ut2004-vr)

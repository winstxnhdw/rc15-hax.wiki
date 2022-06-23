# Abilities

## Aimbot

Snaps the crosshair to the closest player's centre of mass on screen.

![Aimbot](resources/aimbot.gif)

## Voodoo

The ultimate Robocraft cheat. No information for now because the game devs are watching.

## NoClip

Move anywhere and phase through walls. Non-kinematic rigid bodies will still detect collisions against you.

![NoClip](resources/noclip.gif)

## Freecam

On activation, you leave your body in its place and become a phantom. In this state, you can travel anywhere, phase through walls, while no one can see you. On deactivation, you return to your real position.

## PlayerESP

A box that reveals every player's position along with their distance away from you.

## RectifyOrientation

Instantly rectify your machine's orientation.

## FakeCrosshair

A fake crosshair. Useful when using Plasma Cannons.

![Fake Crosshair](resources/fakecrosshair.gif)

# Mods

## NoFog

- Removes the infamous fog and increases the view distance

## NoCameraShake

- Disable all camera shake

## UndergroundSpawn

- Spawn below the ground when you enter a match, out of sight from everyone
- The bots are unable to detect you when you underground

## PingMod

- Automatically pings all enemies with no cooldown.
- Manually ping with no cooldown.

## EnemyRadarMod

- Infinite range
- No cooldown
- Cannot be jammed

## AerofoilMod

- Increased max carrying mass

## JetMod

- Increases the force production of the jet

## RotorMod

- Remove drift acceleration
- Increased max carrying mass.

## WheelMod

- Increased RPM
- Increased ground friction
- Larger steering angle
- Improved braking capabilities

## LegMod

- Remove leg mass
- Improved walking speed
- Improved turning speed

## WeaponMod

- Removed inaccuracy
- Removed recoil
- No aim delay
- 360° ROM

## ProjectileMod

- Improved projectile speed
- Improved projectile range

## SMGMod

- Shoot all six SMGs at once

![SMG Mod](resources/smgmod.gif)

## PlasmaMod

- Use up to twelve plasma cannons at once
- Improved projectile speed
- Improved projectile range
- Improved damage
- Improved explosion radius

## RailMod

- Remove reload delay
- Remove fire delay
- Improved damage

## Nanomod

- Infinite range
- Improved healing
- Improved damage

![Rail Cannon Mod](resources/showcase.gif)

## TeslaMod

- Disable Tesla Blade collisions
- Tesla Blade still deals damage
- Turn your existing Tesla Blades into a field that extends from your body
- Improved damage

# Console

A console is available to developers for debugging purposes. Type `help` in the console to see the list of commands.

# Menu

As more features are added to the cheat, there will soon be no remaining keys to use. The menu allows the user to toggle/modify low-priority features. The following features can be toggled via the menu.

- [Stealth](#Stealth)
- [PlayerESP](#PlayerESP)
- [FakeCrosshair](#FakeCrosshair)
- Unload the cheat permanently

# Binds

- `Backquote` to toggle the [Console](#Console)
- `Backslash` to trigger [RectifyOrientation](#RectifyOrientation)
- `1` to decrease NoClip speed
- `3` to increase NoClip speed
- `F5` to toggle/cycle through [TeslaField](#TeslaMod)
- `F6` [SECRET]
- `F7` to toggle/cycle through [Voodoo](#Voodoo)
- `F8` to toggle the [Menu](#Menu)
- `F9` to toggle [NoClip](#NoClip)
- `F10` to toggle [Freecam](#Freecam)
- `Ctrl` hold to trigger [Aimbot](#Aimbot)
- `Pause` to pause all cheats

# Settings

Parameters can be adjusted in [HaxSettings](https://github.com/winstxnhdw/rc15-hax/blob/master/rc15-hax/Scripts/Main/HaxSettings.cs) but you will have to re-build the code with the `--dev` flag.

```bash
launch.sh --dev
```
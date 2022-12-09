## Abilities

### Aimbot

Snaps the crosshair to the closest player's centre of mass on screen.

![Aimbot](resources/aimbot.gif)

### Voodoo

The ultimate Robocraft cheat. Summon any player/enemy/reactor to you. You may interact with them without anyone knowing.

![Voodoo](resources/voodoo.gif)

### NoClip

Move anywhere and phase through walls. Non-kinematic rigid bodies will still detect collisions against you.

![NoClip](resources/noclip.gif)

### NetworkDesync

Stop registering incoming packets from the server. Your player state is permanently saved, and you will be able to continue killing players, even in server death. No one can see you.

### Freecam

On activation, you leave your body in its place and become a phantom. In this state, you can travel anywhere, phase through walls, while no one can see you. On deactivation, you return to your real position.

### PlayerESP

A box that reveals every player's position along with their distance away from you.

### RectifyOrientation

Instantly rectify your machine's orientation.

### FakeCrosshair

A fake crosshair. Useful when using Plasma Cannons.

![Fake Crosshair](resources/fakecrosshair.gif)

### SelfDestruct

You don't actually self-destruct. Instead, you broadcast your death to the server. If you are the last one standing, you can instantly end the game by losing. Useful for denying enemies of a kill.

### Stealth

Someone's watching your screen? No worries! While toggled, Stealth allows you to pause all visual cheats while still maintaining your non-visual cheats.

## Mods

### NoFog

- Removes the infamous fog and increases the view distance

### NoCameraShake

- Disable all camera shake

### UndergroundSpawn

- Spawn below the ground when you enter a match, out of sight from everyone
- The bots are unable to detect you when you are underground

### PingMod

- Automatically pings all enemies with no cooldown
- Manually ping with no cooldown

### EnemyRadarMod

- Infinite range
- No cooldown
- Cannot be jammed

### AerofoilMod

- Increased max carrying mass

### JetMod

- Increases the force production of the jet

### RotorMod

- Remove drift acceleration
- Increased max carrying mass

### WheelMod

- Increased RPM
- Increased ground friction
- Larger steering angle
- Improved braking capabilities

### LegMod

- Remove leg mass
- Improved walking speed
- Improved turning speed

### WeaponMod

- Removed inaccuracy
- Removed recoil
- No aim delay
- 360° ROM

### ProjectileMod

- Improved projectile speed
- Improved projectile range

### SMGMod

- Shoot all six SMGs at once

![SMG Mod](resources/smgmod.gif)

### PlasmaMod

- Use up to twelve plasma cannons at once
- Improved projectile speed
- Improved projectile range
- Improved damage
- Improved explosion radius

![Plasma Mod](resources/plasmamod.gif)

### RailMod

- Remove reload delay
- Remove fire delay
- Improved damage

![Rail Cannon Mod](resources/showcase.gif)

### NanoMod

- Infinite range
- Improved healing
- Improved damage

![Nano Mod](resources/nanomod.gif)

### TeslaMod

- Disable Tesla Blade collisions
- Tesla Blade still deals damage
- Turn your existing Tesla Blades into a field that extends from your body
- Improved damage

![Tesla Mod](resources/teslamod.gif)

## Console

A console is available to developers for debugging purposes. Type `help` in the console to see the list of commands.

## Menu

As more features are added to the cheat, there will soon be no remaining keys to use. The menu allows the user to toggle/modify low-priority features. The following features can be toggled via the menu.

- [Stealth](#Stealth)
- [PlayerESP](#PlayerESP)
- [FakeCrosshair](#FakeCrosshair)
- [NetworkDesync](#NetworkDesync)
- Unload the cheat permanently

## Binds

| Action  | Shortcut |
| ------- | -------- |
| Toggle [Console](#Console) | ` |
| [RectifyOrientation](#RectifyOrientation) | \ |
| Increase [NoClip](#NoClip) Speed | 1 |
| Decrease [NoClip](#NoClip) Speed | 2 |
| Toggle/cycle through [TeslaField](#TeslaMod) | F5 |
| [HIDDEN] | F6 |
| Toggle/cycle through [Voodoo](#Voodoo) | F7 |
| Toggle [Menu](#Menu) | F8 |
| Toggle [NoClip](#NoClip) | F9 |
| Toggle [Freecam](#Freecam) | F10 |
| [SelfDestruct](#SelfDestruct) | F12 |
| Trigger [Aimbot](#Aimbot) | Control |
| Pause all cheats | Pause|

## Settings

Parameters can be adjusted in [HaxSettings](https://github.com/winstxnhdw/rc15-hax/blob/master/rc15-hax/Scripts/Main/HaxSettings.cs) but you will have to re-build the code with the `--dev` flag.

```bash
launch.sh --dev
```

Features consist of abilities and mods.

## Abilities

### Aimbot

Snaps the crosshair to the closest player's centre of mass on screen.

![Aimbot](https://github.com/winstxnhdw/rc15-hax/blob/master/resources/aimbot.gif)

### NoClip

Move anywhere and phase through walls. Non-kinematic rigid bodies will still detect collisions against you.

![NoClip](https://github.com/winstxnhdw/rc15-hax/blob/master/resources/noclip.gif)

### Phantom

On activation, you leave your body in its place and become a phantom. In this state, you can travel anywhere, phase through walls, while no one can see you. On deactivation, your real body teleports to your phantom's position.

![Phantom](https://github.com/winstxnhdw/rc15-hax/blob/master/resources/phantom.gif)

### PlayerESP

A box that reveals every player's position along with their distance away from you.

### RectifyOrientation

Instantly rectify your machine's orientation.

### FakeCrosshair

A fake crosshair. Useful when using Plasma Cannons.

## Mods

### NoFog

- Removes the infamous fog and increases the view distance

### NoCameraShake

- Disable all camera shake

### RoofSpawn

- Spawn on top of the roof when you enter a match, out of sight from everyone
- The bots are unable to detect you when you are on the roof

### AerofoilMod

- Increased max carrying mass

### JetMod

- Increases the force production of the jet

### RotorMod

- Remove drift acceleration
- Increased max carrying mass.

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

![SMG Mod](https://github.com/winstxnhdw/rc15-hax/blob/master/resources/smgmod.gif)

### PlasmaMod

- Use up to twelve plasma cannons at once
- Improved projectile speed
- Improved projectile range

### RailMod

- Remove reload delay
- Remove fire delay

![Rail Cannon Mod](https://github.com/winstxnhdw/rc15-hax/blob/master/resources/showcase.gif)

# Console

A console is available to developers for debugging purposes. Type `help` in the console to see the list of commands.

# Binds

- `Backquote` to toggle the [Console](#Console)
- `Backslash` to trigger [RectifyOrientation](#RectifyOrientation)
- `1` to decrease NoClip speed
- `3` to increase NoClip speed
- `F9` to toggle [NoClip](#NoClip)
- `F10` to toggle [Phantom](#Phantom)
- `F11` to toggle [FakeCrosshair](#FakeCrosshair)
- `Ctrl` hold to trigger [Aimbot](#Aimbot)
- `Pause` to pause all cheats
- `End` to unload the cheat permanently

# Settings

Parameters can be adjusted in [HaxSettings](https://github.com/winstxnhdw/rc15-hax/blob/master/rc15-hax/Scripts/Static/HaxSettings.cs) but you will have to re-build the code with the `--dev` flag.

```bash
launch.sh --dev
```

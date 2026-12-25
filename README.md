# Sword Environment Collision — Ocarina of Time (Switch 2)

An ExeFS-only code mod for *The Legend of Zelda: Ocarina of Time* (Nintendo Switch 2) that causes Link's melee weapons to **stagger/recoil against solid environment walls** using the same `GuardJustRepelled` (`"CutReverse"`) reaction triggered when hitting a parrying enemy.

## Features
- **Enemy-Parry Stagger on Wall Impact:** Hitting a wall mid-swing triggers `ExecutePlayerReactionGuardJustRepelled` (`"CutReverse"` + `"PlayerGuard"` rumble/feedback and root-motion knockback).
- **Weapon Scope:** Applies to **all swords** (Kokiri Sword, Master Sword, Giant's Knife, Biggoron's Sword), **Deku Stick**, and **Megaton Hammer**, while excluding non-melee C-items.
- **Active-Attack-Only Gating:** Only triggers while Link is executing a melee attack (`BasicAttack`, `JumpAttack`, `DodgeAttack`, etc.) — running, walking, or idling near walls with a weapon unsheathed never triggers false collisions.
- **Gameplay Safeguards:**
  - **Floor & Stair Clearance:** Casts a horizontal ray at blade-tip height and ignores tips below `player.y + 0.30f`, avoiding false staggers on floors, slopes, stairs, and Jump Attack ground slams.
  - **Enemy/Actor Priority:** Skips wall recoil on frames where the weapon's attack sensor hit an enemy, pot, bush, or switch.
  - **Spin Attack Exemption:** Preserves vanilla's Spin Attack (`SpinAttack` `0x75` / `ChargeAttack` `0x77`) exemption so charged spins do not snag awkwardly in tight corridors.
- **ExeFS-Only:** Zero RomFS edits — compatible with texture, model, and HUD mods.

## Supported Versions
| Game | Title ID | Version | NSO Build ID | Source Patch |
|---|---|---|---|---|
| The Legend of Zelda: Ocarina of Time (Switch 2) | `0400486024DEC000` | **1.1.1** (`v131072`) | `E0F3CCFAF50065AE4EA01EB5AEB13B1A45DA3348` | [src/1.1.1.pchtxt](src/1.1.1.pchtxt) |

## Installation

### Longshot (v4.3+)
Longshot v4.3+ natively applies ExeFS `.pchtxt` patches during build:
1. Open your Longshot profile's `mods/` folder (e.g. `Longshot/data/profiles/default/mods/`).
2. Extract the `SwordEnvironmentCollision/` folder from the release zip into `mods/` (so you have `mods/SwordEnvironmentCollision/exefs/1.1.1.pchtxt`).
3. Open **Longshot Launcher** → **Mods** tab, enable **SwordEnvironmentCollision**, and rebuild when prompted so Longshot recompiles the patched functions into the game executable.

### Other Recomps **(Not Maintained)**:
Should work on other recomp projects targeting the same game version (`1.1.1` / `v131072`) with ExeFS `.pchtxt` support.

## How It Works
1. **Reaction Hook (`main+0x0082BE60`, VMA `0x8084be60`):** Inside `SelectorPlayerSchedulerReaction::selectChild`, replaces the `playerComp->flags_30 & 0x80` test (`ldrb w8, [x20, #0x30]; tbnz w8, #7, 0x8084c134`) with a call to `check_sword_env_collision` (`bl 0x83c66200; cbnz w0, 0x8084c134`).
2. **Environment Collision Helper (`main+0x03C46200`, VMA `0x83c66200`, 440 bytes):** Placed in the unused zero-filled `.text` tail padding (`0x83c661d0..0x83c67000`):
   - Preserves vanilla `playerComp->flags_30 & 0x80` recoil.
   - Requires an active melee attack `ActionId` (`0x70..0x74`, `0x76`, `0x78`, `0x7c`, `0x7d`, or `0xf2`, excluding `0x75`/`0x77` Spin Attack and all non-attack movement states).
   - Verifies a drawn melee weapon (`isWeaponDrawn` at `0x804c8a60`) for slot 0 (swords) or slot 1 with `equippedItemId == 0` (Deku Stick) or `7` (Megaton Hammer).
   - Checks `hasWeaponSensorHit` (`0x804ca590`) to preserve actor/enemy-hit priority.
   - Queries the weapon tip world transform via `getWeaponTipMtx` (`0x80e87c40`), enforces `tip.y >= player.y + 0.30f`, builds a player-excluding filter via `getRayCastFilter` (`0x803f2dd0`), and casts a horizontal ray against static environment geometry (layer group `0x1a`) via `castRay` (`0x8061f750`).

# Sword Environment Collision — Ocarina of Time (Switch 2)

An ExeFS-only code mod for *The Legend of Zelda: Ocarina of Time* (Nintendo Switch 2) that causes Link's melee weapons to **stagger/recoil against solid environment walls** using the same `GuardJustRepelled` reaction triggered when hitting a parrying enemy.

## Features
- **Enemy-Parry Stagger on Wall Impact:** Hitting a wall mid-swing triggers `ExecutePlayerReactionGuardJustRepelled` (`"CutReverse"` for swords/hammer, `"GuardBreak"` for Deku Stick, plus `"PlayerGuard"` haptic rumble and backward root-motion knockback).
- **Weapon Scope:** Applies to **all swords** (Kokiri Sword, Master Sword, Giant's Knife, Biggoron's Sword), **Deku Stick**, and **Megaton Hammer**, while excluding non-melee C-items.
- **Active-Attack-Only Gating:** Only triggers while Link is executing a melee attack (`BasicAttack`, `JumpAttack`, `DodgeAttack`, etc.) — running, walking, or idling near walls with a weapon unsheathed never triggers false collisions.
- **Stair, Slope & Gameplay Safeguards:**
  - **Vertical-Wall Normal Filter:** Inspects the raycast `hitNormal.y` and ignores walkable ramps, slopes, and ramp-based stairs (`|hitNormal.y| > 0.35f`).
  - **Sword-Only 85% Raycast Tip Pullback:** Pulls the environment raycast endpoint back to 85% of the link-to-tip distance for swords (slot `0`) to prevent stair-riser and doorway grazing, while retaining **100% of the sword's real combat hitbox**. Deku Stick and Megaton Hammer keep 100% ray length.
  - **Floor Clearance:** Ignores tips below `player.y + 0.30f` to avoid false staggers on floors and Jump Attack ground slams.
  - **Enemy/Actor Priority:** Skips wall recoil on frames where the weapon's attack sensor hit an enemy, pot, bush, or switch.
  - **Spin Attack Exemption:** Keeps Spin Attack (`SpinAttack` `0x75` / `ChargeAttack` `0x77`) exempt.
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
1. **Reaction Hook (`main+0x0082BE60`, VMA `0x8084be60`):** Inside `SelectorPlayerSchedulerReaction::selectChild`, replaces the `playerComp->flags_30 & 0x80` check with `bl 0x83c66200; cbnz w0, 0x8084c134`.
2. **Deku Stick Recoil Animation Hook (`main+0x027FB148`, VMA `0x8281b148`):** Inside `ExecutePlayerReactionGuardJustRepelled::enter_`, redirects `PlayerComponent_requestAnimState` to `0x83c66500`, substituting `"GuardBreak"` (`0x849e7468`) when Deku Stick is active (`equippedItemId == 0` and slot `0` is not drawn) so Deku Stick plays a full stagger/knockback animation.
3. **Environment Collision Helper (`main+0x03C46200`, VMA `0x83c66200`, 628 bytes):**
   - Preserves vanilla `playerComp->flags_30 & 0x80` recoil.
   - Requires an active melee attack `ActionId` (`0x70..0x74`, `0x76`, `0x78`, `0x7c`, `0x7d`, or `0xf2`) and a drawn melee weapon (`0x804c8a60`) in slot `0` (swords) or slot `1` (`DekuStick = 0` / `Hammer = 7`).
   - Preserves actor/enemy-hit priority (`0x804ca590`), enforces `tip.y >= player.y + 0.30f`, applies 85% tip pullback for swords only, casts a horizontal ray into a stack-local `RayCast` via `Physics_castRay` (`0x8061f750`), and filters out ramps/stairs where `|hitNormal.y| > 0.35f`.

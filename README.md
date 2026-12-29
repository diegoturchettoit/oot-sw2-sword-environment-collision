# Sword Environment Collision — Ocarina of Time (Switch 2)

An ExeFS-only code mod for *The Legend of Zelda: Ocarina of Time* (Nintendo Switch 2) that causes all of Link's melee weapons to **stagger/recoil against solid environment walls** using the same `GuardJustRepelled` (`"CutReverse"`) reaction triggered when hitting a parrying enemy.

## Features
- **Enemy-Parry Stagger & Impact Sound on Wall Collision:** Hitting a wall mid-swing triggers `ExecutePlayerReactionGuardJustRepelled` (`"CutReverse"` + `"PlayerGuard"` haptic rumble and root-motion knockback) and emits the game's native `HitReaction` guard-impact sound effect at the wall hit point (metallic guard clang for swords & Megaton Hammer; Deku Stick weapon impact for Deku Stick, without double-playing on real enemy blocks). Deku Stick also sets the AS blackboard `WeaponType` to `SmallSword` (`1`) so it plays Young Link's exact compact Kokiri Sword `"CutReverse"` recoil.
- **Targeted Weapons (All 7 Melee Weapons):**
  - **Slot 0 (Swords):** Kokiri Sword, Master Sword, Giant's Knife, Broken Giant's Knife, Biggoron's Sword
  - **Slot 1 (Melee C-Items):** Deku Stick, Megaton Hammer
  - *(Non-melee C-items — Slingshot, Bow, Boomerang, Hookshot, Longshot, Bombs, Bombchu, Deku Nuts, Bottles, Ocarina, Magic — are excluded.)*
- **Active-Hitbox & Forward-Hemisphere Gating (Back-to-Wall Protection):**
  - **Active Hitbox Window:** Requires both an active melee attack `ActionId` (`BasicAttack`, `JumpAttack`, `DodgeAttack`, etc.) **and** an active weapon hitbox (`AttackComponent->activeAttackMask != 0`) — wind-up (backswing), recovery (follow-through), and running/idling unsheathed never trigger false collisions.
  - **Forward-Hemisphere (±90°) Filter:** Compares the weapon tip's horizontal offset against Link's facing direction (`PlayerComponent_getForwardDir`) and ignores tips behind Link's shoulders (`dot <= 0`), so attacking with your back against a wall never snags on the rear wall.
- **Stair, Slope & Gameplay Safeguards:**
  - **Two-Ray Wall-Height Check (`tip.y` & `tip.y + 0.45m`):** When the primary horizontal ray hits a vertical surface, a second confirmation ray is cast `0.45m` higher — stepped stair risers and low curbs miss in open air above the stairs, while true vertical walls hit both rays.
  - **Vertical-Wall Normal Filter:** Inspects `PhysicsRayCast.hitNormal.y` and ignores walkable ramps and slopes (`|hitNormal.y| > 0.35f`).
  - **Uniform 75% Raycast Pullback:** Pulls the horizontal environment raycast endpoint to `75%` of the link-to-tip distance for all 7 melee weapons while retaining **100% of every weapon's real combat hitbox**.
  - **Floor Clearance:** Ignores tips below `player.y + 0.30f` to avoid false staggers on floors and Jump Attack ground slams.
  - **Enemy/Actor Priority & Spin Attack Exemption:** Skips wall recoil when the weapon's attack sensor hit an enemy/pot/bush/switch, and keeps Spin Attack (`0x75` / `0x77`) exempt.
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
2. **Deku Stick `"CutReverse"` Recoil Hook (`main+0x027FB148`, VMA `0x8281b148`):** Inside `ExecutePlayerReactionGuardJustRepelled::enter_`, redirects `PlayerComponent_requestAnimState` to `0x83c66540`. When Deku Stick is active (`equippedItemId == 0` and slot `0` is not drawn), it sets `ASBlackboard::setInt(bb, playerComp->asParamIdWeaponType, WEAPON_TYPE_SMALL_SWORD)` before tail-calling `0x80953270` with `"CutReverse"`.
3. **Environment Collision Helper (`main+0x03C46200`, VMA `0x83c66200`, 788 bytes):**
   - Preserves vanilla `playerComp->flags_30 & 0x80` recoil (bypassing wall SFX so real enemy blocks never double-play).
   - Requires an active melee attack `ActionId` (`0x70..0x74`, `0x76`, `0x78`, `0x7c`, `0x7d`, or `0xf2`), an active attack hitbox (`AttackComponent` at `+0x410`, `activeAttackMask` at `+0x174 != 0`), and a drawn melee weapon (`0x804c8a60`) in slot `0` (all swords) or slot `1` (`DekuStick = 0` / `Hammer = 7`).
   - Preserves actor/enemy-hit priority (`0x804ca590`), enforces `tip.y >= player.y + 0.30f`, rejects weapon tips behind Link's facing direction (`PlayerComponent_getForwardDir` `0x82e98500`, `dot <= 0`), applies `75%` horizontal ray pullback uniformly, confirms wall height with two horizontal rays (`tip.y` and `tip.y + 0.45f`) via `Physics_castRay` (`0x8061f750`) with `|hitNormal.y| <= 0.35f`, and invokes the wall-impact SFX helper on confirmed wall hits.
4. **Wall-Impact Sound Helper (`main+0x03C46640`, VMA `0x83c66640`, 544 bytes):**
   - Builds a stack-local `HitReactionEmitArg` with `HitReactionType = "Guard"` (`0x83f19860`) and `SoundTargetAffiliation = "Enemy"` (`0x83f197e8`) via `HitReaction_lookupXLinkProp` (`0x82e4f680`), sets `HitWeaponType = SwordMaster (1)` / `SoundMaterial = Metal (6)` for swords & Megaton Hammer (or `HitWeaponType = DekuStick (5)` / `SoundMaterial = Stone (3)` for Deku Stick), and emits 3D spatial audio at `hitPos` through `ContactSoundEmitter::emit` (`0x807e76a0`).

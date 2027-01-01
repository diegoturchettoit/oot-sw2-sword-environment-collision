# Sword Environment Collision — Ocarina of Time (Switch 2)

An ExeFS-only code mod for *The Legend of Zelda: Ocarina of Time* (Nintendo Switch 2) that causes all of Link's melee weapons to **stagger/recoil against solid environment walls** using the same `GuardJustRepelled` (`"CutReverse"`) reaction triggered when hitting a parrying enemy, paired with per-sword wall-impact audio and a distinct audio cue when striking bomb-destructible walls and boulders.

## Features
- **Enemy-Parry Stagger on Wall Collision:** Hitting a solid wall mid-swing triggers `ExecutePlayerReactionGuardJustRepelled` (`"CutReverse"` + `"PlayerGuard"` haptic rumble and root-motion knockback). Deku Stick sets the AS blackboard `WeaponType` to `SmallSword` (`1`) so it plays Young Link's compact Kokiri Sword `"CutReverse"` recoil.
- **Per-Sword Wall-Impact & Bombable-Surface Audio:**
  - **Swords vs. Normal Walls:** Emits each sword's distinct metallic wall-impact clip directly via `ReactionHit` SLink2 (`mode = 1`, positioned at the 3D wall-impact point): `Hit_Mukou_AdditionalSword_Kokiri_01`, `Master_01`, `Giant_01`, or `Broken_01` (without double-playing on real enemy blocks).
  - **Swords vs. Bomb-Destructible Walls & Boulders:** Detects bomb-destructible obstacles (excluding hammer-only boulders) and plays `Hit_Mukou_AdditionalSword_Broken_01` so bombable secrets can be identified by ear.
  - **Deku Stick:** Plays `Hit_Obj_DekuStick` (`SoundMaterial = Stone`) on normal walls and `Guard` → `Guard_01` (`SE_ReactionHit_Guard_MetalShield00`, `SoundMaterial = Metal`) on bombable surfaces via `ContactSoundEmitter::emit`.
- **Targeted Weapons (All 7 Melee Weapons):**
  - **Slot 0 (Swords):** Kokiri Sword, Master Sword, Giant's Knife, Broken Giant's Knife, Biggoron's Sword
  - **Slot 1 (Melee C-Items):** Deku Stick, Megaton Hammer
  - *(Non-melee C-items — Slingshot, Bow, Boomerang, Hookshot, Longshot, Bombs, Bombchu, Deku Nuts, Bottles, Ocarina, Magic — are excluded.)*
- **Back-to-Wall & Gameplay Safeguards:**
  - **Active Attack Action Gating:** Requires an active melee attack `ActionId` (`BasicAttack`, `LargeAttack`, `JumpAttack`, `DodgeAttack`, `ThrustAttack`, `InterruptHammer`, etc.) — running or idling unsheathed never triggers collisions, and Spin Attack (`0x75` / `0x77`) remains exempt.
  - **Forward-Hemisphere (±90°) Filter:** Compares the weapon tip's horizontal offset against Link's facing direction (`PlayerComponent_getForwardDir`) and ignores tips behind Link's shoulders (`dot <= 0`), so attacking with your back against a wall never snags on the rear wall.
  - **Two-Ray Wall-Height Check (`tip.y` & `tip.y + 0.45m`):** Confirms a true vertical wall with a second ray `0.45m` higher so stepped stair risers and low curbs miss in open air above the stairs.
  - **Vertical-Wall Normal Filter:** Ignores walkable ramps and slopes (`|hitNormal.y| > 0.35f`).
  - **Uniform 75% Raycast Pullback:** Pulls the horizontal environment raycast endpoint to `75%` of the link-to-tip distance for all 7 melee weapons while retaining **100% of every weapon's real combat hitbox**.
  - **Floor Clearance & Enemy Priority:** Ignores tips below `player.y + 0.30f` and yields to real enemy/actor weapon sensor hits (while still allowing bombable walls/boulders with a `Tg` sensor to recoil and play the bombable cue).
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
All 5 code caves are placed exclusively in untouched 28-byte `.text` alignment zero-padding slots (with the 4 SLink2 key strings in `.rodata` trailing zero-padding at `main+0x0484C800`), leaving `main+0x03C46000..0x03C47000` completely untouched for full compatibility with **Longshot**, **Lichii** (including built-in Dynamic FPS / FPS Unlock / Texture Pool / Text Speed / Epona Jump), and other merged ExeFS mods.

1. **Reaction Hook (`main+0x0082BE60`, VMA `0x8084be60`):** Inside `SelectorPlayerSchedulerReaction::selectChild`, replaces the `playerComp->flags_30 & 0x80` check with `bl 0x81b16aa4; cbnz w0, 0x8084c134`.
2. **Deku Stick `"CutReverse"` Recoil Hook (`main+0x027FB148`, VMA `0x8281b148`):** Inside `ExecutePlayerReactionGuardJustRepelled::enter_`, redirects `PlayerComponent_requestAnimState` to Cave 2 (`0x81b18f64`, 7 × 28-byte slots). When Deku Stick is active (`equippedItemId == 0` and slot `0` is not drawn), it sets `ASBlackboard::setInt(bb, playerComp->asParamIdWeaponType, WEAPON_TYPE_SMALL_SWORD)` before tail-calling `0x80953270` with `"CutReverse"`.
3. **Cave 1 — Environment Collision Helper (entry `main+0x01AF6AA4`, VMA `0x81b16aa4`, 37 × 28-byte slots):**
   - Preserves vanilla `playerComp->flags_30 & 0x80` recoil (bypassing wall SFX so real enemy blocks never double-play).
   - Validates active melee attack `ActionId`, drawn slot `0` (swords) or slot `1` (Deku Stick / Megaton Hammer), `tip.y >= player.y + 0.30f`, forward-hemisphere (±90°) filter (`0x82e98500`), 75% pullback, and two-ray wall-height confirmation (`tip.y` and `tip.y + 0.45f`, `|hitNormal.y| <= 0.35f`) via `Physics_castRay` (`0x8061f750`).
   - Classifies the hit surface via Cave 4, resolves the equipped sword timbre via Cave 5, and calls Cave 3 to emit the wall-impact sound.
4. **Cave 3 — Wall-Impact Sound Helper (entry `main+0x01DFCA04`, VMA `0x81e1ca04`, 41 × 28-byte slots; strings in `.rodata` `main+0x0484C800`):**
   - **Swords & Hammer:** Resolves the `"ReactionHit"` actor from `ContactSoundEffectMgr::actorListHead` (`0x84ca29b8`), emits the exact `Hit_Mukou_AdditionalSword_*_01` SLink2 leaf via `XLinkComponent_searchAndEmit` (`0x8045fd50`, `mode = 1`), and sets the emitted SLink2 event's 3D world position to `hitPos`.
   - **Deku Stick:** Emits via `ContactSoundEmitter::emit` (`0x807e76a0`) with `HitIneffectual___Object` + `SoundMaterial = Stone (3)` on normal walls, and `GuardArrow___Player` + `SoundMaterial = Metal (21)` on bombable surfaces.
5. **Cave 4 — Bomb-Destructible Surface Check (entry `main+0x01AF9CE4`, VMA `0x81b19ce4`, 19 × 28-byte slots):**
   - Resolves `hitRigidBody->userData (+0x108)` → `ActorUserData` → `Actor*` → `LifeComponent (+0x2b8)` → `DamageParameters` → `AttackTypeDamageRates` (`0x804a6f30`) and returns `true` when `DamageRates[Bomb] > 0.0f` and either `DamageRates[Normal] <= 0.0f` or `ShatterParam` requires bombs (excluding hammer-only boulders).
6. **Cave 5 — Equipped Sword Timbre Lookup (entry `main+0x01AFC244`, VMA `0x81b1c244`, 7 × 28-byte slots):**
   - Resolves slot `0`'s equipped weapon actor (`0x8022e220`) and maps `WeaponComponent` type/subtype (`0x82d2e8b0`, `0x82d2a870`) to `HitWeaponType` (`Kokiri = 0`, `Master = 1`, `Biggoron/Giant = 3`, `Broken = 4`).

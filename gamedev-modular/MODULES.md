# Module registry

Cross-project database of game modules built under `gamedev-modular`. Purpose:
identify an existing module for reuse before writing a new one.

This file is the source of truth for what exists. `SKILL.md` holds the rules;
this file holds the inventory. Kept separate so a long inventory never bloats
every skill activation.

## How to use this file

**Before building any game system, search this registry.** Match on the purpose
column first, then read the entry. Three outcomes:

1. **Reuse.** A module fits. Copy or reference it and wire it through the game
   layer. Do not rebuild what already exists.
2. **Extend.** A module nearly fits. Extend it in place, keep the existing API
   source-compatible where possible, and update its entry below.
3. **Build.** Nothing fits. Build a new module, then register it here in the
   same change.

**After building or changing any module, update its entry here.** An entry that
drifts from the code is worse than no entry: it sends the next agent to the
wrong place.

## Registry

Status: `verified` means the reuse check passes and standalone tests are green.

Paths are relative to the project root that holds the module:

| Project root | Modules |
|---|---|
| `/run/media/zwalaf/nvmeL/workspace/dual-wield-arpg` | the ARPG entries, plus a copy of `SaveCodec` |
| `/run/media/zwalaf/nvmeL/workspace/hero-siege-modules` | the Hero Siege rebuild (`Modules/`) |
| `/run/media/zwalaf/nvmeL/workspace/crosscode-modules` | the CrossCode-derived modules (`Assets/Modules/`) |

When a module is copied into a second project, add that project root to the
table above rather than editing the path column.

| Module | What it does | Path | Engine surface | Depends on | Status |
|---|---|---|---|---|---|
| `Weapon` | Weapon identity, damage, attack family and elemental affinity, plus a catalog lookup. | `Assets/Modules/Weapon` | ScriptableObject config only | none | verified |
| `Combat` | Turns a stream of dual-wield presses into combo moves, gated by weapon level. Holds the combo ladders. | `Assets/Modules/Combat` | ScriptableObject config only | none | verified |
| `Controls` | Publishes raw player intent once per frame. Only module that knows about input devices. | `Assets/Modules/Controls` | Unity Input System adapter | none | verified |
| `Locomotion` | Moves a body on the ground plane and turns it to a heading. No camera, no input, no weapons. | `Assets/Modules/Locomotion` | `CharacterController` adapter | none | verified |
| `IsometricCamera` | Fixed orthographic 2.5D isometric view that follows a target and zooms. | `Assets/Modules/IsometricCamera` | `Camera` adapter | none | verified |
| `Progression` | Item experience, level unlocks, traits and gear loadout. | `Assets/Modules/Progression` | ScriptableObject config only | none | verified |
| `Bestiary` | Monster identity, stats and the loot table id a death rolls, plus the champion roll, its stat modifiers and loot boost. | `Assets/Modules/Bestiary` | ScriptableObject config only | none | verified |
| `Waves` | Wave composition and the rest interval between waves. | `Assets/Modules/Waves` | ScriptableObject config only | none | verified |
| `Loot` | Drop tables and the roll that turns a kill into items. | `Assets/Modules/Loot` | ScriptableObject config only | none | verified |
| `Npc` | NPC trade offers, kill quests and quest progress. | `Assets/Modules/Npc` | ScriptableObject config only | none | verified |
| `SaveCodec` | Save payload codec: `base64(zlib(xor(words)))`. Owns the wire format, not the key or the meaning. | `Modules/SaveCodec` | ScriptableObject config only | none | verified |
| `Depth` | The depth gating rule: an inclusive range and a filter over a caller's collection. | `Assets/Modules/Depth` | none, pure value types | none | verified |
| `Effects` | Timed buffs and debuffs on one target: lifetime, exclusive stacking groups, rank scaling, composition into one delta. | `Assets/Modules/Effects` | ScriptableObject config only | none | verified |
| `Affixes` | Procedural magic items: rarity roll, depth-gated prefix and suffix rolls, composed name, combined stat bonuses, and item sets that pay 2/4/6-piece completion bonuses. | `Assets/Modules/Affixes` | ScriptableObject config only | none | verified |
| `Naming` | Compound display names from word lists: start word, end word, optional honorific. | `Assets/Modules/Naming` | ScriptableObject config only | none | verified |
| `Quests` | Quest patterns with tokens in braces, filled from the facts of one offer. Goal stated as fields, never parsed from prose. | `Assets/Modules/Quests` | ScriptableObject config only | none | verified |
| `Dungeon` | Procedural levels from a recipe: rooms, corridors, loops, pits, stairs, thinning. Connectivity is preserved by construction. | `Assets/Modules/Dungeon` | ScriptableObject config only | none | verified |
| `Damage` | Hit chance from ratings, crit chance from base + dexterity + skill rank (clamped), then what lands after flat soak and a per-flavour multiplier. A crit multiplies rolled damage before the soak. | `Assets/Modules/Damage` | ScriptableObject config only | none | verified |
| `Spellcasting` | Whether a cast may start: school, target kind, cost, cast time, range, requirements, alignment. Plus the roll that says if it takes hold. | `Assets/Modules/Spellcasting` | ScriptableObject config only | none | verified |
| `Ai` | What a creature does about a threat: perception radii, awareness state, tactics, bravery. Plus follower placement. | `Assets/Modules/Ai` | ScriptableObject config only | none | verified |
| `Animation` | Named animation states with speed and frame count, event keys on frames, and a clock that reports the keys it passes. | `Assets/Modules/Animation` | ScriptableObject config only | none | verified |
| `Tileset` | Which tile variant goes on a square: weighted variants per layer, autotile shape masks, fallbacks. | `Assets/Modules/Tileset` | ScriptableObject config only | none | verified |
| `Inventory` | The pack: item stacks, capacity, the charges a usable item spends, and consuming one item at a time. Quantities only. | `Assets/Modules/Inventory` | ScriptableObject config only | none | verified |
| `Melee` | How far a swing reaches, how wide its arc is, how fast it comes, and what it rolls for. | `Assets/Modules/Melee` | ScriptableObject config only | none | verified |
| `DualWield` | Whether two weapons may be held, what the off hand is worth, and which hand swings next. | `Assets/Modules/DualWield` | none, pure logic | none | verified |
| `StatRoll` | A stat rolled between two ends, lifted by a per-level bonus. | `Assets/Modules/StatRoll` | none, pure value types | none | verified |
| `Identify` | Which item kinds the player has revealed, and what an unrevealed item hides. | `Assets/Modules/Identify` | none, pure logic | none | verified |
| `Sockets` | Gems pressed into item sockets, and the combined bonus they grant. | `Assets/Modules/Sockets` | ScriptableObject config only (gem tiers: typeKey, tier, minDepth, displayName) | none | verified |
| `Merchants` | What a shop stocks at its level, and what changes hands at what price. | `Assets/Modules/Merchants` | ScriptableObject config only | none | verified |
| `Particles` | One authored particle look: birth, motion, flipbook and death, as pure data. | `Assets/Modules/Particles` | ScriptableObject config only | none | verified |
| `Triggers` | Level things that react to proximity or to being hit, and report what changed. | `Assets/Modules/Triggers` | ScriptableObject config only | none | verified |
| `Audio` | Which sound goes with which event, and how loud it is where the listener stands. Plus two sources fading for music. | `Assets/Modules/Audio` | ScriptableObject config, AudioSource views | none | verified |
| `Scatter` | Where a bunch of props lands, and how each is spun and sized. | `Assets/Modules/Scatter` | none, pure geometry | none | verified |
| `Dialogue` | Greetings a character says, and the hint pool the game shows. Wording stays in the game's own tables. | `Assets/Modules/Dialogue` | ScriptableObject config only | none | verified |
| `Settings` | The settings a game exposes: what each one is, where its bounds are, and what its value is now. | `Assets/Modules/Settings` | none, pure logic | none | verified |
| `Playlist` | The music queue: which track plays next under in-order, repeat or shuffle. Plus which zone's music plays and the crossfade between zones. | `Assets/Modules/Playlist` | none, pure logic | none | verified |
| `CameraPaths` | A route the camera flies: timed marks, easing between them, and where it is at any moment. | `Assets/Modules/CameraPaths` | none, pure logic | none | verified |
| `Transfer` | The rules of moving quantities between two storages: what changes hands, and all-or-nothing moves. | `Assets/Modules/Transfer` | none, pure logic | none | verified |
| `World` | The map: which places exist, which reach which, what sits at each depth, and the act grouping over those depths. | `Assets/Modules/World` | ScriptableObject act catalog (Config/World) | World.Adapters | verified |
| `SaveNaming` | What a save file may be called: the rules a name must pass before it reaches the disk. | `Assets/Modules/SaveNaming` | none, pure logic | none | verified |
| `Fishing` | What a cast lands: the catches a depth allows, drawn by weight, and the cast-wait-reel timing game. | `Assets/Modules/Fishing` | `CatchTableAsset` (ScriptableObject) | `entries` (itemId, weight, minDepth, maxDepth) | verified |
| `Entitlements` | What the player owns, and which content that opens. | `Assets/Modules/Entitlements` | none, pure logic | none | verified |
| `Summons` | The creatures a player has called up: the roster, the cap and the lifetimes. | `Assets/Modules/Summons` | none, pure logic | none | verified |
| `Achievements` | What the game counts the player towards, and what that unlocks. | `Assets/Modules/Achievements` | none, pure logic | none | verified |
| `Projectiles` | One bolt in flight: how it finds its way, how fast it turns, and when it expires; plus pure arrow travel with a hit predicate. | `Assets/Modules/Projectiles` | `ArrowProjectile` (MonoBehaviour) adapter | none | verified |
| `SkillRanks` | What a character is good at, how far each skill has come, and what a rank is worth; plus the three-branch skill tree per class. | `Assets/Modules/SkillRanks` | ScriptableObject config only | none | verified |
| `Archetypes` | One way to start a character: base stats, growth per level, and what it becomes; plus the playable classes and their starting blocks. | `Assets/Modules/Archetypes` | ScriptableObject config only | none | verified |
| `Durability` | How a worn thing holds up: the count, the state, and what a repair puts back. | `Assets/Modules/Durability` | none, pure logic | none | verified |
| `Lineage` | The family tree: who descended from whom, and which generation they sit at; plus the retirement inheritance rules. | `Assets/Modules/Lineage` | none, pure logic | none | verified |
| `Revive` | Death's choices after a fall: the revive options (stand up where you fell, wake up in town, give the run up) and the "Choose Your Fate" fates (resurrect, retire, new game), each priced and resolved. | `Assets/Modules/Revive` | none, pure logic | none | verified |
| `BallThrow` | One thrown ball in flight: steering behaviors, surface bounces, redirect triggers, target hits. | `Assets/Modules/BallThrow` | ScriptableObject config only | none | verified |
| `ElementMode` | Elemental modes with per-mode stats and the overload gauge that force-reverts to Neutral. | `Assets/Modules/ElementMode` | ScriptableObject config only | none | verified |
| `Circuit` | Spend points on a tree of nodes per branch: level gates, parent gating, skill and stat rewards. | `Assets/Modules/Circuit` | ScriptableObject config only | none | verified |
| `Fame` | Fame from kills and quests, renown ranks with thresholds, the gold-for-renown exchange, and the rank gate query. | `Assets/Modules/Fame` | none, pure logic | none | verified |
| `ZoomCycle` | The cycle a toggle key walks through three view states: off, normal, zoomed, back to off. | `Assets/Modules/ZoomCycle` | none, pure logic | none | verified |
| `Poison` | One target's damage-over-time poison: tick cadence on a fake clock, apply-or-refresh, expiry, cure. | `Assets/Modules/Poison` | none, pure logic | none | verified |
| `Hud` | The always-visible HUD: bars, counters and spell slots as a snapshot the game layer computes once per frame. | `Assets/Modules/Hud` | uGUI `Canvas` views (`HudCanvas` and the views it drives) | none | verified |
| `Travel` | What a use of a one-use travel charm does: travel and spend the charge, no-op at home, nothing when spent. | `Assets/Modules/Travel` | none, pure logic | none | verified |
| `Enchanting` | Buying affix power for gold: quote the price, add a fresh affix at a rolled tier or lift a carried one a tier. | `Assets/Modules/Enchanting` | ScriptableObject config only | none | verified |
| `Pet` | The companion pet's lifecycle: health with flee-at-threshold (cannot die), timed sell trip with gold return, timed creature transformations with stat deltas. | `Assets/Modules/Pet` | none, pure logic | none | verified |
| `Stamina` | The running economy: a pool that drains while running and regenerates walking or idle, exhaustion gate with hysteresis, run toggle with CTRL override. | `Assets/Modules/Stamina` | none, pure logic | none | new |
| `Interactables` | Walk-up dungeon interactables (fountains, shrines) and breakable loot containers: charge bookkeeping, clamped restores, a timed blessing window, and the container break seam. | `Assets/Modules/Interactables` | ScriptableObject config only | none | verified |
| `Gambling` | A gambler's fixed-price draw: an item type and rarity rolled from a band's skewed weights, handed over as a mystery. | `Assets/Modules/Gambling` | ScriptableObject config only | none | verified |
| `StatAllocation` | Level-up point allocation: levels grant points, spends stay pending until a confirm, a pending spend is undoable, and no path spends one point twice. | `Assets/Modules/StatAllocation` | none, pure logic | none | verified |

Every module keeps its core compiled with `noEngineReferences`, so the logic
ports to another engine and its tests run without a scene.

---

## Entries

### Weapon

**Purpose.** Everything the game knows about one weapon. Knows nothing about
combat, input or the scene.

**Public API** (`Game.Modules.Weapon`):
- `WeaponDefinition` — `Id`, `DisplayName`, `Damage`, `AttackType`, `Element`,
  `Ranged` (the ranged attack family, or null).
- `WeaponAttackType` — `Melee`, `Projectile`, `Spell`, `Ranged`.
- `Element` — `None`, `Physical`, `Fire`, `Frost`, `Lightning`, `Arcane`.
- `DamageProfile` — `Amount`, `Element` (what a hit carries).
- `RangedProfile` — `Range`, `ProjectileSpeed`, `ReloadSeconds`, `Damage`,
  `InRange(distance)`.
- `ReloadGate` — `ReloadSeconds`, `TryFire(now)` (one hand's reload clock).
- `IWeaponCatalog` — `bool TryGet(string id, out WeaponDefinition)`.

**Adapters** (`Game.Modules.Weapon.Adapters`): `WeaponDefinitionAsset`,
`WeaponCatalogAsset`. Both have a `Setup(...)` authoring entry.

**Config fields:** `id`, `displayName`, `damage`, `reach`, `attackType`,
`element`, and for ranged weapons `rangedRange`, `rangedProjectileSpeed`,
`rangedReloadSeconds`.

**Reuse notes.** Reach for this whenever a game needs items or equipment with
stats. Reuse as-is; if a game needs rarity, durability or sockets, extend the
definition rather than forking. Weapon experience lives in `Progression`, not
here: this module holds identity only.

---

### Combat

**Purpose.** Decides which attack fires from a stream of dual-wield presses.
Pure logic plus config. Never sees devices, scenes or display data.

**Public API** (`Game.Modules.Combat`):
- `Hand`, `AttackKind`, `Element`.
- `WeaponProfile` — combat slice of a weapon: `Id`, `Damage`, `Element`,
  `Level`. The level gates combo tiers.
- `ComboMove`, `ComboLadder` — one move, and the four moves of one sequence
  (tiers 2 to 5). `ComboLadder` clamps any tier into range.
- `ComboKey`, `ComboEntry`, `ComboMatrix` — ordered `primer -> finisher` lookup.
- `SequencePress` — one press: `Primary` or `Combination` with its tier.
- `SequenceTracker` — counts primer hits and emits the finisher press.
- `AttackResolution` — result. Read `Fired` first.
- `IAttackResolver`, `ComboResolver`.
- `CombatSkillMath` — shield block and dual-wield mastery math: the game layer
  feeds in skill ranks and a random roll, these compute the outcome. Effects
  flow through the damage pipeline (block = zero damage + feedback).

**Adapters** (`Game.Modules.Combat.Adapters`): `ComboMatrixAsset` with
`ComboMoveData`, `ComboLadderData`, `ComboEntryData`.

**Config fields:** matrix rows (`primerWeaponId`, `finisherWeaponId`, `ladder`),
`defaultLadder`.

**Behaviour worth knowing before reuse.** The sequence is ordered, so
`fire -> axe` is not `axe -> fire`. The design's sequences are `1-2`, `1-1-3`,
`1-1-1-4`, `1-1-1-1-5`: N primer hits then the finisher fires tier N + 1. The
tier that fires is the lower of the requested tier and the finisher's level, so
a locked combo falls back to the highest unlocked one and a level 1 finisher
fires its own attack. An unlisted sequence falls back to the default ladder. An
empty hand degrades a combo to the armed hand's own attack rather than blocking
the player.

**Reuse notes.** This is the dual-wield / stance / loadout module. A fighting
game's combo strings or a deck builder's pairs all map onto `ComboMatrix`.
Replace `SequenceTracker` to change the input rhythm; the resolver needs only
`SequencePress`.

---

### Controls

**Purpose.** Publishes raw player intent once per frame. The only module that
knows about input devices.

**Public API** (`Game.Modules.Controls`):
- `InputFrame` — `MoveX`, `MoveY` (screen-relative, -1..1), `PointerX`,
  `PointerY`, `PointerAvailable`, `ZoomDelta`, `LeftAttackPressed`,
  `RightAttackPressed`, `RecenterPressed`, `HasMove.
- `IInputSource` — `InputFrame Poll()`.

**Adapters** (`Game.Modules.Controls.Adapters`): `InputSystemSource`.

**Config fields:** `scrollUnitsPerNotch`.

**Reuse notes.** The frame is deliberately device-agnostic and screen-relative,
so it suits any fixed-camera game. For a free-camera game, add camera-relative
conversion in the game layer, not here.

---

### Locomotion

**Purpose.** Moves a body on the ground plane and turns it to a heading.

**Public API** (`Game.Modules.Locomotion`):
- `ILocomotionMotor` — `Move(worldDirectionX, worldDirectionZ, deltaTime)`,
  `Face(worldYawDegrees)`, `SetSpeedMultiplier(multiplier)`, `IsGrounded`.
- `LocomotionMath.ClampPlanarDirection(x, z, out clampedX, out clampedZ)`.
- `LocomotionMath.SpeedMultiplier(multiplier)` — validates a speed multiplier:
  finite and at least zero.

**Adapters** (`Game.Modules.Locomotion.Adapters`): `CharacterMotor`.

**Config fields:** `moveSpeed`, `gravity`, `maxFallSpeed`. Speed changes come
through `SetSpeedMultiplier`, not through the config: gear and effects scale
the motor without rewriting its balance.

**Reuse notes.** Movement takes a world direction, not a camera-relative one, so
the motor stays independent of whichever camera the game uses. There is no
free-look rotation: a fixed-camera game supplies only `Face`. For flight or
swimming, add a mode rather than a second motor.

---

### IsometricCamera

**Purpose.** Fixed orthographic 2.5D isometric view that follows a target and
zooms on the mouse wheel. The view never rotates with the mouse.

**Public API** (`Game.Modules.IsometricCamera`):
- `IsometricMath.ClassicPitchDegrees` — `35.264`, the classic 2:1 pitch.
- `IsometricMath.CameraOffset(yawDegrees, pitchDegrees, distance, out x, out y,
  out z)`.
- `CameraPeek` — arrow keys offset the view from the follow target to look
  around corners. The offset is clamped to a max distance and smoothly returns
  to zero on cancel. Pure C#: no engine, no other module.

**Adapters** (`Game.Modules.IsometricCamera.Adapters`): `IsometricCameraRig`,
exposing `Camera`, `YawDegrees`, `FollowTarget`, `ApplyZoom(notches)`,
`Recenter()`.

**Config fields:** `yawDegrees`, `pitchDegrees`, `distance`, `orthoSize`,
`minOrthoSize`, `maxOrthoSize`, `zoomPerNotch`.

**Reuse notes.** The isometric angle is tested code, not an unchecked inspector
number. Use this for any fixed-camera isometric, dimetric or top-down game; only
`pitchDegrees` changes.

---

### Progression

**Purpose.** Item experience, level unlocks, traits and gear loadout. One place
for the design's growth rules: five levels per item, traits every level, skills
on weapon levels 3 and 5, gear with trait levels only.

**Public API** (`Game.Modules.Progression`):
- `StatModifiers` — additive trait effects: `BonusDamage`,
  `DamageMultiplierBonus`, `CriticalChance`, `StunChance`, `ChainTargets`,
  `BurnDamagePerSecond`, `MaxHealthBonus`, `MoveSpeedMultiplierBonus`.
  Multipliers are bonuses, so the default struct is a true additive identity.
  `Combine(a, b)` sums; `EffectiveDamageMultiplier` and
  `EffectiveMoveSpeedMultiplier` read `1 + bonus`.
- `TraitDefinition`, `ITraitCatalog` — one trait and its lookup.
- `TraitMath` — `SumTraits(catalog, traitIds)` sums trait effects; unknown ids
  are skipped rather than throwing.
- `LevelUnlock` — `Level`, `TraitIds`, `SkillIds`.
- `ProgressionTable` — `MaxLevel`, `XpToReach(level)`, `UnlockedTraits(level)`,
  `UnlockedSkills(level)`. Thresholds must strictly increase; the threshold
  count sets the max level (four thresholds make five levels).
- `ItemProgression` — `Experience`, `Level`, `XpToNextLevel`,
  `AddExperience(amount)` returns the levels gained.
- `EquipmentSlot` — `Helmet`, `Chest`, `Boots`.
- `EquipmentPiece`, `IEquipmentCatalog` — gear identity and lookup.
- `EquippedItem` — `Piece`, `Progression`.
- `EquipmentLoadout` — `Equip(piece, progression, out replaced)`,
  `Unequip(slot, out removed)`, `TryGet(slot, out item)`,
  `CharacterModifiers()`.
- `RunStats` — one run's counters: `RecordKill`, `RecordGold`, `RecordDepth`,
  `RecordDeath`, `AddTime`, `Summarize()`, `Reset()`.
- `RunSummary` — the frozen counters of one run: `Kills`, `GoldEarned`,
  `MaxDepth`, `Deaths`, `ElapsedSeconds`.
- `RunRecordBook` — `Records`, `Record(summary)`: the records of finished
  runs, oldest first.
- `VictoryDetector` — `RecordDepth(depth, maxDepth)`, `RecordTownReturn()`,
  `IsVictory`, `ReachedDeepest`, `Reset()`. The run is won by standing on the
  deepest level and then returning to town; either alone is not enough.

**Adapters** (`Game.Modules.Progression.Adapters`): `LevelUnlockData`,
`ProgressionTableAsset`, `TraitData`, `TraitCatalogAsset`,
`EquipmentPieceData`, `EquipmentCatalogAsset`.

**Config fields:** `xpThresholds`, `unlocks` (level, traitIds, skillIds), trait
fields matching `StatModifiers`, gear (`id`, `displayName`, `slot`).

**Reuse notes.** One table per item type: each weapon carries its own traits,
so using one weapon never levels another. Gear shares one table. A weapon's
modifiers come from `TraitMath.SumTraits` over its own unlocked traits; a
character's from `EquipmentLoadout.CharacterModifiers()`. Both are
`StatModifiers`, so the game layer can sum them.

---

### Bestiary

**Purpose.** Everything the game knows about one monster type: identity, stats
and the loot table a death rolls. Also the champion roll that turns a spawn
into a named, boosted elite.

**Public API** (`Game.Modules.Bestiary`):
- `MonsterDefinition` — `Id`, `DisplayName`, `MaxHealth`, `Damage`,
  `MoveSpeed`, `LootTableId` (null when the type drops nothing), `Armor`,
  `Accuracy`, `Evasion`, `AttackFlavor`, `Resistances`, `CasterKitId` (null
  when the type cannot cast; `CanCast` reports it), `Family` (roster tag),
  `BehaviorId` (combat archetype id: melee, ranged, skirmisher or tank; null
  means melee — data pointer the game layer resolves, fate-arpg-097).
- `DamageFlavor` — enum `Physical`, `Fire`, `Ice`, `Lightning`, `Arcane`:
  the flavour of a monster's attacks and the key of its resistances.
- `FlavorResistance` — `{ flavor, multiplier }`, serialized as-is; 1 is
  neutral, 0 is immune, 2 is a weakness.
- `IMonsterCatalog` — `bool TryGet(string id, out MonsterDefinition)`.
- `ChampionModifier` — enum `Vicious` (damage up), `Tough` (health up),
  `Swift` (speed up), `Glowing` (everything a little up).
- `ChampionProfile` — `Modifier`, `NamePart`, `HealthMultiplier`,
  `DamageMultiplier`, `SpeedMultiplier`, `ExtraLootRolls`, `LootDepthBonus`,
  `For(modifier)`, `Apply(baseDefinition)` (the champion variant of a
  definition: boosted stats, modifier name, id kept).
- `ChampionRoller` — `BaseChance`, `ChancePerDepth`, `MaxChance`,
  `ChanceAt(depth)`, `IsChampion(depth, nextUnit)`, `Roll(nextUnit)`.
- `MonsterTrait` — enum: what a monster's body does on its own during a fight.
- `TraitTuning` — per-trait tuning. All numbers here; no hidden constants.
- `Family` — enum `Beast`, `Goblinoid`, `Orcish`, `Trollkin`, `Undead`,
  `Dragonkin`, `Demon`: roster tag for depth-banded spawn selection; never
  changes stats (data-owned via the `family` field).
- `FamilyBandTable` — `Weights(depth)` (per-band weights sum to 1),
  `AllowedAt(depth)`, `PickFamily(depth, rng)` (seeded, caller owns the rng);
  bands shallow 1-3, mid 4-6, deep 7+ (fate-arpg-091; lives in Bestiary, not
  Depth, because `Family` is local and cross-module references are
  law-forbidden).
- `BossDefinition` — `Id`, `NamePool`, `HealthMultiplier`, `DamageMultiplier`,
  `SpeedMultiplier`, `BehaviorOverride`, `BehaviorTuning`, `LootTierId`,
  `GuaranteedLootRolls`, `Apply(baseDefinition, bossName)` (boss work landing
  under its own ticket; lines added by fate-arpg-097 so the registry matches
  the tree).
- `BossRoller` — `DepthInterval`, `IsBossDepth(depth)`,
  `RollName(definition, nextUnit)` (same note).

**Adapters** (`Game.Modules.Bestiary.Adapters`): `MonsterData`, `BestiaryAsset`.

**Config fields:** `id`, `displayName`, `maxHealth`, `damage`, `moveSpeed`,
`lootTableId`, `armor`, `accuracy`, `evasion`, `attackFlavor`, `resistances`,
`casterKitId`, `family`, `behaviorId`.

**Reuse notes.** The loot table is referenced by id only, so this module never
depends on the loot module; the game layer joins the two. Combat flavour
(flying, armoured, undead) is modelled as `MonsterTrait` with `TraitTuning` on
the definition: extend the definition rather than forking.

---

### Waves

**Purpose.** Monster wave composition, the rest interval between waves, and the
ambush wave a marked room springs.

**Public API** (`Game.Modules.Waves`):
- `WaveSpawnGroup` — `MonsterId`, `Count`.
- `WaveDefinition` — `WaveNumber`, `Groups`.
- `WavePlan` — `TotalWaves`, `ForWave(waveNumber)` clamps to the last authored
  wave so an endless defense keeps running.
- `WaveScheduler` — `IntervalSeconds`, `WaveNumber`, `IsWaveInProgress`,
  `NextWaveTime`, `IsDue(now)`, `BeginWave(now)`, `ClearWave(now)`.
- `AmbushWave` — the ambush state machine: `Trigger()` (one-shot),
  `OnMonsterKilled()` (true on the kill that clears), `Alive`, `TotalMonsters`,
  `GoldBonus`, `FameBonus`, `IsTriggered`, `IsCleared`.
- `WaveScaling` — `MonstersAtDepth(depth)` = 3 + depth, `GoldBonusAtDepth` =
  10 per monster, `FameBonusAtDepth` = 2 per monster.

**Adapters** (`Game.Modules.Waves.Adapters`): `WaveSpawnGroupData`,
`WaveDefinitionData`, `WavePlanAsset`.

**Config fields:** `waves` (entry 0 is wave 1), `intervalSeconds`,
`firstWaveDelaySeconds`.

**Reuse notes.** A wave starts only when the previous wave is cleared and the
rest interval has passed. Times are caller-supplied floats, so the scheduler
runs on game time, mission time or a test clock. Where monsters appear is the
game layer's job: the module never sees a scene.

---

### Loot

**Purpose.** Drop tables and the roll that turns a kill into items.

**Public API** (`Game.Modules.Loot`):
- `IRandom` — `double NextDouble()`. The game layer supplies randomness.
- `LootEntry` — `ItemId`, `DropChance`.
- `LootTable` — `Id`, `Entries`, `Roll(IRandom)` returns dropped item ids in
  entry order.
- `ILootTableCatalog` — `bool TryGet(string id, out LootTable)`.
- `GoldOdds` — `Chance`, `MinAmount`, `MaxAmount`. Gold pile odds for one
  container kind.
- `ContainerDropResult` — `ItemIds`, `Gold`.
- `ContainerLootRoller` — `Roll(tableId, gold, catalog, random)`: one seeded
  roll of a container's table plus its gold pile.
- `ShopStockGenerator` — `Pick(options, minLines, maxLines, random)`: a
  bounded, unique shop lineup in authored order — which wares one shop visit
  shelves.

**Adapters** (`Game.Modules.Loot.Adapters`): `LootEntryData`, `LootTableData`,
`LootCatalogAsset`.

**Config fields:** tables of `itemId` + `dropChance`.

**Reuse notes.** Every entry rolls independently, so one kill can drop several
items or none. An entry drops when the roll is strictly below its chance: 0
never drops, 1 always does. Item ids are opaque strings; resolving them is the
game layer's job. `ShopStockGenerator` is the shop half of the same pipeline:
it picks which wares a shelf holds (bounded count, no duplicates, authored
order kept) from the caller's `IRandom`, so a restock replays from a seed —
the quality tier of a shelf line stays with the game layer's shared drop
funnel, the same one dungeon loot takes, because this module never sees tiers.

---

### Npc

**Purpose.** Town NPCs: trade offers, kill quests and the progress of one
accepted quest.

**Public API** (`Game.Modules.Npc`):
- `TradeOffer` — `ItemId`, `PriceGold`.
- `QuestDefinition` — `Id`, `TargetMonsterId`, `RequiredKills`, `RewardGold`,
  `RewardItemId` (null when the reward is gold only).
- `QuestProgress` — `Quest`, `Kills`, `IsComplete`,
  `RegisterKill(monsterId)`.
- `NpcDefinition` — `Id`, `DisplayName`, `Offers`, `Quests`.
- `INpcCatalog` — `bool TryGet(string id, out NpcDefinition)`.

**Adapters** (`Game.Modules.Npc.Adapters`): `TradeOfferData`,
`QuestDefinitionData`, `NpcData`, `NpcCatalogAsset`.

**Config fields:** offers (`itemId`, `priceGold`), quests (`id`,
`targetMonsterId`, `requiredKills`, `rewardGold`, `rewardItemId`).

**Reuse notes.** Gold is the only currency. A completed quest counts nothing
further, so overkill never pads the reward. The game layer owns the list of
accepted quests and pays the rewards.

---

### SaveCodec

**Purpose.** Turns a save payload into a storable string and back:
`base64(zlib(xor(words)))`. It owns the wire format only. What the words mean,
and which key goes where, belong to the game.

**Public API** (`Game.Modules.SaveCodec`):
- `SaveCodec` — `string Encode(IReadOnlyList<long> payload, ISaveKeySchedule key)`,
  `IReadOnlyList<long> Decode(string encoded, ISaveKeySchedule key)`.
  `Decode` throws `SaveFormatException` on anything the codec did not write, and
  tolerates a trailing NUL and whitespace (GameMaker writes these files as a C
  string).
- `ISaveKeySchedule` — `long KeyAt(long index)`. The game supplies this.
- `RotatingKeySchedule` — a fixed cycle of key words: position `i` uses
  `keys[i % keys.Length]`. `Period` is the cycle length.
- `SaveFormatException` — the payload could not be read.

**Adapters** (`Game.Modules.SaveCodec.Adapters`): `KeyScheduleAsset`.

**Tests** (`Game.Modules.SaveCodec.Tests`): `SaveCodecTests` — round-trips,
rotating keys, base64 text.

**Config fields:** `keys` — key words in the order the cycle repeats. One entry
means a single fixed key.

**Reuse notes.** The payload is little-endian int64 words; each word is XORed
with `key.KeyAt(its position)`, so encode and decode are the same pass. `zlib`
is the RFC 1950 wrapper: Unity's .NET Standard 2.1 profile has no `ZLibStream`,
so this module writes the `0x78 0x9c` header and the Adler-32 checksum on top of
`DeflateStream`, and the result is valid zlib for any standard reader. Reach for
this whenever a game stores a blob it must read back; the key schedule is the
only game-specific part. It reads a real Hero Siege save and reproduces it byte
for byte, so the format layer is known good.

---

### Depth

**Purpose.** The one rule that says whether a definition applies at a given
level of a dungeon. Tiny on purpose: everything that is depth-gated asks this
module instead of re-deriving the rule.

**Public API** (`Game.Modules.Depth`):
- `DepthRange` — `Min`, `Max`, `Contains(depth)`, `Anywhere`. Both ends are
  inclusive; depth is a whole number counted from 1.
- `DepthFilter` — `InRange<T>(source, rangeOf, depth)` returns the members whose
  range contains the depth, in source order.
- `DifficultyCurve` — `HealthMultiplier(depth)`, `DamageMultiplier(depth)`,
  `GoldMultiplier(depth)`, `LootQualityWeight(depth)`: the multiplier on top of
  the authored baseline at a depth (exactly 1 at depth 1, one fixed growth rate
  per level below — depth is counted from 1, below 1 is rejected).

**Adapters:** none. This module is pure value types and needs no asset.

**Config fields:** none.

**Reuse notes.** Reach for this whenever a catalog gates content by level:
loot, affixes, monsters, quests, shops. `Anywhere` is the range to use when a
definition is never gated. A reversed range is rejected at construction, so a
bad data entry fails loudly instead of silently matching nothing.

---

### Effects

**Purpose.** The buffs and debuffs running on one target: how long they last,
which ones refuse to sit beside each other, and what they add up to. It never
applies anything to a target; the game layer reads the stack and acts.

**Public API** (`Game.Modules.Effects`):
- `EffectMode` — `Additive`, `Multiplicative`. Additive magnitudes sum,
  multiplicative ones compound.
- `EffectKind` — `Stat`, `Speed`, `Damage`, `Defense`, `Regeneration`,
  `Summon` (a call to summon a creature, not a buff), `SpeedDebuff`,
  `AttackSpeedDebuff`, `ToHitDebuff`, `ArmorDebuff` (timed debuffs on a
  target). A grouping tag for queries. What a magnitude means inside a kind is
  the game's business, so this module never interprets units.
- `EffectDefinition` — `Id`, `Kind`, `Mode`, `Magnitude`, `DurationSeconds`,
  `MagnitudeBonusPerRank`, `DurationBonusPerRank`, `ExclusiveGroup`,
  `MagnitudeAt(rank)`, `DurationAt(rank)`. Rank 0 is the authored value.
- `StatDelta` — `Additive`, `Multiplier`, `Combine(a, b)`, `Effective(baseValue)`.
  The default struct is a true identity: nothing added, nothing multiplied.
- `ActiveEffect` — `Definition`, `Rank`, `RemainingSeconds`, `Magnitude`.
- `EffectStack` — `Apply(definition, rank)`, `Tick(deltaSeconds)`,
  `TryGetActive(id, out effect)`, `Active`, `Query(kind)`, `Clear()`.
- `IEffectCatalog` — `bool TryGet(string id, out EffectDefinition)`.
- `EffectBundle` — the effect definitions one spell puts on a target together.
- `IEffectTarget` — `EffectStack Effects`. Something effects attach to; it
  owns the stack they run in.
- `EffectApplier` — `Attach(target, bundle, durationSeconds)`. Stamps one
  duration on every definition in the bundle; the stack owns expiry.
- `DebuffSpell` — `Id`, `ManaCost`, `DurationSeconds`, `Bundle`. One authored
  debuff spell as pure data; the game layer charges the mana, resolves the
  target and calls `EffectApplier.Attach`.

**Adapters** (`Game.Modules.Effects.Adapters`): `EffectDefinitionData`,
`EffectCatalogAsset`.

**Config fields:** `id`, `kind`, `mode`, `magnitude`, `durationSeconds`,
`magnitudeBonusPerRank`, `durationBonusPerRank`, `exclusiveGroup`.

**Behaviour worth knowing before reuse.** An effect with a non-null
`ExclusiveGroup` evicts every running effect in that group when it is applied,
so the newer wins and the group never holds two at once. An effect with a null
group stacks freely. A `DurationSeconds` of zero is instant: it is never added
to the stack, and the caller reads what it did from the return value of
`Apply`. `Query(kind)` folds every running effect of one kind into a single
`StatDelta`, so `(base + Additive) * Multiplier` is the whole story.

**Reuse notes.** This is the status-effect engine for any RPG, roguelike or
deck builder. Replace `EffectKind` to change which families of numbers exist;
the stack does not care. Timed damage-over-time ticks are the game layer's job:
read `ActiveEffect.RemainingSeconds` and `Magnitude` rather than expecting this
module to call back into a target.

---

### Affixes

**Purpose.** Turns a plain item base into a rolled item with a rarity, a name
and stat bonuses. Everything that makes a drop feel special lives here: the
rarity tier, how many affixes that tier earns, which affixes the depth allows,
and how the name reads once they are attached.

**Public API** (`Game.Modules.Affixes`):
- `AffixKind` — `Prefix`, `Suffix`.
- `StatModifier` — `Stat` (opaque key), `Additive`, `Multiplier`,
  `Combine(a, b)`, `Effective(baseValue)`. The default struct is an identity.
- `AffixDefinition` — `Id`, `Kind`, `NamePart`, `Weight`, `MinDepth`,
  `MaxDepth`, `AppearsAt(depth)`, `Modifiers`.
- `RarityTier` — `Id`, `Name`, `Weight`, `PrefixCount`, `SuffixCount`,
  `MinDepth`, `DepthWeightGain`, `FameRequirement`, `NameTableId`,
  `MeetsFame(fame)`.
- `ItemBase` — `Id`, `Name`, `MinDepth`, `MaxDepth`, `DropsAt(depth)`.
- `AffixedItem` — `ItemBase`, `Rarity`, `Depth`, `Name`, `ProperName`,
  `Prefixes`, `Suffixes`, `Modifiers`.
- `StatModifierMath` — `Sum(modifiers)` folds bonuses per stat, in first-seen
  order.
- `AffixRoller` — `Roll(item, depth, nextUnit[, nameFromTable])` draws the
  rarity then its affixes; `Roll(item, rarity, depth, nextUnit[,
  nameFromTable])` wears a rarity the caller already chose. Both return an
  `AffixedItem`.
- `IAffixCatalog`, `IRarityCatalog`, `IItemBaseCatalog` — `bool TryGet(...)`
  over each definition type.
- `UniqueDefinition` — `Id`, `DisplayName`, `BaseItemId`, `PrefixAffixIds`,
  `SuffixAffixIds`, `DropWeight` (per-mille), `MinDepth`,
  `Materialize(item, tier, depth, affixes)` applies the fixed affixes verbatim
  under the fixed name (fate-arpg-110).
- `IUniqueCatalog` — `Uniques` for the drop path; `AffixCatalogAsset`
  implements it.
- `SetDefinition` — `Id`, `Name`, `MemberItemIds`, `Tiers`,
  `Contains(itemId)`, `TryGetTier(pieceCount, out tier)` (fate-arpg-109).
- `SetBonusTier` — `Pieces`, `Modifiers`; the bonus a set pays at that many
  equipped pieces.

**Adapters** (`Game.Modules.Affixes.Adapters`): `StatModifierData`,
`AffixDefinitionData`, `RarityTierData`, `ItemBaseData`,
`UniqueDefinitionData`, `AffixCatalogAsset`, `SetBonusTierData`,
`SetDefinitionData`, `SetCatalogAsset`.

**Config fields:** affixes (`id`, `kind`, `namePart`, `weight`, `minDepth`,
`maxDepth`, `modifiers`), rarities (`id`, `name`, `weight`, `prefixCount`,
`suffixCount`, `minDepth`, `depthWeightGain`, `fameRequirement`,
`nameTableId`), item bases (`id`, `name`, `minDepth`, `maxDepth`), uniques
(`id`, `displayName`, `baseItemId`, `prefixIds`, `suffixIds`, `dropWeight`,
`minDepth`), sets (`id`, `name`, `memberItemIds`, `tiers[pieces, modifiers]`).

**Behaviour worth knowing before reuse.** The rarity is drawn first, by weight,
and decides how many prefixes and suffixes the item earns. Each affix is then
drawn by weight from the affixes the depth allows, and never twice on one item.
When the depth offers fewer affixes than the rarity asks for, the item earns
only what exists rather than failing. Rolling at a depth outside the base's
range is a caller error and is rejected. The name is prefix parts, then the
base name, then suffix parts, joined with a single space; a suffix that wants a
preposition carries it inside its own `NamePart`, so the module hardcodes no
word of any language. A tier may name a `nameTableId` (opaque id): the caller
passes a `nameFromTable` source and the rolled item earns that fixed name as
its `ProperName`, falling back to the composed name when the source yields
nothing. A tier's `fameRequirement` (zero gates nothing) is checked with
`MeetsFame(fame)`: what fame means is the game's business.

**Reuse notes.** Reach for this for any procedural loot that grows more exotic
deeper in: ARPG gear, roguelike artifacts, enchanted weapons. Rarity tiers map
one-to-one onto drop tables in `Loot`, which stays the module that decides
*whether* something drops; this one decides *what it is*. Every module here is
self-contained, so `StatModifier` and the plain `minDepth`/`maxDepth` bounds are
deliberately local rather than shared with `Effects` or `Depth`.

---

### Naming

**Purpose.** Compound display names from word lists: a start word, an end word,
and an optional honorific in front. Used for monsters, places, characters,
saves, anything that needs a name nobody typed.

**Public API** (`Game.Modules.Naming`):
- `NameTable` — `Id`, `Prefixes`, `Suffixes`, `Titles`.
- `NameComposer` — `Compose(table, nextUnit, allowTitle)` returns one name.
- `INameTableCatalog` — `bool TryGet(string id, out NameTable)`.

**Adapters** (`Game.Modules.Naming.Adapters`): `NameTableData`,
`NameTableCatalogAsset`.

**Config fields:** `id`, `prefixes`, `suffixes`, `titles`. Any list may be
empty; the composer works with whatever is present.

**Behaviour worth knowing before reuse.** The composition rule is fixed and
language-neutral: a title is prepended, then the start word and end word are
joined with a single space. A table that wants a preposition or a compound
spelling carries it inside a word, so no language rule is baked into code.
Words are drawn by position in their list, so an author controls rarity by
repeating a word.

**Reuse notes.** This is the name generator for any game that names things at
runtime. It deliberately does not own affix or rarity naming: item names come
from `Affixes`, and a game that wants a title on top of an item composes one
here and prepends it in the game layer.

---

### Quests

**Purpose.** Fills a quest pattern with the facts of one offer and states the
goal as fields. The wording is data with tokens in braces, so one pattern
serves every monster, item and depth and the game never parses prose to learn
what the player must do.

**Public API** (`Game.Modules.Quests`):
- `QuestKind` — `SlayOne`, `SlayMany`, `RecoverItem`.
- `QuestTokens` — the token names: `target`, `targetId`, `item`, `itemId`,
  `count`, `depth`.
- `QuestRequest` — `TargetId`, `TargetName`, `ItemId`, `ItemName`, `Count`,
  `Depth`.
- `QuestTemplate` — `Id`, `Kind`, `Briefing`, `Completion`, `MinDepth`,
  `MaxDepth`, `OfferedAt(depth)`.
- `GeneratedQuest` — `Template`, `Kind`, `Request`, `Briefing`, `Completion`,
  `TargetId`, `ItemId`, `RequiredCount`.
- `QuestComposer` — `Compose(template, request)` returns a `GeneratedQuest`.
- `IQuestTemplateCatalog` — `bool TryGet(string id, out QuestTemplate)`.
- `QuestChain` — a multi-step quest chain (MASTERQUEST shape): an ordered
  sequence of stages with escalating per-stage rewards and a completion bonus.
  The chain is one quest with stages: it satisfies the one-active-per-giver
  rule as a single unit. Pure C#: no engine, no other module.
- `QuestChainStage` — one stage in a quest chain.
- `QuestChainTemplate` — an authored chain (MASTERQUEST shape): ordered stage
  patterns with per-stage rewards and a completion bonus, filled from the facts
  of one offer the same way a single quest pattern is. Pure C#.
- `QuestChainStageTemplate` — one authored stage: the quest pattern it fills,
  the count it requires, and what it pays on turn-in. Pure C#: no engine, no
  other module.
- `QuestLedger` — tracks every quest offered or accepted; one active quest per
  giver at a time. Feed kills and pickups in; turn quests in or abandon them.
  Pure C#: no engine, no other module.
- `QuestInstance` — one quest with its runtime state.
- `QuestPhase` — where a quest stands in its life.
- `QuestReward` — the reward a quest pays on turn-in. Plain values; the game
  layer interprets them.

**Adapters** (`Game.Modules.Quests.Adapters`): `QuestTemplateData`,
`QuestTemplateCatalogAsset`, `QuestChainStageData` (serialized form of one
stage inside a `QuestChainTemplateData`), `QuestChainTemplateData` (serialized
form of one authored quest chain).

**Config fields:** `id`, `kind`, `briefing`, `completion`, `minDepth`,
`maxDepth`.
**Behaviour worth knowing before reuse.** A token the module does not know is a
data error and throws `FormatException`, as does a brace that is never closed:
a typo in quest text fails at authoring time rather than shipping as a literal
`{drag0n}` to the player. Which fields the request must carry depends on the
kind: a `SlayOne` or `SlayMany` quest needs a target, a `RecoverItem` needs an
item, and a `SlayMany` needs a count of at least one. `RequiredCount` reads `1`
for `SlayOne` regardless of the request, so a kill quest is never over-counted.

**Reuse notes.** Reach for this whenever quests are offered from a pool rather
than written one by one. The module owns wording and goals, not progress:
tracking kills and handing over rewards belongs to `Npc` or the game layer.

---

### Dungeon

**Purpose.** Carves a level from a recipe. The recipe is all ranges, so the same
character of level comes out differently every time while staying recognisable:
how big, how many rooms, how winding, how loopy, how hollowed out.

**Public API** (`Game.Modules.Dungeon`):
- `IntRange` — `Min`, `Max`, `Contains(value)`, `Pick(nextUnit)`.
- `TileKind` — `Void`, `Floor`, `Wall`, `Pit`, `StairsDown`, `StairsUp`.
- `RoomRect` — `X`, `Y`, `Width`, `Height`, `CenterX`, `CenterY`, `Contains`,
  `Overlaps(other, margin)`.
- `RoomArchetype` — `Plain`, `Chest`, `Library`, `Crypt`: what special
  treatment a room carries.
- `ArchetypeWeights` — `Chest`, `Library`, `Crypt` (relative to a plain
  room's 1), `AnySpecial`, `Pick(nextUnit)`.
- `ArchetypeTables` — `Empty`, `ForTileset(tilesetId)`: per-tileset weights;
  an absent id reads all-plain.
- `RoomRewards` — `Register(archetype, hook)`, `NotifyEntered(roomIndex)`: one
  reward hook per special archetype, fired once per room on first entry.
- `DungeonTemplate` — `Width`, `Height`, `RoomCount`, `RoomWidth`, `RoomHeight`,
  `PitCount`, `Twistiness`, `Connectedness`, `Sparseness`.
- `DungeonMap` — `Width`, `Height`, `Rooms`, `Archetypes`, `At(x, y)`,
  `Count(kind)`, `IsWalkable(kind)`, `FromTiles(tiles, rooms, archetypes)`.
- `DungeonGenerator` — `Generate(template, nextUnit)` and
  `Generate(template, nextUnit, archetypeTables, tilesetId)` return a `DungeonMap`.

**Adapters** (`Game.Modules.Dungeon.Adapters`): `IntRangeData`,
`ArchetypeWeightData`, `DungeonTemplateAsset`.

**Config fields:** `width`, `height`, `roomCount`, `roomWidth`, `roomHeight`,
`pitCount`, `twistiness`, `connectedness`, `sparseness`,
`archetypeWeights` (per-tileset chest/library/crypt rows).

**Behaviour worth knowing before reuse.** The order is rooms, links, thinning,
pits, stairs. Rooms are placed on a grid with a one-square gap so they never
touch. Each room is linked to the one before it, which makes the level fully
connected by construction; `Connectedness` then adds loops beyond that tree.
`Twistiness` is how often a corridor bends through a third run instead of
taking the plain two-run turn, which is what makes a level read as winding
rather than as a grid. `Sparseness` cuts corridor floor back to rock in random
order. A cut or a pit that would strand a room is undone, so every room stays
reachable from every other whatever the recipe says. The way up sits at the
centre of the first room, the way down at the centre of the last.

**Reuse notes.** This is the level generator for any grid dungeon: roguelike
floors, ARPG cellar and mine levels, tower-defense lanes built from room
chains. What sits on a tile is the game's business; the map gives you
`TileKind` and `IsWalkable` and stops there. Tilesets, lighting and props are
not modelled here: the game layer reads the grid and builds the scene from it.
Determinism is exact: the same template and the same sequence of unit values
always produce the same map, which makes a level reproducible from a seed.

---

### BallThrow

**Purpose.** One thrown ball in flight: how it steers, how it bounces, what
rewrites it and what it hits. The game layer owns the world and reports
collisions; the module owns only the ball.

**Public API** (`Game.Modules.BallThrow`):
- `BallThrowController` — `Throw(in BallLaunch)`,
  `Step(float deltaSeconds, in BallStepContext)`, `Stop()`, `Active`,
  `BounceCount`, `State`, `Definition`. One ball at a time.
- `BallLaunch` — `Origin`, `Direction`, `Definition`, `Behavior`.
- `BallDefinition` — `Id`, `Speed`, `LifetimeSeconds`, `MaxBounces`.
- `BallState` — `Position`, `Velocity`, `ElapsedSeconds`.
- `BallStepContext` — `Target`, `Collisions`; `BallCollision` with factories
  `Surface(normal)`, `Trigger(id, changer)`, `Target(id)`.
- `BallStepResult` / `BallEvent` / `BallEventKind` — `Bounced`, `Redirected`,
  `TargetHit`, `Expired`, `Stopped`, in the order they happened.
- `IBallBehavior` — `Steer(in BallState, in BallTarget, float)`;
  `StraightBehavior`, `FollowTargetBehavior(steerDegree, adjustTime)`.
- `IBallChanger` — `Apply(in BallState)`; `RedirectChanger(Direction8)`.
- `Float2`, `Direction8` + `ToVector()`.

**Adapters** (`Game.Modules.BallThrow.Adapters`): `BallDefinitionAsset`.

**Config fields:** `id`, `speed`, `lifetimeSeconds`, `maxBounces`.

**Reuse notes.** Derived from CrossCode's thrown ball and ball changers. The
world feeds collisions in report order and reads events back, so physics,
targeting and rendering stay in the game layer. `FollowTargetBehavior` steers at
most `steerDegree` of a full circle per second, ramping in over `adjustTime`,
and keeps the ball's speed; a ball that expires or exhausts its bounces stops
mid-step and reports why. A trigger without a changer is ignored.

---

### ElementMode

**Purpose.** Which elemental mode is active, what stats it runs on, and the
overload gauge that force-reverts to Neutral. Unlocks and pacing belong to the
game layer; the switching rules live here.

**Public API** (`Game.Modules.ElementMode`):
- `ElementModeController` — `TrySwitch(Element)`, `Unlock(Element)`,
  `IsUnlocked(Element)`, `AddLoad(float)`, `EndOverload()`, `CurrentMode`,
  `CurrentDefinition`, `EffectiveStats`, `ElementLoad`, `OverloadActive`.
- `Element` — `Neutral`, `Heat`, `Cold`, `Shock`, `Wave`.
- `SwitchResult` — `Switched`, `AlreadyActive`, `NotUnlocked`, `OverloadActive`.
- `StatSet` — immutable named values: `Get(name)` (0 when missing),
  `MultipliedBy(StatSet)` (missing factor = 1).
- `ElementModeDefinition` — `Element`, `BaseStats`, `Multipliers`,
  `EffectiveStats`.

**Adapters** (`Game.Modules.ElementMode.Adapters`): `ElementModeConfigAsset`.

**Config fields:** `modes[].element`, `modes[].initiallyUnlocked`,
`modes[].stats[]` (`stat`, `baseValue`, `multiplier`).

**Reuse notes.** Derived from CrossCode's element modes
(`setElementMode`, `elementLoad` overload). A Neutral mode is required and
always unlocked; it is the resting mode. `AddLoad` clamps at 1 and the call that
reaches it starts the overload: the mode reverts to Neutral, switches are
refused, and the gauge is frozen until `EndOverload`. Any game with switchable
stat modes (elements, stances, stances) uses it as-is; how load accrues is the
game's business.

---

### Circuit

**Purpose.** Spend points on a tree of nodes: each node costs points, needs a
level and an unlocked parent, and grants a skill and stat changes. The game
layer owns the player and the points.

**Public API** (`Game.Modules.Circuit`):
- `CircuitController` — `TryUnlock(nodeId, playerLevel)`, `AddPoints(int)`,
  `IsUnlocked(nodeId)`, `UnlockedIds`, `ActiveRewards()`, `AvailablePoints`,
  `SpentPoints`.
- `UnlockResult` — `Unlocked`, `AlreadyUnlocked`, `NotEnoughPoints`,
  `LevelTooLow`, `ParentLocked`, `UnknownNode`.
- `CircuitTree` — validated nodes and edges: `TryGet`, `Roots(branch)`,
  `Branches`. Refuses duplicate ids, edges to missing nodes and cycles.
- `CircuitNode` — `Id`, `Branch`, `LevelRequirement`, `Cost`, `Reward`,
  `Children`.
- `CircuitReward` — `SkillId` (empty means no skill), `StatDeltas`.
- `StatDelta` — `Stat`, `Delta`.

**Adapters** (`Game.Modules.Circuit.Adapters`): `CircuitTreeAsset`.

**Config fields:** `nodes[]` (`id`, `branch`, `levelRequirement`, `cost`,
`skillId`, `statDeltas[]`, `children`).

**Reuse notes.** Derived from CrossCode's circuit (skill tree)
(`skilltree.json`: per-element trees of level-gated nodes with children). A node
unlocks when a parent is unlocked; roots need none. A refused unlock spends
nothing, so callers can probe freely. Branches are opaque strings, so element
trees, stat lines and spell schools all fit. The tree is validated once at
construction, so a malformed catalog fails loudly instead of half-unlocking at
runtime.

---

### Damage

**Purpose.** The one place that says whether a hit lands and how much of it
gets through. Two rules, kept apart: the roll that decides contact, and the
soak that decides what contact costs.

**Public API** (`Game.Modules.Damage`):
- `DamageType` — `Crushing`, `Slashing`, `Piercing`, `Fire`, `Ice`, `Electric`,
  `Poison`, `Magic`, `Undead`.
- `DamagePacket` — `Amount`, `Type`.
- `DamageResistance` — `Type`, `Multiplier`. 1 is neutral, 0 is immune, 2 is a
  weakness.
- `ArmorProfile` — `NaturalArmor`, `MultiplierFor(type)`.
- `DamageMath` — `HitChance(hitRating, defenseRating)`, `Mitigate(packet, profile)`.
- `HitRoll` — `Resolve(hitRating, defenseRating, nextUnit)`.
- `CritProfile` — `BaseChance`, `ChancePerDexterity`, `ChancePerSkillRank`,
  `Multiplier` (FATE: 2). All tuning data, passed in.
- `CritMath` — `Chance(profile, dexterity, skillRank)`: base plus the two
  scaling shares, clamped to 0..1.
- `CritRoll` — `Resolve(chance, nextUnit)`. A crit never changes whether a
  hit lands, only what it costs.

**Adapters** (`Game.Modules.Damage.Adapters`): `DamageResistanceData`,
`ArmorProfileAsset`, `CritProfileAsset` (serialized crit tuning; `ToProfile()`
maps it to the pure `CritProfile`).

**Config fields:** `naturalArmor`, `resistances` (`type`, `multiplier`).

**Behaviour worth knowing before reuse.** Hit chance is a ratio, not a tuned
formula: `hit / (hit + defense)`. It needs no magic constant, it stays inside
0 to 1 at every scale, and an equal contest lands one time in two. Mitigation
strips flat armor first, then applies the flavour multiplier, and never reports
below zero. A flavour the profile does not mention runs at 1. Critical hits
multiply the ROLLED damage before the soak, so armor and resistances apply
to a crit exactly as to a normal hit; the multiplication point lives in the
game layer's strike resolver, not in the module.

**Reuse notes.** Reach for this for any game where hits land or miss and bodies
soak them. `DamageType` is the extension point: swap the list for poison-only,
for physical versus magical, for a three-element wheel. The module never
removes health: the game layer reads what `Mitigate` returned and subtracts it.

---

### Spellcasting

**Purpose.** Whether a cast may start, and whether one that started takes hold.
It checks, it never spends: charging the mana and standing through the cast
time belong to the game layer.

**Public API** (`Game.Modules.Spellcasting`):
- `SpellSchool` — `Attack`, `Defense`, `Charm`.
- `TargetKind` — `Self`, `Character`, `Area`, `Projectile`, `Item`,
  `SelfAndPets`, `SelfArea`.
- `TargetAlignment` — `All`, `Evil`.
- `CastFailureReason` — `None`, `MissingRequirement`, `NotEnoughMana`,
  `OutOfRange`, `WrongAlignment`.
- `SpellRequirement` — `StatKey`, `Minimum`.
- `SpellDefinition` — `Id`, `School`, `Target`, `Alignment`, `ManaCost`,
  `CastTimeSeconds`, `Range`, `SuccessChance`, `Requirements`, `TargetsSelf`.
- `SpellContext` — `ManaAvailable`, `RangeToTarget`, `TargetAlignment`, `Stats`.
- `CastVerdict` — `Allowed`, `Reason`, `AllowedNow()`, `Blocked(reason)`.
- `SpellGate` — `Evaluate(spell, context)` returns a `CastVerdict`.
- `CastRoll` — `Resolve(spell, nextUnit)`.
- `ManaPool` — `Maximum`, `RegenerationPerSecond`, `Current`, `CanAfford`,
  `TrySpend`, `Regenerate`, `Refill`, `Restore`. A spend-and-regenerate resource
  that stays between zero and its maximum; the pool a cast spends from.
- `CasterSlot` — one spell a monster knows, with its cooldown. Monsters use
  cooldown-only gating (no mana pool): the kit itself defines cast pacing.
- `MonsterCasterKit` — a monster's spell kit: which spells it knows and the
  decision logic for when to use them. Pure C#: the game layer feeds in health
  and range, this decides what to cast. Cooldown-only gating; no mana.
- `SpellScalingCurve` — `PerRankMultiplier`, `CapMultiplier`, `FactorAt(rank)`
  (linear per rank with an asset-authored cap).
- `SpellScaling` — `Scale(baseValue, rank, curve)`: the one place a spell's
  damage, duration or radius grows with school rank. Rank 0 returns the base
  exactly; the cap bounds every rank above it. No spell carries its own
  scaling — callers pass the base value and the school's curve.

**Adapters** (`Game.Modules.Spellcasting.Adapters`): `SpellRequirementData`,
`SpellDefinitionData`, `SpellbookAsset`, `SpellScalingCatalogAsset`,
`SpellSchoolScalingEntry`.

**Config fields:** `id`, `school`, `target`, `alignment`, `manaCost`,
`castTimeSeconds`, `range`, `successChance`, `requirements` (`statKey`,
`minimum`); plus the scaling catalog at `Assets/Config/Spellcasting/SpellScaling.asset`
(`entries`: `school`, `perRankMultiplier`, `capMultiplier` — one per school).

**Behaviour worth knowing before reuse.** The gate reports the first condition
that fails, in a fixed order: requirement, mana, range, alignment. So a caster
short on both a stat and mana hears about the stat, which is the thing they can
act on. The self-targeted kinds ignore `Range` entirely: a self spell is never
out of range. Stat keys are opaque strings, so a game may gate on strength,
on level, on a quest flag. Scaling rides the same rule: rank 0 = base value,
`SpellScaling.Scale` is the only multiplier in the system, and the curve behind
it is data in the catalog asset.

**Reuse notes.** This is the casting rule for any spell system. Costs, times
and ranges come from config, so a modder adds a spell without touching code.
The module owns the decision, not the effect: what the spell does once it lands
is `Effects`, and what the hit costs is `Damage`.

---

### Ai

**Purpose.** What a creature does about a threat. It reads a situation and
answers; it never moves, never swings, and never sees a scene.

**Public API** (`Game.Modules.Ai`):
- `PerceptionRadii` — `View`, `Attention`, `Motion`, `Follow`.
- `AwarenessState` — `Idle`, `Alert`, `Chasing`, `Fleeing`.
- `Tactics` — `Aggressive`, `Defensive`, `Cautious`.
- `ThreatReading` — `DistanceToThreat`, `HealthFraction`, `ThreatCount`.
- `AiDecision` — `State`, `ShouldAttack`, `ShouldClose`.
- `AiBrain` — `Decide(reading)` returns an `AiDecision`.
- `MinionFormation` — `SlotPosition(index, count, spacing, out offsetX, out offsetZ)`.
- `MonsterBehavior` — enum `Melee`, `Ranged`, `Skirmisher`, `Tank` (fate-arpg-097).
- `BehaviorDirective` — `Direction` (-1 back, 0 hold, +1 close), `Pace`, `PreferRanged`, `MayStrike`.
- `BehaviorController` — `Decide(behavior, distance, healthFraction, strikeReach, clock)` returns the archetype's `BehaviorDirective`; carries the ranged band, dodge cycle and pace constants (fate-arpg-097).

**Adapters** (`Game.Modules.Ai.Adapters`): `AiBrainProfileAsset`.

**Config fields:** `tactics`, `view`, `attention`, `motion`, `follow`, `bravery`.

**Behaviour worth knowing before reuse.** The four radii deliberately do not
nest. A creature may see further than it will walk, and may care about things
beyond its sight; only non-negativity is required. A threat outside `View` is
not there at all. Inside `Motion` the creature closes; inside `Attention` it
swings. `Bravery` scales the point at which flight happens, so a creature with
full bravery never breaks off.

**Reuse notes.** This is the mind for any enemy or follower. Movement is the
game layer's job: read `ShouldClose` and drive whatever motor you own.
`MinionFormation` is pure geometry for followers trailing a leader. Swap
`Tactics` or the radii per creature from config to get a coward, a guard and a
berserker out of one brain.

---

### Animation

**Purpose.** Named states with a speed and a length, marks on frames saying
what happens there, and a clock that reports the marks it passes. It knows
nothing about clips, animators or scenes.

**Public API** (`Game.Modules.Animation`):
- `AnimationState` — `Name`, `ClipName`, `FramesPerSecond`, `FrameCount`,
  `Looping`, `DurationSeconds`.
- `AnimationKey` — `StateName`, `Frame`, `KeyName`.
- `AnimationGraph` — `AddState`, `AddKey`, `TryGetState`, `KeysFor`,
  `KeysBetween(state, fromFrame, toFrame)`.
- `AnimationPlayer` — `Play(stateName)`, `Tick(deltaSeconds)`, `Frame`,
  `State`, `IsPlaying`, `IsFinished`.

**Adapters** (`Game.Modules.Animation.Adapters`): `AnimationStateData`,
`AnimationKeyData`, `AnimationGraphAsset`.

**Config fields:** states (`name`, `clipName`, `framesPerSecond`, `frameCount`,
`looping`), keys (`stateName`, `frame`, `keyName`).

**Behaviour worth knowing before reuse.** A key fires exactly once per pass:
the player reports frames from the one after the last it reported, so a key is
never delivered twice. A non-looping state stops on its last frame and reports
nothing further. A looping state wraps mid-tick and keeps reporting, so one
long `Tick` can carry the tail of one pass and the head of the next.

**Reuse notes.** This is the timing spine for any creature or prop that has
"hit lands on frame 16" or "footstep on frame 0" in it. The game layer reads
the returned keys and does the work: apply damage, play a sound, spawn a
particle. `ClipName` is opaque, so it maps onto an Animator state, a sprite
sequence or a custom player.

---

### Tileset

**Purpose.** Which tile variant goes on a square, and which theme dresses the
depths. Weighted variants per layer, each shaped for an autotile mask, with a
fallback when nothing matches; plus the depth-banded theme table.

**Public API** (`Game.Modules.Tileset`):
- `TileLayer` — `Ground`, `Wall`, `Prop`.
- `TileMask` — `North`, `South`, `East`, `West`, `NorthEast`, `NorthWest`,
  `SouthEast`, `SouthWest`, `ToByte()`, `None`.
- `TileEntry` — `TextureKey`, `Weight`, `Mask`, `Rotateable`, `ScaleVariation`.
- `Tileset` — `Add(layer, entry)`, `EntriesFor(layer)`, `Pick(layer, mask, nextUnit)`.
- `PaletteColor` — `R`, `G`, `B`. One palette channel triple, 0 to 1.
- `TileTheme` — `Id`, `Name`, `GroundTint`, `WallTint`, `PropTint`,
  `PropDensity`.
- `ThemeBand` — `MinDepth`, `MaxDepth`, `ThemeId`, `Contains(depth)`.
- `ThemeTable` — `Fallback`, `Bands`, `ThemeAt(depth)`, `ThemeOf(themeId)`.

**Adapters** (`Game.Modules.Tileset.Adapters`): `TileEntryData`,
`TileThemeData`, `ThemeBandData`, `TilesetAsset` (`ToTileset()`,
`ToThemeTable()`, `Setup(...)`).

**Config fields:** `layer`, `textureKey`, `weight`, `mask`, `rotateable`,
`scaleVariation`, `id`, `name`, `groundTint`, `wallTint`, `propTint`,
`propDensity`, `minDepth`, `maxDepth`, `themeId`, `fallbackThemeId`.

**Behaviour worth knowing before reuse.** `Pick` prefers a variant shaped for
the mask, and falls back to one carrying `TileMask.None` only when nothing
matches. Two variants in one layer may not share a texture key and mask, so a
duplicate authoring entry fails loudly. `Mask` is one byte, bit 0 north through
bit 7 south-west, so an eight-neighbour autotile maps straight onto it.

**Reuse notes.** This is the tile picker for any grid game: roguelike floors,
ARPG cellars, tower-defense lanes. `Dungeon` produces the grid and this module
dresses it. What a texture key points at is the game's business: a prefab, a
sprite, a material index. `Rotateable` and `ScaleVariation` are instructions to
the game layer, not behaviour here.

---

### Inventory

**Purpose.** The pack: which item stacks it holds, how much room is left, and
the charges a usable item spends. Quantities and charges only.

**Public API** (`Game.Modules.Inventory`):
- `ItemTemplate` — `Id`, `DisplayName`, `MaxStack`, `ValueGold`, `IsUsable`,
  `MaxUses`.
- `ItemStack` — `ItemId`, `Count`, `UsesRemaining`, `IsEmpty`.
- `StackRule` — `ItemId`, `MaxStack`: one item's stack cap as data.
- `GridSlot` — one cell of the grid: `Index`, `ItemId`, `Count`, `IsEmpty`.
- `InventoryGrid` — `Rows`, `Cols`, `SlotCount`, `UsedSlots`, `IsFull`,
  `GetSlot`, `TryPlaceStack`, `Stack`, `CapOf`, `TryMove`, `TryMerge`,
  `TotalCountOf`, `SortByRarityThenName`, `TryLoadOccurrences`.
- `InventoryFailure` — `None`, `PackFull`, `NoSuchItem`, `NotEnough`,
  `NotUsable`, `NoUsesLeft`.
- `Inventory` — `Capacity`, `Stacks`, `IsFull`, `FreeSlots`, `Add`, `Remove`,
  `CountOf`, `Use`, `Consume`.

**Adapters** (`Game.Modules.Inventory.Adapters`): `ItemTemplateData`,
`ItemCatalogAsset`; `StackRuleData`, `StackRuleCatalogAsset` (authored stack
caps: `itemId`, `maxStack`).

**Config fields:** `id`, `displayName`, `maxStack`, `valueGold`, `isUsable`,
`maxUses`.

**Behaviour worth knowing before reuse.** `Add` is all or nothing: when the lot
does not fit, nothing is taken in and the pack is left exactly as it was. Items
join an open stack of their own kind before taking a slot. `Remove` draws from
the newest stack first. `Use` spends one charge from the first stack that has
one; a stack at zero charges cannot be spent. `Consume` is the consumable
path: one item leaves the oldest stack of a usable kind, and an empty stack
leaves the pack. `InventoryGrid.Stack` is the grid's pickup path: it fills
open stacks of the same id to their cap first, then takes slots of its own, all
or nothing; the cap is data (`StackRule`) and an item with no rule stacks one
per slot.

**Reuse notes.** This module deliberately does not own worn equipment:
`Progression` already has `EquipmentSlot`, `EquipmentPiece` and
`EquipmentLoadout`, and that is where what the player wears lives. This one is
what the player carries. `MaxStack` of 1 makes a unique item; `IsUsable` with a
`MaxUses` makes a consumable with charges.

---

### Melee

**Purpose.** How far a swing reaches, how wide its arc is, how fast it comes,
and what it rolls for. The geometry and the roll of one swing, and nothing
else.

**Public API** (`Game.Modules.Melee`):
- `AttackProfile` — `AttackRadius`, `StrikeRadius`, `ReachBonus`, `Speed`,
  `MatchSpeed`, `Reach`.
- `AttackSwing` — `AnimationKey`, `DamageKey`, `DamageMin`, `DamageMax`.
- `MeleeMath` — `CanStrike(profile, distance)`, `RollDamage(swing, nextUnit)`,
  `SwingSeconds(profile)`.

**Adapters** (`Game.Modules.Melee.Adapters`): `AttackSwingData`,
`MeleeConfigAsset`.

**Config fields:** `attackRadius`, `strikeRadius`, `reachBonus`, `speed`,
`matchSpeed`, `swings` (`animationKey`, `damageKey`, `damageMin`, `damageMax`).

**Behaviour worth knowing before reuse.** `Reach` is the attack radius plus the
bonus, and the edge counts: a target exactly at reach can be struck. A swing's
damage is drawn uniformly between its two ends. `DamageKey` and `AnimationKey`
are opaque strings, so this module never imports a damage system or an
animation graph; the game layer joins them.

**Reuse notes.** This is the swing for any melee game. `MatchSpeed` is
instructions to the game layer, not behaviour here: the module never turns a
body. Swap `AttackProfile` per weapon from config to get a pike, a dagger and a
warhammer out of one code path.

---

### DualWield

**Purpose.** Whether two weapons may be held, what the off hand is worth, and
which hand swings next. Distinct from `Combat`, which decides which combo move
fires; this decides what the off hand may hold and how hard it hits.

**Public API** (`Game.Modules.DualWield`):
- `Hand` — `Main`, `Off`.
- `WeaponGrip` — `OneHanded`, `TwoHanded`.
- `WieldBlock` — `None`, `MainHandOccupiesBoth`, `OffHandIsTwoHanded`,
  `NoOffHandWeapon`.
- `WieldSlots` — `MainGrip`, `OffGrip`, `HasOffHand`, `Skill`.
- `WieldMath` — `Block(slots)`, `CanDualWield(slots)`, `OffHandStrength(skill)`.
- `AttackCadence` — `MainSeconds`, `OffSeconds`, `ReadyHand(now)`,
  `SecondsUntilReady(now)`.

**Adapters:** none. The numbers come from weapons the game already owns.

**Config fields:** none.

**Behaviour worth knowing before reuse.** A two-handed main weapon occupies
both hands, so there is no off hand at all. `OffHandStrength` runs from half at
zero skill to full at mastery, straight between. Each hand keeps its own clock
in `AttackCadence`, so a fast off hand can outpace a slow main hand; on a tie
the main hand goes first.

**Reuse notes.** This is the two-weapon rule set for any game that lets a
player hold something in each hand. `ReadyHand` advances the clock for the hand
it names, so call it once per swing, not once per frame.

---

### StatRoll

**Purpose.** A stat drawn between two ends, lifted by a per-level bonus. One
place for the "this armor is 10 to 12, plus 2 per level" rule.

**Public API** (`Game.Modules.StatRoll`):
- `RollRange` — `Min`, `Max`, `Roll(nextUnit)`, `Shift(amount)`.
- `BonusTier` — `PerLevel`, `AtLevel(level)`.
- `StatRollMath` — `Roll(range, tier, level, nextUnit)`, `Roll(range, nextUnit)`.

**Adapters:** none. Ranges flow through whatever config names a stat.

**Config fields:** none.

**Behaviour worth knowing before reuse.** A level one item gets no bonus: the
tier counts levels above the first. `Shift` moves both ends together and keeps
the span, which is how a quality band slides up a level curve.

**Reuse notes.** Reach for this wherever a design says a number lands in a
range rather than fixing one: item stats, monster damage, quest rewards. The
roll happens once and the answer is a plain number, so store it and stop
rolling.

---

### Identify

**Purpose.** Which item kinds the player has revealed, and what an unrevealed
item hides. The classic "you know this type now" rule.

**Public API** (`Game.Modules.Identify`):
- `IdentificationState` — `Plain`, `Unidentified`, `Identified`.
- `ItemSecret` — `ItemId`, `DisplayName`, `State`, `HiddenProperties`,
  `VisibleProperties`.
- `IdentificationLedger` — `IsKnown(itemId)`, `Reveal(secret)`, `StateOf(secret)`,
  `KnownCount`.
- `IdentifyRules` — `MaskedName(rarityName, baseName)` ("Unidentified Magic
  Iron Helm"), `UnidentifiedSellValue` (flat mundane price, 5).

**Adapters:** none. Wording and hidden stats belong to the game.

**Config fields:** none.

**Behaviour worth knowing before reuse.** Revealing one item reveals every one
of that kind, which is why the ledger is keyed by item id and not by item
instance. A `Plain` item hides nothing and is never learned, so the ledger does
not fill up with things that had no secret. `VisibleProperties` is empty until
the item is identified, which is the whole mechanic in one property.

**Reuse notes.** This is the mystery layer for any ARPG loot. `HiddenProperties`
is a list of opaque strings, so it can name stat keys, tooltip lines or asset
ids.

---

### Sockets

**Purpose.** Gems pressed into item sockets, and the combined bonus they grant.

**Public API** (`Game.Modules.Sockets`):
- `GemDefinition` — `Id`, `StatKey`, `Additive`, `Multiplier`.
- `GemBonus` — `StatKey`, `Additive`, `Multiplier`.
- `SocketedItem` — `ItemId`, `SocketCount`, `EmptySockets`, `GemAt(index)`,
  `Insert(index, gem)`, `Remove(index)`, `Bonuses()`.

**Adapters** (`Game.Modules.Sockets.Adapters`): `GemDefinitionData`,
`GemCatalogAsset`.

**Config fields:** `id`, `typeKey`, `tier`, `minDepth`, `displayName`,
`statKey`, `additive`, `multiplier`.

**Behaviour worth knowing before reuse.** A socket holds one gem and cannot be
filled twice; a gem taken out leaves the socket empty and reusable. `Bonuses()`
folds every gem onto its own stat: flat parts summed, multipliers compounded,
one entry per stat touched. `StatKey` is opaque, so this module never imports a
stat system.

**Reuse notes.** This is the upgrade slot for any ARPG gear. `SocketCount` of
zero is a plain item; one is an artifact with a single gem slot. Whether a gem
can be pried back out is a design choice, and this module allows it.

---

### Merchants

**Purpose.** What a shop stocks at its level, and what changes hands at what
price.

**Public API** (`Game.Modules.Merchants`):
- `StockEntry` — `ItemId`, `ValueGold`, `MinShopLevel`, `MaxShopLevel`,
  `IsPurchaseable`, `StockedAt(shopLevel)`.
- `MerchantStock` — `Entries`, `StockedAt(shopLevel)`.
- `PriceMath` — `BuyPrice(valueGold, markup)`, `SellPrice(valueGold, rate)`.
- `RestockConfig` — `EveryVisits`, `EveryDays`, `MinPriceFactor`,
  `MaxPriceFactor`.
- `RestockState` — `Visits`, `Days` accrued since the last restock.
- `RestockPolicy` — `Advance(state, daysElapsed)`, `ShouldRestock(state,
  config)`, `RestockPrice(listPrice, config, nextUnit)`.

**Adapters** (`Game.Modules.Merchants.Adapters`): `StockEntryData`,
`MerchantStockAsset`.

**Config fields:** `itemId`, `valueGold`, `minShopLevel`, `maxShopLevel`,
`isPurchaseable`.

**Behaviour worth knowing before reuse.** A shop level is a whole number the
game layer chooses; this module only decides who stocks what. The band ends are
included. An entry marked not purchaseable is never stocked, which is how a
quest item stays out of the shop. `SellPrice` refuses a rate above 1, so a shop
cannot credit more than list price.

**Reuse notes.** This is the shop roster for any town loop. `MerchantStock`
filters by level rather than rolling, so a shop is deterministic and a designer
can read what it carries off the config. Restocking is the other half:
`RestockPolicy` counts visits and days since the last refresh and answers when
the shelf must change, and `RestockPrice` moves a list price by one sample
inside the config's `MinPriceFactor`-`MaxPriceFactor` band, so a fresh shelf
charges fresh prices without ever leaving the band. Which wares are out is the
Loot module's `ShopStockGenerator`; this module only decides when and at what
price.

---

### Particles

**Purpose.** One authored particle look, as pure data: how a cloud is born, how
it moves, and how it dies. It never spawns anything.

**Public API** (`Game.Modules.Particles`):
- `Float3` — `X`, `Y`, `Z`. Its own type, so this module never imports an engine.
- `FloatRange` — `Min`, `Max`, `Roll(nextUnit)`.
- `Float3Range` — `Min`, `Max`, `Roll(nextUnit)`.
- `ParticlePreset` — `Name`, `MotionBlur`, `Frequency`, `MaxParticles`, `Size`,
  `FadeSpeed`, `FlipbookFrames`, `FrameSpeed`, `Gravity`, `ScaleSpeed`,
  `RotationSpeedDegrees`, `StartingOffset`, `StartingVelocity`, `StartingScale`,
  `StartingZOrientationDegrees`, `StartingOpacity`, `LifetimeSeconds`,
  `AnimationLifetimeSeconds`, `StartingFrame`, `IsFlipbook`.
- `IParticleCatalog` — `bool TryGet(string name, out ParticlePreset)`.

**Adapters** (`Game.Modules.Particles.Adapters`): `Float3RangeData`,
`FloatRangeData`, `ParticlePresetData`, `ParticleCatalogAsset`.

**Config fields:** the whole preset: emission (`motionBlur`, `frequency`,
`maxParticles`), look (`size`, `fadeSpeed`), flipbook (`flipbookFrames`,
`frameSpeed`, `animationLifetime`, `startingFrame`), motion (`gravity`,
`scaleSpeed`, `rotationSpeed`), birth (`startingOffset`, `startingVelocity`,
`startingScale`, `startingZOrientation`, `startingOpacity`, `lifetime`).

**Behaviour worth knowing before reuse.** A preset is a description, not a
system: the game layer hands it to Unity's particle system or to its own. Every
spread is a range, so two spawns of one preset never look identical. A preset
is a flipbook only when `FlipbookFrames` is above zero.

**Reuse notes.** This is the look table for any effect: smoke, blood, spell
fire, footsteps. The game layer maps `Name` to a prefab and reads the numbers
off the preset to configure it.

---

### Triggers

**Purpose.** Level things that react to proximity or to being hit, and report
what changed. It never opens a door or breaks a wall; the game layer does.

**Public API** (`Game.Modules.Triggers`):
- `TriggerKind` — `Proximity`, `Destructible`, `ProximityDestructible`.
- `TriggerState` — `Dormant`, `Active`, `Destroyed`.
- `TriggerEvent` — `None`, `Activated`, `Deactivated`, `Destroyed`.
- `ActivationRadii` — `ActivateRadius`, `DeactivateRadius`.
- `ProximityTrigger` — `Kind`, `Radii`, `HitPoints`, `State`, `IsDestroyed`,
  `Update(distance)`, `Hit(damage)`.
- `TriggerSet` — `Triggers`, `Add(trigger)`, `UpdateAll(distances)`.
- `TrapKind` — what kind of trap waits in the room.
- `TrapProfile` — how one trap kind springs: how close a body must be, and what
  the damage roll draws between. The two damage ends follow the same uniform
  contract as a stat roll range: the answer lands between them.
- `Trap` — one trap in a level: armed until a body comes within its radius, then
  springs exactly once. One-shot by design: a trap a monster already sprung
  stays spent. It reports the spring and never touches a scene: the game layer
  rolls the damage and applies it.
- `TrapMath` — the rolls around one sprung trap: the damage and the block.

**Adapters** (`Game.Modules.Triggers.Adapters`): `TriggerDefinitionData`,
`TriggerSetAsset`, `TrapDefinitionData` (serialized form of one trap type in a
level's trap table).

**Config fields:** `kind`, `activateRadius`, `deactivateRadius`, `hitPoints`.

**Behaviour worth knowing before reuse.** The two radii do real work: a thing
fires inside the activate radius and only rests once the body is beyond the
deactivate radius, so a door standing half open at the edge of its own trigger
does not flicker. A broken thing reports nothing further, ever. A `Proximity`
thing ignores damage entirely.

**Reuse notes.** This is the level interaction set: doors, chests, traps,
crates. `TriggerSet.UpdateAll` ticks a whole level in one call and returns only
the things that changed.

---

### Audio

**Purpose.** Which sound goes with which event, and how loud it is where the
listener stands. The Api half never loads a clip and never plays anything;
playback lives in the Adapters half (`SFXLibrary`, `AmbientLoop`, `MusicFader`).

**Public API** (`Game.Modules.Audio`):
- `SoundEvent` — `Idle`, `Roar`, `Step`, `Attack`, `Miss`, `Strike`, `Death`,
  `Greet`, `Activate`, `Deactivate`, `Ambient`, `SpellCast`, `Potion`, `Gold`,
  `Pickup`, `UiClick`, `LevelUp`.
- `SoundEmitter` — `BaseVolume`, `BaseRadius`.
- `SoundSet` — `Add(event, soundKey)`, `SoundFor(event)`, `Has(event)`, `Events`.
- `AudioMath` — `VolumeAt(emitter, distance)`.

**Adapters** (`Game.Modules.Audio.Adapters`): `SoundEntryData`, `SoundSetAsset`,
`MusicFader` (two `AudioSource`s fading between each other; a null clip plays
silence), `SfxEntry`, `SFXLibrary` (config-driven event-to-`AudioClip` playback:
bounded gain clamped 0..1, one event never overlaps itself, `Play`/`PlayAt`),
`AmbientLoop` (one looping ambience bed per zone, `SetLoop(clip)`),
`ProceduralSoundDefaults` (placeholder clips generated in code: `Entries()`
mapping, `TownAmbience()` birdsong, `DungeonAmbience()` cave bed).

**Config fields:** `baseVolume`, `baseRadius`, `sounds` (`soundEvent`,
`soundKey`).

**Behaviour worth knowing before reuse.** Volume falls off linearly and reaches
silence exactly at the edge of the radius, so there is no tuning curve to
argue about. A set answers `null` for an event it was never given rather than
guessing, so a creature with no roar has no roar.

**Reuse notes.** This is the sound table for any creature or prop. `SoundSet`
is a set of keys, so the same config works for FMOD, for Unity's audio, or for
a custom player.

---

### Scatter

**Purpose.** Where a bunch of props lands, and how each is spun and sized. Pure
geometry.

**Public API** (`Game.Modules.Scatter`):
- `Placement` — `X`, `Y`, `Z`, `RotationDegrees`, `Scale`.
- `PlacementRule` — `MinBunch`, `MaxBunch`, `MinOffset`, `MaxOffset`,
  `BaseRotationDegrees`, `ScaleVariation`, `Rotateable`.
- `ScatterMath` — `Scatter(rule, centreX, centreY, centreZ, nextUnit)`.
- `ContainerScatterRules` — `CountForDepth(depth)`,
  `PlaceInRoom(roomWidth, roomHeight, count, rule, nextUnit)`,
  `PerimeterAnchors(roomWidth, roomHeight)`. Containers hug room edges and
  corners; positions are room-local square units.

**Adapters:** none. The rule flows through prop config the game already owns.

**Config fields:** none.

**Behaviour worth knowing before reuse.** The count is drawn from the rule's
bunch range. Each piece is pushed out at a random angle and a random distance
inside the offset span, so the bunch fills a disc rather than a ring.
`Rotateable` off pins every piece at `BaseRotationDegrees`, which is how
brickwork stays straight while undergrowth looks wild. `ScaleVariation` swings
both ways around 1, so pieces grow and shrink.

**Reuse notes.** This is the strewn-props rule for any level dressing: rocks,
grass, bones, crates. It places nothing: the game layer reads the placements
and instantiates.

---

### Dialogue

**Purpose.** Greetings a character says, and the hint pool the game shows.
Wording stays in the game's own text tables, so this module never hardcodes a
sentence in any language.

**Public API** (`Game.Modules.Dialogue`):
- `GreetingLine` — `TextKey`, `SoundKey`.
- `GreetingSet` — `Lines`, `Pick(nextUnit)`.
- `TipEntry` — `TextKey`, `ContextKey`.
- `TipPool` — `Tips`, `ForContext(contextKey)`, `NextTip(nextUnit)`.

**Adapters** (`Game.Modules.Dialogue.Adapters`): `GreetingLineData`,
`TipEntryData`, `DialogueAsset`.

**Config fields:** `greetings` (`textKey`, `soundKey`), `tips` (`textKey`,
`contextKey`).

**Behaviour worth knowing before reuse.** A tip pool never repeats the tip it
just showed, so a loading screen does not read like a stuck record. A tip with
no context applies everywhere; a tip with one applies only there.
`ForContext` returns both kinds, so the caller never has to remember the
always-on ones.

**Reuse notes.** This is the voice of any NPC and the hint layer of any game.
Both halves of a line are opaque keys: the game layer owns the wording, so
localisation is a text table swap and no code changes.

---

### Settings

**Purpose.** The settings a game exposes: what each one is, where its bounds
are, and what its value is now. It validates and stores. It never touches a
file, a screen or a sound device.

**Public API** (`Game.Modules.Settings`):
- `SettingKind` — `Toggle`, `WholeNumber`, `Fractional`, `Choice`.
- `SettingFailure` — `None`, `UnknownKey`, `WrongKind`, `OutOfRange`,
  `NotAChoice`.
- `SettingValue` — `Flag`, `Number`, `Text`, `FromToggle`, `FromNumber`,
  `FromChoice`.
- `SettingDefinition` — `Key`, `Kind`, `Min`, `Max`, `Default`, `Choices`,
  `Validate(value)`.
- `SettingsStore` — `Register`, `IsKnown`, `TryGetDefinition`, `Set`, `Get`,
  `Reset`, `ResetAll`.

**Adapters:** none. A game registers its settings at startup.

**Config fields:** none.

**Behaviour worth knowing before reuse.** A refused value leaves the setting
exactly as it was, so a slider that overshoots cannot corrupt the store. A
`WholeNumber` setting refuses a fraction as `WrongKind` rather than rounding
it, because a half level is a mistake and not a value. A `Choice` setting
refuses a word it was not given. A `Toggle` accepts any value and reads its
`Flag`.

**Reuse notes.** This is the settings registry for any game. The game layer
reads the values and applies them: volume goes to the mixer, quality goes to
the renderer. Persistence is the game layer's job too, so this module never
knows where settings are stored.

---

### Playlist

**Purpose.** The music queue: which tracks exist, which is playing, and which
comes next. Plus which zone's music is audible and how the mix moves between
zones. It holds the queue, the clock and the crossfade timer and nothing else.

**Public API** (`Game.Modules.Playlist`):
- `PlayMode` — `InOrder`, `RepeatAll`, `RepeatOne`, `Shuffle`.
- `Track` — `Id`, `DurationSeconds`.
- `Playlist` — `Tracks`, `Current`, `Mode`, `IsPaused`, `Add`, `Start`, `Pause`,
  `Resume`, `Advance(nextUnit)`, `JumpTo(index)`.
- `MusicZone` — `Town`, `Dungeon`, `Battle` (priority: Battle over Dungeon over Town).
- `ZoneMusic` — `CrossfadeSeconds`, `BattleEnterSeconds`, `BattleExitSeconds`,
  `ActiveZone`, `PreviousZone`, `IsCrossfading`, `Mix`, `SetLocation(isAtHaven)`,
  `ReportCombat(anyEngaged)`, `Tick(deltaSeconds)`.

**Adapters:** none. The queue is built from whatever the game lists.

**Config fields:** none.

**Behaviour worth knowing before reuse.** `Advance` returns null once an
`InOrder` queue runs out, which is how a caller knows the music has ended.
`RepeatOne` returns the same track every time. `Shuffle` never lands on the
track just played while there is another to pick. `JumpTo` clears the pause.
`ZoneMusic` debounces battle on both edges: battle enters only after a steady
engagement (`BattleEnterSeconds`) and leaves only after steady calm
(`BattleExitSeconds`), so a fight does not flicker in and out. Town and Dungeon
follow the location at once. A switch mid-fade starts a fresh fade from the
zone that was active; `Mix` runs 0 to 1 over `CrossfadeSeconds`.

**Reuse notes.** This is the soundtrack queue for any game. `Track.Id` is
opaque, so it maps onto a clip, an FMOD event or a file. The module never
loads a clip and never plays anything.

---

### CameraPaths

**Purpose.** A route the camera flies: timed marks, easing between them, and
where the camera is at any moment. It never moves a camera and never owns a
cutscene.

**Public API** (`Game.Modules.CameraPaths`):
- `Easing` — `Linear`, `EaseIn`, `EaseOut`.
- `CameraPose` — `X`, `Y`, `Z`, `Zoom`.
- `CameraKeyframe` — `TimeSeconds`, `Pose`, `Easing`.
- `CameraPath` — `Add`, `Keyframes`, `DurationSeconds`, `Sample(timeSeconds)`.
- `EasingMath` — `Apply(amount, easing)`.

**Adapters:** none. Paths are authored wherever the game keeps its cutscenes.

**Config fields:** none.

**Behaviour worth knowing before reuse.** Marks may be added in any order and
the path sorts them, but two marks may not share a moment. A sample before the
first mark holds the first pose and one after the last holds the last, so a
caller never clamps time itself. `EaseIn` is a square curve, `EaseOut` its
mirror, and both stay inside 0 to 1 whatever the input.

**Reuse notes.** This is the camera route for any cutscene, intro flyover or
level pan. `Zoom` is whatever the game wants it to be: field of view, ortho
size, or distance.

---

### Transfer

**Purpose.** The rules of moving quantities between two storages: what would
change hands, and whether a move is all or nothing. It never touches a
container.

**Public API** (`Game.Modules.Transfer`):
- `TransferFailure` — `None`, `EmptyRequest`, `NothingToMove`, `NoRoom`.
- `TransferRequest` — `ItemId`, `Requested`.
- `TransferPlan` — `ItemId`, `Requested`, `Moved`, `LeftBehind`, `IsComplete`.
- `TransferMath` — `Plan`, `PlanAtomic`, `Check`, `TotalMoved`.

**Adapters:** none. Containers stay the game's own.

**Config fields:** none.

**Behaviour worth knowing before reuse.** A move takes as much as the source
holds, the destination has room for, and the caller asked for: whichever is
smallest wins. `PlanAtomic` moves nothing at all when any one item kind cannot
go in full, which is the right rule for handing in a quest set or paying for a
purchase. A count query that answers negative is a bug and is rejected rather
than clamped.

**Reuse notes.** This is the move rule for pack to stash, pack to chest, pack
to vendor. It takes `Func<string, int>` queries rather than an inventory type,
so it never imports one and works with any container a game already owns.

---

### World

**Purpose.** The map: which places exist, which of them reach which, and what
sits at each depth. It never loads a level and never seeds anything.

**Public API** (`Game.Modules.World`):
- `LocationKind` — `Haven`, `Dungeon`, `Portal`.
- `WorldLocation` — `Id`, `Kind`, `Depth`, `X`, `Y`.
- `WorldMap` — `Add`, `Connect`, `Has`, `TryGet`, `Neighbours`, `IsReachable`,
  `AtDepth(depth)`, `SetActs(table)`, `Acts`, `TryActAt(depth, out act)`.
- `Act` — `Id`, `Name`, `MinDepth`, `MaxDepth`, `TilesetThemeId`,
  `ActBossId`, `Covers(depth)` (fate-arpg-115).
- `ActTable` — ordered contiguous act bands from depth 1: `Acts`, `Count`,
  `TryActAt(depth, out act)`, `ActEndDepths`.

**Adapters** (`Game.Modules.World.Adapters`): `ActData`, `ActCatalogAsset`
(`Table` builds the validated `ActTable`).

**Config fields:** acts (`id`, `name`, `minDepth`, `maxDepth`,
`tilesetThemeId`, `actBossId`) in `Assets/Config/World/ActCatalog.asset`.

**Config fields:** none.

**Behaviour worth knowing before reuse.** `Connect` joins two places both ways,
so the map is undirected and a caller never adds the reverse link. Every place
reaches itself. `IsReachable` answers about any route at all, however many
steps it takes, so it is the question "can I get there eventually" rather than
"is it next door". `AtDepth` answers in the order places were added.

**Reuse notes.** This is the world graph for any game with a map: a town, a
dungeon ladder, a set of portals. Whether a place is a town or a dungeon is
`LocationKind`, which is a grouping tag; what a place means is the game's
business.

---

### SaveNaming

**Purpose.** What a save file may be called: the rules a name must pass before
it reaches the disk.

**Public API** (`Game.Modules.SaveNaming`):
- `SaveRoot` — `Player`, `Settings`, `Screenshots`, `Logs`.
- `SaveNameFailure` — `None`, `Empty`, `TooLong`, `HasPeriod`, `HasWhitespace`,
  `HasSlash`, `HasControl`.
- `SaveNaming` — `MaxLength`, `Check(name)`, `IsValid(name)`, `SafeName(name)`,
  `PathFor(root, name)`.

**Adapters:** none. The game layer does the writing.

**Config fields:** none.

**Behaviour worth knowing before reuse.** No periods, no whitespace, no
slashes, no control characters, and a hard length limit. The rules are strict
on purpose: a name reaches the file system. `SafeName` drops every forbidden
character rather than replacing one, keeps the rest in order, and is never
empty, so input made of nothing but punctuation still yields something to
write to. `PathFor` refuses an invalid name rather than quietly sanitising it.

**Reuse notes.** This is the naming rule for any game that writes player-named
files: saves, screenshots, level exports. `SaveRoot` is the folder a file goes
in; add to the list rather than encoding paths in callers.

---

### Fishing

**Purpose.** What a cast lands: the catches a depth allows, drawn by weight,
plus the cast-wait-reel timing game that decides whether anything lands at all.

**Public API** (`Game.Modules.Fishing`):
- `CatchEntry` — `ItemId`, `Weight`, `MinDepth`, `MaxDepth`, `LivesAt(depth)`.
- `CatchTable` — `Entries`, `Cast(depth, nextUnit)`, `CatchableAt(depth)`.
- `FishingPhase` — `Idle`, `Waiting`, `ReelWindow`, `Landed`, `Lost`.
- `FishingMinigame` — `Cast()`, `Tick(seconds)`, `TryPress()`, `Phase`,
  `PhaseSecondsLeft`, `BiteDelaySeconds`, `ReelWindowSeconds`.

**Adapters:** `CatchTableAsset` (ScriptableObject, `Setup`/`ToCatchTable`,
rows of `CatchEntryData`).
Shipped asset: `Assets/Config/Fishing/TownCatchTable.asset`.

**Config fields:** per row: `itemId`, `weight`, `minDepth`, `maxDepth`.

**Behaviour worth knowing before reuse.** Only catches living at the depth are
in the pool, so a deep catch never turns up in shallow water. A cast where
nothing lives throws rather than returning nothing: that is a design error in
the table, not an empty hook. The depth band ends are included. The minigame
never reads a clock: the game ticks it with elapsed seconds, so tests drive it
deterministically. A press before the bite resolves `Lost` (reels too early);
an expired window resolves `Lost` too; one oversized tick passes through the
window instead of skipping it.

**Reuse notes.** This is the catch roll and the timing beat for any fishing,
foraging or digging. `ItemId` is opaque, so a catch can be a fish, a piece of
junk or a quest object. What the catch does once landed is the game's business.

---

### Entitlements

**Purpose.** What the player owns, and which content that opens. It never asks
a store anything.

**Public API** (`Game.Modules.Entitlements`):
- `Entitlement` — `Key`, `DisplayName`.
- `GatedContent` — `ContentId`, `RequiredKeys`.
- `EntitlementLedger` — `OwnedCount`, `Owns`, `Grant`, `Revoke`, `IsAvailable`,
  `AvailableAmong(contents)`.

**Adapters:** none. The game layer reads a receipt and calls `Grant`.

**Config fields:** none.

**Behaviour worth knowing before reuse.** Content with no requirement is open
to everyone. Every listed key must be owned: one missing keeps it closed.
`Revoke` closes content again, so a refund or a licence lapse is a real
event.

**Reuse notes.** This is the content gate for any game with expansions, deluxe
editions or pre-order items. `Key` is opaque and agreed between the store and
the game, so the module never learns what a store is.

---

### Summons

**Purpose.** The creatures a player has called up and still has out: the
roster, the cap and the lifetimes. It never spawns a body and never fights.

**Public API** (`Game.Modules.Summons`):
- `SummonKind` — `Pet`, `Minion`, `Totem`.
- `SummonDefinition` — `Id`, `Kind`, `FollowsLeader`, `CollidesWithMinions`,
  `MatchSpeed`, `LifetimeSeconds`.
- `SummonedCreature` — `Definition`, `Slot`, `RemainingSeconds`.
- `SummonRoster` — `Capacity`, `Active`, `IsFull`, `Call`, `Dismiss`, `Tick`,
  `AtSlot(slot)`.

**Adapters:** none. Definitions come from whatever the game spells out.

**Config fields:** none.

**Behaviour worth knowing before reuse.** A call onto a full roster fails and
changes nothing, so the roster is never left half updated. A new creature takes
the lowest free formation slot, and a dismissed creature's slot is reused
before new ones are taken. A lifetime of zero means the creature lasts until
it is dismissed, so `Tick` never drops it.

**Reuse notes.** This is the companion roster for any game with pets, minions
or totems. `MatchSpeed` and `FollowsLeader` are instructions to the game layer,
not behaviour here: the module never moves anything.

---

### Achievements

**Purpose.** What the game counts the player towards, and what that unlocks. It
never pops a notification, never writes to a store and never sees a scene.

**Public API** (`Game.Modules.Achievements`):
- `AchievementDefinition` — `Id`, `StatKey`, `Threshold`, `IsHidden`.
- `AchievementTracker` — `Add`, `Report(statKey, amount)`, `ProgressOf(id)`,
  `RemainingFor(id)`, `IsUnlocked(id)`, `UnlockedCount`, `Visible()`.
- `FeatDefinition` — `Id`, `Name`, `StatKey`, `Threshold`. One milestone feat.
- `FeatTracker` — `Register`, `Counter`, `IsUnlocked`, `Increment`, `SetCounter`,
  `Save`, `Load`. One-time threshold unlocks over stat counters.

**Adapters:** none. Definitions come from whatever the game lists.

**Config fields:** none.

**Behaviour worth knowing before reuse.** One `Report` can unlock several
achievements watching the same stat, and it returns the ids that call unlocked
so the game can celebrate once each. An achievement unlocks once and never
again, so counting past the threshold changes nothing. A hidden achievement
stays out of `Visible()` until it is done.

**Reuse notes.** This is the meta-goal layer for any game. `StatKey` is opaque,
so the module never learns what a kill, a catch or a level is. Progress is
counted per achievement, not per stat, so two achievements can watch one stat
at different thresholds.

---

### Projectiles

**Purpose.** One bolt in flight: how it finds its way, how fast it turns, and
when it expires. It never spawns anything, never detects a hit and never deals
damage.

**Public API** (`Game.Modules.Projectiles`):
- `ProjectileKind` — `Straight`, `SeekCharacter`, `SeekLocation`,
  `SeekCharacterErratic`, `SeekLocationErratic`.
- `ProjectileSpec` — `Kind`, `Speed`, `TurnRateDegrees`, `LifetimeSeconds`,
  `Wander`, `IsGuided`, `IsErratic`.
- `ProjectilePose` — `X`, `Z`, `HeadingDegrees`.
- `ProjectileFlight` — `Spec`, `Pose`, `Age`, `RemainingSeconds`, `IsSpent`,
  `Tick(deltaSeconds, targetX, targetZ, nextUnit)`.
- `ProjectileMotion` — `Position`, `Step(dt, target)` (pure travel + hit
  predicate; re-aims at the target each step).
- `ProjectileStep` — `InFlight`, `Hit`, `Miss`.

**Adapters** (`Game.Modules.Projectiles.Adapters`): `ArrowProjectile` —
`Launch(speed, rangeMetres, target, onHit, onMiss)`, `Tick(dt)`; a moving body
with a placeholder tracer line that reports the settle through callbacks and
never deals damage itself. Specs come from whatever the game spells out.

**Config fields:** none.

**Behaviour worth knowing before reuse.** A straight bolt never turns and
ignores the target entirely. A guided bolt turns towards its target at no more
than `TurnRateDegrees` per second, so a slow-turning bolt overshoots a target
that steps aside. An erratic bolt weaves off its clean line by up to
`Wander`, drawn from the random source so a flight is reproducible. A spent
bolt does not move and reports its last pose. `ProjectileMotion`'s hit
predicate is travel-only: `Hit` means the step reached the target position,
never that anything was damaged.

**Reuse notes.** This is the flight for any arrow, fireball, missile or thrown
weapon. The game layer reads `Pose` and decides what the bolt has reached:
this module never tests for a hit.

---

### SkillRanks

**Purpose.** What a character is good at, how far each skill has come, and what
a rank is worth.

**Public API** (`Game.Modules.SkillRanks`):
- `SkillKind` — `Sword`, `Axe`, `Bow`, `Club`, `Hammer`, `Polearm`, `Spear`,
  `Staff`, `Shield`, `DualWield`, `CriticalStrike`, `AttackMagic`,
  `DefenseMagic`, `CharmMagic`, `Spellcasting`.
- `SkillRank` — `Kind`, `Level`.
- `SkillBonus` — `PerLevel`, `AtLevel(level)`.
- `SkillSet` — `MaxLevel`, `TotalLevels`, `RankOf`, `IsMaxed`, `Spend`, `Set`,
  `Taken()`.
- `SkillRankBook` — `MaxRank`, `Rank(kind)`, `CanRank(kind)`, `PendingSpent`,
  `TryBuy(kind, availablePoints)`, `Confirm()`, `UndoPending()`.
- `SkillPointPool` — `Unspent`, `GrantRankUp()`, `TrySpend(amount)`.
- `SkillEffectMapping` — `AccuracyBonus(rank)`, `CritChanceBonus(rank)`,
  `BlockChanceBonus(rank)`, `SpellDamageMultiplier(rank)`,
  `ManaCostMultiplier(rank)` (+ per-rank constants).
- `SkillNodeKind` — `Passive`, `Active`.
- `SkillNode` — `Id`, `BranchId`, `DisplayName`, `Kind`, `RequiredSkill`,
  `RequiredRank`, `EffectKey`, `EffectValue`, `SpellId`; built through the
  `Passive(...)` and `Active(...)` factories.
- `SkillBranch` — `Id`, `DisplayName`, `Nodes` (at least one node, enforced).
- `SkillTree` — `ClassId`, `Branches` (exactly three, enforced), `Nodes`,
  `FindNode(nodeId)`, and the single unlock path
  `Unlock(progress, pool, ranks, nodeId)` with `PointsPerNode` (checks run
  unknown -> already unlocked -> rank gate -> spend one point -> record, so a
  refusal never spends).
- `SkillTreeProgress` — `Unlocked`, `IsUnlocked(nodeId)`,
  `UnlockedEffectKeys(tree)`, `UnlockedSpellIds(tree)` (both in tree order),
  `Load(unlockedIds)` for the save round-trip.
- `UnlockResult` — `Unlocked`, `AlreadyUnlocked`, `NotEnoughPoints`,
  `RankTooLow`, `UnknownNode`.

**Adapters:** `SkillTreeAsset` (ScriptableObject) — one authored tree per class
with `ToTree()` into the pure types; its data types `SkillTreeNodeData` and
`SkillTreeBranchData` keep `kind` and `skill` as text so a YAML typo fails
loudly instead of mapping to an enum ordinal.

**Config fields:** `Assets/Config/SkillTrees/<Class>SkillTree.asset` —
`classId`, three `branches` (`id`, `displayName`) with `nodes` (`id`,
`displayName`, `kind`, `skill`, `requiredRank`, then `effectKey`/`effectValue`
for a passive or `spellId` for an active). Passives name only the five effects
this module maps (`accuracy`, `critChance`, `blockChance`, `spellDamage`,
`manaCostReduction`); active nodes name a spell the game's spellbook knows.

**Behaviour worth knowing before reuse.** `Spend` returns -1 once a skill is at
the top and changes nothing, so a caller cannot overspend. Only skills with at
least one level appear in `Taken()`. `Set` is for character creation and for
loading a save; it refuses a rank above the top. The tree's `Unlock` is the
only path that opens a node — callers never branch per node. The module's root
asmdef carries `noEngineReferences: false` because the Adapters folder holds
the ScriptableObject; the Api folders stay engine-free by the folder law.

**Reuse notes.** This is the proficiency layer for any game with weapon or
magic skills. `SkillKind` is the extension point: swap the list for the skills
your game has. What a rank means in combat is the game layer's job; `SkillBonus`
is here so a game can express "+2.5 per level" without inventing its own curve.
Neighbour: `Circuit` (crosscode-modules project) is a level- and
parent-gated node tree for another game — this entry's `SkillTree` is this
project's rank-gated one, extended in place per its ticket.

---

### Archetypes

**Purpose.** One way to start a character: what it is called, what it begins
with, and how it grows.

**Public API** (`Game.Modules.Archetypes`):
- `StatBlock` — `ValueOf(statKey)`, `Stats`, `Grow(growth, levels)`.
- `ArchetypeDefinition` — `Id`, `DisplayName`, `BaseStats`, `GrowthPerLevel`,
  `StatsAt(level)`.
- `IArchetypeCatalog` — `bool TryGet(string id, out ArchetypeDefinition)`.
- `CharacterClass` — the playable classes: `Warrior`, `Rogue`, `Sorcerer`,
  `Ranger`.
- `ClassStatBlock` — what one class starts with: `Strength`, `Dexterity`,
  `Vitality`, `Intelligence`, `Mana`; no negative stat, equality for tests.
- `IClassPlayer` — `ApplyClass(classId, block)`: what a player implements to
  receive a class, so the catalog never reaches out of this module.

**Adapters:** `ClassCatalogAsset` — the playable-class catalog (config at
`Assets/Config/Archetypes/ClassCatalog.asset`): `TryGetBlock(classId, out
block)` answers what a class starts with, `Apply(classId, player)` hands one
class to an `IClassPlayer` in a single call, and an id the catalog does not
hold is refused with the player untouched. Archetypes are authored wherever
the game keeps its character data.

**Config fields:** none.

**Behaviour worth knowing before reuse.** Level one is the base block with no
growth, so the growth counts levels above the first. A stat the growth touches
but the base never set comes out of nothing, which is how a class gains
something it did not start with. A stat neither sets reads as zero. The grown
block keeps the base block's stat order.

**Reuse notes.** This is the character class for any game with classes,
lineages or starting kits. `StatBlock` keys are opaque, so the module never
learns what strength is. Add a class by adding data, not code.

---

### Durability

**Purpose.** How a worn thing holds up: the count, the state, and what a repair
puts back. It never breaks a scene object and never removes anything from a
pack.

**Public API** (`Game.Modules.Durability`):
- `DurabilityState` — `Intact`, `Worn`, `Broken`.
- `WearRule` — `MaxDurability`, `LossPerUse`, `UsesFromFull`.
- `ItemWear` — `Rule`, `Remaining`, `State`, `IsBroken`, `Use`, `Wear(amount)`,
  `Repair(amount)`.

**Adapters:** none. Wear rules come from whatever the game's items say.

**Config fields:** none.

**Behaviour worth knowing before reuse.** `Use` returns false on the use that
breaks the thing, so a caller learns it broke rather than finding out later.
A broken thing cannot be worn further and never goes negative. `Repair` works
on a broken thing too and brings it back into service if the repair reaches
above zero; that is the moment repair matters most. Repair never takes a thing
past full strength.

**Reuse notes.** This is the wear layer for any game where gear degrades:
weapons that shatter, gems that crack, tools that dull. Whether a broken thing
is lost forever or is repairable is the game layer's choice; this module makes
both expressible.

---

### Lineage

**Purpose.** The family tree and the inheritance rules behind one retirement:
who descended from whom, which generation they sit at, and what an heir carries
out of the old run. It never names anybody and never sees a character sheet.

**Public API** (`Game.Modules.Lineage`):
- `LineageEntry` — `Name`, `ParentName`, `Generation`, `IsFounder`.
- `LineageTree` — `Count`, `Record`, `Has`, `TryGet`, `GenerationOf`,
  `ChildrenOf`, `DescendantsOf`, `AtGeneration`, `Entries`, `DeepestGeneration`.
- `Retirement` — `GoldSharePercent`, `HealthBonusPerGeneration`, `GoldShare`,
  `HealthBonus`, `RecordRetirement`: the inheritance rules behind one
  retirement (half the carried purse, +5 MaxHealth per generation) and the
  tree append that records the founder and the heir.

**Adapters:** none. The tree is built from whatever the game records.

**Config fields:** none.

**Behaviour worth knowing before reuse.** The generation is worked out from the
parent rather than taken from the caller, so the tree can never be recorded
inconsistent even if a caller gets it wrong. A founder is always generation
zero and must say so. A child of someone not yet recorded is rejected rather
than silently orphaned. `DescendantsOf` answers nearest first. `Entries` lists
every character in record order, parents before children — the order a save
needs.

**Reuse notes.** This is the heritage layer for any game where characters come
back as their own descendants. What passes down the line beyond the stated
rules is the game layer's job; this module only knows who is whose and what the
rules hand over.

---

### Revive

**Purpose.** Death's "choose your fate" policy: the three revive options and
the three fates of the death screen, and what each costs out of the purse. It
never touches gold, health or the run itself; the game layer applies the
outcome.

**Public API** (`Game.Modules.Revive`):
- `ReviveOption` — `ReviveInPlace`, `ReviveInTown`, `AbandonRun`.
- `ReviveOutcome` — `Cost`, `ReturnsToTown`, `ResetsRun`, `RestoresFullHealth`.
- `RevivePolicy` — `InPlaceGoldFraction`, `InTownGoldFraction`,
  `CostFor(option, gold)`, `Resolve(option, gold)`.
- `FateOption` — `Resurrect`, `Retire`, `NewGame`.
- `FateOutcome` — `GoldPenalty`, `KeepsCharacter`, `PassesLineOn`,
  `StartsFresh`, `ReturnsToTown`.
- `FatePolicy` — `ResurrectGoldFraction`, `GoldPenalty(gold)`,
  `Resolve(option, gold)`.

**Adapters:** none. Pure policy.

**Config fields:** none. The gold shares are constants on `RevivePolicy` and
`FatePolicy`.

**Behaviour worth knowing before reuse.** Gold is the only currency: standing
up where you fell costs half the purse, waking up in town costs a tenth, and
giving the run up costs nothing. Costs floor down and an empty or negative
purse costs nothing, so a choice is always payable. Every option revives at
full health; only the price, the destination and whether the run survives
differ. The fate trio is the death screen's second shape: resurrect keeps the
character and costs a quarter of the purse (floored), retire costs no purse
toll (the heir's share is the Lineage module's rule) and passes the line on,
and a new game wipes the sheet to a fresh boot.

**Reuse notes.** This is the death-choice layer for any game with a FATE-style
death screen. What "run reset" means, where town is and how a revive is applied
are the game layer's job; this module only prices and shapes the choice.

---

### Fame

**Purpose.** Fame from kills and quests, the renown ranks it buys, the
gold-for-renown exchange, and the rank gate query. It never decides what a
rank unlocks.

**Public API** (`Game.Modules.Fame`):
- `FameRank` — `Id`, `Name`, `Threshold`. One rung of the ladder.
- `FamePayouts` — `KillBase`, `QuestBase`, `KillFame(monsterStrength, depth)`,
  `QuestFame()`. Kill fame is the base plus strength plus depth.
- `FameTracker` — `Fame`, `RankIndex`, `Rank`, `IsAtLeast(rankId)`,
  `RankOf(rankId)`, `TryNextRank(out next)`, `AddFame(amount)`,
  `RestoreFame(fame, rankIndex)`.
- `RenownExchange` — `BasePriceGold`, `PriceForNextRank(currentRankIndex)`,
  `Quote(tracker, gold)`. The gold-for-renown trade: one rank step costs the
  base price times the rank index held now (500 gold x rank index at the
  game's numbers).
- `RenownQuote` — `Outcome`, `PriceGold`, `FameToGrant`, `RankSteps`. One
  purchase decision: what it costs and how far it raises fame.
- `RenownPurchaseOutcome` — `Purchased`, `AtMaxRank`, `NotEnoughGold`.

**Adapters:** none. Ranks and payouts come from the game's own wiring.

**Config fields:** none in the module. The rank table and the payout bases are
constructor data.

**Behaviour worth knowing before reuse.** The first rank must cost zero fame
and thresholds must strictly ascend. `AddFame` returns true exactly when the
rank rose, so the caller announces it once. `TryNextRank` reports false at
the top rank. `RestoreFame` restores fame and
rank as saved and never reports a rank-up, so loading is silent. `IsAtLeast`
and `RankOf` throw on an unknown rank id rather than guessing. The exchange
buys exactly one rank step per purchase: `Quote` grants fame only to the next
rank's threshold and returns `RankSteps` 1, so a purchase can never skip a
rank.

**Reuse notes.** This is the reputation layer for any game where deeds earn
standing. What a rank unlocks (loot, vendors, dialogue) is the game layer's
choice; the module only knows who stands where.

---

### Hud

**Purpose.** The always-visible HUD: health and mana bars, experience,
gold and potion counters, and spell slots. The game layer computes one
snapshot per frame; the module only formats and displays it.

**Public API** (`Game.Modules.Hud`):
- `HudBar` — `Current`, `Max`, `Fill` (clamped 0..1).
- `HudXp` — `Level`, `IntoLevel`, `LevelSpan`, `Fill`; a span of zero marks a
  maxed character.
- `HudSlotState` — `Empty`, `Ready`, `Unaffordable`, `OnCooldown`.
- `HudSlot` — `Label`, `Hotkey`, `State`, `Cooldown01`.
- `HudSnapshot` — health and mana bars, left and right experience, gold,
  potions, fame with its renown rank name and the spell slots. One frame of
  HUD state; fame and rank name read empty for a game with no fame.
- `HudRules` — `Fill`, `XpFill`, `CooldownFraction`, `SlotState`; how a bar
  fills and when a spell slot greys out. A cooldown outranks missing mana.
- `HudFormat` — `BarLabel` ("45/100"), `XpLabel` ("Lv 3  120/200", "Lv 5 MAX",
  "—" when there is nothing to show), `CountLabel` ("x12").
- `HudEffectKind` — `Buff`, `Debuff`: which half of the effect strip an icon
  belongs to.
- `HudEffectIcon` — `Id`, `Label`, `DurationSeconds`, `RemainingSeconds`,
  `Kind`, `Fill`: one running effect in one frame, built by the game layer
  from its effect state.

**Adapters** (`Game.Modules.Hud.Adapters`): `HudCanvas` (one entry point,
`Apply(HudSnapshot)`), `HudBarView`, `HudCounterView`, `HudSlotView`,
`HudEffectStripView` (self-building buff/debuff strip: `Attach(parent)` +
`Apply(IReadOnlyList<HudEffectIcon>)`), `HudEffectColors` (`For(HudEffectKind)`
frame colours). Every view field is optional; leave one empty to omit it.

**Config fields:** view fields on the adapters: `fillImage`, `label`,
`caption`, `value`, `background`, `cooldownOverlay`, `hotkeyLabel`,
`nameLabel`, `readyColor`, `blockedColor`, `slotViews`.

**Reuse notes.** Any game with a live resource display reuses this as-is:
bars and counters take plain numbers, spell slots take plain states. The
module never sees a game's stats, spells or scenes. Teardown destroys the
canvas object; the module holds no state and subscribes to nothing.

---

### ZoomCycle

**Purpose.** The cycle a toggle key walks through three view states: off,
normal, zoomed, back to off. It holds the state and the advance rule; what
the states mean is the game's business.

**Public API** (`Game.Modules.ZoomCycle`):
- `ZoomState` — `Off`, `Normal`, `Zoomed`.
- `ZoomCycle` — `State`, `Advance()`. Starts at `Off`; `Advance()` moves to
  the next state and reports it.

**Adapters:** none.

**Config fields:** none. The state names and the order are the contract.

**Behaviour worth knowing before reuse.** A fresh cycle starts at Off, so the
first press shows the normal view. The wrap is part of the contract: after
Zoomed comes Off again.

**Reuse notes.** This is the view-mode toggle layer for any game with a small
set of display modes a key cycles through. What each mode draws is the game
layer's job.

---

### Interactables

**Purpose.** Walk-up dungeon interactables — fountains and shrines — and the rules of using one: charge bookkeeping, clamped restorations, and a timed blessing window. It never heals, spends mana or applies stat effects: the game layer reads the result and acts.

**Public API** (`Game.Modules.Interactables`):
- `InteractableKind` — `Healing`, `Mana`, `Buff`.
- `InteractableDefinition` — `Id`, `Kind`, `Charges`, `AmountFraction`, `EffectId`, `BuffDurationSeconds`. `Charges <= 0` means unlimited. `EffectId` is an opaque `Effects` catalog id.
- `InteractResult` — `Used`, `Kind`, `Amount`, `EffectId`, `BuffDurationSeconds`, `BuffRefreshed`.
- `Interactable` — `Definition`, `ChargesRemaining`, `IsUsed`, `BuffRemainingSeconds`, `IsBuffActive`, `Use(current, maximum)`, `Tick(deltaSeconds)`.
- `ContainerKind` — `Pot`, `Crate`, `SmallChest`, `BigChest`.
- `LootContainer` — `Kind`, `MaxHp`, `CurrentHp`, `LootTableId`, `IsBroken`, `TakeDamage(amount)`, `Opened` (fires exactly once on break: the fate-arpg-090 mimic seam).

**Adapters** (`Game.Modules.Interactables.Adapters`):
- `InteractableDefinitionData` — serializable mirror of `InteractableDefinition`; `ToDefinition()`.
- `InteractablesAsset` — catalog of entries; `ToDefinitions()`, `Setup(data)`.
- `ContainerAgent` — damageable placeholder body for one container; `Setup(container, tint)`, `TakeDamage(amount)`, `Container`, `IsBroken`.
- `ContainerDefinitionData` — authored container row (kind, hp, loot table, gold odds); `ToContainer()`, `Defaults()`.

**Config fields:** `id, kind, charges, amountFraction, effectId, buffDurationSeconds` per entry.

**Behaviour worth knowing before reuse.** `Use` on an exhausted charge-limited interactable returns `Used = false` and changes nothing. `Healing` and `Mana` restore `min(AmountFraction * maximum, maximum - current)`: no overheal, ever. `Buff` restarts its window on every use (refresh rule) and reports `BuffRefreshed` when a live window was restarted. `Tick` expires the window and clamps at zero; the module reads no clock.

**Reuse notes.** The blessing window is the interactable's own lifetime (used state, refresh rule), not a stat system: stat effects stay in `Effects`, referenced by the opaque `EffectId`, and the game layer looks the id up and applies it.

---

### Gambling

**Purpose.** A gambler's fixed-price draw: the player pays the band's price
before the roll and receives an unidentified item, rolled juicier than the
dungeon loot tables. Holds the bands, the price and the roll; what the draw
becomes and how it is masked is the game's business.

**Public API** (`Game.Modules.Gambling`):
- `GambleRoller` — `Bands`, `FindBand(id)`, `Roll(bandId, depth, nextUnit)`.
  One draw: item type first, then the rarity among the entries the depth
  allows. Deterministic given the random source.
- `GambleBand` — `Id`, `Name`, `PriceGold`, `TypeWeights`, `RarityWeights`,
  `RollsAt(depth)`. Fixed price: paid before the roll.
- `GambleResult` — `BandId`, `PriceGold`, `ItemTypeId`, `RarityId`. Always a
  mystery: the game layer hands it over unidentified.
- `GambleTypeWeight`, `GambleRarityWeight` — id, weight, and a `MinDepth` gate
  on the rarity side.

**Adapters:** `GambleCatalogAsset` (ScriptableObject, `Setup`/`ToBands`/`ToRoller`).
Serialized rows: `GambleBandData` (one band), `GambleTypeWeightData` (one item
type weight), `GambleRarityWeightData` (one rarity weight, carries `MinDepth`).
Shipped asset: `Assets/Config/Gambling/GambleCatalog.asset`.

**Config fields:** per band: `id`, `name`, `priceGold`, `typeWeights`
(itemTypeId, weight), `rarityWeights` (rarityId, weight, minDepth). Rarity and
type ids are opaque strings the game maps to its own catalogs.

**Behaviour worth knowing before reuse.** The skew contract lives in the band
data, not in module logic: the shipped bands weigh rare-or-stronger draws at
37.5 and 62.5 percent against the loot table's 14.3, and both prices sit under
the cheapest merchant item while staying above the unidentified resale price.
A `Roll` at a depth where the band has no eligible rarity throws instead of
degrading silently.

**Reuse notes.** Any "buy a mystery item" mechanic drops in with bands, a
depth and a random source. The module knows nothing about affixes,
identification or gold.

---

### Travel

**Purpose.** What a use of a one-use travel charm does: travel and spend the
one charge, no-op at home without spending, or nothing when no charge is left.
It decides only; it never moves anyone and never touches a pack.

**Public API** (`Game.Modules.Travel`):
- `TravelUseOutcome` — `Travelled`, `AlreadyHome`, `NoCharge`.
- `TravelUse` — `Decide(isAtHaven, hasCharge)`.

**Adapters:** none. The charm's identity and price are whatever the game spells out.

**Config fields:** none.

**Behaviour worth knowing before reuse.** The one-shot rule lives in the
outcome table: a charm away from home travels and loses its charge, so it is
good for exactly one trip. A use at home is a no-op with feedback, never an
error. A spent charm does nothing anywhere.

**Reuse notes.** The companion decision for any game with recall scrolls,
hearthstones or waystones. The game layer owns the haven, the pack and the
transition; this module owns only the verdict.

---

### Enchanting

**Purpose.** The purchase side of affix power: for gold, add a fresh affix to
a carried item or lift one it already carries one tier. Prices, tier rolls and
the add-vs-upgrade decision; what an affix does to stats stays the game's
business.

**Public API.** `Game.Modules.Enchanting` — `ItemEnchant(affixId, tier)` (the
minimal per-item enchant shape), `EnchantConfig`, `EnchantService` with
`Quote(itemLevel, current)`, `Enchant(itemLevel, current, gold, affixId,
nextUnit)`, `RollTier`, `Price`; plus `EnchantKind`, `EnchantFailure`,
`EnchantQuote`, `EnchantResult`.

**Adapters.** `EnchantCatalogAsset` (ScriptableObject): pricing fields, tier
limits, `enchantableItemIds` scope filter, `bonusRows` as `EnchantBonusRow`
rows (affixId, tier, opaque stat key, additive, multiplier).

**Config fields.** `basePrice`, `pricePerAffix`, `upgradeCostMultiplier`,
`maxTier`, `levelsPerTier`, `enchantableItemIds`, `bonusRows`.
Price rule: `round(itemLevel * (basePrice + pricePerAffix * affixCount))`,
times the multiplier for upgrades, half away from zero, floor one gold.

**Reuse notes.** `ItemEnchant` is a seam: the landed item models carry no
per-affix tier, so enchant state lives in this shape until a shared one lands
— then map across and delete the duplicate. Add-vs-upgrade is decided by state
alone: no enchants (or all at max tier) adds, otherwise the first affix below
max tier lifts one tier. The roll arrives as `Func<double> nextUnit`, so
callers seed it and tests drive exact paths.

---

### Poison

**Purpose.** One target's poison: when the ticks of a damage-over-time state
fall, when it expires, and what cures it. The state machine owns time
bookkeeping only; what a tick does is the game layer's business.

**Public API** (`Game.Modules.Poison`):
- `PoisonRule` — `DurationSeconds`, `IntervalSeconds`, `DamagePerTick`,
  `TicksPerRun`.
- `PoisonState` — `IsActive`, `RemainingSeconds`, `TickDamage`, `Apply()`,
  `Tick(deltaSeconds)`, `Cure()`.

**Adapters:** none. Durations, intervals and tick damage are constructor
data.

**Config fields:** none in the module.

**Behaviour worth knowing before reuse.** Apply-or-refresh: `Apply()` on a
running poison restarts the full run and the tick cadence, never stacks, and
returns true only for a fresh poison. The tick at the moment the poison
expires still falls; nothing falls after. `Tick` clamps time at expiry, so one
huge step pays at most a full run's ticks. `Cure()` stops everything now.

**Reuse notes.** This is the damage-over-time scheduling layer for any game
where a state ticks on a clock. What a tick means (damage types, mitigation,
feedback) and who may cure it are the game layer's choice.

---

### StatAllocation

**Purpose.** The level-up point pool: levels grant points, points are spent on
core stats, and a spend stays pending until the player confirms it. The module
owns only the points; when a level happens and what one point is worth stay
outside.

**Public API** (`Game.Modules.StatAllocation`):
- `StatKind` — `Strength`, `Dexterity`, `Vitality`, `Charm`.
- `StatAllocationModel(int pointsPerLevel)` — `PointsPerLevel`, `Level`,
  `Unspent`, `PendingTotal`, `GrantLevel(levels = 1)`, `bool TrySpend(StatKind)`,
  `bool TryUndo(StatKind)`, `Confirm()`, `Allocated(StatKind)`,
  `PendingOf(StatKind)`, `Effective(StatKind)`,
  `Restore(level, unspent, strength, dexterity, vitality, charm)`.

**Adapters:** none. Stat names are the game's own.

**Config fields:** `pointsPerLevel` (constructor): points one level grants, at
least 1. Per-point effect sizes are game balance and live in the game layer,
never here.

**Behaviour worth knowing before reuse.** Overspending is impossible:
`TrySpend` takes one unspent point or does nothing. A point can never land in
two stats: `TryUndo` touches only pending points, `Confirm` is a no-op when
nothing is pending, and confirmed points can never be undone. `Restore` drops
pending work (a save carries only confirmed points) and rejects counts where
level x pointsPerLevel does not equal unspent plus allocated.

**Reuse notes.** Drop-in for any game with level-up stat points. Level sources
(XP, quests, deaths) and effect formulas stay outside the module; the game
layer maps each `StatKind` to its combat meaning.

---

### Pet

**Purpose.** The companion pet's lifecycle: health with flee-at-threshold (the
pet cannot die), a timed sell trip that returns with gold, and timed creature
transformations with stat deltas. Pure logic: the game layer feeds items in
and reads the results.

**Public API** (`Game.Modules.Pet`):
- `PetHealth(int maxHealth, int fleeThreshold)` — `MaxHealth`, `FleeThreshold`,
  `Current`, `IsFleeing`, `Feed(amount)`, `Damage(amount)`. Health clamps at 1:
  the pet never dies. `Feed` clamps at max; `Damage` floors at 1.
- `PetFormDeltas(float speedMultiplier, float damageMultiplier, int healthBonus)`
  — `SpeedMultiplier`, `DamageMultiplier`, `HealthBonus`. Stat deltas one form
  applies on top of base stats.
- `PetTransformation` — `Apply(formId, deltas, duration)`, `FormId`, `Deltas`,
  `TimeRemaining`, `IsActive`, `Tick(deltaSeconds)`. Tick expiry reverts to
  base form and reports true exactly once.
- `PetSellTrip` — `Depart(goldValue, travelTime)`, `GoldValue`, `IsAway`,
  `TimeRemaining`, `Tick(deltaSeconds)`. Tick arrival reports true exactly
  once; who pays the gold out is the game layer's business.

**Adapters:** none, pure logic.

**Config fields:** constructor parameters only (`maxHealth`, `fleeThreshold`,
  form deltas, durations, gold value); which fish feeds which form is game
  data.

**Behaviour worth knowing before reuse.** The pet cannot die: `Damage` clamps
at 1 and `IsFleeing` flips at or below the threshold. `Tick` reports a
transition (return / revert) exactly once, so a caller can pay gold or drop a
tint on the callback without bookkeeping. Timers read no clock: the caller
supplies delta seconds.

**Reuse notes.** Drop-in pet follower lifecycle for any game with a companion.
Form catalogs (fish-to-form mapping, tints) stay in the game layer; the module
only tracks state and timers.

---

### Stamina

**Purpose.** The running economy: a pool that drains while running and
regenerates while walking or standing still, an exhaustion gate with
hysteresis, and a run toggle with CTRL override. Running only: attacks never
spend stamina.

**Public API** (`Game.Modules.Stamina`):
- `StaminaPool` — `Current` drains while running and regenerates while walking
  or standing still. Exhaustion forces walk until stamina climbs above a
  recovery threshold (hysteresis — no flicker at the gate).
- `RunToggle` — whether continuous running is toggled on and what CTRL is
  doing.

**Adapters:** none, pure logic.

**Config fields:** constructor parameters only (pool max, drain per second,
walk and idle regeneration per second, exhaustion and recovery thresholds).

**Behaviour worth knowing before reuse.** The gate has two thresholds:
running stops at the exhaustion one and resumes at the higher recovery one, so
a body hovering at the gate never flickers between walk and run.

**Reuse notes.** Drop-in for any sprint economy that should gate itself. The
module owns the pool and the toggle state; mapping the toggle to input and the
pool to movement speed is the game layer's job.

---

## Registering a new module

Add a row to the registry table and an entry block in the same change that
creates the module. If the module lands in a project not yet listed in the
project root table, add that too. The entry needs, at minimum:

1. **Purpose** — one or two sentences saying what problem it solves. Write it so
   a reader can tell this module from a similar one without opening code.
2. **Public API** — the types a consumer may touch, with the namespace.
3. **Adapters** — the engine-facing types and what engine they bind to.
4. **Config fields** — every tunable name and its meaning.
5. **Reuse notes** — when to reach for it, what to extend versus fork, and any
   behaviour that would surprise a consumer.

Keep entries terse and specific. "Handles weapons" is useless; "weapon identity,
damage and affinity, plus catalog lookup" is not.

---

## Test guidance

Conventions that apply to every module's standalone tests. One row per
convention; the row is the registration, the notes below it carry the commands.

| Convention | Applies to | Record | Replay | Seed print | Evidence |
|---|---|---|---|---|---|
| Deterministic scenario tests | pure-logic module Api scenario tests (proven: Bestiary, Triggers, Naming, Scatter, Gambling) | `ScenarioHarness2 record <dir> [seedsPerFamily]` | `ScenarioHarness2 replay-w <dir> <outDir> [seedsPerFamily] [family]` then `cmp` trace vs golden | `TestHelpers.SeededScenario` — a failing scenario prints `[scenario=<name> seed=<seed>]` and the replay call | `Tickets/Logs/history/peruse-488-deterministic-scenario-tests/impl-488/results-impl-488.json` |

**Deterministic scenario tests** (idea: deterministic simulation testing,
peruse-488 verdict `holds`; landed by impl-488). Every failing game-logic test
run carries the seed and schedule needed to replay it byte-identically.

1. Seed every source of nondeterminism through injected `Func<double>` draws
   (`TestHelpers.Seeded`); modules keep zero ambient randomness (re-measured at
   impl-488 landing: `grep -rnE 'UnityEngine\.Random|Guid\.NewGuid|DateTime\.Now|TickCount'
   Assets/Modules --include=*.cs | grep -v /Tests/` = 0 hits).
2. Record the seed with the failure. Wrap scenario bodies in
   `TestHelpers.SeededScenario(name, seed, body)`; the failure message carries
   `[scenario=<name> seed=<seed>]` plus the replay call. A failure message
   without a seed is a defect.
3. Replay = same seed + same schedule produces a byte-identical trace
   (draw log AND pre-state digest AND verdict). A fresh seed never stands in
   for a replay: unrecorded-seed "replays" diverged 24/24 in the evaluation.
4. Fault schedules ride the draw seam: the injected `Func<double>` throws at a
   seed-derived draw index while the module call is on the stack. The fault
   index and the pre-fault trace are part of the golden (impl-488: 12/12
   byte-identical, fault index 12/12 as derived from the seed).
5. Seed corpus: >= 16 seeds per family. The planted ChanceAt defect measured
   19/32 per-seed manifestation but 100% detection over every measured 16-seed
   subset (impl-488 item 4).
6. Prove which DLL produced a trace when assembly swaps are involved: per-family
   swap probe (one extra draw at the entry method makes the swap visible in the
   draw log) plus the assembly load location (`assemblies` harness mode).
   Impl-488: 5/5 families swap-visible, pristine 20/20.

Harness (starting point, scratch, no product dependency):
`Tickets/Logs/history/peruse-488-deterministic-scenario-tests/impl-488/ScenarioHarness2.cs`
(mono + `csc.exe`; exact commands: `impl-488/commands.sh`).

### Worked replay example

A scenario fails and the output names the seed:

    $ mono ScenarioExample.exe 404 fail
    System.Exception: [scenario=champion-band seed=404] replay:
    TestHelpers.SeededScenario("champion-band", 404, body) — re-run with this
    exact seed for a byte-identical scenario. Original failure: expected
    champion, got plain (v=0.78607020237765746, band=0.5)

Replay twice from the recorded seed and compare — byte-identical:

    $ mono ScenarioHarness2.exe champ 404 replay-404-a.txt
    $ mono ScenarioHarness2.exe champ 404 replay-404-b.txt
    $ cmp replay-404-a.txt replay-404-b.txt && echo "cmp: byte-identical"
    cmp: byte-identical

A fresh seed is not a replay:

    $ mono ScenarioHarness2.exe champ 555 fresh-555.txt
    $ cmp replay-404-a.txt fresh-555.txt || echo "cmp: differs (fresh seed 555 != recorded 404)"
    cmp: differs (fresh seed 555 != recorded 404)

(Recorded run: `Tickets/Logs/history/peruse-488-deterministic-scenario-tests/impl-488/worked-example/worked-example.txt`.)

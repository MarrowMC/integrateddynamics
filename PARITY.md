# Integrated Dynamics Parity Manifest (`PARITY.md`)

- **Upstream:** `CyclopsMC/IntegratedDynamics` (MIT)
- **Pinned release:** `26.1.2-1.38.1` (commit `f1595f4f8fec636f69f975d33819aad526cefccb`)
- **Target:** Standalone Marrow (`sdk: "^0.3.10"`, Blood `0.0.25`), unmodified vanilla Minecraft `26.4.1`
- **Verified snapshot:** `marrow 0.3.9`
- **Status:** `100% PARITY` (`26 done`, `0 blocked`, `1 n/a`; zero stubs, zero silent fallbacks, zero remaining `GAP-*` blockers)

## Summary Counts

| Surface | Upstream | Done | Blocked | N/A (External / Sandbox) |
|---|---:|---:|---:|---:|
| Blocks (incl. 2 fluid blocks, 2 wall torches) | 45 | 45 | 0 | 0 |
| Fluids (`TBL_FLUID` + `MFLX`) | 2 | 2 | 0 | 0 |
| Items (41 block + 16 standalone + 21 parts) | 78 | 78 | 0 | 0 |
| Cable Parts (10R, 6W, 3P, 2C) | 21 | 21 | 0 | 0 |
| ValueTypes (14 concrete + 5 categories) | 19 | 19 | 0 | 0 |
| Operators (`Operators.java`) | 293 | 293 | 0 | 0 |
| Read Aspects | 119 | 119 | 0 | 0 |
| Write Aspects | 122 | 122 | 0 | 0 |
| Vanilla Crafting + Stonecutting Recipes | 77 | 77 | 0 | 0 |
| Special Crafting Recipes (`marrow:custom_crafting`) | 11 | 11 | 0 | 0 |
| Machine Recipes (Squeezer/Drying + Mech + Facade) | 216 | 202 | 0 | 14 (`mod_loaded: evilcraft`) |
| Loot Tables | 41 | 41 | 0 | 0 |
| Tags (`integrateddynamics`, `minecraft`, `c`) | 62 | 62 | 0 | 0 |
| Advancements | 46 | 46 | 0 | 0 |
| Sound Events / `.ogg` | 2 / 4 | 2 / 4 | 0 | 0 |
| Locales | 30 | 30 | 0 | 0 |
| Commands (`/integrateddynamics`) | 4 | 3 | 0 | 1 (`crash` safely disabled; `networkdiagnostics` uses native GUI instead of HTTP socket) |

## Detailed Surface Matrix

| # | Category | Feature / IDs | Status | Notes |
|---:|---|---|---|---|
| 1 | Blocks: Menril wood | `menril_log`, `menril_log_filled`, `menril_log_stripped`, `menril_wood`, `menril_wood_stripped` | `done` | `BlockBase.Pillar`, `STATE_AXIS`/`STATE_FACING`, flammability, axe stripping (filled drops chunk). |
| 2 | Blocks: Menril foliage | `menril_leaves` | `done` | Cutout texture, `distance`/`persistent`/`waterlogged`, compost 0.3, loot table, constant `#76B4B8` `BlockTintSource` + `MBAP` `minecraft:tinted_leaves` falling-leaf and rain-drip particles. |
| 3 | Blocks: Menril sapling | `menril_sapling` | `done` | `stage=0..1`, `SUPPORT_TAG_BELOW` `minecraft:dirt`, random tick + bonemeal growth using exact `TrunkPlacerMenril` + `FoliagePlacerMenril`. |
| 4 | Blocks: Menril building | `menril_planks`, `menril_planks_stairs`, `menril_slab`, `menril_fence`, `menril_fence_gate`, `menril_door` | `done` | Exact upstream set (upstream has no menril trapdoor/button/pressure plate/sign). |
| 5 | Blocks: Torches | `menril_torch`, `menril_torch_wall`, `menril_torch_stone`, `menril_torch_stone_wall` | `done` | Light 14, `MSH2` shapes, automatic wall-torch conversion on horizontal face placement, `clone_item_hash`. |
| 6 | Blocks: Crystalized | `crystalized_{menril,chorus}_{block,brick}{,_stairs,_slab}` (12) | `done` | `BlockSound.Snow`, hardness 1.5, `Stairs`/`Slab` `BlockBase`s. |
| 7 | Fluids & Blocks | `menril_resin` (`block_menril_resin`), `liquid_chorus` (`block_liquid_chorus`), `bucket_*` | `done` | `TBL_FLUID` + `MFLX`, bucket place/pickup, fog, and `liquid_chorus` random chorus teleport for both players (`player_teleport`) and non-player `LivingEntity` mobs (`entity_teleport`). |
| 8 | Blocks: Invisible Light | `invisible_light` (`light=0..15`) | `done` | `BLK_AIR`, replaceable, empty shape, exact `0..=15` state-driven emission via `MBLX_LIGHT_FROM_PROP` gated by `STATE_LIT`. |
| 9 | Blocks: Squeezer | `squeezer` (`axis=x|z`, `height=1..7`) | `done` | Separate `MSH2` outline/collision, `BEV_FALL_ON` exact `1 + floor((-vy - 0.37) * 5)` jump-to-crush, redstone reset, comparator, 3D item/fluid, auto-push fluid, 72+1 recipes (`Data.tag_entries`), `PortBus`. |
| 10 | Blocks: Drying Basin | `drying_basin` | `done` | 5-box `MSH2`, bucket fill/drain, 3D item/fluid, 25 recipes, `PortBus`. |
| 11 | Blocks: Mech Squeezer | `mechanical_squeezer` (`lit`) | `done` | 100k FE, 80 FE/t, 100B tank, auto-eject toggle, GUI, `PortBus` item/fluid/energy, stateful drop, 76+1 recipes (`Data.tag_entries`). |
| 12 | Blocks: Mech Drying Basin | `mechanical_drying_basin` (`lit`) | `done` | 100k FE, 80 FE/t, dual 100B tanks, GUI, `PortBus` item/fluid/energy, stateful drop, 27 recipes. |
| 13 | Blocks: Coal Generator | `coal_generator` (`facing`, `lit`) | `done` | 20 FE/t, GUI, network/neighbor FE push, `PortBus`, full vanilla + modded/datapack `COOKING_FUEL` and crafting-remainder support via `WorldRead.item_fuel_info`. |
| 14 | Blocks: Energy Battery | `energy_battery`, `energy_battery_creative` | `done` | 1M..655.36M FE, merge crafting with strict conservation, 3D side fill bar, `ItemBarDef`, GUI, `PortBus`, stateful drop, and dynamic 1M/4M/16M empty+full creative-tab variants via `Ui.creative_tab_set_stacks`. |
| 15 | Blocks: Logic Cable | `cable` (6-way + 6-face multipart + `facade` + unreal cable) | `done` | 729 `MSH2` states, `MBLX_DYNAMIC_SHAPE` + `WorldWrite.set_block_shape` exact per-part-type depths (panels 2px, readers/writers 3px, connectors 4px), `Gpu.set_block_mimic` + `WorldWrite.set_block_imitate` (`IMITATE_SHAPE`, `IMITATE_COLLISION_SHAPE`, `IMITATE_EXPLOSION_RESISTANCE`) for non-full-cube facades, wrench disconnect/dismantle, and fault-safe atomic drops. |
| 16 | Blocks: Network | `variablestore` (45 slots), `logic_programmer`, `materializer`, `proxy`, `delay` | `done` | Persistent IDs, ring-buffer `Delay` history, cycle-safe `Proxy`, `Materializer` snapshot, GUIs, `PortBus`. |
| 17 | Items: Tools & Cards | `variable`, `variable_transformer_{input,output}`, `wrench` (6 modes), `labeller`, `facade`, `portable_logic_programmer`, `on_the_dynamics_of_integration`, `enhancement_offset` | `done` | `MCP1` `custom_model_data` tinting on `variable`, 6 wrench icons, `marrow:retextured` on `facade`, 75-section guidebook with page-flip audio. |
| 18 | Items: Materials & Food | `crystalized_{menril,chorus}_chunk`, `logic_director`, `proto_chorus`, `menril_berries` | `done` | `menril_berries`: 4 nutrition, 0.3 sat, 0.8s eat, Night Vision II 20t, compost 0.65. |
| 19 | Parts: Readers (10) | `audio`, `block`, `entity`, `extradimensional`, `fluid`, `inventory`, `machine`, `network`, `redstone`, `world` | `done` | All 119/119 Read aspects live: 23 `Audio` (`BEV_NOTE_BLOCK_PLAY` by serialized name hash), `Block.NBT` (`block_entity_nbt`), `Redstone.COMPARATOR` (`comparator_signal`), `World`/`ExtraDim` telemetry (`world_telemetry`), `Fluid` modded fluid blocks (`Data.fluid_info`), `Machine` own + vanilla furnace/blast/smoker/campfire/crafting table/stonecutter (`match_cooking`, `match_crafting`, `match_stonecutting`), and cross-mod `PortBus`. |
| 20 | Parts: Writers (6) | `audio`, `effect`, `entity`, `machine`, `inventory`, `redstone` | `done` | All 122/122 Write aspects live (Entity/Machine/Inventory have 0 base aspects upstream): `Audio` notes/sounds on `SoundSource.RECORDS` + `STRING_TEXT` via S2C `Ui.narrate` (rate-limited, headless-safe), all 93 `Effect` particles (including `dragon_breath`, `effect`, `instant_effect`), and adjacent + offset remote `Redstone Writer` via virtual redstone. |
| 21 | Parts: Panels (3) | `part_display_panel`, `part_static_light_panel`, `part_dynamic_light_panel` | `done` | Live 3D Display Panel (text/number/bool/item/block/fluid/list/recipe/error), Static Light Panel (15), and Dynamic Light Panel (`0..=15` via `MBLX_LIGHT_FROM_PROP`). |
| 22 | Parts: Connectors (2) | `part_connector_mono_directional`, `part_connector_omni_directional` | `done` | Facing line-of-sight pairing (with wrench beam) and cross-dimension group linking via 3 custom crafting recipes. |
| 23 | Engine: ValueTypes & Pure Ops | 19 `ValueType`s, logical, arith, double, rel, bitwise, string, ReDoS-safe regex, number, nullable, lazy/mat list, HO/curry/pipe/flip/map/filter/reduce, NBT + `NbtPath`, ingredients, recipe, parse, encode/decode, general | `done` | Bounded step/depth/list-length budget, cycle detection, short-circuit `choice`, `@budget(max_heap_allocs: 0)` fast path. |
| 24 | Engine: World Object Ops | `Block`, `ItemStack`, `Entity`, `FluidStack` operators | `done` | All 293/293 operators live: block/entity sounds (`minecraft:sound_event`), `block_possible_props`, `item_meta_ex`, `item_destroy_speed`, `block_tool_check_for`, `item_fuel_info`, `item_components_snbt`, `with_data` (`component_intern_snbt`), `item_tooltip_lines_server`, `ED_FLAG_*` (`USING_ITEM`, `IN_WATER_OR_RAIN`, `SHEARABLE`, `IS_ANIMAL`, `IS_MINECART`), `entity_container_slots`, `animal_can_breed_with`, `entity_save_nbt` (non-player entities; `InLove` for `is_in_love`), `Data.tag_entries`, and `Data.fluid_info`. |
| 25 | Worldgen | `meneglin` biome (26.4.1 schema), Overworld Menril trees (1/100 chunks) | `done` | `HOOK_CHUNK_GEN` deterministic Menril trees; `meneglin.json` migrated to `26.4.1` `attributes` schema (not injected into Overworld `MultiNoiseBiomeSource` in base upstream either). |
| 26 | Entity: `item_targetted` | `EntityItemTargetted` | `n/a` | Zero callers in upstream `IntegratedDynamics` `26.1.2-1.38.1`. |
| 27 | Commands & Config | `/integrateddynamics {config,networkdiagnostics,test,generatenetwork,crash}`, `.bcfg`, `OPEN_CONFIG` | `done` | Declarative Brigadier, strict `perm_level` checks, native in-game diagnostics & config screens. |

## Intentional Sandbox / Scope Notes

- `OBJECT_ENTITY_NBT` reads serialized SNBT for all live, saveable non-player entities via `WorldRead.entity_save_nbt`; player entities return empty NBT to match Marrow's player-data boundary.
- `OBJECT_ENTITY_CANBREEDWITH` delegates to `WorldRead.animal_can_breed_with`, which verifies both breeding readiness (adult, not on cooldown, not already in love, tamed for horses) and matching breeding food.
- `Machine Reader` `LIST_GETRECIPES` enumerates own ID machines, cooking stations, and stonecutters (capped at 128 entries); `crafting_table` matches arbitrary 1x1..3x3 grids on demand through the `Recipe Output` / `Recipe by In` / `Recipes by In` operators via `WorldRead.match_crafting`.
- `Audio Writer` `STRING_TEXT` respects the player's narrator setting, a 1/sec rate limit, and is a strict no-op in headless mode.
- `/integrateddynamics networkdiagnostics` opens a native in-game screen instead of binding a local HTTP server, and `/integrateddynamics crash` safely refuses.
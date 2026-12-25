# Integrated Dynamics Parity Manifest (`PARITY.md`)

- **Upstream:** `CyclopsMC/IntegratedDynamics` (MIT)
- **Pinned release:** `26.1.2-1.38.1` (commit `f1595f4f8fec636f69f975d33819aad526cefccb`)
- **Target:** Standalone Marrow (`snap-0784086b`, `marrow 0.3.8`, Blood `0.0.22`), unmodified vanilla Minecraft `26.4.1`
- **Status:** `BLOCKED_ON_CORE` (untagged; zero stubs, zero silent fallbacks; every blocked surface is documented in the Core Gap Spec with exact `26.4.1` `javap` signatures)

## Summary Counts

| Surface | Upstream | Done | Blocked (Core Gap) | N/A (External / Sandbox) |
|---|---:|---:|---:|---:|
| Blocks (incl. 2 fluid blocks, 2 wall torches) | 45 | 43 | 2 partial (`invisible_light` `1..14`, `block_liquid_chorus` mob TP) | 0 |
| Fluids (`TBL_FLUID` + `MFLX`) | 2 | 2 | 0 | 0 |
| Items (41 block + 16 standalone + 21 parts) | 78 | 78 | 0 | 0 |
| Cable Parts (10R, 6W, 3P, 2C) | 21 | 19 | 2 partial (`audio_reader`, `dynamic_light_panel`) | 0 |
| ValueTypes (14 concrete + 5 categories) | 19 | 19 | 0 | 0 |
| Operators (`Operators.java`) | 293 | 272 | 21 (+ partial `fluid` 3rd-party / `entity` non-player inv) | 0 |
| Read Aspects | 119 | 89 | 30 (23 `Audio`, 1 `Comparator`, 6 `Telemetry`; + vanilla machine recipes) | 0 |
| Write Aspects | 122 | 118 | 4 (`Audio.STRING_TEXT`, 3 `Effect` particles; + offset RS) | 0 |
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

| # | Category | Feature / IDs | Status | Notes / Gap ID |
|---:|---|---|---|---|
| 1 | Blocks: Menril wood | `menril_log`, `menril_log_filled`, `menril_log_stripped`, `menril_wood`, `menril_wood_stripped` | `done` | `BlockBase.Pillar`, `STATE_AXIS`/`STATE_FACING`, flammability, axe stripping (filled drops chunk). |
| 2 | Blocks: Menril foliage | `menril_leaves` | `blocked:GAP-MA-02` | Block, cutout texture, `distance`/`persistent`/`waterlogged`, compost 0.3, loot table done; constant `#76B4B8` falling-leaf particle `BlockTintSource` awaits `GAP-MA-02`. |
| 3 | Blocks: Menril sapling | `menril_sapling` | `done` | `stage=0..1`, `SUPPORT_TAG_BELOW` `minecraft:dirt`, random tick + bonemeal growth using exact `TrunkPlacerMenril` + `FoliagePlacerMenril`. |
| 4 | Blocks: Menril building | `menril_planks`, `menril_planks_stairs`, `menril_slab`, `menril_fence`, `menril_fence_gate`, `menril_door` | `done` | Exact upstream set (upstream has no menril trapdoor/button/pressure plate/sign). |
| 5 | Blocks: Torches | `menril_torch`, `menril_torch_wall`, `menril_torch_stone`, `menril_torch_stone_wall` | `done` | Light 14, `MSH2` shapes, automatic wall-torch conversion on horizontal face placement, `clone_item_hash`. |
| 6 | Blocks: Crystalized | `crystalized_{menril,chorus}_{block,brick}{,_stairs,_slab}` (12) | `done` | `BlockSound.Snow`, hardness 1.5, `Stairs`/`Slab` `BlockBase`s. |
| 7 | Fluids & Blocks | `menril_resin` (`block_menril_resin`), `liquid_chorus` (`block_liquid_chorus`), `bucket_*` | `blocked:GAP-RFTB-04` | `TBL_FLUID` + `MFLX`, bucket place/pickup, fog, and `liquid_chorus` player teleport done; non-player `LivingEntity` teleport awaits `GAP-RFTB-04`. |
| 8 | Blocks: Invisible Light | `invisible_light` (`light=0..15`) | `blocked:GAP-ID-03` | `BLK_AIR`, replaceable, empty shape, `0`/`15` via `STATE_LIT` done; intermediate `1..14` emission awaits `GAP-ID-03`. |
| 9 | Blocks: Squeezer | `squeezer` (`axis=x|z`, `height=1..7`) | `done` | Separate `MSH2` outline/collision, jump-to-crush, redstone reset, comparator, 3D item/fluid, auto-push fluid, 72+1 recipes, `PortBus`. (`BEV_FALL_ON` noted in `GAP-ID-07` for polish.) |
| 10 | Blocks: Drying Basin | `drying_basin` | `done` | 5-box `MSH2`, bucket fill/drain, 3D item/fluid, 25 recipes, `PortBus`. |
| 11 | Blocks: Mech Squeezer | `mechanical_squeezer` (`lit`) | `done` | 100k FE, 80 FE/t, 100B tank, auto-eject toggle, GUI, `PortBus` item/fluid/energy, stateful drop, 76+1 recipes. |
| 12 | Blocks: Mech Drying Basin | `mechanical_drying_basin` (`lit`) | `done` | 100k FE, 80 FE/t, dual 100B tanks, GUI, `PortBus` item/fluid/energy, stateful drop, 27 recipes. |
| 13 | Blocks: Coal Generator | `coal_generator` (`facing`, `lit`) | `blocked:GAP-AA-04` | 20 FE/t, GUI, network/neighbor FE push, `PortBus`, vanilla + Menril fuels done; arbitrary modded/datapack `COOKING_FUEL` awaits `GAP-AA-04`. |
| 14 | Blocks: Energy Battery | `energy_battery`, `energy_battery_creative` | `done` | 1M..655.36M FE, merge crafting with strict conservation, 3D side fill bar, `ItemBarDef`, GUI, `PortBus`, stateful drop, and dynamic 1M/4M/16M empty+full creative-tab variants via `Ui.creative_tab_set_stacks`. |
| 15 | Blocks: Logic Cable | `cable` (6-way + 6-face multipart + `facade` + unreal cable) | `blocked:GAP-RFTB-01` | 729 `MSH2` `none|cable|part` shapes + full-cube facade fallback, `Gpu.set_block_mimic`, wrench disconnect/dismantle, atomic drop of cable+facade+parts+cards done; non-full-cube facade / exact per-part-depth `VoxelShape` awaits `GAP-RFTB-01`. |
| 16 | Blocks: Network | `variablestore` (45 slots), `logic_programmer`, `materializer`, `proxy`, `delay` | `done` | Persistent IDs, ring-buffer `Delay` history, cycle-safe `Proxy`, `Materializer` snapshot, GUIs, `PortBus`. |
| 17 | Items: Tools & Cards | `variable`, `variable_transformer_{input,output}`, `wrench` (6 modes), `labeller`, `facade`, `portable_logic_programmer`, `on_the_dynamics_of_integration`, `enhancement_offset` | `done` | `MCP1` `custom_model_data` tinting on `variable`, 6 wrench icons, `marrow:retextured` on `facade`, 75-section guidebook with page-flip audio. |
| 18 | Items: Materials & Food | `crystalized_{menril,chorus}_chunk`, `logic_director`, `proto_chorus`, `menril_berries` | `done` | `menril_berries`: 4 nutrition, 0.3 sat, 0.8s eat, Night Vision II 20t, compost 0.65. |
| 19 | Parts: Readers (10) | `audio`, `block`, `entity`, `extradimensional`, `fluid`, `inventory`, `machine`, `network`, `redstone`, `world` | `blocked:GAP-ID-01` | 89/119 aspects live (incl. `Block.NBT` via `WorldRead.block_entity_nbt` and cross-mod `PortBus`). Blocked: 23 `Audio` (`GAP-ID-01`), `Redstone.COMPARATOR` (`GAP-ID-02`), 6 `World`/`ExtraDim` telemetry (`GAP-ID-05`), vanilla machine recipe handlers (`GAP-ART-06`). |
| 20 | Parts: Writers (6) | `audio`, `effect`, `entity`, `machine`, `inventory`, `redstone` | `blocked:GAP-ID-02` | 118/122 aspects live (Entity/Machine/Inventory have 0 base aspects upstream). Blocked: `Audio.STRING_TEXT` (`GAP-ID-08`), `dragon_breath`/`effect`/`instant_effect` (`GAP-ID-07`), offset remote `Redstone Writer` (`GAP-ID-02`). |
| 21 | Parts: Panels (3) | `part_display_panel`, `part_static_light_panel`, `part_dynamic_light_panel` | `blocked:GAP-ID-03` | Live 3D Display Panel (text/number/bool/item/block/fluid/list/recipe/error) & Static Light Panel (15) done; Dynamic Light Panel `1..14` levels await `GAP-ID-03`. |
| 22 | Parts: Connectors (2) | `part_connector_mono_directional`, `part_connector_omni_directional` | `done` | Facing line-of-sight pairing (with wrench beam) and cross-dimension group linking via 3 custom crafting recipes. |
| 23 | Engine: ValueTypes & Pure Ops | 19 `ValueType`s, logical, arith, double, rel, bitwise, string, ReDoS-safe regex, number, nullable, lazy/mat list, HO/curry/pipe/flip/map/filter/reduce, NBT + `NbtPath`, ingredients, recipe, parse, encode/decode, general | `done` | Bounded step/depth/list-length budget, cycle detection, short-circuit `choice`, `@budget(max_heap_allocs: 0)` fast path. |
| 24 | Engine: World Object Ops | `Block`, `ItemStack`, `Entity`, `FluidStack` operators | `blocked:GAP-ID-04` | 21 ops return explicit `BlockedOnCore`: `BLOCK_{BREAK,PLACE,STEP}SOUND` (`GAP-ID-07`), `BLOCK_POSSIBLE_PROPERTIES` / `ITEM_{ISENCHANTABLE,REPAIRCOST,RARITY,TOOLTIP,ENTITY_TOOLTIP}` (`GAP-ID-06`), `ITEM_{STRENGTH_VS_BLOCK,CAN_HARVEST_BLOCK}` (`GAP-MR-03`), `ITEM_{FUELBURNTIME,CANBURN}` (`GAP-AA-04`), `ENTITY_{ISEATING,HURTSOUND,DEATHSOUND,ISSHEARABLE,NBT}` (`GAP-ID-04`), `ENTITY_{CANBREED,ISINLOVE,CANBREEDWITH}` (`GAP-AA-02`). Third-party fluid meta awaits `GAP-ID-09`. |
| 25 | Worldgen | `meneglin` biome (26.4.1 schema), Overworld Menril trees (1/100 chunks) | `done` | `HOOK_CHUNK_GEN` deterministic Menril trees; `meneglin.json` migrated to `26.4.1` `attributes` schema (not injected into Overworld `MultiNoiseBiomeSource` in base upstream either). |
| 26 | Entity: `item_targetted` | `EntityItemTargetted` | `n/a` | Zero callers in upstream `IntegratedDynamics` `26.1.2-1.38.1`. |
| 27 | Commands & Config | `/integrateddynamics {config,networkdiagnostics,test,generatenetwork,crash}`, `.bcfg`, `OPEN_CONFIG` | `done` | Declarative Brigadier, strict `perm_level` checks, native in-game diagnostics & config screens. |
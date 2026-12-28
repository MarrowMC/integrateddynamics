# Changelog

All notable changes to this unofficial Marrow port of Integrated Dynamics are recorded here.

## 2026-12-28 v0.0.2

### Highlights

- Menril Saplings can be planted on grass, podzol, mud, moss and farmland, like vanilla saplings.
- Fluids are counted correctly when they move between this mod and other mods. Before, amounts could be off by a factor of 81. ([#7](https://github.com/MarrowMC/integrateddynamics/pull/7))
- Energy readers and writers respect locked and one-way ports of other mods. ([#7](https://github.com/MarrowMC/integrateddynamics/pull/7))

**Full Changelog**: https://github.com/MarrowMC/integrateddynamics/compare/v0.0.1...v0.0.2

## 2026-12-26 v0.0.1

### Highlights

- Initial unofficial standalone Marrow port of Integrated Dynamics `26.1.2-1.38.1` for Minecraft `26.4.1`, written in clean-room Blood with all 293 operators and all 241 aspects.

### Content & Machines

#### Improvements

- Added all 45 blocks, 2 fluids (`menril_resin` and `liquid_chorus` with player and mob teleportation), 78 items (including 21 cable parts and 1M/4M/16M Energy Battery creative-tab variants), 30 locales, 46 advancements, and 2 sound events (4 `.ogg` files).
- Added Menril tree growth and Overworld generation, axe stripping, and `#76B4B8` tinted falling-leaf particles on Menril leaves.
- Added Squeezer (jump-to-crush and redstone reset), Drying Basin, Mechanical Squeezer, Mechanical Drying Basin, Coal Generator (vanilla and modded fuels with remainders), Energy Battery (mergeable up to 655.36M FE), and Creative Energy Battery with full `PortBus` support and 202 machine recipes plus 88 crafting/stonecutting/special recipes.

### Logic Networks, Parts & Engine

#### Improvements

- Added 6-way multipart Logic Cables with per-part-type collision/outline depths, shape-imitating Facades, 6-mode Wrench, Variable Store, Logic Programmer (block and portable), Materializer, Proxy, Delay, Labeller, and Mono/Omni-Directional connectors.
- Added all 119 Read aspects and 122 Write aspects, including Note Block audio capture, comparator output reads, offset remote redstone emission, `0..15` Dynamic Light Panels, world/server TPS and weather telemetry, all 93 Effect Writer particles, `Speak Text` narration, and vanilla furnace, crafting table, and stonecutter recipe lookups.
- Added all 19 `ValueType`s and all 293 operators with currying, lazy lists, NBT/`NbtPath`, ReDoS-safe regex, entity NBT and container inspection, item component reads/writes and tooltips, block/entity sounds, and modded fluid metadata.
- Added live 3D Display Panel overlays, native Minecraft beveled-stone GUIs, the 75-section *On the Dynamics of Integration* guidebook, `/integrateddynamics` commands, and an in-game config screen.
- Added fault-safe item conservation across breaks, slot writes, component interning, and save/reload persistence (including a persisted retry queue for failed drops on committed breaks).

### Credits

- Thanks to `rubensworks (aka kroeser)`, `josephcsible`, and all `CyclopsMC/IntegratedDynamics` contributors for the original MIT-licensed mod.
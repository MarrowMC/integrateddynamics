# Integrated Dynamics (Unofficial Marrow Port)

> **Unofficial port:** This is a clean-room, unofficial Marrow port of [CyclopsMC/IntegratedDynamics](https://github.com/CyclopsMC/IntegratedDynamics) (`26.1.2-1.38.1`, commit `f1595f4f8fec636f69f975d33819aad526cefccb`, MIT). It is not made by, endorsed by, or affiliated with CyclopsMC, rubensworks, or Mojang/Microsoft.

![Integrated Dynamics on standalone Marrow](./docs/cover.webp)

Take full, automated control of your base on standalone Marrow (Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`). See [`PARITY.md`](./PARITY.md) for the full 27-row parity matrix (`293/293` operators, `241/241` aspects, zero stubs, zero silent fallbacks).

## Features

- **Menril & Chorus content:** All 45 blocks (Menril wood set, filled/stripped logs with axe stripping, tinted falling-leaf particles on Menril leaves, sapling growth & Overworld worldgen, torches & wall torches, Crystalized Menril & Chorus blocks/bricks/stairs/slabs), 2 `TBL_FLUID` + `MFLX` fluids (`menril_resin`, `liquid_chorus` with player and mob chorus teleport) with buckets, and `menril_berries`.
- **Machines & power:** `Squeezer` (jump to crush via `BEV_FALL_ON`, redstone resets, 3D item/fluid, auto-push), `Drying Basin` (3D item/fluid), `Mechanical Squeezer`, `Mechanical Drying Basin`, `Coal Generator` (all vanilla and modded `COOKING_FUEL` items + remainders), `Energy Battery` (combinable capacity up to 655.36M FE, 3D side fill bar, 1M/4M/16M creative-tab variants), and `Creative Energy Battery`, all wired to `PortBus` (item, fluid, energy) with 200 static + 2 dynamic facade recipes.
- **Logic networks & multipart cables:** 6-way `Logic Cable` with up to 6 attached parts per block and per-part-type dynamic shapes, `Facade` visual and shape/collision imitation, 6-mode `Wrench`, `Variable Store` (45 slots), `Logic Programmer` (+ portable), `Materializer`, `Proxy`, `Delay`, `Labeller`, `Mono-Directional` and cross-dimension `Omni-Directional` connectors.
- **All 21 cable parts & 241 aspects:** 10 readers (119 Read aspects, including `Audio Reader` note-block capture, `Block` NBT, `Redstone` comparator output, `World`/`Extra-Dimensional` TPS and weather telemetry, vanilla and modded `Fluid` blocks, vanilla furnace/crafting/stonecutter `Machine Reader` recipes, and cross-mod `PortBus`), 6 writers (122 Write aspects, including `SoundSource.RECORDS` audio, `Speak Text` narrator, all 93 `Effect` particles, and adjacent + offset remote `Redstone Writer`), 3 panels (`Display Panel`, `Static Light Panel`, and `0..15` `Dynamic Light Panel`), and 2 connectors.
- **Functional evaluation engine:** All 19 `ValueType`s and all 293 operators (currying, `apply`, `pipe`, `pipe2`, `flip`, `map`, `filter`, `reduce`, lazy infinite lists, NBT/SNBT/`NbtPath`, ReDoS-safe PikeVM regex, `Ingredients`, `Recipe`, `encode`/`decode`, and live `Block`/`ItemStack`/`Entity`/`FluidStack` operators), cycle detection, and strict step/depth/list-length budgets.
- **In-world 3D & native UI:** Live 3D `Display Panel` rendering (text, numbers, booleans, items, blocks, fluids, lists, recipes, errors), native Minecraft beveled-stone GUIs, 75-section *On the Dynamics of Integration* guidebook with page-flip audio, 30 locales, 46 advancements, `/integrateddynamics` Brigadier commands, and `OPEN_CONFIG` screen.

## License & Credits

- Licensed under the [MIT License](./LICENSE).
- Upstream `LICENSE.txt` is preserved verbatim in [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM).
- See [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) for provenance, credits to `rubensworks (aka kroeser)`, `josephcsible`, and CyclopsMC contributors, and asset exclusions.
# Integrated Dynamics (Unofficial Marrow Port)

> **Unofficial port:** This is a clean-room, unofficial Marrow port of [CyclopsMC/IntegratedDynamics](https://github.com/CyclopsMC/IntegratedDynamics) (`26.1.2-1.38.1`, commit `f1595f4f8fec636f69f975d33819aad526cefccb`, MIT). It is not made by, endorsed by, or affiliated with CyclopsMC, rubensworks, or Mojang/Microsoft.

> **Status: `BLOCKED_ON_CORE` (untagged working slice).** This repository is not yet released as `v0.0.1` because a small set of upstream features awaits additive Marrow core primitives (see [`PARITY.md`](./PARITY.md)). Every supported feature works live on standalone Marrow (Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`) with zero stubs and zero silent fallbacks.

## What Works

- **Menril & Chorus content:** All 45 blocks (Menril wood set, filled/stripped logs with axe stripping, sapling growth & Overworld worldgen, torches & wall torches, Crystalized Menril & Chorus blocks/bricks/stairs/slabs), 2 `TBL_FLUID` + `MFLX` fluids (`menril_resin`, `liquid_chorus`) with buckets, and `menril_berries`.
- **Machines & power:** `Squeezer` (jump to crush, redstone resets, 3D item/fluid, auto-push), `Drying Basin` (3D item/fluid), `Mechanical Squeezer`, `Mechanical Drying Basin`, `Coal Generator`, `Energy Battery` (combinable capacity up to 655.36M FE + 3D side fill bar), and `Creative Energy Battery`, all wired to `PortBus` (item, fluid, energy) with 200 static + 2 dynamic facade recipes.
- **Logic networks & multipart cables:** 6-way `Logic Cable` with up to 6 attached parts per block, `Facade` mimic (`Gpu.set_block_mimic` + `marrow:retextured`), 6-mode `Wrench`, `Variable Store` (45 slots), `Logic Programmer` (+ portable), `Materializer`, `Proxy`, `Delay`, `Labeller`, `Mono-Directional` and cross-dimension `Omni-Directional` connectors.
- **Functional evaluation engine:** All 19 `ValueType`s, 272/293 operators (currying, `apply`, `pipe`, `pipe2`, `flip`, `map`, `filter`, `reduce`, lazy infinite lists, NBT/SNBT/`NbtPath`, ReDoS-safe PikeVM regex, `Ingredients`, `Recipe`, `encode`/`decode`), cycle detection, and strict step/depth/list-length budgets. The 21 core-blocked operators return an explicit `BlockedOnCore` error.
- **In-world 3D & native UI:** Live 3D `Display Panel` rendering (text, numbers, booleans, items, blocks, fluids, lists, recipes, errors), native Minecraft beveled-stone GUIs, 75-section *On the Dynamics of Integration* guidebook with page-flip audio, `/integrateddynamics` Brigadier commands, and `OPEN_CONFIG` screen.

## License & Credits

- Licensed under the [MIT License](./LICENSE).
- Upstream `LICENSE.txt` is preserved verbatim in [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM).
- See [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) for provenance, credits to `rubensworks (aka kroeser)`, `josephcsible`, and CyclopsMC contributors, and asset exclusions.
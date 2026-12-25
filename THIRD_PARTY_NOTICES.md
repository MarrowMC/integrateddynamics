# Third-Party Notices

This repository is an **unofficial Marrow port** of **Integrated Dynamics**.
It is not made by, endorsed by, or affiliated with CyclopsMC, rubensworks, or Mojang/Microsoft.

## Upstream Source

- **Project:** Integrated Dynamics
- **Repository:** https://github.com/CyclopsMC/IntegratedDynamics
- **Pinned tag:** `26.1.2-1.38.1`
- **Pinned commit SHA:** `f1595f4f8fec636f69f975d33819aad526cefccb`
- **License:** MIT (verbatim copy in `LICENSE-UPSTREAM`, upstream `LICENSE.txt` blob SHA `2d6b99efe8d7c9d6b1bd16eed624db84560b505f`)
- **Copyright:** Copyright (c) 2015 Cyclops
- **Upstream authors and contributors:** rubensworks (aka kroeser), josephcsible, and the CyclopsMC / Integrated Dynamics contributors (plus Crowdin localization contributors).
- **Upstream asset statement:** `README.md` line 40 states "All code and images are licensed under the MIT License".

## Clean-Room Implementation and Exclusions

- **Code:** All `.blood` code is written clean-room for standalone Marrow (Blood `0.0.22`, Minecraft `26.4.1`). No upstream Java code, CyclopsCore, CommonCapabilities, NeoForge, Mixin, or ASM code is included.
- **Excluded bundled Java libraries:** Upstream ships `LICENSE-netty.txt` (Apache-2.0) and `LICENSE-re2j.txt` (BSD-3-Clause) for shadowed Java dependencies. Neither library is included here; regex matching is implemented clean-room in `regex.blood` using a bounded linear-time Thompson NFA, and network diagnostics runs as a native in-game screen instead of an embedded HTTP server.
- **Excluded GUI container sheets:** Upstream `assets/integrateddynamics/textures/gui/*.png` container background sheets (derived from vanilla container layouts) are excluded and rebuilt with Marrow's native Minecraft-style 9-slice beveled UI primitives. Only `gui/advancements/backgrounds/dynamics.png` and `gui/icons.png` are retained.
- **Excluded non-runtime files:** `data/integrateddynamics/web/diagnostics.html`, `data/integrateddynamics/test_environment/`, `data/integrateddynamics/neoforge/`, `data/neoforge/`, and `resources/textures/gui/*.psd` are excluded.
- **Retained assets and data:** Block, item, part, aspect, custom overlay, and slot textures (plus `.mcmeta` animations), 4 page-flip `.ogg` sounds and `sounds.json`, 30 locale JSON files (with `U+2014` normalized to `-`), block/item models and blockstates migrated to Minecraft `26.4.1`, vanilla-compatible crafting/stonecutting recipes, 11 special recipes migrated to `marrow:custom_crafting`, loot tables, advancements, tags, and `meneglin` biome JSON migrated to the `26.4.1` schema.
- **Added clean-room assets:** `models/block/cable_core.json`, `cable_arm.json`, `cable_arm_part.json`, `facade_cube.json`, `energy_battery_creative.json`, `models/item/cable.json`, and `textures/item/variable_tint.png` (16x16 white tint-mask overlay for `ValueType`-colored variable cards).

# Changelog

## Test version

### Added
- **Rendering & shaders:** Replaced Shine with Iris and Colorwheel, added tuned shader presets (Photon Medium default; Bliss, BSL, Complementary Unbound, and MakeUp UltraFast), and added True Darkness.
- **Survival & realism:** Added Cold Sweat, Thirst Was Taken 2, Warfactory Medical (`WFMedical`), WF Chat, and Warfactory: Ultimate Weight.
- **NTM integrations:** Added **NTM: Subtle QoL** `0.2.2` (renamed from NTM: Convenience Continuum, GPL-3.0 modified fork of NTM: Convenience), **NTM: Fit For Production** `0.3.0`, modified **NTM: Thermalize** `1.1.0` with Cold Sweat and PDA support, and **Modern Foundry** + **Hilt** with **NTM: Tinkering** `0.2.0` (22 NTM materials, 22 molten fluids including molten fireclay, 11 NTM smeltery fuels, crucible alloys, traits including garbled Dineutronium names, 5 NTM harvest abilities, and Polonium/White Phosphorus weapon modifiers adapted from NTNH).
- **World & transport:** Added Create and Railways Untold (with Starlight sky light compatibility fix).
- **Performance:** Added Krypton FNP, AsyncParticles, and Gnetum.
- **PDA & UI:** Added starter soulbound PDA with PDA-only Xaero world map, integrated FTB Chunks claims app, and machine/climate apps via `ntmpdarules`. Added `ntmpresets` for client graphics presets and UI fixes.

### Fixed & Changed
- Updated **NTM Presets** to `0.1.2`: fixed Modern Foundry `4.1.6` multiplayer join disconnect (`UpdateModifiersPacket` enchantment registry unavailable on Netty thread), switched shader preset buttons to live Iris reload, and highlighted active selections in both columns.
- Added **Offscreen Modern** (`0.1.0`, client-side).
- Offset Cold Sweat's world temperature gauge (`[0, -24]`) so it clears WF Weight's stamina readout.
- Updated **NTM: Continuum** to `1.0.10`, **Golem Core** to `1.0.10`, **NTM: Space** to `1.0.7`, and **GemRender** to `0.2.2`.
- Fixed Iris `GlResource` double-destroy crash with GemRender on world switch.
- Fixed Railways Untold + SuperChunk/Starlight sky light NPE (`WorldWrite.writePlainCell`).
- Fixed NEI-moved FTB sidebar buttons dropping mouse release events (`TaskNH`, drag-and-drop).
- Fixed PDA map right-click selecting a huge box to chunk `(0, 0)`.
- Capped FTB sidebar buttons to 2 columns, moved NEI Kit button right of NEI Planner, disabled Xaero minimap, enabled Mishmash status effect HUD with other HUDs, and bumped InGameInfoXML scale.
- Replaced All Rights Reserved and third-party raw jars in `mods/` with packwiz Modrinth/CurseForge/GitHub links (updating Cupboard to `4.4`).
- Turned the crater biome back on (needs a new world).
- Fixed a freeze right after joining a world by turning off Mobs Info's villager trades page.
- Changed build of Random NTM Continuum Additions so radiation works.

## 0.1.0

- First version of the pack.
- Changed build of SuperChunk so NTM's nukes no longer crash the game.

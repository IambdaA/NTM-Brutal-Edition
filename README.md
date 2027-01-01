# NTM Brutal Edition, test version

A [packwiz](https://packwiz.infra.link/) modpack around Hbm's Nuclear Tech Mod: Continuum. This is the `test` branch: it changes often and can break worlds. The normal version is on [`main`](https://github.com/IambdaA/NTM-Brutal-Edition/tree/main).

- Minecraft 1.21.1
- NeoForge 21.1.268
- Java 25 recommended (Java 21 also works)
- 6 GB of memory for the game

To install or auto-update it, point [packwiz-installer](https://packwiz.infra.link/tutorials/installing/packwiz-installer/) at `https://raw.githubusercontent.com/IambdaA/NTM-Brutal-Edition/test/pack.toml`.

Start a new world with it. NTM: Space changes the ores in the ground, so older worlds don't match.

## What's in the test pack

- Iris + Colorwheel with tuned shader presets (Photon Medium by default; Bliss, BSL, Complementary Unbound, and MakeUp UltraFast also included).
- Cold Sweat, Thirst Was Taken 2, True Darkness, and NTM: Thermalize for temperature, thirst, and lighting.
- Warfactory Medical (`WFMedical`), WF Chat, and Warfactory: Ultimate Weight.
- Create and Railways Untold.
- A starter soulbound PDA with integrated map, claims, machine, and climate apps.
- NTM: Subtle QoL, NTM: Fit For Production, and Modern Foundry (Tinkers' Construct 1.21.1) with **NTM: Tinkering**.

This branch holds only the pack: links to the mods, settings, and a few mod files whose licence allows passing them on. All other mods are downloaded from their own pages on CurseForge, Modrinth and GitHub. Each mod keeps its own licence. The licences and notices of the files in `mods/` are in `licences/`.

## Credits

- [IntegratedNTWiki](https://github.com/Levviata/integratedntwiki) by Levviata, all rights reserved. Players get the unmodified file from its official GitHub release, as its modpack permission asks.
- AE2 recipes from [Nuclear Tech New Horizons (NTNH)](https://github.com/NTNewHorizons) 2.16.0 by its contributors, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), adapted to Minecraft 1.21.1 in `mods/ntnh-ae2-recipes-0.1.0.jar`. That file is under the same licence: give credit, no commercial use, share changes the same way.
- [Advanced Hitbox Framework](https://github.com/Warfactory-Official/Advanced-Hitbox-Framework) by Warfactory Official, MIT, built for this pack.
- [Warfactory Medical](https://github.com/Warfactory-Official/WFMedical) by Warfactory Official, LGPL-3.0-only, built from the `neoforge-1.21.1` branch for this pack.
- [SuperChunk](https://github.com/TheProKnightGamer/SuperChunk) by TheProKnightGamer, LGPL-3.0. This is a changed build, not the official file: one line is different, so that NTM's nukes don't crash the game. The change and its source are in `licences/superchunk-0.7.0-nuke-fix/`.
- [Random NTM Continuum Additions](https://github.com/JacyKu/ntm-additions) by jkitter and deepacat, MIT. This is a changed build, not the official file: one class that breaks radiation in NTM Continuum 1.0.9 is taken out. The change is in `licences/ntmadditions-0.5.1.1-radiation-fix/`.
- [Simple Trowel](https://www.curseforge.com/minecraft/mc-mods/simple-trowel) by HoshnoHikari, MIT, built from [its source](https://github.com/creamIcec/simple-trowel).
- [NTM: Subtle QoL](https://github.com/IambdaA/NTM-Subtle-QoL), GPL-3.0. A modified version based on [NTM: Convenience](https://github.com/G-C-Royal-Atomics/NTM-Convenience) by Pelmen2223 and nucleargrandfather (ɴᴜᴄʟᴇᴀʀ ɢʀᴀɴᴅꜰᴀᴛʜᴇʀ), rewritten for NTM: Continuum. Not an official G-C-Royal-Atomics release.
- [NTM: Thermalize](https://github.com/IambdaA/NTM-Thermalize), LGPL-3.0-only. Modified fork of [twister716/NTM-Thermalize](https://github.com/twister716/NTM-Thermalize) by Twister716 with Cold Sweat and PDA integration added for this pack.
- [NTM: Fit For Production](https://github.com/IambdaA/NTM-Fit-For-Production), MIT.
- [NTM: Tinkering](https://github.com/IambdaA/NTM-Tinkering), GPL-3.0. Adapted from the Tinkers' Construct integration in [NTNewHorizons/Hbm-s-Nuclear-Tech-GIT](https://github.com/NTNewHorizons/Hbm-s-Nuclear-Tech-GIT) (PRs #88 and #97, GPL-3.0).

## Mod files in `mods/`

| File | Licence | Source |
|---|---|---|
| ae2qol | LGPL-3.0 or later | [AE2-QoL](https://github.com/RenovatioLudi/AE2-QoL/tree/73b6e0d) |
| ahf | MIT | Warfactory Official, see Credits |
| anextratouch | GPL-3.0, some sounds not for commercial use | [AnExtraTouch](https://github.com/RenovatioLudi/AnExtraTouch/tree/fd2e13e) |
| bogosorter | LGPL-3.0 or later | [BogoSorter-Extras](https://github.com/RenovatioLudi/BogoSorter-Extras/tree/0640e75) |
| catchup | LGPL-3.0 | [Catchup](https://github.com/RenovatioLudi/Catchup/tree/20cf67b) |
| chromatictooltips | GPL-3.0 | [ChromaticTooltips](https://github.com/RenovatioLudi/ChromaticTooltips/tree/5837158) |
| claimwings, ntmbrutal-recipes | MIT | made for this pack |
| fitforproduction | MIT | [NTM-Fit-For-Production](https://github.com/IambdaA/NTM-Fit-For-Production) |
| holoinventory | LGPL-3.0 or later | [HoloInventory](https://github.com/RenovatioLudi/HoloInventory/tree/f08b9da) |
| ingameinfoxml | MIT, its templates CC BY-NC-SA 4.0 | [InGame-Info-XML](https://github.com/RenovatioLudi/InGame-Info-XML/tree/198ed1d) |
| mishmash | LGPL-3.0 | [Mishmash](https://github.com/RenovatioLudi/Mishmash/tree/cd89c2e) |
| neikit | MIT | [NEI-Kit](https://github.com/RenovatioLudi/NEI-Kit/tree/5fab07d) |
| neiplanner | MIT | [NEI-Planner](https://github.com/RenovatioLudi/NEI-Planner/tree/88e1b71) |
| ntmadditions (changed build) | MIT | [ntm-additions](https://github.com/JacyKu/ntm-additions/tree/fda196228bfb9260254588c7dbecea49767c4450) plus the patch in `licences/`, see Credits |
| ntmpdarules | MIT | [ntm-pda-rules](https://github.com/IambdaA/ntm-pda-rules) |
| ntmpresets | MIT | [ntm-presets](https://github.com/IambdaA/ntm-presets) |
| ntmsubtleqol | GPL-3.0 | [NTM-Subtle-QoL](https://github.com/IambdaA/NTM-Subtle-QoL), see Credits |
| ntmthermalize (changed build) | LGPL-3.0-only | [NTM-Thermalize](https://github.com/IambdaA/NTM-Thermalize), see Credits |
| ntmtinkering | GPL-3.0 | [NTM-Tinkering](https://github.com/IambdaA/NTM-Tinkering), see Credits |
| ntnh-ae2-recipes | CC BY-NC-SA 4.0 | see Credits |
| radialmenu | MIT | [RadialMenu](https://github.com/RenovatioLudi/RadialMenu/tree/4c2100b) |
| simple_trowel | MIT | see Credits |
| superchunk (changed build) | LGPL-3.0 | [SuperChunk](https://github.com/TheProKnightGamer/SuperChunk/tree/1365c0f) plus the patch in `licences/`, see Credits |
| wfmedical | LGPL-3.0-only | [WFMedical](https://github.com/Warfactory-Official/WFMedical/tree/neoforge-1.21.1), see Credits |

## Licence

The pack files here are MIT, see `LICENSE`. That does not cover the mods or other third-party content: each keeps its own licence.

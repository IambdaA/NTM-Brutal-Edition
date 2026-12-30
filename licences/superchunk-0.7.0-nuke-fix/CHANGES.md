# Changed build of SuperChunk

`superchunk-0.7.0-nuke-fix.jar` is a changed build of [SuperChunk](https://github.com/TheProKnightGamer/SuperChunk) 0.7.0 by TheProKnightGamer. It isn't an official release, so please don't report its problems to SuperChunk's author.

- **Changed on 2026-12-30:** one line in `src/main/java/dev/superchunk/worldgen/ClimateColumns.java`. SuperChunk now skips its column reuse when a biome rewrite passes no climate sampler. Without this, the fallout of an NTM nuke stops the game.
- **Source:** [commit 1365c0fe658b7e9bc6120b91896612f8194756f7](https://github.com/TheProKnightGamer/SuperChunk/tree/1365c0fe658b7e9bc6120b91896612f8194756f7) plus `source/nuke-fix.patch` in this folder.
- **Build:** check out that commit, run `git apply nuke-fix.patch`, then `./gradlew shellJar`.
- **Licence:** LGPL-3.0 only, in `LICENSE`, on top of GPL-3.0, in `COPYING`. The change is under the same licence. `NOTICE` is SuperChunk's own list of the projects in it.

## Libraries inside the jar, unchanged

| Library | Licence |
|---|---|
| asyncutil 0.1.0, caffeine 3.2.1, exp4j 0.4.8, jctools-core 4.0.5, rxjava 3.1.12 | Apache-2.0, in `APACHE-2.0.txt` |
| lwjgl 3.3.3 and lwjgl-opencl 3.3.3 | BSD-3-Clause, in `LICENSE-LWJGL.md` |
| reactive-streams 1.0.4 | MIT-0 |

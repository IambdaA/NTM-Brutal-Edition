# Changed build of Random NTM Continuum Additions

`mods/ntmadditions-0.5.1.1-radiation-fix.jar` is Random NTM Continuum Additions 0.5.1.1 by jkitter and deepacat, MIT, changed on 2026-12-30. It is not the official file.

- **Changed:** one class is taken out, `HbmRadiationMapThreadSafetyMixin`. It doesn't fit NTM Continuum 1.0.9 and stopped its radiation from loading. NTM 1.0.9 no longer needs it.
- **Source:** commit [fda1962](https://github.com/JacyKu/ntm-additions/tree/fda196228bfb9260254588c7dbecea49767c4450) plus `source/radiation-fix.patch`, built against NTM Continuum 1.0.9 and Golem Core 1.0.9.
- **Licence:** `LICENSE`, also in the jar.

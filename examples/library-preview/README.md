# Library preview reference

Original: [live preview](https://www.kieramoon.com/library/?preview=true) · [source](https://github.com/KRMRGold/KMwebsite/blob/main/src/pages/library/index.astro).

Source inspected 2026-11-29; live runtime not tested. The existing page uses native range inputs, live geometry, reset and JSON copy. It is not yet integrated with UniAppInspector.

| Property | Default | Min | Max | Step |
|---|---:|---:|---:|---:|
| rotationDegrees | 228 | 0 | 360 | 0.5 |
| rotationRadius | 400 | 0 | 400 | 5 |
| verticalSpacing | 340 | 100 | 800 | 5 |
| pillarWidth | 240 | 0 | 400 | 5 |

First prototype: reproduce these controls against a controlled browser scene, with a reusable descriptor registry, explicit write allowlist, authoritative reads, validation, reset and JSON export. Then integrate with the actual website only after approval. Test invalid values, unknown properties, read-only access, reset and visible changes. Compare a second app before extracting broader SDK contracts.

---
description: Claim-level evidence for Q-000415 Even G2 firmware image availability.
---

# Q-000415 — How to get the firmware image for my Even Realities G2?

Observed 2026-12-05 in [ffs-os issue #4](https://github.com/yonif8/ffs-os/issues/4). Registry retains the original observation. Issue open, zero comments at review on 2026-12-12.

| Claim | Evidence | Limit |
| --- | --- | --- |
| Public project describes bridge software and custom firmware separately | [Project README](https://github.com/yonif8/ffs-os) | Not proof of image availability |
| Proprietary firmware excluded from public bridge; independent CI SHA-256, integrity checks, exact-image dry-run and both OTA channels required | [Apple bridge documentation](https://github.com/yonif8/ffs-os/blob/main/apple/README.md) | Project documentation, not independent hardware test |
| Requested image, supported starting build and stock recovery image remain unverified | [Original issue](https://github.com/yonif8/ffs-os/issues/4) | No maintainer reply at review; not a claim that images cannot exist elsewhere |
| Stop until compatibility, provenance and recovery are established | Editorial inference from documented prerequisites | Not a flashing procedure or guarantee |

Proposed answer: /docs/faq/09-development-openness/#how-can-i-obtain-a-firmware-image-for-even-realities-g2-to-try-ffs-glasses-os

Publication verified 2026-12-14 at 20:59 UTC: [production proof run 49391054414](https://github.com/theGreenJedi/GlassesResearch/actions/runs/49391054414) checked the exact answer page (digest `174e2e694fcf`), evidence page (`752b1eb6021e`) and evergreen directory (`737eaa7d52f3`) for merge `bbae7f95f7c8a9a08f1b92b582638b9dbe8ae2c3`. The answer was independently retrieved again on 2026-12-20. Q-000420 already credits the same canonical URL; reconciling the original observation Q-000415 adds no distinct URL.

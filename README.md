# Limnium

**The place of the lake** — backup and multi-tier access without the
compromises of Time Machine, CCC, or cloud-backup tools.

- Product: [`limnium/limnium`](https://github.com/limnium/limnium)
- Engine: [`limnifs/limnifs`](https://github.com/limnifs/limnifs)
- Site: [limnium.com](https://limnium.com) · [limnium.net](https://limnium.net) · [limnium.org](https://limnium.org)

What makes it different: sub-file dedup (a 20 GB VM with 1 MB changed
costs megabytes, not gigabytes — the case Time Machine tells users to
exclude), Merkle integrity with parity repair, per-slab storage tiers
from NVMe to Glacier Deep, and random-access restore of any file from
any snapshot, ever.

# Third-party notices

This repository contains or uses components originating from third-party
projects. Unless explicitly stated otherwise, these components are not
covered by the Apache License 2.0 applied to the original code developed
for this repository.

| Component | Authors or provider | Source | License or permission | Use in this repository |
|---|---|---|---|---|
| Zernike2D | Zernike2D authors and contributors | [Original GitHub repository](https://github.com/matmi8/Zernike2D) and associated publication | No public upstream license; selected portions used and adapted with permission | Selected routines adapted in `surface_processing.py`, `binding_site_utils.py`, and `get_complementary_plane.py` |
| zepyros | Mattia Miotto and contributors | [Upstream repository](https://github.com/matmi8/zepyros) and [optimized fork](https://github.com/LuGiova/zepyros) | Apache License 2.0 | External dependency installed from the optimized fork |
| DMS | UCSF Computer Graphics Laboratory / RBVI | [Official UCSF distribution](https://www.cgl.ucsf.edu/Overview/software.html#dms) | UCSF/RBVI open-source license terms included in the distribution | Bundled as `dms.zip` and used to generate molecular-surface files |
| Docking datasets | See `DATA_NOTICE.md` | Thesis datasets distributed through the repository releases | Rights and reuse conditions described separately in `DATA_NOTICE.md` | Input structures, docking models, class labels, and associated metadata used in the thesis analyses |

## DMS attribution

DMS was originally developed by the UCSF Computer Graphics Laboratory
with support from the NIH National Center for Research Resources,
grant P41-RR01081.

The original copyright notices, license terms, README files, and source
headers are retained inside `dms.zip`. DMS is not distributed under this
project's Apache License 2.0.
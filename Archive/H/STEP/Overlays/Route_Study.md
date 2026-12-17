# PT-01 H  /  Optional route study

Load `Route_Study.step` at the campus origin in millimetres, with +X east, +Y north and +Z up. Use a top view and hide roofs, upper floors and the separate closed-leaf study. The three route names each contain four independently selectable groups. Isolate groups where projections overlap.

| Group | Graphic | Meaning |
|---|---|---|
| Cart projection | Teal | Loaded cart rectangles on straight runs and full turning discs. A moving pivot produces a capsule. |
| Rear projection | Amber | Straight sweeps for the 2.50 × 2.00 ft rear-space study. |
| Rear poses | Orange and brown | Representative rear rectangles every 15° during turns, including each endpoint. The numerical check uses 0.5° samples. |
| Stops and axes | Navy arrows and gold centres | Ordered route vertices. A04 and Clean01 share a centre. |

## Local reference points in feet

| Study | 01 | 02 | 03 | 04 | 05 | 06 |
|---|---|---|---|---|---|---|
| A | 14.1, 7.6 | 14.1, 11.6 | 37, 11.6 | 37, 45.24 | 37, 54.35 | 40, 54.35 |
| Clean | 37, 45.24 | 88.5, 45.24 | 88.5, 52.25 | 88.5, 58 | 88.5, 63.85 | 69, 63.85 |
| RDG | 23, 467.5 | 23, 471 | 28, 471 | −7.55, 471 | −7.55, 529 | 26, 529 |

The solids are thin plan graphics. Their small vertical offsets separate the layers for display. Ignore those offsets for height, quantities and clash checks. Colours and opacity depend on the receiving CAD application.

The Clean route ends in the original suite. No handoff or cart movement into 115 has been established. The geometry follows `routes.json` and `checks/route.py`. Turn sample positions include the recorded pivot advance. The separate 2 ft expansion sensitivity is omitted. The study excludes actual steering, human behaviour, door motion, floor performance and handoff. No route approval or equipment rating is implied.

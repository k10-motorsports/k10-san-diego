# k10-san-diego — CLAUDE.md

Comprehensive agentic context for this project. Read this before touching anything.

---

## What this project builds

Two Assetto Corsa tracks for San Diego, shipped as **one combined kn5**:

1. **Lake Murray loop** — 13.5 km closed ring around the reservoir (Kevin's childhood neighborhood).
   Five real roads: `Alvarado Rd → College Ave → Navajo Rd → Jackson Drive → Lake Murray Blvd/70th`.
   Built **Blender-first**: the loop is mapped from OSM at real USGS elevation, imported into Blender
   as editable meshes, and shaped by hand before any kn5 export. `project/loop.blend` is the source
   of truth once hand-editing begins.

2. **SD freeway network** — I-5 / CA-52 / CA-163 / I-8 corridor (downtown San Diego to ~32.705°N),
   both carriageways + every on/off ramp and interchange connector. Built with the deterministic
   network pipeline (`project_freeway_net/`). The retired single-ribbon layout lives in
   `project_freeway/` — do not use it.

The two pieces are ~12 km apart in real space ("connect them eventually"). The combined track ships
via GitHub Releases, not git.

---

## Repository layout

```
k10-san-diego/
├── CLAUDE.md                      # this file
├── README.md
├── pyproject.toml                 # name/version/requires-python (no external deps — stdlib only)
├── bootstrap.sh                   # fetches prodrive-ac-builder engine into .engine/ at pinned tag
├── .engine-version                # current pin: v0.66.3
├── .engine/                       # pinned engine checkout — GIT-IGNORED; run ./bootstrap.sh
│
├── project/                       # Lake Murray loop (Blender-first)
│   ├── track.config.json          # source of truth: roads, bbox, terrain knobs, texture_overrides
│   ├── loop.blend                 # THE WORK — hand-edit here; don't regenerate without intent
│   ├── data/
│   │   ├── centerline.geojson         # loop as lon/lat (real OSM roads)
│   │   ├── centerline.elevation.json  # along-lap real elevation profile
│   │   ├── centerline.local.json      # loop projected to local metres + per-vertex widths (Blender reads this)
│   │   ├── heightfield.npy / .meta.json  # terrain grid (real USGS DEM)
│   │   ├── network.cache.json         # cached OSM drivable network (no live Overpass needed)
│   │   └── bridges.cache.json         # cached OSM bridge spans
│   └── source/                    # notes / screenshots
│
├── project_freeway/               # RETIRED single-ribbon freeway layout — do not use
├── project_freeway_net/           # freeway as full network (active)
│   ├── track.config.json          # osm-network source: I-5/CA-52/CA-163/I-8 box
│   ├── source/realworld_capture.json  # texture_overrides: CC0 cement on 1ROAD/HWYSTRUCT/1WALL etc.
│   └── data/                      # network.geojson + elevation + heightfield committed (offline rebuild)
│                                  # track.obj / environment.obj are regenerated, git-ignored
│
├── scripts/                       # SD-UNIQUE code only; engine-covered stages run from .engine/
│   ├── config.py
│   ├── gps/
│   │   ├── road_widths.py
│   │   └── street_route.py        # real OSM network routing
│   ├── geometry/
│   │   ├── bridge_level.py        # hold OSM bridge decks level between abutments
│   │   ├── extra_lines.py         # Del Cerro sub-loop + split carriageways
│   │   ├── palm.py                # foliage chunk balancing
│   │   ├── scenery.py
│   │   └── smooth.py
│   ├── blender/
│   │   ├── build_loop_blend.py    # imports the mapped loop into Blender (resets base geometry)
│   │   └── live/                  # Blender operator tools for live session
│   ├── ac/
│   │   ├── build_network_kn5.py   # SD-unique: network Blender assembler
│   │   ├── merge_freeway.py       # translate freeway OBJs into loop's local frame
│   │   └── combine_layouts.py
│   ├── build_combined.sh          # merge freeway into loop -> combined kn5 + zip
│   ├── build_kn5.sh               # loop kn5 (all stages from .engine/)
│   └── build_network.sh           # freeway network full pipeline
│
└── vendor/io_import_accsv/        # jwl-7 AC Blender Tools addon, vendored (kn5 exporter; Blender 4.2 only)
```

---

## Central engine (prodrive-ac-builder)

This repo **consumes** the shared track engine rather than carrying hand-ported copies (copies went stale
twice). The engine lives at `.engine/` — git-ignored, fetched by `bootstrap.sh`:

```bash
./bootstrap.sh          # clone/fetch prodrive-ac-builder at the tag in .engine-version
```

Current pin: **v0.66.3** (see `.engine-version`). Bump the file then re-run `bootstrap.sh` to upgrade.

Engine stages run as:
```bash
(cd .engine && python3 -m scripts.<pkg>.<mod> <ABSOLUTE-project-dir>)
```
The shell wrappers (`scripts/build_network.sh`, `scripts/build_kn5.sh`, `scripts/build_combined.sh`)
handle this already.

`scripts/` in this repo keeps **only SD-unique** code. Everything else — pbr, export addon, ground check,
track_folder, ext_config, verify, install, credits, and (since v0.16.0) the Blender-first loop front-end
(`build_kn5_loop.py`) — runs from `.engine/`.

---

## The method (read this before operating Blender)

> **Kevin is the designer. Claude is the Blender operator. We build it live in Blender together,
> shaping real geometry by hand, and only export to kn5 once it's right.**

This is a deliberate pivot away from the old fully-headless "config → kn5 in one shot" pipeline. That
pipeline was good at mapping the real world but bad at judgement calls — it kept guessing wrong about
which roads, how the terrain should read, where things belong. So we inverted it:

1. **Map the real loop** from OSM + USGS elevation (headless, deterministic). Already done; result in `project/data/`.
2. **Import into Blender** as editable meshes at real elevation (`scripts/blender/build_loop_blend.py`).
3. **Work on it live.** Kevin directs, Claude operates Blender. The `.blend` is the source of truth.
4. **Export to kn5** once the geometry is right (engine `build_kn5_loop.py`).

**When operating Blender:** show, don't assert. Check actual mesh/scene state before claiming anything.
When Kevin says the real world is a certain way and the data disagrees, trust Kevin and fix the data —
he knows this neighborhood.

---

## Key commands

### Bootstrap (after clone or engine-pin bump)
```bash
./bootstrap.sh
```

### Lake Murray loop — Blender scene (resets base geometry)
```bash
BL="$HOME/.cache/prodrive-ac-builder/Blender4.2.9.app/Contents/MacOS/Blender"
"$BL" --background --python scripts/blender/build_loop_blend.py -- project
# then open project/loop.blend in Blender GUI
# WARNING: once hand-editing begins, do NOT regenerate without intent
```

### Lake Murray loop — export to kn5
```bash
scripts/build_kn5.sh project
# -> project/build/<slug>_track.zip (drop into Content Manager)
```

### Freeway network — full pipeline (Overpass → zip)
```bash
./scripts/build_network.sh project_freeway_net
```

### Freeway network — offline resume from cached data (usual case)
```bash
./scripts/build_network.sh project_freeway_net mesh
```

### Combined kn5 (loop + freeway, the shipped track)
```bash
scripts/build_combined.sh                  # merge current freeway build into loop -> combined kn5 + zip
scripts/build_combined.sh freeway          # rebuild freeway (mesh+env, unmirrored) first, then merge
```

### Re-map the loop from real roads (only if route/roads change)
```bash
python3 - <<'PY'
import json
from scripts.gps import overpass, centerline
from scripts.trace import osm
from collections import defaultdict
cache = json.load(open('project/data/network.cache.json'))
byname = defaultdict(list)
for w in cache:
    if w.get('name'): byname[w['name']].append([(x[0], x[1]) for x in w['geom']])
overpass.fetch_ways   = lambda bbox, names, **k: {n: byname.get(n, []) for n in names}
osm.fetch_drivable    = lambda bbox, **k: [{"geom": [(x[0], x[1]) for x in w['geom']]} for w in cache]
print(centerline.build_centerline('project')[1])
PY
# then: elevation (heightfield) -> projection -> bridge_level -> rebuild the .blend
```

---

## Freeway network pipeline

The freeway is a branching graph (both carriageways + every on/off ramp and interchange connector),
so it uses the deterministic network pipeline — `project_freeway_net/` is its project directory.

Pipeline stages:
1. `net` — Overpass motorway+motorway_link, mainlines ref-filtered (I-805 stays out)
2. `classify`
3. `elev` — 3DEP elevation
4. `mesh` — `build_network_mesh`: ribbons per edge, OSM-layer flyover decks, viaduct piers with
   clear-span suppression, concrete walls, median fill
5. **audit gate** — `audit_mesh` checks A (supports-in-road) and B (terrain-poke) must be 0
6. `env`, `blend`/`kn5`/`pack` (Blender 4.2)

Pier suppression uses the audit's own band (y_top−45 … y_top−1.5) with a ±3-cell scan — the fix
that cleared 6 downtown piers standing in I-5.

---

## Combined track — how the merge works

The loop stays Blender-first; the freeway is a build input:

- Freeway network MUST be built `mirror_x=false` (matching the loop's frame).
- `scripts/ac/merge_freeway.py` translates freeway `track.obj` + `environment.obj` into the loop's
  local frame (origin delta + elevation-datum delta), suffixing group names `_fw`.
- The loop's prep pass (`build_kn5_loop.py`) imports those OBJs with the same `(x,z,y)`-reflect remap
  that `make_mesh` uses, so they land in the loop frame. Walls + HWYSTRUCT are double-sided (the
  reflection flips winding; a barrier must collide from both sides).
- One layout (`full`) = the whole thing. Ships as one zip via GitHub Releases.

---

## Lake Murray extras

Both feed the loop via `scripts/geometry/extra_lines.py` → `connectors.local.json`:

- **Del Cerro sub-loop** — Del Cerro Blvd/Ave, Airoso, Adelante, Colorado, Connecticut, Wisconsin
  (`route.connectors` in `track.config.json`)
- **Per-direction carriageways** on divided roads (`route.split_carriageways`, e.g. Navajo/College):
  the opposing carriageway is pulled from OSM, sampled at its own real 3DEP, and added beside the loop
  where the two are cleanly divided; the main loop is narrowed to one carriageway there.

---

## kn5 export pipeline (engine stages)

`loop.blend` is the source of truth; the kn5 pipeline consumes it — so hand-edits ship.

Engine stages (all from `.engine/` at the pinned tag):
1. `build_kn5_loop.py` — opens `loop.blend`, renames meshes to AC conventions:
   - `ROAD` → `1ROAD_road`, `TERRAIN` → `1GRASS`, `KERB` → `1KERB_kerb`, `GUARDRAIL` → `1WALL_guard`
   - Adds tiling UVs + PBR materials + AC_START/PIT/TIME/HOTLAP dummies
   - Welds grass watertight
   - **Flips drivable faces up** (the local→Blender axis remap is a reflection that inverts winding —
     face-down = car falls through; fixed by reversing only normal.z<0 faces, never `recalc_face_normals`)
   - **65,535-vert cap is FATAL** — pre-chunks clustered foliage with `palm.chunk_mesh` (balanced
     median bisection; equal-width band split alone left a PALMFROND band at 82,797 verts)
2. `export_kn5_addon.py` — vendored addon (Blender **4.2**, not 5) writes the kn5
3. `verify_kn5` — gates: no dup meshes, drivable face-up, under 65k cap, spawns on road
4. `kn5_ground_check` — kn5-internal (Blender-first: no source OBJs)
5. `track_folder` — writes surfaces.ini / ui / map / models.ini / CSP ext_config

The loop's green-turf `1GRASS` look uses `texture_overrides` in `project/track.config.json`
(engine default is dry chaparral).

---

## Hard-won lessons — do NOT relearn these

These were paid for in the old repo. They are baked into the data and scripts; keep them.

- **Roads and kerbs stay TIGHT to their real sampled elevation.** The road is ground truth. Kerbs sit
  right on the road edge, not floating or sunk.
- **Map the REAL roads.** The loop routes along the actual OSM drivable network (`scripts/gps/street_route.py`),
  not traced or guessed. Divided roads pick one carriageway. A road whose name changes through an
  interchange (70th ⇄ Lake Murray Blvd over I-8) still connects on real pavement. Never invent a road
  — there is **no** "Cowles Mountain road" (that was a stitching error).
- **No fake mountains.** Raw USGS DEM carries real peaks (Cowles ~500 m) that tower over a neighborhood
  loop. Terrain is clamped to within `±terrain.terrain_band_m` (22 m) of the nearest road height.
  *Roads keep their real elevation* — Jackson/Navajo genuinely climb the San Carlos hills (~213 m),
  Alvarado sits low by I-8 (~108 m).
- **Bridges are held LEVEL.** Bare-earth DEMs contain no bridge decks — a road crossing a freeway
  samples the trench underneath and dips. `scripts/geometry/bridge_level.py` holds each real OSM bridge
  deck (College Ave, Lake Murray Blvd) level between its abutments. Run it AFTER projection, BEFORE mesh.
- **Interchange aliasing.** Where a flat road threads a freeway interchange, a coarse terrain grid can
  alias the road into the embankment (70th St read a 57% cliff). Fix: sample that road's elevation
  directly from 3DEP at its own points, not the grid.
- **Units and axes.** Everything metric. Local frame: `x = east, y = up (elevation), z = north`
  (AC/kn5 is Y-up). Blender importer remaps to Blender Z-up: `(x, z, y)`, +Y = north.

---

## Build environment

- **Mac** (this machine): all geometry + Blender work.
  - Blender **4.2.9** at `$HOME/.cache/prodrive-ac-builder/Blender4.2.9.app`
  - Python **3.11+** (stdlib only — no numpy; the `.npy` reader is hand-rolled)
  - No virtualenv or package install needed — all scripts use stdlib
- **Windows**: only for in-game drive/QA once kn5 export is complete

---

## What NOT to do

- Do NOT commit `project/ai/` — it is untracked for a reason.
- Do NOT commit `track.obj`, `environment.obj`, or anything in `project/build/` — generated, git-ignored.
- Do NOT regenerate `project/loop.blend` unless you mean to throw away all hand-editing.
- Do NOT use Blender 5 — the kn5 export addon (`vendor/io_import_accsv`) only works with Blender **4.2**.
- Do NOT run `recalc_face_normals` on drivable meshes — it will flip faces down and the car falls through.
- Do NOT route via Cowles Mountain — there is no road there.
- Do NOT use `project_freeway/` — it is the retired single-ribbon layout; use `project_freeway_net/`.

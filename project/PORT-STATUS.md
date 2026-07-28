# Lake Murray → native OBJ→kn5 writer — port status

**Blocked, and the blocker moved.** `KN5_WRITER=native` writes the kn5 straight from the audited
OBJs (fidelity 0.00 m by construction), which is what closes the "gates green, game broken" gap this
loop shipped through for months — the old path exported a hand-seated `loop.blend` while the gates
measured `track.obj`, two different geometries.

## Where it stands

| gate | state |
|---|---|
| `audit_mesh` | **CLEAN** |
| `verify_kn5` | **PASS** |
| `drive_test` | FAIL — pre-existing, see below |
| `kn5_ground_check` | **FAIL — p95 0.198 m against a 0.100 m gate** |

`drive_test`'s failure is **not** the port: it is the lap seam from fleet ledger 0017 (worst severe
step 0.442 m at station 13478 on a 13478 m lap — station 0 and the lap end are the same physical
point) plus the 0.29–0.35 m junction lip at 3237–3254. Every drive-test metric is bit-identical to
the pre-port baseline except two excursion counts, which improved.

`kn5_ground_check` is the live blocker.

## What was fixed, and where it lives

The port was stuck on an immovable **4.051 m** connector float. It is gone — target window p95
4.051 → 0.182 m, max 4.077 → 0.445 m.

`del_cerro_blvd` is a **divided street**: two carriageways 13–20 m apart horizontally and 2.0–4.7 m
apart vertically over ~412 m, and the loop is 414 m away from it. Every engine pass that seats
terrain against pavement took the minimum height in the XZ column, and a flat 20 m layer window
cannot tell two carriageways apart — so the upper carriageway's embankment was shaved down to the
lower one, and nothing could lift it because the affected nodes sit just *outside* the upper
carriageway's pavement.

**The fix is engine code, not SD code.** This repo carries none of it by design — every stage runs
from `.engine/` at the tag in `.engine-version`. Full diagnosis, the fix, the measurements and one
recorded negative result:

- `k10-track-agents`, `fleet/feedback/0019-a-divided-street-loses-its-embankment.md`
- branch `claude/k10-track-agents-connector-debug-ce619e` (commits `92f46c8`, `752bc6d`)

## To consume it here

This repo is pinned at **v0.60.0**, which does **not** contain the fix. In order:

1. Merge the engine branch above and tag it (`v0.61.0`).
2. Bump `.engine-version` to that tag and run `./bootstrap.sh`.
3. Rebuild the loop and re-commit `project/data/`'s tracked artifacts.

`project/data/` currently holds **pre-fix** artifacts, and they were left that way deliberately —
the whole diagnosis ran against a throwaway copy so nothing here was overwritten mid-investigation,
and refreshing them against an engine this repo is not pinned to would put the committed numbers out
of step with `.engine-version`. Do step 2 before step 3. (`track.obj` is gitignored, so build outputs
do not travel with the repo either way — they have to be rebuilt wherever the work continues.)

## What is left

`kn5_ground_check` p95 0.198 m vs the 0.100 m gate. The tail is **entirely connector terrain** —
`1ROAD_main` is clean at p95 0.021, while `del_cerro_blvd`, `college_avenue_opp` and
`navajo_road_opp` own 175 of the ~198 samples over 0.10 m. That is fleet ledger 0014's
corridor-resolution family, not the layer-ownership defect that was just fixed.

Ledger 0019 records a **negative result** worth not repeating: extending the same layer discipline to
the contact pins gained 0.012 m of p95 and cost 3058 terrain pokes through the road. The next lever
is connector-side terrain resolution — these connectors are 10 m wide against 2.87 m cells, which is
what LAWS L3b is about — not more pass-level layer work.

Instruments for continuing, both in the engine: `scripts/diag/` (where is the float, what is holding
a node down) and `scripts/geometry/nodedbg.py` (why — traces one grid node's height through every
write in the mesh build).

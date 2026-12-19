# maxscript

> 🌐 English | [繁體中文](README.zh-TW.md)

A collection of 3ds Max MAXScript helpers from 2017, written for day-to-day 3D production: custom attributes, random materials and material IDs, object collection and selection, file merging, map renaming, knot rounding and simple timers.

These are utility scripts rather than a single add-on. Each `.ms` file is independent and can be opened in the 3ds Max Script Editor, reviewed, and run with **Tools → MAXScript → Run Script**.

## Files

| File | Purpose |
| --- | --- |
| `addCustAttr.ms`, `getCustAttr.ms` | add / read custom attributes on objects |
| `random_material.ms`, `random_selected_vraymtl_id.ms`, `random_vraymtl_id.ms` | random materials and random V-Ray material IDs |
| `random_select.ms` | random object selection |
| `CollectOverLimitObject.ms` | collect objects over a configured limit |
| `mergeFiles.ms` | merge scene files |
| `renameMaps.ms` | rename texture map files |
| `roundingKnots.ms` | round spline knot values |
| `loss_weight_for_max.ms` | loss-weight helper |
| `deleteRaytrace.ms` | remove ray-trace-related setup |
| `scriptTimer.ms` | small script timer |

## Usage

1. Back up the scene (`.max`) first.
2. Open the Scripting → MAXScript Editor, load a file, read its variables at the top, and adjust paths/names.
3. With the target objects selected (if required), press **Ctrl+E** to evaluate or **Tools → MAXScript → Run Script**.

Most scripts target 3ds Max 2017/2018-era V-Ray and may need path or API updates in newer versions.

## Tests / verification

No automated test suite. Verify on a copy of a real scene: run the script, inspect the selection/material/custom attribute it affects, then undo. Check the Listener window for errors. There is no CI.

## License

GPL-3.0 — see `LICENSE`.

---
name: prevue-section-and-export
description: Create and adjust 3D section clipping planes or section boxes, isolate building storeys, and export section plans to DXF or models to IFC4 in Prevue.
---

# Prevue Section and Export

Use this workflow to slice models by elevation or storey and export clean 2D DXF drawings or IFC4 files.

## Workflow

1. **Inspect storeys and bounds**: Call `get_active_model` to get the model bounding box, units, and available storey/level names. If no model is open, display the returned **Open** links table and wait for the user to open one.
2. **Create a section cut or isolate a storey**:
   - To slice horizontally at a height or level, call `set_clipping_plane` with `action: "create"` and either `elevation` (Z in meters) or `storeyName`. Use `flip: true` to cut upwards (`+Z`), or `action: "flip"` to reverse an existing cut.
   - To isolate a whole floor, call `filter_by_storey` with `storeyName` and `action: "isolate"` (or `"show"` / `"hide"`).
   - To box around the current selection, call `set_section_box` with `action: "fit_selection"`.
3. **Preview before exporting**:
   - For floor plans, pair the cut with `set_camera_view` (`view: "Top"`, `projection: "Parallel"`) via `batch_execute`.
   - Call `capture_viewport` (or ask the user to confirm the cut in the viewport) before generating export files.
4. **Export**:
   - Call `export_section_dxf` (with optional `projectName` prefix) to export the active section cut as an AutoCAD DXF.
   - Call `export_ifc` (set `selectedOnly: true` to export only selected objects) to export an IFC4 file.
5. **Clean up when asked**: Call `set_clipping_plane` with `action: "clear"` or `set_section_box` with `action: "clear"` / `"reset"`.

## Rules

- Do not invent storey names; use names returned by `get_active_model`.
- Confirm whether the user wants a full model or `selectedOnly: true` before calling `export_ifc` if objects are selected.

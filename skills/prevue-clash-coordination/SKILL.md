---
name: prevue-clash-coordination
description: Run clash detection and minimum clearance checks in Prevue, isolate or ghost conflicting elements, log punch-list issues with framed viewpoints, and export BCF or PDF reports.
---

# Prevue Clash Coordination

Use this workflow to coordinate clashes and clearances across layers or disciplines in an open Prevue 3D model.

## Workflow

1. **Inspect real layer names first**: Call `get_active_model` to confirm the model is open and read the exact layer names and units. If no model is open, show the returned **Open** links table and stop until the user opens one.
2. **Run clash or clearance checks**:
   - Use `detect_geometric_clashes` with exact regex `sourceLayerPattern` and `targetLayerPattern` (for example `"Structure"` vs `"MEP"`). Set `tolerance` (in meters) only when checking proximity gaps.
   - Use `check_minimum_clearance` for headroom or tight-gap checks (for example `"Stair|Structure"` vs `"Ceiling|Beam"`). Set `maxThreshold` in meters when needed.
3. **Isolate context visually**:
   - Use `set_visibility_by_criteria` with `action: "ghost"` or `"isolate"` on the relevant `layerPatterns` so the user can clearly see the conflict in the viewport.
   - Optionally call `set_view_style` (`mode: "X-Ray"`) for hidden internal clashes.
4. **Log issues with framed cameras**:
   - For each confirmed clash the user wants tracked, call `create_issue` with a clear `title`, `description`, pin coordinates (`x`, `y`, `z`), and `focusCamera: true`.
   - Call `capture_viewport` if the user wants a snapshot attached in chat.
5. **Export reports**:
   - Use `export_markup_bcf` to export a BCF 2.1 archive (`.bcf`).
   - Use `export_markup_pdf` to export a PDF presentation report.

## Rules

- Do not invent layer patterns; derive them from `get_active_model`.
- Ask the user before logging many issues at once or calling `manage_issue` with `action: "delete"`.

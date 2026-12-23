---
name: prevue-revit-sheets-review
description: List and inspect 2D Revit sheets in Prevue, capture sheet snapshots, and cross-check 2D sheets against 3D storey isolates and section cuts.
---

# Prevue Revit Sheets Review

Use this workflow to review 2D Revit sheets alongside the 3D model in Prevue.

## Workflow

1. **Check available sheets**:
   - Call `get_active_model` to confirm a model is open.
   - Call `toggle_sheets_mode` with `enabled: true` (omit `sheetIndex` first to list available 2D sheets).
   - If the model has no 2D sheets, tell the user clearly and continue in 3D mode.
2. **Open a specific sheet**:
   - Call `toggle_sheets_mode` with `enabled: true` and the chosen `sheetIndex`.
   - Call `capture_viewport` if the user wants a snapshot of the open sheet.
3. **Cross-check against 3D**:
   - Exit sheets mode with `toggle_sheets_mode` (`enabled: false`).
   - Use `filter_by_storey` (`action: "isolate"`) or `set_clipping_plane` (`action: "create"`, `storeyName` or `elevation`) to inspect the matching floor in 3D.
   - Pair with `set_camera_view` (`view: "Top"`, `projection: "Parallel"`) for a clean plan comparison.
4. **Log discrepancies**:
   - Call `create_issue` with a clear title referencing the sheet number/name and 3D discrepancy.

## Rules

- Do not invent sheet indices; always list sheets first before selecting a `sheetIndex`.
- Exit Sheets mode (`enabled: false`) before running 3D camera, clash, or section tools.

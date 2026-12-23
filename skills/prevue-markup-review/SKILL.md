---
name: prevue-markup-review
description: Frame a 3D viewpoint in Prevue, place 2D screen annotations (arrows, rectangles, text callouts), log matching 3D issues, and export PDF review decks.
---

# Prevue Markup Review

Use this workflow to annotate viewport screenshots and produce client-ready review markups in Prevue.

## Workflow

1. **Frame the viewpoint first**:
   - Call `get_active_model` if you have not inspected the model yet.
   - Use `focus_element` (by `layerName` or `coordinates`) or `set_camera_view` to frame the area to annotate.
   - Call `capture_viewport` so you can confirm the framing before placing screen-pixel annotations.
2. **Place 2D annotations with `create_markup`**:
   - Use `type: "rect"` for areas, `"arrow"` to point to a defect, and `"text"` for short labels.
   - Provide `startX`, `startY`, `endX`, `endY` in screen pixels, short `text`, `fontSize`, and a high-contrast `color`:
     - `#ef4444` (red) for critical defects/clashes
     - `#f59e0b` (amber) for warnings or items to check
     - `#10b981` (green) for verified/approved items
     - `#ffffff` (white) for neutral callouts on dark views
3. **Pair with persistent 3D issues**:
   - Call `create_issue` when the markup should stay pinned in 3D space with a saved camera viewpoint and assignee.
4. **Export the review deck**:
   - Call `export_markup_pdf` to generate a PDF report with all 2D markups, viewpoints, and comments.
   - Call `export_markup_bcf` when handing issues to Revit, Navisworks, or BIMcollab.

## Rules

- Keep `text` callouts short (under ~8 words) so labels do not overlap the geometry.
- Confirm the active viewpoint with `capture_viewport` after adding multiple annotations.

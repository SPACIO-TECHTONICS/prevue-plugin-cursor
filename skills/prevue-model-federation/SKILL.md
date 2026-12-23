---
name: prevue-model-federation
description: List, open, link, align, color-code, and unlink multiple federated 3D discipline models (RVT, IFC, 3DM, SKP, DXF, DWG) in Prevue.
---

# Prevue Model Federation

Use this workflow to combine and align multiple discipline models in a single Prevue scene.

## Workflow

1. **List available models**: Call `list_projects` to see saved cloud projects and any currently loaded or linked models (use `forceRefresh: true` if the user just uploaded a file).
2. **Open the host model**: Call `open_model` with `projectId` (or direct `url`, `name`, and `format`) if no host model is open yet.
3. **Link discipline models**: Call `link_model` with `projectId` (or `url`). Optionally pass `position: [x,y,z]` (meters) and `rotationZ` (degrees).
4. **Align linked models**:
   - Call `align_model` with `modelId` and either:
     - `position` + `rotationZ` / `rotation` (`[x,y,z]` degrees), or
     - `sourcePoints` and `targetPoints` (3 matching `[[x,y,z], ...]` pairs) for exact 3-point registration.
   - Verify alignment visually by calling `zoom_extents` and `capture_viewport` (or asking the user to inspect the viewport).
5. **Make disciplines easy to distinguish**:
   - Call `set_color_mode` with `mode: "category"` to separate BIM categories by color, or `"material"` to restore authentic materials.
   - Use `toggle_datums` to verify grids and levels match across linked models.

## Safety

- Always confirm with the user before calling `unlink_model` (pass the exact `modelId` to remove).
- Never run `unlink_model` inside `batch_execute`.

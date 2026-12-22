---
name: prevue
description: Open and review Revit (.rvt), Rhino (.3dm), SketchUp (.skp), IFC, DXF, DWG, and GLB models in Prevue using the Prevue MCP server. Run clash detection, clearance checks, quantity takeoffs, section cuts, and BCF/PDF markup exports.
---

# Prevue 3D & BIM Review

Use the `prevue_mcp` tools to inspect and review 3D models in the user's active Prevue browser session (`https://prevue.spaciotechtonics.info`).

## Standard Workflow

1. **Check the session first**: Call `get_active_model` (or `list_projects` if no model is open).
2. **Inspect and filter**: Use `list_rooms`, `audit_geometry`, `filter_by_storey`, or `set_visibility_by_criteria` to narrow down elements before measuring or capturing.
3. **Analyze**:
   - Use `detect_geometric_clashes` for layer-to-layer collision checks (specify `tolerance` in meters).
   - Use `check_minimum_clearance` for headroom or gap checks.
   - Use `calculate_quantity_takeoffs` for surface area, solid volume, and object counts.
   - Use `measure_between_points` for exact 3D, horizontal, and vertical distances.
4. **Document and export**:
   - Capture viewpoints with `capture_viewport`.
   - Log issues with `create_issue` and add annotations with `create_markup`.
   - Export reports with `export_markup_pdf`, `export_markup_bcf`, `export_ifc`, or `export_section_dxf`.
5. **Batch related calls**: Use `batch_execute` when running multiple independent viewer commands in sequence.

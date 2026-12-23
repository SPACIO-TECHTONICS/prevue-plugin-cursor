---
name: prevue-quantity-takeoff
description: Extract surface areas, solid volumes, object counts, and room schedules from a Prevue 3D model, and audit geometry health and unassigned materials.
---

# Prevue Quantity Takeoff

Use this workflow to extract geometry-based quantities and audit model quality in an open Prevue session.

## Workflow

1. **Inspect the active model**: Call `get_active_model` to check model units, layer names, material names, and object counts. If no model is open, display the returned **Open** links table and wait for the user to open one.
2. **Extract room/space data (when relevant)**: Call `list_rooms` to get room names, numbers, areas, volumes, levels, and departments from the model.
3. **Calculate quantities**:
   - Call `calculate_quantity_takeoffs` with `groupBy: "layer"`, `"material"`, or `"all"`.
   - Pass `filterPattern` (regex) when the user asks for specific elements (for example `"Concrete|Slab"`).
   - Pass `spatialZone: { min: [x,y,z], max: [x,y,z] }` when scoping quantities to a room or zone box.
4. **Audit model health**:
   - Call `audit_geometry` to detect unassigned materials, vertex/face counts, and layer metrics.
   - Flag unassigned materials or anomalous counts so the user knows which numbers may need review.
5. **Present clearly**:
   - Report quantities in a compact Markdown table with exact units reported by the model.
   - State any active filter (`filterPattern` or `spatialZone`) next to the totals.

## Rules

- Never guess or convert units without stating the source units returned by the tool.
- Do not invent layer or material names; use values from `get_active_model`.

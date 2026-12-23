---
name: prevue-spatial-measurements
description: Measure exact 3D Euclidean distance, horizontal span (deltaXY), and vertical height (deltaZ) between coordinates in Prevue, combined with clearance checks and camera framing.
---

# Prevue Spatial Measurements

Use this workflow to verify spans, floor-to-floor heights, and clearances in an open Prevue 3D model.

## Workflow

1. **Confirm model units and bounds**:
   - Call `get_active_model` to check model units and bounding box extents before interpreting distances.
2. **Measure point-to-point distances**:
   - Call `measure_between_points` with `pointA: [x, y, z]` and `pointB: [x, y, z]`.
   - Report all three values clearly:
     - 3D Euclidean distance
     - Horizontal distance (`deltaXY`)
     - Vertical height difference (`deltaZ`)
3. **Check layer-to-layer clearances when coordinates are unknown**:
   - Use `check_minimum_clearance` with exact regex `sourceLayerPattern` and `targetLayerPattern` from `get_active_model` to find the shortest 3D surface gap automatically (for example headroom or slab-to-duct clearance).
4. **Inspect visually**:
   - Call `focus_element` near the measured midpoint or issue coordinate to let the user verify the measurement in the 3D viewport.
   - Optionally call `capture_viewport` if the user needs visual evidence.
5. **Log failures as issues**:
   - If a measurement violates a required clearance or span limit, offer to log it with `create_issue` including the measured values in the description.

## Rules

- Do not invent coordinates or layer names; derive them from `get_active_model`, `list_rooms`, `check_minimum_clearance`, or the user.
- Always state the measurement unit alongside every distance.

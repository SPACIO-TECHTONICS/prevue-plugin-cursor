---
name: prevue-presentation-shots
description: Batch camera views, display styles, sun shadows, ambient occlusion, datums, and viewport layouts in Prevue to capture clean presentation snapshots.
---

# Prevue Presentation Shots

Use this workflow to configure polished 3D views and capture consistent snapshots in Prevue.

## Workflow

1. **Confirm model is open**: Call `get_active_model` if you do not yet know the active model state.
2. **Apply view settings in one batch**:
   Use `batch_execute` to minimize round-trips when combining 2 or more viewer settings:
   - `set_view_style`: `mode` (`"Arctic"`, `"Shaded"`, `"Colors Only"`, `"X-Ray"`, `"Realistic"`), `shadows`, `lines`.
   - `set_sun_position`: `enabled`, `hour` (0–24), `month` (1–12), `day` (1–31).
   - `toggle_ambient_occlusion`: `enabled`, `intensity` (0.0–2.0).
   - `toggle_datums`: `levelsVisible`, `gridsVisible` (turn off for clean client renders).
   - `set_camera_view`: `projection` (`"Perspective"` or `"Parallel"`), `view` (`"Top"`, `"Front"`, `"Back"`, `"Left"`, `"Right"`, `"Bottom"`, `"Isometric"`, `"Walk"`).
   - `set_viewport_layout`: `1` (single), `2` (split), or `4` (quad).
   - `set_theme`: `"dark"` or `"light"` if the user requests a specific backdrop mood.
3. **Frame and capture**:
   - Call `zoom_extents` for full-building shots, or `focus_element` (`layerName` or `coordinates` + `distance`) for close-ups.
   - Call `capture_viewport` (optionally with `cameraPosition`, `target`, and `restoreCamera: true`) to take the snapshot.
4. **Reset cleanly**: Mention `history_action` (`action: "undo"`) if the user wants to revert a recent viewer change.

## Rules

- For architectural plans/elevations, use `projection: "Parallel"`.
- For client presentation renders, default to `levelsVisible: false`, `gridsVisible: false`, and `set_viewport_layout: 1` unless the user asks otherwise.

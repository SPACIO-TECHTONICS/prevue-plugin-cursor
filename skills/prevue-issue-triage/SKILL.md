---
name: prevue-issue-triage
description: Review, inspect, update, assign, resolve, reopen, or delete punch-list issues in Prevue, frame saved viewpoints, and export BCF or PDF issue reports.
---

# Prevue Issue Triage

Use this workflow to audit and update review comments and issues on a Prevue project.

## Workflow

1. **List issues (works without opening the model)**:
   - Call `list_issues`. If the user specifies a project without opening it, pass `projectId` to read directly from Supabase.
   - Set `includeCompleted: false` when the user only wants open punch-list items.
2. **Inspect specific viewpoints**:
   - When the model is open in Prevue, call `capture_viewport` with `issueId` to frame the issue's saved camera and target and inspect the defect visually. Set `restoreCamera: true` when checking multiple issues in sequence.
   - Use `toggle_panel` (`panel: "comments"`, `open: true`) if the user wants the comments panel visible in the UI.
3. **Update issues**:
   - Call `manage_issue` with `action: "update"`, `issueId`, and only the fields that change (`title`, `description`, `priority`: `"critical" | "high" | "medium" | "low"`, or `assigneeEmail`).
   - Use `action: "resolve"` or `"reopen"` to change status.
4. **Summarize and export**:
   - Group open issues by priority and status in a compact Markdown table.
   - Offer `export_markup_bcf` (`.bcf` 2.1) or `export_markup_pdf` when the user needs a deliverable.

## Safety

- Always confirm with the user before calling `manage_issue` with `action: "delete"`.
- Never run `manage_issue` (`delete`) inside `batch_execute`.

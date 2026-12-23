---
name: prevue-sharing-and-access
description: Audit project sharing permissions, collaborator emails, and public link status in Prevue, and safely grant or revoke access after explicit user confirmation.
---

# Prevue Sharing and Access

Use this workflow to inspect or update sharing permissions on a Prevue project.

## Workflow

1. **Identify the project**:
   - If the user did not give a `projectId`, use the active open model or call `list_projects` to find the exact UUID.
2. **Audit current access first**:
   - Call `manage_sharing` with `action: "get"` (and `projectId` if not the active model).
   - Report the current public link state and collaborator list clearly before proposing any changes.
3. **Confirm before making any change**:
   - Always ask for explicit user approval before calling `manage_sharing` with:
     - `enable_public` or `disable_public`
     - `share_with_email` (state the exact `email` and whether `readOnly` is `true` or `false`)
     - `revoke_email` (state the exact `email`)
4. **Apply and verify**:
   - Default `readOnly: true` for `share_with_email` unless the user explicitly asks for edit access.
   - Never run `manage_sharing` changes inside `batch_execute`.
   - Call `manage_sharing` (`action: "get"`) again after the update to confirm the new access state.

## Rules

- Never guess or autocomplete collaborator email addresses.
- Do not enable public links without explicit user confirmation.

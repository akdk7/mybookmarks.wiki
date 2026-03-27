# Dialog: Integration Flows

## Purpose
The Integration Flows dialog is the central registry for reusable runtime flows that can be assigned to links.

It combines:
- placeholder contracts
- Prompt Flow step definitions
- API placeholder bindings
- optional API action execution
- usage tracking for assigned links

## How to open the dialog
- Via the `Integration Flows` button in the toolbar
- Via the link editor when a link already has a central flow assignment

## Full mode and scoped mode
![Screenshot: Integration Flows overview](screenshots/dialog-integration-flows-overview.png)

The dialog has two operating modes:

### Full mode
- Opens from the toolbar
- Shows the flow list on the left
- Allows creating, duplicating, and deleting flows

### Scoped mode
- Opens from a link that already references a flow
- Hides the global flow list
- Hides the `Add Flow` action
- Saves only the currently assigned flow back into the central registry

## Validation behavior
- The dialog shows a validation summary banner when warnings or errors exist.
- Save is blocked while validation errors are present.
- Duplicate placeholder names inside one flow are treated as save-blocking errors.

## Main tabs

### Overview
- Flow name
- Read-only flow ID
- Description
- Test Placeholder JSON used as a reusable draft for flow testing and review

### Placeholders
- Defines the flow contract
- Each row stores:
  - placeholder name
  - role
  - type
  - required flag
  - `Visible in prompt`
  - `Show in link table`
- Placeholder names must be unique inside one flow

### Steps
![Screenshot: Integration flow steps for the prompt](screenshots/dialog-integration-flows-steps.png)

- Each flow contains an ordered step list
- Supported step types:
  - `Prompt`
  - `API Load`
  - `Assign`
  - `Branch`
  - `Confirm`
- Steps can be added, reordered, duplicated, and removed
- Step details include title, description, and type-specific configuration

Verified step behavior:
- `Prompt` and `API Load` steps choose the contract placeholders they operate on
- `Prompt`, `API Load`, and `Assign` can auto-advance to the next step
- `Branch` steps define an expression plus `Then` and `Else` targets
- Step conditions are stored as separate rows, combined with `AND`, and can run on enter or on exit
- Condition expressions can be edited through the Expression Editor
- `API Load` steps can bind placeholder sources inline for the selected placeholders

### Bindings
- Sets the central execution mode for the flow
- Assigns an API action template
- Defines placeholder-to-source bindings
- Supports an optional JSON body override for the selected action template

### Usage
- Lists links that are directly assigned to the current flow
- Flows that are still assigned to links cannot be deleted until they are unassigned

## Relationship to link editing
- The link editor assigns a central flow instead of storing a private runtime flow per link.
- Opening a flow from the link editor uses scoped mode.
- The runtime execution still happens in the Link Placeholder Prompt dialog.

## Legacy migration behavior
Legacy link-local flows are migrated into the central Integration Flow registry when the app encounters supported legacy flow data.

Verified migration paths:
- opening affected links in the editor
- executing affected links at runtime
- loading stored app data
- importing shared envelopes
- applying sync updates

## Important relationships
- API endpoints, response mappings, placeholder sources, and action templates are still defined in:
  - [Dialog: Data Integrations](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Data-Integrations)
- Runtime value entry and step execution are shown in:
  - [Dialog: Link Placeholder Prompt](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Link-Placeholder-Prompt)
- Non-URL dependency patterns are documented here:
  - [Guide: API Prompt Flow with Non-URL Dependencies](https://github.com/akdk7/mybookmarks/wiki/Guide:-API-Prompt-Flow-with-Non-URL-Dependencies)

## Technical
- Open: `openIntegrationFlowsDialog()`
- Save: `saveIntegrationFlowsDialog()`
- Add/remove flows: `addIntegrationFlowDialogEntry()`, `removeIntegrationFlowDialogEntry()`
- Add/remove steps: `addIntegrationFlowStep()`, `removeIntegrationFlowStep()`
- Dialog container: `#integrationFlowsModal`

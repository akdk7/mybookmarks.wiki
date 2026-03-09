## Purpose
This dialog resolves URL placeholders interactively right before a link action is executed.

## Typical actions that can trigger it
- Open link
- Copy URL
- Share link
- Create QR code

## Where it is configured
- In the generic link edit dialog for links with URL placeholders
- Per action, so the prompt can be required for some actions but not for others

## Configuration in the edit dialog
- `Prompt for placeholders before executing link actions`
- Per-action checkboxes for `Open`, `QR`, `Copy`, and `Share`

## What the runtime dialog shows
- The URL template currently being resolved
- One input row per placeholder found in the template
- Type-aware controls for text, number, boolean, select, and multi-select placeholders
- URL-encoding hints where relevant

## Execution behavior
- The dialog appears only when placeholder prompting is enabled and the selected action requires it
- Values entered here are used only for the current execution
- If required values are still missing and the URL cannot be resolved, execution is blocked

## Typical use cases
- Customer- or environment-specific URLs
- Share/copy flows where the final URL must be reviewed first
- QR generation for URLs that depend on context-specific placeholder values

## Important relationships
- Depends on placeholder definitions from global/group/link scope
- Complements the Expression Editor: the editor is for authoring expressions, this dialog is for resolving values at execution time

## Technical
- Container: `#interactiveLinkPromptModal`
- Link config field: `placeholderPrompt`

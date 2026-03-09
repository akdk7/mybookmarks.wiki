## Purpose
This dialog manages global placeholders used in URL templates.

## What is a placeholder?
A placeholder is a name inside double curly braces, for example `{{PROJECT}}`.
When opening a link, it is replaced with its stored value.

## Fields in the dialog
- `Name`
- `Value`
- `Type`
- `Encode` (URL encoding on/off)
- `Optional`

## Extra controls
- Copy button for the placeholder token such as `{{PROJECT}}`
- Usage button that shows where the placeholder is currently used
- Type-aware value editors for text, number, boolean, select, and multi-select rows

## Save flow
- The dialog edits a working list of placeholder rows.
- On save, rows are normalized and stored in the app settings.

## Value priority (important)
For URL template resolution, priority is:
1. Global placeholder (base)
2. Group placeholder (overrides global)
3. Link placeholder (overrides group)
4. Reference-link local overrides where applicable

Empty values intentionally do not override existing non-empty values.

## Typical use cases
- Environment-specific API endpoints
- Customer key, region, project name
- Reusable parameters for many links

## Important relationships
- Directly affects URL resolution, and therefore navigation, sharing, and shortcut targets.
- Placeholders can also be reviewed in group/link edit dialogs.
- The Expression Editor uses the same placeholder data and can apply temporary test values without overwriting stored globals.
- Placeholder action prompts can request runtime values on top of these stored defaults.

## Technical
- Handler: `openGlobalPlaceholderDialog()`
- Dialog container: `#globalPlaceholdersModal`

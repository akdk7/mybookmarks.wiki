## Purpose
The Expression Editor provides a larger workspace for editing placeholder-based text and URL expressions.

## Where it appears
- Generic group and link edit dialogs via the `fx` button
- Reference-link alias editing via the `fx` button

## Main areas
1. Main editor field
- Large textarea for the current expression
- Updates the bound field live while the dialog is open

2. Resolved preview
- Shows the currently resolved output
- Lists unresolved placeholders
- Lists missing placeholder values separately

3. Reference
- Shows syntax entries, snippets, and examples
- Lets the user inspect a selected item and insert it directly
- Includes rules and current parser limits

4. Available placeholders
- Lists placeholders available in the current scope
- Shows type badges and whether a placeholder is optional
- Lets the user insert the token directly into the expression

5. Temporary test values
- Each available placeholder can receive a temporary test value
- Controls adapt to the placeholder type (`text`, `number`, `boolean`, `select`, `multiselect`)
- `Reset` clears a single temporary value
- `Reset all` clears all temporary values

## Supported expression concepts
- Placeholder tokens such as `{{ PROJECT }}`
- Comparisons for text, number, boolean, and placeholder-to-placeholder checks
- Logical operators such as `&&` and `||`
- Fallback operator `??`
- Presence checks such as `isMissing` and `isPresent`
- Collection/text helpers such as `hasAny`, `hasAll`, `startsWith`, `endsWith`, and `in`

## Built-in date/time functions
The editor documents and supports built-in functions such as:
- `today_iso()`
- `now_iso()`
- `now_timestamp()`
- `year()`
- `month()`
- `day()`
- `weekday()`
- `time_hm()`
- `time_hms()`
- `fdatetime("YYYY-MM-DD HH:mm:ss")`

## Important behavior
- `Cancel` restores the original field value from before the dialog opened
- `Apply` keeps the current expression value
- Temporary test values affect only preview/evaluation inside the editor and do not overwrite stored placeholder data
- Built-in date/time helpers use function syntax, so they no longer collide with placeholder names

## Important relationships
- Uses the same placeholder hierarchy as group/link/reference editing
- Works together with global placeholders and URL placeholder resolution
- Helps verify expressions before they are used in links, group titles, or reference texts

## Technical
- Openers: `openGenericExpressionEditor()`, `openReferenceAliasExpressionEditor()`
- Actions: `applyExpressionEditor()`, `cancelExpressionEditor()`
- Container: `#expressionEditorDialog`

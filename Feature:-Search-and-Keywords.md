# Feature: Search and Keywords

## Purpose
MyBookmarks combines toolbar search with a keyword cloud so large bookmark collections can be narrowed down quickly.

## Main UI areas
![Screenshot: Search field with active keyword filtering](screenshots/feature-search-and-keywords.png)

- Toolbar search input
- Clear button next to the search field
- Keyword cloud directly below the toolbar
- `Manage` button for the keyword manager dialog

## Search behavior
- Full-text search includes:
  - group titles
  - link titles
  - URLs
  - keywords
- The text input buffers typing and commits the value on blur or on `Enter`
- The clear button resets both the search text and all active keyword filters
- An option can decide whether `Clear` also collapses groups again
- When `Search as you type` is enabled, normal typing can focus the search field automatically

## Keyword cloud behavior
- The cloud is rebuilt from the currently visible matching content
- Clicking a keyword chip toggles that keyword as an active filter
- Multiple keyword filters can be active at the same time
- Active keyword filters are combined, so visible items must match all selected keywords
- Active keywords stay visible in the cloud even when the current result set is very small

## Keyword management
- The `Manage` button opens a dialog with all currently known keywords
- Keywords can be renamed globally
- Keywords can be deleted globally
- Rename and delete operations update groups and links consistently
- Active keyword filters are updated as part of rename/delete operations

## Keyword entry points outside the manager
- Group and link badges can open quick-add keyword dialogs
- Group and link context menus can add or remove assigned keywords
- Notes and reference links participate in the same keyword system

## Important relationships
- Hidden items only participate when they are currently revealed:
  - [Feature: Hidden Items](https://github.com/akdk7/mybookmarks/wiki/Feature:-Hidden-Items)
- Toolbar placement is summarized in:
  - [Toolbar Functions](https://github.com/akdk7/mybookmarks/wiki/Toolbar-Functions)
- Advanced link item types that can also carry keywords are documented here:
  - [Feature: Link Item Types](https://github.com/akdk7/mybookmarks/wiki/Feature:-Link-Item-Types)

## Technical
- Search input: `onSearchTextInput()`, `flushPendingSearchFilterDraft()`
- Clear action: `onClearClick()`
- Keyword toggle: `onKeywordClick()`
- Keyword manager: `openKeywordManagerDialog()`, `renameManagedKeyword()`, `deleteManagedKeyword()`

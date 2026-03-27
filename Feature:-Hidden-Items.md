# Feature: Hidden Items

## Purpose
Hidden items let users temporarily remove groups or links from the normal workspace without deleting them.

## Main controls
- Group context menu: `Hide group` / `Unhide group`
- Link context menu: `Hide link` / `Unhide link`
- Toolbar eye button: reveal or hide all currently hidden items at once

## Workspace behavior
![Screenshot: Hidden groups and links temporarily revealed](screenshots/feature-hidden-items.png)

- Hidden groups and links are not rendered in the normal workspace
- The toolbar button is disabled when no hidden items exist
- The toolbar badge shows the combined count of hidden groups and hidden links
- Revealing hidden items only changes the current view state
- The actual hidden state stays stored and survives reloads
- After reload, hidden items start hidden again even if they were temporarily revealed before

## Visibility details
- Revealed hidden groups get a dedicated reveal class
- Revealed hidden links get a dedicated reveal class
- Group and link options can apply a slight transparency while hidden items are temporarily shown

This makes it possible to:
- distinguish revealed hidden items from normal items
- style them separately in the Visual CSS Editor

## Layout behavior
- Columns that only contain hidden groups disappear from the visible layout
- Revealing hidden items restores those columns
- Manual group-column resizing keeps working when intermediate hidden columns are skipped
- Revealing and hiding again does not gradually corrupt stored column widths

## Filtering relationship
- Search and keyword filtering work on the currently visible workspace
- Hidden items rejoin search results and keyword-derived views only when `Show hidden items` is active

## Important relationships
- The toolbar toggle is summarized in:
  - [Toolbar Functions](https://github.com/akdk7/mybookmarks/wiki/Toolbar-Functions)
- Search and keyword filtering are documented here:
  - [Feature: Search and Keywords](https://github.com/akdk7/mybookmarks/wiki/Feature:-Search-and-Keywords)
- Layout side effects are documented here:
  - [Feature: Layout Resizing](https://github.com/akdk7/mybookmarks/wiki/Feature:-Layout-Resizing)

## Technical
- Reveal toggle: `toggleShowHiddenItems()`
- Group hide/unhide: `toggleGroupHidden()`
- Link hide/unhide: `toggleLinkHidden()`
- State maps: `data.options.groups.hiddenState`, `data.options.links.hiddenState`

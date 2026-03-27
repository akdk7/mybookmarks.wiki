# Toolbar Functions

This page explains the current top toolbar from left to right.

## Core idea of the toolbar
The toolbar is the control center of the app. Some buttons run actions directly, while others open a dialog or sidebar with additional settings.

![Screenshot: Toolbar functions overview](screenshots/toolbar-functions.png)

## 1) Add group
What it does:
- Creates a new group immediately.
- Automatically selects a target column.
- Applies default formatting from options.

Important relationship:
- Default values come from the options dialog.

## 2) Options
What it does:
- Opens the central options dialog.
- Manages global settings for behavior, appearance, sharing, sync, and security.

Read more:
- [Dialog: Options](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Options)
- [Dialog: Local Encryption (Password)](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Local-Encryption-%28Password%29)

## 3) Favicon Rules
What it does:
- Opens the favicon rules dialog.
- Lets you define domain, prefix, and regex icon rules.

Read more:
- [Dialog: Favicon Rules](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Favicon-Rules)

## 4) Visual CSS Editor
What it does:
- Opens a right sidebar instead of a classic modal dialog.
- Lets you customize UI styling via rules, tokens, and selectors.

Read more:
- [Sidebar: Visual CSS Editor](https://github.com/akdk7/mybookmarks/wiki/Sidebar:-Visual-CSS-Editor)

## 5) Find duplicates
What it does:
- Searches for identical URLs across all groups.
- Opens a dialog for selective removal.

Read more:
- [Dialog: Duplicates](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Duplicates)

## 6) Shortcut Manager
What it does:
- Shows defined shortcuts.
- Supports global shortcuts for groups, links, and direct URL targets.

Read more:
- [Dialog: Shortcut Manager](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Shortcut-Manager)

## 7) Global placeholders
What it does:
- Opens the global placeholder dialog.
- Values can be reused inside URL, text, note, and prompt templates.

Read more:
- [Dialog: Global Placeholders](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Global-Placeholders)

## 8) Data Integrations
What it does:
- Opens the central registry for connections, endpoints, response mappings, placeholder sources, and action templates.
- The current UI label is `Data Integrations`; the wiki reference page keeps the historic name `API Integrations`.

Read more:
- [Dialog: API Integrations](https://github.com/akdk7/mybookmarks/wiki/Dialog:-API-Integrations)

## 9) Integration Flows
What it does:
- Opens the flow editor for staged runtime prompt flows.
- This is where multi-step prompt, API-load, assign, branch, and execution flows are managed.
- Also stores the central placeholder contract, API bindings, and link usage overview for each flow.

Read more:
- [Dialog: Integration Flows](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Integration-Flows)
- [Dialog: Link Placeholder Prompt](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Link-Placeholder-Prompt)
- [Guide: API Prompt Flow with Non-URL Dependencies](https://github.com/akdk7/mybookmarks/wiki/Guide:-API-Prompt-Flow-with-Non-URL-Dependencies)

## 10) Clear extension cache
What it does:
- Only visible if the browser extension is available.
- Clears companion cache and can trigger favicon refetch.

Important relationship:
- Directly affects favicon display.

## 11) Reset API cache
What it does:
- Clears the runtime API cache.
- Refreshes visible API-backed link titles and visible prompt-driven API consumers.

Important relationship:
- Useful after remote data changed or after editing API-backed prompt behavior.

## 12) Sync now
What it does:
- Only visible when a sync backend is configured.
- Starts manual sync via the active adapter.

Important relationship:
- The backend is defined in options.

## 13) Contacts and Quick-Connect
What it does:
- Opens the contacts dialog with two tabs: `Contacts` and `Quick-Connect`.

Read more:
- [Dialog: Contacts and Quick-Connect](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Contacts-and-Quick-Connect)

## 14) Expand all groups
What it does:
- Expands all groups and saves state.

## 15) Collapse all groups
What it does:
- Collapses all groups and saves state.

## 16) Equalize column widths
What it does:
- Only visible when manual column width is enabled.
- Redistributes available width evenly across visible group columns.

## 17) Show/Hide hidden items
What it does:
- Toggles whether hidden groups and links are currently visible.
- The button is disabled when there are no hidden items to reveal.

Important relationship:
- Works together with the hidden-item settings in group and link editing.

Read more:
- [Feature: Hidden Items](https://github.com/akdk7/mybookmarks/wiki/Feature:-Hidden-Items)

## 18) Export
What it does:
- Opens the export dialog.
- Lets you select groups, links, and output format.

Read more:
- [Dialog: Export](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Export)

## 19) Import
What it does:
- Opens the import dialog for file, URL, and clipboard sources.

Read more:
- [Dialog: Import](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Import)

## 20) Bookmarklet
What it does:
- Opens the bookmarklet help dialog.
- The bookmarklet copies URL and title of the current page to the clipboard.

Read more:
- [Dialog: Bookmarklet](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Bookmarklet)

## 21) Undo
What it does:
- Moves one step back in edit history.

Read more:
- [Feature: Snapshots and History](https://github.com/akdk7/mybookmarks/wiki/Feature:-Snapshots-and-History)

## 22) Redo
What it does:
- Restores the next step from redo history.

Read more:
- [Feature: Snapshots and History](https://github.com/akdk7/mybookmarks/wiki/Feature:-Snapshots-and-History)

## 23) Snapshots (dropdown)
What it does:
- Saves manual restore points.
- Restores snapshots.
- Deletes snapshots.

Important relationship:
- Undo/redo is short-term history.
- Snapshots are explicit named restore points.

Read more:
- [Feature: Snapshots and History](https://github.com/akdk7/mybookmarks/wiki/Feature:-Snapshots-and-History)

## 24) Search controls
What it does:
- The clear button resets search text and active keyword filters.
- The search input filters groups and links directly from the toolbar.
- The keyword cloud directly below the toolbar adds multi-keyword filtering and opens the keyword manager.

Important relationship:
- Depending on options, clearing search can also collapse groups again.

Read more:
- [Feature: Search and Keywords](https://github.com/akdk7/mybookmarks/wiki/Feature:-Search-and-Keywords)

## 25) Storage indicator and backup urgency
What it does:
- Shows current local storage usage in the toolbar.
- The optional urgency indicator next to it opens the backup activity log sidebar.

Read more:
- [Sidebar: Backup Activity Log](https://github.com/akdk7/mybookmarks/wiki/Sidebar:-Backup-Activity-Log)

## 26) Help / Feature Overview
What it does:
- Opens the bilingual in-app feature/help sidebar.

Read more:
- [Sidebar: Feature Overview](https://github.com/akdk7/mybookmarks/wiki/Sidebar:-Feature-Overview)

## Key relationships at a glance
- Options affect almost all toolbar functions.
- Data Integrations, Integration Flows, and Reset API cache work together for API-backed runtime behavior.
- Global placeholders affect link URLs, import/export, shortcut targets, and expression-driven templates.
- Favicon rules affect link rendering in lists and edit dialogs.
- Contacts/Quick-Connect is the basis for sharing workflows.
- Hidden-item toggles and backup urgency reflect current runtime state rather than opening a classic modal.

## Technical
- Add group button: `addGroup`
- Options button: `showOptionsDialog`
- Favicon rules button: `openFaviconRulesModal`
- Visual CSS Editor button: `openCssSidebar`
- Duplicates button: `findAndResolveDuplicates`
- Shortcut Manager button: `openShortcutManagerDialog`
- Global placeholders button: `openGlobalPlaceholderDialog`
- Data Integrations button: `openApiIntegrationsDialog`
- Integration Flows button: `openIntegrationFlowsDialog`
- Clear extension cache button: `clearExtensionCache`
- Reset API cache button: `resetApiRuntimeCacheFromToolbar`
- Sync now button: `syncNowGeneric`
- Contacts button: `openContactsDialog`
- Expand all groups button: `expandAllGroups`
- Collapse all groups button: `collapseAllGroups`
- Equalize column widths button: `equalizeGroupColumnWidths`
- Hidden-items toggle: `toggleShowHiddenItems`
- Export button: `exportAndDownload`
- Import button: `openPasteModal`
- Bookmarklet button: `showBookmarkletHelp`
- Undo button: `undo`
- Redo button: `redo`
- Snapshot actions: `saveSnapshot`, `restoreSnapshot`, `deleteSnapshot`
- Search clear action: `onClearClick`
- Search input: `onSearchTextInput()`, `flushPendingSearchFilterDraft()`
- Backup activity sidebar: `openBackupActivitySidebar`
- Feature Overview button: `openFeatureSidebar`

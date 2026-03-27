# Feature: Snapshots and History

## Purpose
MyBookmarks has two recovery layers:
- short-term undo/redo history
- named snapshots for explicit restore points

## Toolbar controls
![Screenshot: Undo, redo, and snapshots in the toolbar](screenshots/feature-snapshots-and-history.png)

- `Undo`
- `Redo`
- `Snapshots` dropdown with save, restore, and delete actions

## Manual snapshots
- Creating a manual snapshot asks for a name
- The snapshot stores the current savable app data as a restore point
- Existing snapshots are not nested inside new snapshots
- Restore asks for confirmation before applying the stored state
- Delete asks for confirmation before removing a snapshot entry

## Automatic snapshots
Automatic snapshots can be configured in the Options dialog.

Verified trigger types:
- before destructive actions
- on sync conflicts
- after a configured change threshold
- after a configured time interval
- at session end

Verified control options:
- global enable/disable
- cooldown between automatic snapshots
- maximum number of retained automatic snapshots

Automatic snapshots are labeled with:
- their reason
- a timestamp-based name

## Undo/Redo versus snapshots
- Undo/redo is the fast local edit history for recent actions
- Snapshots are named restore points kept in the dropdown list
- Restoring a snapshot pushes the current state into undo history before the snapshot payload is applied

## Backup relationship
- Creating, restoring, and deleting snapshots feeds the backup activity log
- The backup activity log can expose direct restore links to linked snapshots
- Backup reminders and automatic snapshots are configured through the Options dialog

## Important relationships
- Backup log details:
  - [Sidebar: Backup Activity Log](https://github.com/akdk7/mybookmarks/wiki/Sidebar:-Backup-Activity-Log)
- Toolbar placement:
  - [Toolbar Functions](https://github.com/akdk7/mybookmarks/wiki/Toolbar-Functions)
- Options dialog:
  - [Dialog: Options](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Options)

## Technical
- Manual save: `saveSnapshot()`
- Restore: `restoreSnapshot()`
- Delete: `deleteSnapshot()`
- Automatic creation: `createAutomaticSnapshot()`
- Session-end handling: `handleSessionEndAutomaticSnapshot()`

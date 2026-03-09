## Purpose
The Backup Activity Log gives users a quick overview of backup-relevant changes since the last export or snapshot.

## How it is opened
- Via the optional backup urgency indicator next to storage usage in the toolbar/search area

## What the sidebar shows
- A summary hint describing current backup urgency
- Chronological backup-related log entries
- Timestamps for each entry
- Linked snapshot information when available
- Direct restore links for snapshots that still exist

## Typical entry types
- Change registered since the last backup
- Backup created
- Snapshot restored
- Snapshot deleted

## Change detail categories
Detailed change summaries can mention:
- groups added/removed/renamed
- links added/removed/updated/moved
- settings changed

## Why it matters
- Helps decide when a manual export is due
- Makes backup activity visible without opening raw data
- Connects recent changes with recoverable snapshots when available

## Important relationships
- Complements the Export dialog and the Snapshots dropdown
- Visibility and detail level are tied to backup reminder settings

## Technical
- Open/close: `openBackupActivitySidebar()`, `closeBackupActivitySidebar()`
- Data source: `getBackupActivityLogEntries()`
- Container: `.mb-backup-activity-sidebar`

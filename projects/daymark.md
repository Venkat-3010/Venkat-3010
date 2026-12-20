[← Venkatesan’s projects](https://github.com/Venkat-3010#selected-projects)

# Daymark

**One task, several views and a safeguard for stale edits**

Daymark is a local project management app. I built it around the way a project owner switches between planning a week, moving work forward and recording time. The board, calendar and timeline all work from the same task records.

**Tech stack** · React, Vite, Node.js, SQLite, Node test runner

![Daymark board showing a sample website redesign with tasks grouped by status](../assets/daymark.png)

*The board shows the next piece of work, who owns it and how much of its checklist is complete. All project data here is fictional.*

## From a task card to a schedule

A card is useful for deciding what to pick up next. When several deadlines fall in the same week, I want to see which tasks overlap. I added a two-week timeline so I can look at the same project by date without copying the tasks into another planning tool.

![The same sample project on Daymark’s two-week timeline](../assets/daymark-timeline.png)

## What if I leave the board open in another tab?

Imagine opening a task on the board, changing it from the calendar in another tab, then saving the older form. That last save could quietly undo the more recent change.

I added a version number to the workspace. Each edit carries the version that was on screen when the user made it. The server checks it inside a SQLite write transaction.

- **Current version.** The server validates the edit, applies the change and increments the version in the same transaction.
- **Older version.** The server rejects the edit with HTTP 409. The interface reloads the latest data and tells the user that the workspace changed.

## What I verified

All four automated tests passed locally. They cover reopening saved data, the task lifecycle and its related records, invalid or stale edits, and HTTP request validation. The stale-edit test checks that a rejected write leaves the stored state unchanged.

A single workspace version is a deliberate compromise for a local, single-operator app. Even an unrelated change can make an open form stale. For a shared workspace, I’d consider versioning individual tasks so that two people editing different records could both save.

[Back to all projects](https://github.com/Venkat-3010#selected-projects)

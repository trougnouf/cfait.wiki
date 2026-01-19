# Features & Concepts

## Hierarchy (Tags & Locations)
Cfait supports infinite nesting using colons (`:`). Children implicitly inherit from parents in filters.
*   **Tags:** `#gardening:tree_planting:fruits`
*   **Locations:** `@@home:office`

## Aliases
Aliases allow you to create macros that expand into multiple properties.
*   **Definition:** `#tree_planting:=#gardening,@@home`
*   **Usage:** Typing `Germinate seeds #tree_planting` automatically applies `#gardening` and `@@home`.
*   **Retroactive:** Changing an alias definition updates all existing tasks using that alias (may take a moment to process).

## Calendar Integration
Cfait can automatically create **Events** (VEVENT) from  **Tasks** (VTODO). (This behavior is disabled by default.)
*   You can enable **Create calendar events for tasks** in Settings.
*   This creates a linked "Shadow Event" for any task with a date.
*   **Behavior:**
    *   Moving the task moves the event.
    *   Deleting the task deletes the event.
    *   Completing the task can optionally delete the event (configurable). Otherwise the event is moved to the completion time (with the ~estimated time if it has been set or 1-hour by default).

## Offline-First Sync
Cfait uses a local journal and caches.
1.  **Offline:** You can create/edit/delete tasks without internet. Changes are logged to a journal.
2.  **Sync:** When you connect, the journal is replayed to the server.
3.  **Conflict Resolution:** If a task changed on both server and local, Cfait performs a 3-way merge to preserve data. If the conflict cannot be safely resolved, a duplicate task is created.

## Local Calendars
You can create calendars that exist *only* on your device (`local://`), and you can bulk export/migrate tasks from a Local calendar to a Server calendar later.

# Local Planner Design

Date: 2026-05-21

## Goal

Build a personal, local-first desktop planning app for Windows. The first version focuses on a clean monthly calendar and simple daily task planning. It should help the user quickly see which days have tasks, open a day, write tasks in order, complete tasks, postpone tasks to tomorrow, or abandon tasks.

The app is for personal use only. It does not require a server, account system, cloud sync, or internet connection.

## Version 1 Scope

Version 1 includes:

- A desktop app for Windows.
- A monthly calendar as the default screen.
- A lightweight iPhone Calendar-inspired visual style.
- One short task summary shown inside each calendar day cell.
- A day detail view with tasks listed in manual order.
- Task priority: high, medium, low.
- Task status: todo, completed, abandoned.
- Completed tasks stay in their original position and appear faded with strikethrough text.
- Postpone action: move a task to tomorrow.
- Local JSON file storage.
- System tray behavior: clicking the window close button hides the app to the Windows system tray instead of quitting.

Version 1 excludes:

- Weekly planning.
- Daily review or recap.
- Repeating tasks.
- Notes, subtasks, or rich task descriptions beyond the task title.
- Mobile app support.
- Cloud sync.
- Login or multi-user support.

## Product Structure

The app has two main screens.

### Monthly Calendar

The monthly calendar is the default screen when the app opens.

Core behavior:

- Show the current month by default.
- Allow switching to previous and next months.
- Provide a "Today" action to jump back to the current date.
- Each date cell shows the date number.
- If the day has tasks, show at most one task summary in a soft colored label.
- Clicking a date opens that day's detail view.
- The selected or current day is visually emphasized with a circular highlight.

Visual direction:

- Use the iPhone Calendar month view as a reference.
- Use a large month title, such as "五月".
- Keep the grid clean and sparse.
- Use soft event labels instead of dense task lists inside the month grid.
- Adapt spacing for desktop so the interface does not feel cramped.

### Day Detail

The day detail view shows all tasks for a selected date.

Each task displays:

- Completion checkbox.
- Task title.
- Priority: high, medium, or low.
- Controls for postponing or abandoning the task.
- Delete action.
- Ordering controls or drag-and-drop ordering.

Task behavior:

- New tasks are added to the end of the selected day.
- The user controls task order manually.
- Completing a task changes its status to completed.
- Unchecking a completed task returns it to todo.
- Completed tasks remain in their original position.
- Completed tasks are faded and shown with strikethrough text.
- Postponing a task moves it to tomorrow.
- A postponed task appears on tomorrow as a todo task.
- Version 1 does not keep a separate postponed copy on the original day.
- Abandoning a task keeps it on the original day but marks it as abandoned.
- Deleting a task removes it from local storage.

## Task Model

Each task belongs to one date.

Required task fields:

- `id`: stable unique task id.
- `title`: task description written by the user.
- `priority`: `high`, `medium`, or `low`.
- `status`: `todo`, `completed`, or `abandoned`.
- `order`: numeric position within the day.
- `createdAt`: creation timestamp.
- `updatedAt`: last update timestamp.

Optional future fields can be added later without changing the first version:

- `sourceDate`: useful if postponed tasks need history later.
- `lastPostponedAt`: useful if postponement history is added later.
- `completedAt`: useful for future review features.
- `color`: useful if the user later wants custom event colors.

## Local Data Storage

Use a local JSON file managed by the app. The user does not need to open or edit this file directly.

Suggested filename:

```text
planner-data.json
```

Suggested data shape:

```json
{
  "schemaVersion": 1,
  "days": {
    "2026-05-21": {
      "tasks": [
        {
          "id": "task_001",
          "title": "学习 RAG 课程",
          "priority": "high",
          "status": "todo",
          "order": 1,
          "createdAt": "2026-05-21T09:00:00+08:00",
          "updatedAt": "2026-05-21T09:00:00+08:00"
        }
      ]
    }
  }
}
```

Storage rules:

- Read the JSON file when the app starts.
- Create the file if it does not exist.
- Write changes after task edits.
- Use atomic write behavior where practical: write to a temporary file first, then replace the real file.
- If the file is unreadable or corrupted, show a clear error instead of rendering a blank screen.
- Keep the data structure simple so future weekly planning or review features can be added later.

## Calendar Summary Rule

Each calendar date cell shows at most one task summary.

Summary selection:

1. Prefer the first todo task with high priority.
2. If none exists, show the first todo task.
3. If all tasks are completed, either show no summary or show the first completed task in a faded style. Version 1 should prefer no summary to keep the calendar clean.
4. Abandoned tasks do not appear in the month summary.

## Desktop Behavior

The app should behave like a local Windows desktop app.

Window behavior:

- Clicking the window close button hides the app to the Windows system tray.
- Closing the window does not quit the app.
- The app can be reopened from the tray.

Tray behavior:

- Left-click tray icon: show or hide the main window.
- Right-click tray icon menu:
  - Open
  - Today
  - Exit
- "Exit" is the only normal way to fully quit the app.
- Before exit, pending data writes must finish.

## Recommended Technical Approach

Use Tauri + React.

Rationale:

- Tauri can package the app as a Windows desktop application.
- React is suitable for building the calendar and task interactions.
- Tauri can provide local filesystem access for the JSON data file.
- Tauri supports system tray behavior.
- This approach is lighter than Electron for a personal local-first tool.

Suggested modules:

- Calendar UI module: renders month grid and month navigation.
- Day detail module: renders selected day and task list.
- Task state module: handles task creation, editing, completion, postponing, abandoning, deletion, and ordering.
- Storage module: reads and writes the local JSON file.
- Desktop shell module: handles tray behavior and close-window behavior.

## Error Handling

The app should handle:

- Missing data file: create a new empty file.
- Invalid JSON: show a readable error and avoid overwriting the corrupted file automatically.
- Failed write: show a save error and keep the current in-memory state.
- Duplicate or missing task order values: normalize ordering when loading a day.
- Postponing to tomorrow when tomorrow has existing tasks: append the postponed task to the end of tomorrow's list.

## Testing Scope

Version 1 should verify:

- The app opens to the current month.
- Month navigation works.
- Clicking a date opens the correct day detail.
- Adding a task saves it to local storage.
- Restarting the app preserves tasks.
- Completing a task fades it, adds strikethrough text, and keeps it in place.
- Unchecking a completed task restores it to todo.
- Postponing a task moves it to tomorrow and appends it after existing tasks.
- Abandoning a task keeps it on the original day.
- Calendar summary chooses the expected task.
- Close button hides the app to the tray.
- Tray menu "Exit" fully quits the app.
- Corrupted local JSON displays an error instead of causing a blank screen.

## Future Ideas

These are intentionally out of scope for version 1:

- Weekly goals.
- Daily review and migration workflow.
- Repeating tasks.
- Mobile version.
- Cloud sync.
- Search across historical tasks.
- Custom task colors.
- Task statistics.

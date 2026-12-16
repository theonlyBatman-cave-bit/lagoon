# Changelog

All notable changes to this build. Version numbers follow the mod header.

## 1.0.0

First public release, built on Dynamic Island for Windows by Himanshu (MIT).

Added
- Tasks with done state, due times and reminders, persisted between sessions
- Notes, plus folders for notes and tasks
- Smooth drag-to-reorder in both lists
- Task links that open a file or URL
- File tray
- Control of hidden tray icons from inside the island
- Fullscreen auto-hide
- JSON export of all tasks and notes

Fixed
- **Data loss on a failed read.** If the saved list existed but could not be
  parsed, the mod carried on with an empty list and the next save wrote that
  empty list over the real one. Saving is now refused for the session, and the
  unreadable file is left in place.
- **Delete on empty.** An empty list used to delete the store file. It is now
  written as a valid empty payload.
- **Backup rotation.** Unchanged data is no longer rewritten, so repeated
  actions cannot roll a good `.bak` out of existence.

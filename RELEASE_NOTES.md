## Taskbar Widgets Lite (v0.5.38)

Bugfix release for Windows 11 taskbar attachment and logging stability:

- **Only inject into shell `explorer.exe`**: Added `GetShellExplorerPids()` so the loader targets only `explorer.exe` processes owning `Shell_TrayWnd` or `Shell_SecondaryTrayWnd`, skipping secondary File Explorer windows.
- **Resilient taskbar `Grid` lookup**: `TryInsertNextToSystemTray` now walks up the visual tree via `VisualTreeHelper::GetParent` (up to 6 levels) when `element.Parent()` isn't directly a `Grid`, and logs logical/visual parent class names if none is found.
- **Stop infinite delayed-init retries**: Capped `ScheduleDelayedInitialization` at 15 retries so non-shell processes stop looping.
- **Prevent unbounded log growth**: Added a 2 MB size cap in `Wh_Log` (rotates `hook.log` to `hook.log.old`).

`TaskbarWidgetsSetup-x64.exe` supports both fresh installations and in-place upgrades while preserving `Data\config.json`.

# MFC ↔ Qt 6 in one process

**First rule:** this repo already has a bridge. Scouts must locate it and document it in the codebase map. Typical search terms:
- `QApplication`, `QWinWidget`, `QWinHost`, `QMfcApp`, `winId(`
- `QWindow::fromWinId`, `createWindowContainer`
- `SetParent(`, `qtwinmigrate`

All changes follow the existing bridge. The notes below are the usual patterns and traps. Verify each against the repo before relying on it.

## Who owns the event loop
- Usually **MFC owns it** (`CWinApp::Run`). Qt 6 on Windows uses the native Windows event dispatcher, so Windows messages pumped by MFC also drive Qt (timers, queued signals, widget events). A `QApplication` must still exist:
  - Create it **once** in `InitInstance()` (or before the first Qt object), with `argc`/`argv` storage that outlives it (a `static int argc = 0;` or stored members).
  - **Don't** call `QApplication::exec()`.
  - The legacy `QMfcApp` helper (qtwinmigrate) hooks the event loop. It is unmaintained and reported to conflict with newer Qt versions (QTBUG-105719). Don't introduce it. If the repo already uses it, keep the existing usage stable and flag the risk.
- Idle processing: some Qt features (deferred deletes via `deleteLater`, posted events) need event processing. If the repo calls `QCoreApplication::sendPostedEvents()`/`processEvents()` from `CWinApp::OnIdle`, keep that intact.

## Embedding
- **Qt widget inside an MFC window**:
  - `QWinWidget` (qtwinmigrate, unmaintained; Qt 6 support depends on the repo's fork), or
  - create a top-level `QWidget`, then set its native parent: `widget->winId()` + `::SetParent(hwndQt, hwndMfc)` + `Qt::FramelessWindowHint`, resized in the MFC `OnSize`, or
  - `QWindow::fromWinId(hwndMfc)` as a transient parent for Qt dialogs.

  Use whichever the repo uses.
- **MFC/native window inside Qt**: `QWidget::createWindowContainer(QWindow::fromWinId(hwnd))` or `QWinHost`.
- Size, focus and visibility must be forwarded explicitly between the two worlds. Check the existing wrapper.

## Modal dialogs
- A `QDialog::exec()` from MFC code runs a nested Qt loop, which also pumps Windows messages. MFC's `DoModal` from Qt code also pumps messages. Both work, but:
  - Set the correct owner, or the dialog can appear behind the main window or not block it. For Qt dialogs over MFC windows, use a transient parent via `QWindow::fromWinId`, or `EnableWindow(mainHwnd, FALSE/TRUE)` like the repo does.
  - Re-entrancy: code after `exec()`/`DoModal()` may run after the parent changed state. Re-validate pointers.
- Prefer `open()` + signals for new non-blocking Qt dialogs if the surrounding code allows.

## Keyboard and focus
- MFC `PreTranslateMessage` / `IsDialogMessage` / accelerator tables can swallow keys meant for an embedded Qt widget (Tab, Enter, Esc, shortcuts). Check how the existing bridge forwards them before adding new embedded widgets.
- Qt shortcuts (`QShortcut`, `QAction` shortcuts) may not fire if MFC translates the accelerator first.

## Shutdown order
1. Destroy all Qt widgets and objects (owning MFC windows destroy their embedded Qt children first).
2. Destroy the `QApplication` (in `ExitInstance()`, before MFC teardown).
3. Then MFC finishes.

Qt objects alive after `QApplication` is destroyed crash or leak at exit.

## Strings, threads, DPI across the boundary
- Convert `CString` ↔ `QString` exactly at the boundary (see `qt6` skill: Strings).
- The UI thread is shared: the MFC main thread is also the Qt GUI thread. Workers must post to that thread via either mechanism. Don't mix both for the same object.
- DPI: Qt 6 is per-monitor DPI aware. The MFC side's awareness comes from the manifest. Mismatches cause blurry or mis-sized embedded widgets. Don't change the manifest without a plan item.

---
name: Qt 6 patterns and pitfalls
description: How to read, change and extend Qt 6 widget code in the legacy MSVC 32-bit app - QObject ownership, signals/slots, threads, QString conversion, moc/uic with MSBuild and CMake, Qt 6 migration traps. See references/mfc-qt-interop.md for the MFC-Qt bridge.
---

# Qt 6

Reference: `references/mfc-qt-interop.md`. Load it whenever code crosses the MFC↔Qt boundary: hosting Qt widgets in MFC windows or the reverse, the event loop, modal dialogs, shutdown order.

## Ownership
- A `QObject` with a parent is **owned by the parent** and deleted with it. Don't put parented objects into `std::unique_ptr`/`shared_ptr` (double delete).
- Top-level / parentless objects: own them with `std::unique_ptr` (or a parent you control).
- `QPointer<T>` for a non-owning reference that may outlive the object (auto-nulls).
- Delete objects that might be in use by the event loop (e.g. inside their own slot) with `obj->deleteLater()`, not `delete`.
- Layouts reparent widgets automatically. `addWidget` transfers ownership to the layout's widget.

## Signals and slots
- Use the **pointer-to-member** syntax only: `connect(sender, &Sender::sig, receiver, &Receiver::slot);`. No `SIGNAL()/SLOT()` strings in new code; they fail at runtime, not compile time.
- Lambdas **always with a context object**: `connect(src, &Src::changed, this, [this]{ … });`. The connection dies with `this`, which prevents dangling captures.
- Cross-thread connections are queued automatically when the receiver lives in another thread. Argument types must be copyable and known to the meta-type system. If you see "Cannot queue arguments of type X", add `Q_DECLARE_METATYPE(X)` (and `qRegisterMetaType<X>()` once, if needed).
- Don't emit signals from destructors. Avoid long work in slots on the GUI thread.
- New signals/slots/properties need `Q_OBJECT` in the class **and** moc processing (see Build below).

## Threads
- GUI objects (`QWidget` and subclasses) only on the GUI thread.
- **Worker-object pattern**: a `QObject` worker, `moveToThread(&thread)`, work triggered via signals, results returned via signals. Or `QtConcurrent::run` + `QFutureWatcher`.
- Subclassing `QThread::run` is acceptable only for simple loops without a need for slots in the thread.
- To run code on the GUI thread: `QMetaObject::invokeMethod(guiObj, [=]{ … }, Qt::QueuedConnection);`.
- Clean shutdown: `thread.quit(); thread.wait();` before destroying workers.

## Strings
- `QString` is UTF-16, like `wchar_t` on Windows. Conversions:
  - `std::wstring`: `qs.toStdWString()` / `QString::fromStdWString(ws)`
  - `CString` (Unicode): `QString::fromWCharArray(cs.GetString(), cs.GetLength())` / `CString(reinterpret_cast<const wchar_t*>(qs.utf16()), static_cast<int>(qs.size()))`
  - UTF-8 `std::string`: `QString::fromStdString` / `toStdString` (UTF-8 in Qt 6). ANSI code page: `QString::fromLocal8Bit`.
- `QString::size()` returns `qsizetype` (32-bit on x86). Cast deliberately.
- User-visible text goes through `tr()` if the module is translated.

## Qt 6 traps (vs Qt 5)
- `QTextCodec`, `QRegExp`, `QStringRef` are gone (Core5Compat only). Use `QStringDecoder`/`QStringEncoder`, `QRegularExpression`, `QStringView`.
- `Q_FOREACH`/`foreach` are deprecated. Use range-for with `std::as_const(container)` to avoid detaching.
- High-DPI scaling is always on in Qt 6. Don't hard-code pixel sizes. Use layouts and `devicePixelRatio()`.
- `QList` is now `QVector` (contiguous). Prefer `QList` in Qt-facing APIs and std containers internally.
- Qt 6 requires MSVC `/Zc:__cplusplus` and `/permissive-`. These are project-level settings. Don't change them.

## Build integration
- **MSBuild (Qt VS Tools)**:
  - A header with `Q_OBJECT` must be a `<QtMoc Include="…">` item in the `.vcxproj` (and listed in `.filters`).
  - `.ui` files are `<QtUic>` items; `.qrc` files are `<QtRcc>`.
  - Missing moc shows up as **LNK2001/LNK2019 unresolved `metaObject`/`qt_metacall`/`staticMetaObject`** or vtable errors.
  - Look at how existing Qt headers are listed in the same project, and copy that exactly.
- **CMake**: `set(CMAKE_AUTOMOC ON)` (+ `AUTOUIC`, `AUTORCC`), `target_link_libraries(... Qt6::Widgets)`. New `Q_OBJECT` headers must be part of the target sources.
- Generated files (`moc_*.cpp`, `ui_*.h`, `qrc_*.cpp`) are never edited or committed.
- Runtime: the test exe and app need Qt DLLs and the `platforms/` plugin on the path (or deployed with `windeployqt`). For headless tests, set `QT_QPA_PLATFORM=offscreen`.

## Testing Qt code (see `gtest` skill)
- Logic in non-QObject classes where possible. That's plain gtest.
- QObject/widget tests need a `QApplication` (or `QCoreApplication` for non-GUI) created in the test `main` before `RUN_ALL_TESTS()`.
- `QSignalSpy` works fine inside gtest. Assert on `spy.count()` and `spy.takeFirst()`.
- Avoid `QTest::qWait` (timing). Drive the event loop deterministically: `QCoreApplication::processEvents()` until a condition holds, with a bounded iteration count.

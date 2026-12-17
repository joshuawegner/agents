# Seams for legacy C++ (Feathers-style, adapted to MSVC/MFC/Qt)

A **seam** is a place where behavior can change for tests without editing the code under test at that point. Pick the **least invasive** seam that works. Seams are production changes, so a developer implements them as their own WP, before the behavior change.

| # | Technique | When | Sketch |
|---|---|---|---|
| 1 | **Extract pure function / class** | Logic buried in an MFC handler, Qt slot or big method | Move the computation into a UI-free function or class. The handler calls it. Test it directly. |
| 2 | **Parameterize constructor** | Class creates its collaborators internally | Add a constructor taking `IFoo&` / `std::unique_ptr<IFoo>`. The old constructor delegates with the real implementation (callers unchanged). |
| 3 | **Extract interface** | Need to fake a concrete collaborator | `struct IClock { virtual ~IClock() = default; virtual std::chrono::system_clock::time_point Now() const = 0; };`, the real implementation + a GMock mock. |
| 4 | **Parameterize method** | One method uses a global/singleton | Add an overload taking the dependency. The old method forwards with the global. |
| 5 | **Wrap Win32/MFC/Qt API** | Calls to the file system, registry, `MessageBox`, `GetTickCount`, `CFileDialog`, network | Thin interface (`IFileSystem`, `IRegistry`, `IUserPrompt`, `IClock`) with a production implementation that just forwards. |
| 6 | **Subclass and override** | Legacy class with a virtual or protectable method that does I/O | Make that method `protected virtual` (if not part of the ABI). A test subclass overrides it. |
| 7 | **Template seam** | Performance-critical code, header-only | `template<class Clock = SystemClock>` with the default keeping callers unchanged. |
| 8 | **Link seam** | Free functions in a separate `.cpp` that can't be touched | The test project links a fake `.cpp` instead of the real one. Last resort, and document it in the test project. |
| 9 | **Humble object / presenter** | Dialog logic (validation, enabling, formatting) | Dialog → presenter with plain data in/out. The dialog becomes a humble view. Test the presenter. |
| 10 | **Characterization tests** | Refactoring code with unknown behavior | First write tests that pin **current** behavior (even if odd). Then change. Assertions come from running the code, not from assumptions. |

## Rules
- The production behavior and the public call sites stay the same. The default path uses the real dependency.
- No test-only code in production builds: no `#ifdef UNIT_TEST`, no friend test classes, no `#define private public`.
- Interfaces get a virtual destructor, are minimal (only what the code under test needs), and live next to the production code.
- Singletons: add a scoped override mechanism (e.g. `SetInstanceForTesting` returning an RAII restorer) only if the repo already has that pattern. Otherwise use technique 2 or 4.
- MFC dialogs and Qt widgets themselves are tested only at the integration level, through their presenter or with offscreen Qt.

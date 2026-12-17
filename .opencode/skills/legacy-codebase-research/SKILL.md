---
name: Legacy codebase research
description: Efficient, evidence-based exploration of a huge legacy C++ (MSBuild/CMake, MFC/Qt6) codebase - where to start, search recipes, how to trace MFC/Qt wiring, git archaeology, and how to write findings for the architect.
---

# Researching a huge legacy C++ codebase

Goal: give the architect **accurate, cited facts** about one area using as little context as possible.

## 1. Start from the map
- `docs/agents/codebase-map.md` (if present) gives modules, projects, entry points and conventions. Trust it, but verify what you rely on.
- Find which projects own which files: `rg -l "<FileName>.cpp" -g "*.vcxproj"`. Find solution membership: `rg "<Project>" -g "*.sln"`. CMake: `rg "add_library|add_executable" -g "CMakeLists.txt"`.

## 2. Search recipes (ripgrep)
```
rg -n "class\s+CMyThing\b" -g "*.h"                     # definition
rg -n "CMyThing::" -g "*.cpp"                            # member implementations
rg -n "\bDoThing\s*\(" -g "*.{cpp,h}"                    # call sites
rg -n "ID_FILE_EXPORT" -g "*.{cpp,h,rc}"                 # command id → handler + menu/resource
rg -n "ON_COMMAND\(ID_FILE_EXPORT" -g "*.cpp"            # MFC handler mapping
rg -n "connect\(.*&\w+::exportRequested" -g "*.cpp"      # Qt wiring for a signal
rg -n "Q_OBJECT" -g "*.h" -l                             # all QObject classes
rg -n "AfxBeginThread|std::(j)?thread|QThread|CreateThread|_beginthreadex" -g "*.cpp"   # threads
rg -n "#pragma pack|Serialize\(CArchive" -g "*.{h,cpp}"   # persisted layouts
rg -n "TEST(_F|_P)?\(\s*\w*MyThing" -g "*.cpp"           # existing tests
```
- Limit scope with `-g` globs and directories. Use `-l` first to count files, then read selectively.
- Skip generated and vendored code: `-g "!moc_*" -g "!ui_*" -g "!qrc_*" -g "!<third_party dir>/**"`.
- Read only the function or class you need (by line range), not whole 5,000-line files.

## 3. Trace the wiring
- **MFC command**: menu/toolbar resource (`.rc`) → ID in `resource.h` → `ON_COMMAND`/`ON_UPDATE_COMMAND_UI` in a message map → handler → logic. Remember command routing: view → doc → frame → app.
- **MFC window messages**: `ON_WM_*`, `ON_MESSAGE(WM_APP+…)` and who `PostMessage`s that id.
- **Qt**: widget/action → `connect(...)` (often in the constructor or `setupUi`) → slot → logic. `.ui` files show object names. `rg "objectName"`.
- **Cross-boundary**: where MFC creates Qt widgets or vice versa (see `qt6/references/mfc-qt-interop.md`).
- **Data flow**: where the data comes from (document, model, file, registry), who mutates it, who observes it.

## 4. Git archaeology
```
git log --oneline -n 30 -- <path>                 # recent change activity
git log -S "<identifier>" --oneline               # when a symbol appeared/disappeared
git log --follow --oneline -- <file>              # across renames
git blame -L <start>,<end> <file>                 # who/why for a specific block
git show <sha> --stat                             # what changed together (hidden coupling)
```
Frequent "fix" commits in an area mean fragility. Record that as a risk.

## 5. What to record (see `handoff-protocol` → research template)
- Facts with `path:line`. Short signatures, not code dumps. Paste a code excerpt only when the exact text matters (≤15 lines).
- Distinguish **verified**, **inferred** and **unknown**.
- Always note: owning project, threading, ownership/lifetime, error convention, string type, 32-bit-sensitive spots, existing tests.
- Be concise. The architect reads several research notes, and 80–250 lines each is the target.

## 6. Mapping mode (/map-codebase)
Produce or refresh `docs/agents/codebase-map.md` sections for your assigned slice:
- **Module table**: path, `.vcxproj`/CMake target, type (exe/dll/lib), purpose (1 line), UI tech (MFC/Qt/none), depends on
- **Entry points**: `CWinApp` subclass, main frame, Qt main windows/dialog hubs, DLL exports
- **Cross-cutting conventions**: logging, error handling, strings, threading, settings storage, PCH name, naming style, MFC↔Qt bridge
- **Tests**: projects, how to run them, what they cover, test `main` variants
- **Fragile areas / hotspots** (git evidence)
- **Glossary** of domain terms found in code

Keep the whole map under about 400 lines. It is loaded into every agent's context.

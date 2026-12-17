---
name: MSVC / MSBuild / CMake build for Win32
description: How agents build and diagnose the 32-bit MSVC solution (MSBuild) and its CMake dependencies on Windows - environment, exact commands, logging to files, reading C/LNK errors, warning policy, line-level formatting.
---

# Building (Win32 / x86)

Exact paths and project names are in **AGENTS.md → Build**. This skill explains how to use them.

## Environment
- Preferred: the human starts opencode from a **Developer PowerShell / Developer Command Prompt for VS 2026 with x86 target** (`Launch-VsDevShell.ps1 -Arch x86 -HostArch amd64`, or `VsDevCmd.bat -arch=x86 -host_arch=amd64`). Every shell command then inherits `msbuild`, `cl`, `cmake` and `ninja` on PATH.
- Check: `where msbuild` / `Get-Command msbuild`. If it's missing, **don't** guess install paths in many commands. Report it, or use one combined command:
  ```
  cmd /c "call \"%ProgramFiles%\Microsoft Visual Studio\18\<Edition>\Common7\Tools\VsDevCmd.bat\" -arch=x86 -host_arch=amd64 && msbuild …"
  ```
  Find the install with `"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe" -latest -property installationPath`.
- MSBuild finds the toolset on its own for `.vcxproj` builds. The x86 environment matters for CMake + Ninja and for `cl`-based tools.

## MSBuild (main solution)
Always pass **`/p:Platform=Win32`**. Never `x64`, and never omit the platform (the default may be wrong).

```powershell
# whole solution
msbuild <App.sln> /p:Configuration=Debug /p:Platform=Win32 /m /nologo /v:minimal `
  "/flp:logfile=.agents-work\<task>\logs\build-<name>.log;verbosity=normal"

# one project, built THROUGH the solution so $(SolutionDir) and references resolve:
msbuild <App.sln> /t:<ProjectName> /p:Configuration=Debug /p:Platform=Win32 /m /nologo /v:minimal `
  "/flp:logfile=.agents-work\<task>\logs\build-<name>.log;verbosity=normal"
#   - project in a solution folder:  /t:"Folder\ProjectName"
#   - dots in names become underscores:  My.Lib -> /t:My_Lib
#   - rebuild just it:  /t:<ProjectName>:Rebuild
```
- In **cmd.exe** the `/flp:` argument needs no backtick line continuation. Keep it on one line and quote the `/flp:` argument because of the `;`.
- Building a `.vcxproj` directly loses solution-level properties (`$(SolutionDir)`) and can fail for reasons unrelated to your change. Prefer the `/t:` form.
- `/m` builds projects in parallel. **Never start two MSBuild runs on the same solution at once** (the orchestrator serializes developers). Intermediate files and PDBs (`vc*.pdb`, C1041 / LNK1201 errors) clash.

## CMake dependencies
```powershell
cmake -S <dep-src> -B build\<dep> -A Win32 -DCMAKE_MSVC_RUNTIME_LIBRARY=<match the app, e.g. MultiThreaded$<$<CONFIG:Debug>:Debug>DLL>
cmake --build build\<dep> --config Debug -- /m /v:minimal
ctest --test-dir build\<dep> -C Debug --output-on-failure
```
- Match the main app: **Win32**, same runtime library (`/MD[d]` with Qt 6 and shared MFC), same configuration.
- Don't re-configure existing dependency build dirs with different options unless the plan says so. Use the commands in AGENTS.md.
- With Ninja (`-G Ninja`, which also yields `compile_commands.json`), the shell must be the x86 developer environment.

## Reading results
Search the log, don't read it whole:
```
rg -n " error |error C|error LNK|fatal error" <log>
rg -n "warning C\d+|warning LNK" <log>
```
Typical errors:
| Code | Usual cause here |
|---|---|
| C1083 | include path / missing file. Was the file added to the project? Is the PCH include first? |
| C1010 | unexpected end of file looking for the PCH: the `.cpp` lacks `#include "stdafx.h"`/`pch.h` as its first line |
| C2039 / C2065 | missing include or a name from a newer standard/toolset |
| C2440 / C2664 | conversions, often `CString`/`QString`/`wchar_t*`, or `const` |
| C4996 | deprecated CRT/Win32 API. Use the safe alternative, don't suppress |
| C4244 / C4267 | narrowing, e.g. `size_t`→`int` (`qsizetype`/`GetLength`). Make it explicit and checked |
| LNK2019 / LNK2001 | missing `.cpp` in the project, missing lib, **missing moc** for `Q_OBJECT`, calling-convention mismatch (x86!), missing `dllexport` |
| LNK2005 / LNK4098 | duplicate symbols / CRT mismatch (`/MD` vs `/MT`, Debug vs Release) |
| C1041 / LNK1201 | concurrent builds fighting over a PDB. Rerun alone |

## Warning policy
- Zero **new** warnings. Incremental builds recompile only the changed translation units (and headers' dependents), so warnings in an incremental log normally come from your change. To compare, filter for your files: `rg "warning C" <log> | rg "<file1>|<file2>"`.
- Pre-existing warnings in files you touched: leave them, list them in your report.
- Never disable warnings in project settings. Use local `#pragma warning(push/disable/pop)` only around third-party includes, with a reason.

## Formatting (changed lines only)
- `git clang-format --style=file <changed files>` (needs `clang-format` + `git-clang-format`; VS ships clang-format under `VC\Tools\Llvm\bin`). Use the repo's `.clang-format`. If none exists, skip formatting and match the surrounding style by hand.
- **Never** run `clang-format -i` on whole legacy files.

## clang-tidy (reviewer, optional)
- Needs `compile_commands.json` (see README → LSP / compile database). Run `clang-tidy -p <dir-with-db> <changed.cpp>` and report only findings on changed lines.

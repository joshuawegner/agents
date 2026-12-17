---
name: Modern C++ for legacy MSVC x86
description: Coding standard for new and changed C++ in the legacy 32-bit MSVC codebase - modern C++ (Core Guidelines, C++23 on MSVC) applied with local consistency. Includes references for 32-bit pitfalls and MSVC C++23 feature availability.
---

# Modern C++ (local consistency)

**Principle:** new code is modern C++, and it reads like it belongs in the file it lives in. Follow the surrounding conventions for naming, string types, error handling, comment style and file layout. Modernize only the lines you are changing anyway. Never refactor unrelated code in passing.

References (load when relevant):
- `references/32bit-pitfalls.md`: **mandatory** when touching casts, sizes, handles, Win32 APIs, serialization or threading
- `references/msvc-cpp23.md`: which C++23/26 features to use on MSVC, and how to check

## Ownership and resources
- RAII for everything: memory, handles, locks, GDI objects, COM. Use `std::unique_ptr` by default and `std::shared_ptr` only for genuinely shared ownership. Create with `std::make_unique`/`make_shared`.
- No new owning raw pointers. No new `new`/`delete` outside RAII wrappers.
  - **Exceptions:** Qt objects with a QObject parent (the parent owns them; see `qt6` skill), and MFC objects that `delete this` in `PostNcDestroy` (see `mfc` skill).
- Win32 handles: wrap in a small RAII type, e.g. `std::unique_ptr<std::remove_pointer_t<HANDLE>, decltype(&::CloseHandle)>` or `wil::unique_handle` if WIL is already used. Never let a handle escape without an owner.
- Raw pointer or reference parameters mean **non-owning**. Prefer references when null isn't valid.
- Rule of zero. If you must write a destructor, handle copy/move explicitly (rule of five), or `= delete` them.

## Interfaces
- Read-only strings: `std::wstring_view` / `std::string_view` (don't store views beyond the call). Buffers: `std::span<T>` / `std::span<const T>`.
- Return values, don't use out-parameters, in new code. When the module's convention is `BOOL Foo(..., T& out)`, follow it in that module.
- `[[nodiscard]]` on functions whose result must be checked (error codes, factories, `expected`).
- Errors in **new, self-contained** code: `std::expected<T, E>` or `std::optional<T>`. Inside existing modules, use the module's convention (HRESULT, BOOL + GetLastError, exceptions, `CException*`). Don't mix styles within one module. Convert at the boundary.
- `enum class` for new enums. Specify the underlying type if it is persisted or crosses an ABI.
- `const` everything that can be. `constexpr` for compile-time constants (no new `#define` constants). Use `inline constexpr` in headers.
- `override` on every override (add `override` when you touch a virtual). `final` where intended. Virtual destructor or protected non-virtual destructor for base classes.
- `explicit` single-argument constructors. `= default` / `= delete` instead of empty bodies and private undefined members.
- Avoid output via globals and singletons in new code. Inject dependencies (this enables tests, see `gtest` skill).

## Expressions and statements
- `auto` when the type is obvious or verbose (iterators, `make_unique`). Spell the type when it documents intent (sizes, handles, Win32 types).
- Range-`for`. `<algorithm>`/`<ranges>` when clearer than a loop. Don't write a pipeline nobody can debug.
- Structured bindings, `if`/`switch` with initializer, `std::exchange`, `std::clamp`, `std::to_underlying`.
- Casts: `static_cast` / `reinterpret_cast` (with a comment) / `std::bit_cast`. **No C-style casts in new code.** `gsl::narrow`-style checked narrowing where data could overflow (write a tiny helper if GSL isn't present).
- Formatting text: `std::format` in new code (type-safe). Don't introduce new `sprintf`/`CString::Format` calls unless the surrounding code consistently uses them; then match specifiers exactly. `std::print` writes to stdout. That's useless in a GUI app, so use the project's logger / `TRACE` / `OutputDebugStringW`.
- Integer types: `<cstdint>` fixed-width types for data with a defined size. `std::size_t` for sizes and indices of std containers. Win32 types (`DWORD`, `UINT_PTR`, `LPARAM`) at Win32 boundaries.

## Concurrency
- `std::jthread` + `std::stop_token` for new worker threads not tied to MFC/Qt. Use `std::mutex` + `std::scoped_lock`, `std::atomic`, `std::latch`/`std::barrier`.
- UI objects are thread-affine. Use the MFC (`PostMessage` to an `HWND`) or Qt (queued signal / `QMetaObject::invokeMethod`) mechanisms to get back to the UI thread.
- No detached threads. No `volatile` for synchronization.

## Exceptions
- Never let C++ exceptions cross: Win32 callbacks, `WndProc`/MFC message handlers, Qt slots invoked by the event loop, COM methods, DLL C exports, thread entry functions. Catch at those boundaries and translate.
- MFC throws `CException*`: `catch (CException* e) { …; e->Delete(); }`.
- Mark move constructors, destructors and swap `noexcept`.

## Headers and includes
- The precompiled header (`stdafx.h`/`pch.h`) stays the first include in `.cpp` files. **Never sort or reorder includes in existing files.** Add new includes next to related ones.
- Include what you use. Forward-declare in headers when it avoids heavy includes (MFC/Qt headers are expensive).
- `#pragma once` for new headers if that is the repo convention. Otherwise use include guards like the neighbors.
- No `using namespace` at namespace scope in headers.
- **No C++20 modules** (`import std;`) in this legacy MSBuild solution.

## MSVC specifics
- Respect the project's existing compiler flags. Typical good flags are `/permissive-`, `/W4`, `/Zc:__cplusplus` (required by Qt 6), `/EHsc`, `/utf-8`. **Never add or change flags** unless the plan says so. In particular, `/utf-8` changes the meaning of narrow literals in an MBCS project.
- Zero new warnings. Suppress a warning only locally (`#pragma warning(push/disable/pop)` around third-party includes) with a comment, never project-wide.
- Unicode: check whether the project defines `UNICODE`/`_UNICODE` (expected) or `_MBCS`. Use `W` APIs explicitly in new code if the project is mixed.
- SAL annotations (`_In_`, `_Out_`) are fine where the surrounding code uses them.

## Comments and naming
- Name things like the surrounding code: Hungarian/`m_` prefixes in MFC classes, camelCase in Qt classes, whatever the module uses. Don't introduce a third style.
- Comment *why*, not *what*. No commented-out code. No change-log comments (git has history).

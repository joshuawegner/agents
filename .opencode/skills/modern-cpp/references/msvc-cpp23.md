# C++23 / C++26 on MSVC (VS 2026 toolset)

State as of late 2026:
- MSVC Build Tools **14.52** (VS 2026 18.12) ships `/std:c++23`, and the MSVC STL is C++23 feature-complete.
- `/std:c++latest` adds in-progress C++26 features.
- The project builds with `/std:c++latest`, but **library features differ by installed toolset**. Before relying on anything newer than C++20, verify it:
  1. Check the feature-test macro in code: `#if defined(__cpp_lib_expected) && __cpp_lib_expected >= 202211L`
  2. Or check the toolset version: `_MSC_VER` (19.5x for the VS 2026 toolsets), `_MSVC_LANG`
  3. Or just build. A failing build means "not available": fall back, don't add flags.

## Safe to use (C++20/23, long supported in MSVC)
| Feature | Header / form | Use for |
|---|---|---|
| `std::span`, `std::string_view` | `<span>`, `<string_view>` | non-owning parameters |
| `std::format` | `<format>` | type-safe formatting (wide: `std::format(L"…", …)`) |
| `std::expected` | `<expected>` | error returns in new code |
| `std::optional`, `std::variant` | | |
| ranges + views, `std::ranges::to` | `<ranges>` | readable transforms (keep pipelines short) |
| `std::jthread`, `std::stop_token`, `std::latch`, `std::barrier` | `<thread>` … | |
| `std::to_underlying`, `std::unreachable`, `std::byteswap` | `<utility>`, `<bit>` | |
| `std::bit_cast` | `<bit>` | instead of type punning via unions/reinterpret_cast |
| `std::print`/`println` | `<print>` | console tools/tests only, not GUI code |
| `std::flat_map`, `std::mdspan` | | check the macro first |
| concepts, `requires` | | constrain new templates |
| designated initializers, `consteval`, `constinit`, three-way `<=>` | | |
| deducing `this`, `if consteval`, `auto(x)`, multidimensional `operator[]` | language C++23 | available in recent toolsets; verify with a build |

## Avoid in this codebase
- **Modules** (`import std;`, named modules): poor fit with PCH, MFC and Qt moc in a legacy MSBuild solution.
- Coroutines in UI code, unless the repo already has a coroutine infrastructure.
- `std::print` / `std::cout` in the GUI app.
- C++26 features (reflection, contracts, `std::execution`) unless the plan explicitly allows them and they compile with the pinned toolset.

## MFC/Qt interplay
- `std::format` has no formatters for `CString` or `QString`. Convert first (`std::wstring_view{cs.GetString(), static_cast<size_t>(cs.GetLength())}`, `qs.toStdWString()`), or write a `std::formatter` specialization once in a shared header if the module needs it often.
- `std::wstring` ↔ Win32 W APIs is direct (`.c_str()`, `.data()` + size).

# 32-bit (Win32 / x86) pitfalls

The application is built **only** for Win32. Code must be correct on x86 and must not *add* new x64 blockers. Code that would silently break in a future x64 port is a review finding too.

## Sizes
| Type | x86 | Note |
|---|---|---|
| pointer, `size_t`, `ptrdiff_t`, `intptr_t`, `UINT_PTR`, `LONG_PTR`, `WPARAM`, `LPARAM`, `LRESULT`, `qsizetype` | 32 bit | `qsizetype` is Qt 6's size type |
| `int`, `long`, `DWORD`, `UINT` | 32 bit | `long` is 32-bit on Windows **x64 as well** |
| `long long`, `__int64`, `std::int64_t`, `ULONGLONG` | 64 bit | |
| `time_t` | 64 bit by default | 32-bit only if `_USE_32BIT_TIME_T` is defined; check, never define it |
| `wchar_t` | 16 bit (UTF-16) | same as `char16_t` / `QChar` storage |

## Pointer ↔ integer
- Never store a pointer in `int`, `long`, `DWORD` or `UINT`. Use `UINT_PTR`/`INT_PTR`/`std::uintptr_t`.
- Window data: `GetWindowLongPtr`/`SetWindowLongPtr` with `GWLP_USERDATA`, `GWLP_WNDPROC`. **Never** the non-`Ptr` versions in new code.
- `SetTimer` IDs, `LPARAM`/`WPARAM` payloads, `ItemData` (`SetItemData` takes `DWORD_PTR`), thread params: pointer-sized types only.
- Handles (`HWND`, `HANDLE`) are pointer-sized. Don't put them in `DWORD` fields or 32-bit serialized structs.

## Size limits and overflow
- `size_t` max is ~4 GB. Use `std::uint64_t` for file sizes, offsets and byte counts that can exceed it (`std::filesystem::file_size` returns `std::uintmax_t`; `LARGE_INTEGER`/`GetFileSizeEx`).
- Multiplications for allocation sizes (`count * sizeof(T)`) can overflow 32 bits. Check them.
- Signed `int` arithmetic on pointers or sizes above 2 GB breaks with `/LARGEADDRESSAWARE`. Never compare pointers as signed integers.
- `GetTickCount()` wraps after 49.7 days. Use `GetTickCount64()` or `std::chrono::steady_clock`.

## Address space
- A 32-bit process has 2 GB of user address space (4 GB on 64-bit Windows if the exe is LARGEADDRESSAWARE). Fragmentation hits earlier.
- Avoid loading whole large files or images into memory. Stream them, use memory-mapped views of limited size, and release buffers early (`shrink_to_fit`/swap idiom).
- Large `std::vector` growth doubles capacity transiently. Use `reserve` when the final size is known.

## Atomicity and alignment
- Plain 64-bit reads and writes are **not atomic** on x86 (they tear). Use `std::atomic<std::int64_t>` (lock-free on MSVC x86) or `InterlockedXxx64`.
- The x86 stack is only 4-byte aligned. MSVC honors `alignas` on locals, but SSE intrinsics or `__m128` members in heap objects need aligned allocation (C++17 aligned `new` handles `alignas` types).
- `double`/`int64` struct members default to 8-byte alignment (`/Zp8`), but `#pragma pack` in legacy headers changes that. **Don't touch packing** of structs that are persisted or exchanged.

## Calling conventions (x86 only!)
- x86 has several: `__cdecl` (default), `__stdcall` (`WINAPI`, `CALLBACK`, `APIENTRY`), `__thiscall` (members), `__fastcall`, `__vectorcall`. On x64 they collapse into one, so **mismatches only crash on x86**.
- Callbacks passed to Win32 must be declared `CALLBACK`/`WINAPI` exactly as the API's typedef says.
- **Never C-cast function pointers** to silence a type mismatch: that corrupts the stack on x86. Fix the signature.
- `GetProcAddress` results: cast to the exact `typedef` with the right convention.
- DLL exports: keep the existing convention and `.def` / `__declspec(dllexport)` scheme. Changing it breaks the ABI.

## Serialization and ABI
- Binary file formats, registry blobs, shared memory and network structs were written by 32-bit code. Their layout (sizes, packing, `long`, `time_t`, `wchar_t`) **is the format**. Never change a field type in such a struct. Add explicit fixed-width types (`std::uint32_t`) in new formats, and serialize field by field, not with `memcpy` of structs.
- `CArchive`/`Serialize` (MFC): field order and types are the format. New fields need versioning (`VERSIONABLE_SCHEMA`/schema number).
- Exported classes or functions across DLLs: don't change signatures, member layout or virtual order without updating every consumer.

## printf-style format specifiers
- `size_t`: `%zu` (or `%Iu`). Pointers: `%p`. `int64`: `%lld`/`%I64d`. `DWORD`: `%lu`. Specifiers that "work" on x86 can be wrong on x64. Prefer `std::format`.

## Third-party and Qt
- Qt 6 for 32-bit Windows: Qt provides no official prebuilt x86 MSVC binaries for most Qt 6 releases, so this repo uses a custom or self-built Qt. Never assume a Qt module exists. Check what the project links.
- Mixing CRTs: every module must use the same runtime (`/MD` vs `/MT`, debug vs release). With Qt 6 and shared MFC (`_AFXDLL`) this is normally `/MD[d]`. CMake dependencies must match: `CMAKE_MSVC_RUNTIME_LIBRARY`, `-A Win32`.

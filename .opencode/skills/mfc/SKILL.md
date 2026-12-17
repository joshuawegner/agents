---
name: MFC patterns and pitfalls
description: How to read, change and safely extend MFC code (message maps, dialogs/DDX, CWnd lifetime, threads, CString, CException, DLL module state, resources, DEBUG_NEW) in the legacy 32-bit app.
---

# MFC

## Orientation (for scouts and architects)
- **App entry**: the `CWinApp`/`CWinAppEx`-derived global object → `InitInstance()` (setup, doc templates, main frame) → `Run()` (message loop) → `ExitInstance()`.
- **Doc/View** (if used): `CDocTemplate` binds `CDocument` + `CFrameWnd` + `CView`. Data lives in the document. Views render it and react to `OnUpdate`.
- **Dialogs**: `CDialog`/`CDialogEx` + resource template `IDD_*` in the `.rc` file. Modal: `DoModal()`. Modeless: `Create()` + heap allocation.
- **Message routing**: `BEGIN_MESSAGE_MAP(CMyWnd, CBase)` … `END_MESSAGE_MAP()` in the `.cpp`, `DECLARE_MESSAGE_MAP()` in the class. To find who handles a command: `rg "ID_FILE_SAVE"` across `.cpp`, `.rc` and `resource.h`. Command routing goes view → document → frame → app.
- Common map macros:
  - `ON_COMMAND(id, fn)`: `void fn()`
  - `ON_UPDATE_COMMAND_UI(id, fn)`: `void fn(CCmdUI*)`
  - `ON_BN_CLICKED`, `ON_EN_CHANGE`, `ON_NOTIFY(code, id, fn)`: `void fn(NMHDR*, LRESULT*)`
  - `ON_WM_*` (fixed signatures from afxmsg_.h)
  - `ON_MESSAGE(WM_X, fn)`: `LRESULT fn(WPARAM, LPARAM)`. The signature must match exactly. A mismatch breaks the stack on x86.
  - `ON_REGISTERED_MESSAGE`
- **User messages**: `WM_APP + n`. Check `resource.h`/headers for existing numbers first. Never reuse one.

## Changing MFC code safely
- Keep handlers **thin**. Put logic in plain C++ classes, testable without a window. The handler gathers input (DDX), calls the logic, and shows results.
- **DDX/DDV**: `DoDataExchange` maps controls to members. `UpdateData(TRUE)` reads controls into members, `UpdateData(FALSE)` writes them back. New controls need a `DDX_Control`/`DDX_Text` entry and a resource ID in **both** `resource.h` and the `.rc` dialog template.
- **Resources**:
  - `.rc` files are often **UTF-16LE** or ANSI code page files. Check the encoding before editing. Edit minimally and preserve encoding and line endings. If unsure, report instead of editing.
  - Adding an ID: add the `#define` to `resource.h` and bump `_APS_NEXT_RESOURCE_VALUE`/`_APS_NEXT_CONTROL_VALUE`/`_APS_NEXT_COMMAND_VALUE` accordingly, keeping the values unique.
- **Window lifetime**:
  - Modal dialogs: stack objects.
  - Modeless windows: heap-allocated, and they delete themselves in `PostNcDestroy() { CBase::PostNcDestroy(); delete this; }`. Never also own them with a smart pointer.
  - Child controls as members: destroyed with the parent.
  - `CWnd::FromHandle` returns a **temporary** object that dies at idle time. Never store it. Store the `HWND`.
- **Threads**:
  - `CWnd` objects are **thread-affine** (per-thread handle maps). Never call `CWnd` methods from a worker thread. Pass the `HWND` and `PostMessage(hwnd, WM_APP_X, …)` to the UI thread. Ownership of any heap payload transfers to the receiver: use `unique_ptr::release()` on send and re-wrap on receive.
  - Worker threads that use no MFC objects can be `std::jthread`.
  - Use `AfxBeginThread` only when the thread needs MFC state (UI threads, `CWinThread`).
- **Exceptions**:
  - MFC throws `CException*` (`CMemoryException`, `CFileException`, `CArchiveException`, …). Catch with `catch (CException* e) { …; e->Delete(); }`. Never `delete e`. Never catch by value.
  - Don't let `std::exception` escape a message handler. Wrap risky handler bodies and report via the app's error UI/log.
- **Strings**:
  - `CString` is `CStringW` in Unicode builds. Use `GetString()` for `const wchar_t*`, and `GetLength()`, not `wcslen`.
  - To `std::wstring`: `std::wstring{cs.GetString(), static_cast<size_t>(cs.GetLength())}`.
  - From `std::wstring_view`: `CString{sv.data(), static_cast<int>(sv.size())}`.
  - `CStringA` ↔ `CStringW` conversions use the **ANSI code page** (`CA2W`/`CW2A`), not UTF-8. For UTF-8 use `CA2W(str, CP_UTF8)` explicitly.
  - `CString::Format` isn't type-safe. In new code, prefer building with `std::format` and converting, unless the function is all `Format` already, in which case match the specifiers exactly.
- **Collections**: keep `CArray`/`CList`/`CMap` where they're part of existing interfaces. Use `std::vector`/`std::unordered_map` in new internal code. Don't convert interfaces you aren't asked to change.
- **Drawing/GDI**:
  - Use `CPaintDC` in `OnPaint` and `CClientDC` elsewhere.
  - Always restore the old object: `CPen* old = dc.SelectObject(&pen); … dc.SelectObject(old);`. Or use `CDC::SaveDC`/`RestoreDC`.
  - Leaked GDI objects exhaust the per-process GDI limit (10k).
- **Regular MFC DLLs** (exported functions called from outside): the first line of every exported function is `AFX_MANAGE_STATE(AfxGetStaticModuleState());`. Without it, resource lookup and window creation use the wrong module.
- **Debug memory**: `.cpp` files may contain `#define new DEBUG_NEW` after the includes. Keep it **after all includes** (it breaks placement new and std headers otherwise). Leak dumps at exit come from MFC's debug heap. New leaks show up there in Debug runs.
- **UI updates**: enable/disable commands via `ON_UPDATE_COMMAND_UI`, not by poking menus directly.
- **DPI**: MFC DPI awareness comes from the manifest. New drawing code should scale with `GetDpiForWindow` and avoid hard-coded pixels.

## Testing MFC code (see `gtest` skill)
- Extract the logic and test it without windows. That's preferred.
- If MFC types are needed in tests (e.g. `CString`, `CArchive` on `CMemFile`), the test exe must link MFC with the same settings and call `AfxWinInit` in its `main`.
- Testing actual dialogs is integration-level and fragile. Test through a presenter/model instead.

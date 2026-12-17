---
name: GoogleTest conventions for the legacy C++ app
description: How to design, write, build and run GoogleTest/GoogleMock unit and integration tests in the 32-bit MSVC MFC/Qt6 codebase, including test mains for MFC/Qt, CRT leak checks, and legacy seams (references/legacy-test-seams.md).
---

# GoogleTest / GoogleMock

Follow the **existing** test projects first (naming, fixture style, main, folder layout). This skill fills the gaps.

## Unit vs integration
| | Unit | Integration |
|---|---|---|
| Scope | one class/function, collaborators mocked/faked | several real components, file system (temp dir), MFC/Qt objects, offscreen widgets |
| Speed | ms | may take seconds |
| Forbidden | files, registry, network, real windows, sleeping, wall clock | external network, user profile/real registry hives, fixed paths, sleeps |
| Location/filter | `<FILL_ME in AGENTS.md>` | suite prefix `Integration` (or separate exe, per AGENTS.md) |

## Structure
- Naming: `TEST(ClassNameTest, Method_Scenario_ExpectedResult)`, or the repo's existing scheme (local consistency wins).
- Arrange-Act-Assert, one behavior per test, small fixtures (`class FooTest : public ::testing::Test`). Shared setup in `SetUp()`, not in constructors that throw.
- `EXPECT_*` by default. `ASSERT_*` only when continuing makes no sense (null pointer, size precondition).
- Strings: `EXPECT_EQ(std::wstring{L"x"}, actual)`. For `CString`/`QString`, convert to `std::wstring` in the assertion so failure output is readable. Or add a `PrintTo` overload in a shared test header.
- Floating point: `EXPECT_DOUBLE_EQ` / `EXPECT_NEAR`.
- Tables of cases: `TEST_P` + `INSTANTIATE_TEST_SUITE_P` with a readable name generator.
- Death tests: avoid them in GUI/MFC test exes (they fork/re-run the process on Windows). Use them only for pure logic.
- Expected exceptions: `EXPECT_THROW(stmt, Type)`. For MFC `CException*`, catch manually and `Delete()`.

## GoogleMock
- Mock **interfaces** (pure virtual) in new code: `MOCK_METHOD(ReturnType, Name, (Args...), (const, override));`.
- `NiceMock` for incidental collaborators, `StrictMock` only when the interaction itself is the behavior under test.
- `EXPECT_CALL` before the action. Prefer matchers (`Eq`, `HasSubstr`, `Field`, `ElementsAre`) over custom lambdas.
- Don't mock what you don't own deeply (MFC/Qt classes). Wrap them behind a thin interface instead (see seams).

## Determinism
- No `Sleep`/`std::this_thread::sleep_for`/`QTest::qWait`. Inject a clock interface. Drive Qt event processing in a bounded loop. Synchronize threads with latches and futures.
- Temp files: a unique dir under `std::filesystem::temp_directory_path()`, removed in `TearDown`.
- No order dependence and no shared mutable globals. Reset singletons via the seam the code provides.
- Run new tests several times: `--gtest_repeat=3 --gtest_shuffle`.

## Test `main` variants
Use the existing one. If a new test exe needs one, pick the right variant:

```cpp
// Pure C++ logic: link gtest_main / gmock_main, no custom main needed.

// MFC types used (CString, CArchive, CWnd-free logic in an MFC dll):
int wmain(int argc, wchar_t** argv)
{
    if (!AfxWinInit(::GetModuleHandleW(nullptr), nullptr, ::GetCommandLineW(), 0))
        return 1;
    ::testing::InitGoogleMock(&argc, argv);
    return RUN_ALL_TESTS();
}

// Qt widgets / QObjects:
int main(int argc, char** argv)
{
    if (qEnvironmentVariableIsEmpty("QT_QPA_PLATFORM"))
        qputenv("QT_QPA_PLATFORM", "offscreen");   // headless; needs the offscreen platform plugin deployed
    QApplication app(argc, argv);                   // QCoreApplication if no widgets
    ::testing::InitGoogleMock(&argc, argv);
    return RUN_ALL_TESTS();
}
```

With both MFC and Qt in one test exe, do `AfxWinInit` first, then `QApplication`, mirroring the app's `InitInstance` order.

## Memory-leak checks (Debug, optional listener)
The MSVC debug CRT can diff the heap per test. Use it if the repo does, or if the plan asks for it:
```cpp
#ifdef _DEBUG
#include <crtdbg.h>
class CrtLeakListener : public ::testing::EmptyTestEventListener {
    _CrtMemState before_{};
    void OnTestStart(const ::testing::TestInfo&) override { _CrtMemCheckpoint(&before_); }
    void OnTestEnd(const ::testing::TestInfo& info) override {
        if (info.result()->Failed()) return;                 // don't stack leak noise on real failures
        _CrtMemState after{}, diff{};
        _CrtMemCheckpoint(&after);
        if (_CrtMemDifference(&diff, &before_, &after)) {
            _CrtMemDumpStatistics(&diff);
            ADD_FAILURE() << "Heap grew during test (possible leak)";
        }
    }
};
// in main, after InitGoogleTest:
// ::testing::UnitTest::GetInstance()->listeners().Append(new CrtLeakListener);
#endif
```
False positives: lazy statics and first-use caches (gtest internals, MFC/Qt lazy init, `std::locale`, logging singletons) allocate on first use. Warm them up in a global environment `SetUp`, or exclude affected suites. Never silence a *real* leak.

## Build and run (details in `msvc-build` skill)
- Build the test project in `Debug|Win32`. Log to `.agents-work/<task>/logs/build-tests.log`.
- Run:
  ```
  <TestExe> --gtest_filter=<Suite>.* --gtest_brief=1 --gtest_output=xml:.agents-work/<task>/logs/tests.xml
  ```
  - Exclude integration tests: `--gtest_filter=-Integration*`.
  - List tests: `--gtest_list_tests`.
  - Find failures in the log: `rg "\[  FAILED  \]" <log>`.
- CMake dependency tests: `ctest -C Debug --output-on-failure` from the build dir.

## When code isn't testable
Don't hack around it (no `#define private public`, no test-only `#ifdef` branches in production code). Request a seam: `references/legacy-test-seams.md`.

# S1-12 · Test ViewModel với Coroutines Test, Turbine & Fake Repository

## Vì sao cần
**ViewModel** giữ logic trạng thái của toàn bộ màn hình (`StateFlow`), kết hợp dữ liệu từ nhiều repository (`Room`, `DataStore`). Nếu chỉ test DAO mà không test ViewModel bằng `StateFlow`, lỗi sai ở máy trạng thái, xử lý lỗi bất đồng bộ, hay lọc dữ liệu khi người dùng thao tác liên tiếp chỉ phát hiện được khi chạy tay trên máy thật.

## Khái niệm chính
- **Kiểm soát `Dispatchers.Main` trên JVM:** `viewModelScope` chạy trên `Dispatchers.Main` (vốn là Looper của Android, không có sẵn trong unit test JVM). Cần gọi `Dispatchers.setMain(testDispatcher)` ở `@Before` và `Dispatchers.resetMain()` ở `@After` (hoặc bọc vào JUnit `TestRule`).
- **`UnconfinedTestDispatcher` vs `StandardTestDispatcher`:**
  - `UnconfinedTestDispatcher` thực thi coroutine khởi chạy ngay lập tức (eager), phù hợp với test hành động UI đồng bộ theo tuần tự giống `runTest { ... advanceUntilIdle() }`.
  - `StandardTestDispatcher` xếp hàng mọi coroutine; cần gọi `advanceUntilIdle()` / `runCurrent()` thủ công để kiểm tra từng trạng thái trung gian (như `isLoading = true` trước khi kết quả về).
- **Thu thập `StateFlow` dùng `SharingStarted.WhileSubscribed` với Turbine:** Một `StateFlow` tạo bởi `.stateIn(..., SharingStarted.WhileSubscribed(5_000L), initial)` sẽ **không kích hoạt `combine`/`map`** khi chưa có collector. Khối `viewModel.uiState.test { ... }` của Turbine mở collector thật để kích hoạt upstream flow và kiểm chứng từng item phát ra.
- **Fake Repository thay cho Mock:** Dùng `FakeUserDataRepository`, `FakeWalletRepository`, `FakeCategoryRepository` trong `core:testing` có `MutableStateFlow` bên trong giúp test kiểm tra cả phản ứng **reactive** khi dữ liệu thay đổi (khác với mock chỉ kiểm tra số lần gọi hàm).

## So với cách cũ bạn quen

| Cũ (`InstantTaskExecutorRule` + `LiveData` + Mockito) | Mới (`kotlinx-coroutines-test` + Turbine + Fake Repository) | Khác biệt chính |
| --- | --- | --- |
| `LiveData.observeForever` lấy giá trị cuối cùng | `flow.test { awaitItem() ... }` | Kiểm tra được chuỗi trạng thái theo thứ tự thời gian, không bỏ sót emission lỗi |
| `verify(repo).save(...)` bằng Mockito | Assert trực tiếp trạng thái mới từ `FakeRepository` và `uiState` | Test hành vi thật thay vì chi tiết cài đặt, dễ refactor ViewModel mà không gãy test |
| `Thread.sleep` chờ tác vụ nền | `runTest` + `TestDispatcher` (thời gian ảo) | Test chạy tức thì trên JVM, không flaky theo tốc độ CPU |

## API và cú pháp cần biết
- `Dispatchers.setMain(dispatcher)` / `Dispatchers.resetMain()`: gắn và tháo dispatcher test cho `viewModelScope`.
- `flow.test { ... }`: extension của Turbine (`app.cash.turbine.test`), cung cấp `awaitItem()`, `expectMostRecentItem()`, `cancelAndIgnoreRemainingEvents()`.
- `advanceUntilIdle()`: đẩy mọi coroutine đang chờ trên `TestScheduler` chạy tới khi rỗi.

```kotlin
viewModel.uiState.test {
    assertEquals(ProfileUiState.Loading, awaitItem())
    profileRepo.emitName("An")
    val ready = awaitItem() as ProfileUiState.Ready
    assertEquals("An", ready.name)
    cancelAndIgnoreRemainingEvents()
}
```

## Lỗi hay gặp
- **Đọc `viewModel.uiState.value` khi chưa mở `uiState.test { ... }`:** Với `SharingStarted.WhileSubscribed`, flow nguồn không chạy nên `uiState.value` kẹt mãi ở `Loading`.
- **Quên `cancelAndIgnoreRemainingEvents()` khi dùng `StateFlow`:** Khối `test { ... }` chờ flow kết thúc hoặc kiểm tra hết item chưa tiêu thụ; bỏ sót `awaitItem()` sẽ làm test báo lỗi `Unconsumed events`.
- **Quên `Dispatchers.resetMain()` ở `@After`:** Dispatcher test bị rò sang class test tiếp theo trong cùng tiến trình Gradle.
- **Dùng `Long` hoặc tên hàm quá dài vi phạm Detekt (`LongMethod`, `TooManyFunctions`):** Nên tách helper tạo dữ liệu test (như `addWallet`) nhưng giữ tổng số hàm trong file test dưới ngưỡng `11`.

## Đọc thêm
- [Android Developers · Testing Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines/test)
- [Cash App · Turbine README](https://github.com/cashapp/turbine)
- [Tài liệu test ViewModel mẫu · OnboardingViewModelTest](../../feature/onboarding/src/test/kotlin/hung/lct/chitieu/feature/onboarding/OnboardingViewModelTest.kt)

# S1-06 · Repository và Hilt

## Vì sao cần
ViewModel và các màn hình `feature:*` không nên gọi trực tiếp Room DAO hay biết dữ liệu đến từ SQLite, DataStore hay bộ nhớ. Tầng Repository đóng vai trò nguồn dữ liệu duy nhất (Single Source of Truth), ánh xạ Entity sang Domain model và gom logic tổng hợp (như cộng dồn danh mục con vào cha). Hilt thay Dagger 2 viết component thủ công để nối Database, DAO, `CoroutineDispatcher` và Repository, còn `core:testing` cung cấp Fake Repository giúp test ViewModel nhanh mà không cần database thật.

## Khái niệm chính
- **Interface Repository + `@Binds` trong `core:data`:** Tách interface (`WalletRepository`, `CategoryRepository`, `TransactionRepository`, …) khỏi lớp cài đặt `OfflineFirst*Repository` có `@Inject constructor`. Dùng `@Module` abstract kết hợp `@Binds` để Hilt gắn implementation vào interface mà không sinh thêm code factory dư thừa.
- **Hilt module cho Database, DAO và Dispatcher (`@Provides`, `@Qualifier`):** `ChiTieuDatabase` dùng `@Singleton` trong `SingletonComponent`; các DAO được cung cấp qua `@Provides`. Với `CoroutineDispatcher`, cần tạo `@Qualifier` riêng (vd. `@Dispatcher(IO)` và `@Dispatcher(Default)`) để phân biệt các binding cùng kiểu.
- **Chỉ seed danh mục mặc định đúng một lần:** Dùng `RoomDatabase.Callback.onCreate` kết hợp `Provider<CategorySeeder>` và `@ApplicationScope` (chạy coroutine sau khi DB vừa tạo file lần đầu). Không chạy `seedIfNeeded()` mỗi lần mở app vì sẽ tạo lại những danh mục mặc định mà người dùng đã xóa.
- **Biến đổi luồng dữ liệu ở Repository (`map`, `combine`, `flowOn`):** Ánh xạ `Flow<List<Entity>>` sang model của `core:model` bằng `asExternalModel()`, dùng `combine` ghép cây danh mục với thống kê để cộng dồn tổng danh mục con vào cha, và dùng `withContext(ioDispatcher)` / `flowOn` cho tác vụ nặng.
- **Fake Repository trong `core:testing` thay cho Mock (`NFR-14`):** Mỗi interface có một `Fake*Repository` lưu dữ liệu bằng `MutableStateFlow` trong bộ nhớ và mô phỏng đúng quy tắc nghiệp vụ (tính số dư ví từ giao dịch, soft-delete, phát `Flow` mới khi dữ liệu đổi). Nhờ vậy test ViewModel (`S1-12`) chạy trên JVM, nhanh và bám sát hành vi thật.

## So với cách cũ bạn quen

| Cũ (Dagger 2 / LiveData) | Mới (Hilt / Flow / Fakes) | Khác biệt chính |
| --- | --- | --- |
| Tự khai báo `@Component`, `Component.Builder` và giữ graph trong `Application` | `@HiltAndroidApp`, `@InstallIn(SingletonComponent::class)`, `@HiltViewModel` | Hilt tự sinh component chuẩn theo vòng đời Android |
| Gọi `Executor` / callback rồi đẩy vào `LiveData` | Hàm `suspend` để ghi, `Flow<T>` để quan sát, inject `@Dispatcher` | Tự hủy theo scope, dễ kiểm soát thời gian trong `runTest` |
| Mock DAO/Repo bằng Mockito cho từng test case | Implement interface bằng `Fake*Repository` dùng `MutableStateFlow` | Tái sử dụng xuyên suốt các feature, tránh test gãy khi sửa nội bộ |

## API và cú pháp cần biết
- `@Module` + `@InstallIn(SingletonComponent::class)`: đăng ký nơi Hilt cài các binding sống suốt vòng đời app.
- `@Binds` vs `@Provides`: `@Binds` nối interface với lớp đã có `@Inject constructor`; `@Provides` dùng cho đối tượng tạo qua builder hoặc thư viện ngoài (`Room.databaseBuilder`, DAO, `Dispatchers.IO`).
- `@Qualifier` (`@Retention(AnnotationRetention.BINARY)`): phân biệt các dependency cùng kiểu (ví dụ `CoroutineDispatcher` IO và Default).
- `@HiltAndroidApp`: gắn vào lớp `Application` ở `:app` để kích hoạt DI graph toàn app.

```kotlin
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class AppDispatcher(val type: DispatcherType)

@Module
@InstallIn(SingletonComponent::class)
abstract class FormatterModule {
    @Binds
    abstract fun bindFormatter(impl: DefaultAmountFormatter): AmountFormatter
}
```

## Lỗi hay gặp
- **Quên `@HiltAndroidApp` ở `:app` hoặc thiếu plugin Hilt:** KSP báo lỗi thiếu component hoặc crash lúc khởi động; kiểm tra lại `:app` và `:core:data` đã bật plugin `chitieu.android.hilt` chưa.
- **Hard-code `Dispatchers.IO` bên trong Repository:** làm unit test không thay thế được bằng `TestDispatcher`, dễ gây flaky test.
- **Gọi `database.get()` đồng bộ trong `RoomDatabase.Callback.onCreate`:** gây vòng phụ thuộc/deadlock lúc Room đang khởi tạo; phải inject `Provider<CategorySeeder>` và chạy bất đồng bộ qua `@ApplicationScope`.
- **Fake Repository trả `flowOf(...)` tĩnh:** UI/ViewModel test không nhận được giá trị mới sau thao tác thêm/sửa/xóa; phải dùng `MutableStateFlow` + `update { ... }`.

## Đọc thêm
- [Android Developers · Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
- [Android Developers · Guide to app architecture · Data layer](https://developer.android.com/topic/architecture/data-layer)
- [Android Developers · Testing Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines/test)
- [Đặc tả · Kiến trúc và Tech stack](../dac-ta-android.html)

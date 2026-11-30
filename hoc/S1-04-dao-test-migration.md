# S1-04 · Test DAO và khung migration

## Vì sao cần
Room KSP chỉ kiểm tra cú pháp câu SQL và tên cột lúc biên dịch, không thể phát hiện lỗi logic nghiệp vụ (như công thức cộng trừ số dư ví, lọc `deleted_at IS NULL`, hay `upsertTotalBudget` tạo trùng dòng `NULL`). Viết test trên SQLite thật trong bộ nhớ giúp chứng minh toàn bộ DAO hoạt động đúng, đồng thời dựng sẵn `MigrationTestHelper` gắn với `schemas/` để bảo đảm an toàn cho các lần nâng cấp schema từ v1.1 trở đi.

## Khái niệm chính
- **In-memory Database (`Room.inMemoryDatabaseBuilder`):** Tạo cơ sở dữ liệu SQLite thật nằm hoàn toàn trong RAM, tốc độ chạy tính bằng mili-giây và tự giải phóng khi gọi `db.close()`, giúp các test độc lập tuyệt đối.
- **Chạy DAO test trên JVM bằng Robolectric:** Đặt test ở `src/test` với `RobolectricTestRunner` thay vì `src/androidTest` giúp toàn bộ test DAO và `MigrationTestHelper` chạy thẳng bằng `./gradlew check` và trên CI mà không cần emulator.
- **Kiểm thử `Flow` bằng Turbine:** Thư viện `app.cash.turbine` cung cấp `flow.test { awaitItem() ... cancelAndIgnoreRemainingEvents() }` để xác nhận DAO tự động phát ra giá trị mới ngay khi có thao tác insert/update/delete.
- **Chứng minh khóa ngoại và ràng buộc bằng test:** Chủ động viết test để kiểm chứng database thực sự ném `SQLiteConstraintException` khi xóa danh mục còn giao dịch (`RESTRICT`), tự xóa ngân sách khi xóa danh mục rỗng (`CASCADE`), đặt `wallet_id = NULL` ở từ điển khi xóa ví (`SET_NULL`), và `upsertTotalBudget` gọi nhiều lần chỉ tạo 1 bản ghi.
- **Khung `MigrationTestHelper` (`room-testing`):** Kết nối thư mục `core/database/schemas/` vào test assets để đọc `1.json`, tạo thử DB v1 và kiểm tra tính toàn vẹn schema ngay từ MVP.

## So với cách cũ bạn quen
| Cũ | Mới | Khác biệt chính |
| --- | --- | --- |
| Chạy app kiểm tra bằng mắt + Database Inspector | `inMemoryDatabaseBuilder` + Robolectric | Tự động hóa, chạy trực tiếp trong `./gradlew check` |
| Cần emulator cho `androidTest` | Unit test JVM với Robolectric | Nhanh, chạy được trên mọi máy và CI |
| Quan sát `LiveData` bằng observer thủ công | `Flow.test { ... }` với Turbine | Code test ngắn gọn, rõ ràng theo từng bước phát dữ liệu |

## API và cú pháp cần biết
- `Room.inMemoryDatabaseBuilder(context, Db::class.java).allowMainThreadQueries().build()`: Khởi tạo DB trong RAM.
- `flow.test { val item = awaitItem(); ... }`: Thu và kiểm tra các giá trị phát ra từ `Flow` bằng Turbine.
- `MigrationTestHelper(InstrumentationRegistry.getInstrumentation(), Db::class.java)`: Helper kiểm tra schema và migration từ file JSON.

```kotlin
// Minh họa thiết lập in-memory DB với Robolectric (ví dụ thư viện sách)
@RunWith(RobolectricTestRunner::class)
@Config(sdk = [35])
class BookDaoTest {
    private lateinit var db: LibraryDatabase

    @Before
    fun setup() {
        db = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            LibraryDatabase::class.java,
        ).allowMainThreadQueries().build()
    }

    @After
    fun teardown() { db.close() }
}
```

## Lỗi hay gặp
- **Robolectric báo lỗi chưa hỗ trợ `compileSdk = 37`:** Cần gắn `@Config(sdk = [35])` (hoặc `[34]`) lên các class test dùng Robolectric.
- **Quên cấu hình `schemas/` làm assets và `isIncludeAndroidResources = true`:** `MigrationTestHelper.createDatabase(..., 1)` sẽ báo `FileNotFoundException` vì không tìm thấy `1.json`.
- **Quên `allowMainThreadQueries()` hoặc `db.close()`:** Gây lỗi luồng hoặc rò rỉ tài nguyên SQLite giữa các ca test.
- **Không hủy `Flow` sau khi test xong:** `Flow` từ Room là cold flow nhưng không bao giờ tự kết thúc (mỗi lần bảng đổi lại phát giá trị mới); cần dùng `cancelAndIgnoreRemainingEvents()` (hoặc thoát khỏi block `.test { ... }` sau khi đã nhận đủ `awaitItem()`) để `runTest` kết thúc.

## Đọc thêm
- Kiểm thử và gỡ lỗi Room Database: https://developer.android.com/training/data-storage/room/testing-db
- Thư viện Turbine kiểm thử Kotlin Flow: https://github.com/cashapp/turbine
- Cấu hình Robolectric (`@Config`): https://robolectric.org/configuring/

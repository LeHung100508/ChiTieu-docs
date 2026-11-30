# S1-05 · Danh mục mặc định

## Vì sao cần
Khi người dùng mở app lần đầu, màn Onboarding (FR-34) và bộ phân tích câu (`core:parser`) cần sẵn một bộ danh mục chi và thu để gán giao dịch ngay lập tức. Nếu lưu tên tiếng Việt cố định vào SQLite, tên danh mục sẽ không đổi được khi người dùng chuyển ngôn ngữ sang tiếng Anh (FR-35, NFR-12).

## Khái niệm chính
- **Tách khóa định danh (`seedKey`) và chuỗi hiển thị (`strings.xml`):** Danh mục mặc định lưu `seedKey` (ví dụ `food_dining`), mã icon, mã màu ARGB (`Long`) và `sortOrder`; cột `name` giữ `null`. UI tra `@StringRes` từ `seedKey` để lấy tên theo ngôn ngữ đang chọn của app.
- **Khớp 1-1 với từ điển của `core:parser`:** Bộ 18 `seedKey` chuẩn (13 danh mục chi, 5 danh mục thu) đã được chốt trong [README bộ câu mẫu](../shared/parser/README.md) và `category_keywords.json`. Dùng đúng tập key này giúp kết quả parse của Android và iOS (iS1) ánh xạ trực tiếp sang bản ghi Room.
- **Nạp dữ liệu idempotent (an toàn khi gọi lặp lại):** Cột `seed_key` đã có `UNIQUE` index và `CategoryDao.insertAllIfAbsent` dùng `OnConflictStrategy.IGNORE`. Nhờ đó, việc gọi seed nhiều lần không tạo bản ghi trùng và không ghi đè màu, icon, thứ tự hay trạng thái ẩn mà người dùng đã tùy chỉnh.
- **Đặt file tài nguyên đúng chuẩn đa ngôn ngữ:** Đặc tả chọn tiếng Việt làm ngôn ngữ mặc định, nên đặt tiếng Việt ở `res/values/strings.xml` (fallback cho mọi locale lạ) và tiếng Anh ở `res/values-en/strings.xml`. Dùng tiền tố rõ ràng cho tên resource (ví dụ `category_food_dining`) để tránh đụng tên khi Gradle gộp tài nguyên giữa các module.
- **Tách phần dữ liệu + hàm nạp (Seeder) khỏi `RoomDatabase.Callback` phức tạp:** Đặt danh sách 18 danh mục hạt giống và lớp/hàm seeder nhận `CategoryDao` để dễ viết unit test độc lập với in-memory DB, đồng thời thuận tiện gắn vào `RoomDatabase.Callback` hoặc luồng khởi tạo ở `S1-06`.

## So với cách cũ bạn quen

| Cũ | Mới | Khác biệt chính |
| --- | --- | --- |
| Chạy câu SQL `INSERT` cứng chuỗi tiếng Việt trong `SQLiteOpenHelper.onCreate` | Lưu `seedKey` + `name = null`, tên lấy từ `strings.xml` theo locale | Đổi ngôn ngữ ngay trên app mà không cần cập nhật lại DB |
| Dùng `resources.getIdentifier(seedKey, "string", pkg)` | Ánh xạ `when (seedKey)` sang `R.string.*` có `@StringRes` | An toàn lúc biên dịch, tránh lint `DiscouragedApi` và tránh R8 xóa nhầm chuỗi |
| Dùng `INSERT OR REPLACE` khi nạp lại | `OnConflictStrategy.IGNORE` trên `UNIQUE(seed_key)` | Không đổi `id`, không gãy khóa ngoại `RESTRICT`, giữ nguyên tùy chỉnh của người dùng |

## API và cú pháp cần biết
- `OnConflictStrategy.IGNORE`: Room bỏ qua bản ghi bị trùng khóa duy nhất (`seed_key`) thay vì báo lỗi hay xóa dòng cũ.
- `@StringRes`: annotation đánh dấu tham số hoặc giá trị trả về `Int` là ID tài nguyên chuỗi, giúp Android Lint kiểm tra sai kiểu.
- `RoomDatabase.Callback.onCreate(db)`: callback chạy một lần khi tệp SQLite được tạo lần đầu (nhớ dùng `Provider<CategoryDao>` ở tầng Hilt nếu chạy coroutine sau `onCreate`).
- Robolectric `@Config(qualifiers = "en")` / `"vi"`: kiểm thử đọc `context.getString(...)` cho cả hai ngôn ngữ ngay trên JVM.

```kotlin
@StringRes
fun labelResFor(seedKey: String): Int? = when (seedKey) {
    "wallet_cash" -> R.string.wallet_cash
    else -> null
}
```

## Lỗi hay gặp
- **Điền cả `seedKey` lẫn `name`:** vi phạm ràng buộc `require((!seedKey.isNullOrBlank()) xor (!name.isNullOrBlank()))` trong model `Category` khi map ra domain.
- **Dùng `OnConflictStrategy.REPLACE` để seed:** Room xóa dòng cũ rồi chèn lại, làm đổi `id` và có thể vướng `FOREIGN KEY RESTRICT` khi đã có giao dịch.
- **Đặt tiếng Anh vào `values/` và tiếng Việt vào `values-vi/`:** máy có locale khác hai ngôn ngữ này sẽ rơi về tiếng Anh thay vì tiếng Việt mặc định như đặc tả.
- **Thiếu key ở một trong hai file `strings.xml`:** Lint `MissingTranslation` cảnh báo hoặc app hiện sai ngôn ngữ khi chuyển sang tiếng Anh.

## Đọc thêm
- [Android Developers · Prepopulate your Room database](https://developer.android.com/training/data-storage/room/prepopulate)
- [Android Developers · Support different languages and cultures](https://developer.android.com/training/basics/supporting-devices/languages)
- [Đặc tả · FR-24 và NFR-12](../dac-ta-android.html)
- [README bộ câu mẫu · Mục 3 seedKey](../shared/parser/README.md)

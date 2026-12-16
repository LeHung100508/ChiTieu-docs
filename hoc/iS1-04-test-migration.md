# iS1-04 · Test vòng đời dữ liệu và khung migration SwiftData

## Vì sao cần

`iS1-03` đã kiểm chứng các truy vấn đọc (`DataQueriesTests`), nhưng chưa kiểm tra luồng **ghi/sửa tại chỗ** (ví dụ sửa tên ví không làm đổi `createdAt` và thứ tự ví), luồng **xóa mềm rồi hoàn tác** (`deletedAt`), và việc **đóng rồi mở lại file store thật trên đĩa** qua `SchemaMigrationPlan`. Dựng sẵn `SchemaMigrationPlan` từ `SchemaV1` giúp mọi đường khởi tạo `ModelContainer` dùng chung một khung nâng cấp schema, sẵn sàng cho các bản schema `V2`, `V3` từ `iS2` trở đi mà không phải viết lại cấu hình lưu trữ.

## Khái niệm chính

- **[`SchemaMigrationPlan`](https://developer.apple.com/documentation/swiftdata/schemamigrationplan):** Protocol khai báo lộ trình nâng cấp schema của SwiftData gồm hai thuộc tính static: `schemas: [any VersionedSchema.Type]` (danh sách các phiên bản schema theo thứ tự thời gian) và `stages: [MigrationStage]` (các bước chuyển đổi giữa hai phiên bản liền kề). Ở MVP mới chỉ có `SchemaV1`, nên `schemas` trả về `[SchemaV1.self]` và `stages` trả về `[]`.
- **[`MigrationStage`](https://developer.apple.com/documentation/swiftdata/migrationstage):** Enum mô tả một bước nâng cấp từ schema cũ sang schema mới, gồm hai dạng: `.lightweight(fromVersion:toVersion:)` cho thay đổi cấu trúc đơn giản (thêm thuộc tính optional/có mặc định, xóa thuộc tính) và `.custom(fromVersion:toVersion:willMigrate:didMigrate:)` khi cần chuyển đổi dữ liệu thủ công bằng `ModelContext`.
- **[`ModelContainer(for:migrationPlan:configurations:)`](https://developer.apple.com/documentation/swiftdata/modelcontainer):** Hàm khởi tạo container gắn kèm `SchemaMigrationPlan`. Mọi container của app (store thật trong App Group, store tạm trên đĩa khi test, và store trong bộ nhớ) đều đi qua cùng một hàm nội bộ truyền chung `SchemaV1` và `migrationPlan` để bảo đảm hành vi nhất quán giữa test và app thật.
- **[`ModelConfiguration(url:)`](https://developer.apple.com/documentation/swiftdata/modelconfiguration):** Cấu hình chỉ định đường dẫn file store cụ thể trên đĩa thay vì App Group mặc định, dùng khi kiểm thử mở lại store trên đĩa trong thư mục tạm.
- **Sửa entity tại chỗ (in-place update):** Trong SwiftData, mỗi `@Model` là `class` được `ModelContext` theo dõi định danh. Khi cập nhật bản ghi đang có (ví dụ đổi tên ví), ta sửa trực tiếp thuộc tính trên chính entity đã fetch ra rồi `save()`, không tạo entity mới để tránh ghi đè `createdAt` làm nhảy thứ tự danh sách ví.
- **Thư mục tạm với [`FileManager.temporaryDirectory`](https://developer.apple.com/documentation/foundation/filemanager/temporarydirectory):** Mỗi test mở store trên đĩa nên tạo một thư mục con có tên `UUID` riêng bên trong `temporaryDirectory`, đặt file store trong đó, và dùng `defer` xóa cả thư mục con sau khi test chạy xong (dọn sạch cả các file phụ đi kèm store trên đĩa mà không ảnh hưởng test khác).

## Quyết định thiết kế chốt ở iS1-04

- **Hàm tạo container cho file tạm khi test (Phương án A):** Giữ nguyên `makeSharedContainer(groupIdentifier:)` (dùng App Group ở app thật) và `makeInMemoryContainer()` (test nhanh trong RAM), đồng thời bổ sung `makeContainer(at url: URL)` cho test trên đĩa. Cả ba hàm gọi chung một hàm `private static func makeContainer(configuration:)` truyền cùng `Schema(versionedSchema: SchemaV1.self)` và `migrationPlan: ChiTieuMigrationPlan.self`. Cách này tách biệt rõ production và test nhưng bảo đảm 100% đi qua cùng một đường khởi tạo.

## So với cách cũ bạn quen

| Android / Room (S1-04) | iOS / SwiftData (iS1-04) | Khác biệt chính |
| --- | --- | --- |
| `MigrationTestHelper` + thư mục `schemas/1.json` | `VersionedSchema` + `SchemaMigrationPlan` + mở store tạm bằng `ModelConfiguration(url:)` | SwiftData định nghĩa phiên bản schema bằng code Swift (`VersionedSchema`) thay vì file JSON xuất ra lúc build |
| `Migration(1, 2)` viết câu lệnh `ALTER TABLE` SQL | `MigrationStage.lightweight` / `.custom` | Thay đổi đơn giản do SwiftData tự xử lý; thay đổi phức tạp dùng closure `willMigrate`/`didMigrate` với `ModelContext` |
| `Room.inMemoryDatabaseBuilder` + Robolectric | `PersistenceContainer.makeInMemoryContainer()` (Swift Testing) | Chạy trực tiếp bằng `swift test` trên macOS/iOS mà không cần Robolectric hay emulator |
| `db.close()` để đóng SQLite rồi mở lại | Cho `ModelContext` và `ModelContainer` rời phạm vi (ARC giải phóng) rồi khởi tạo container mới từ đúng `URL` | SwiftData không có hàm `close()` tường minh trên `ModelContainer`; tách hàm/scope để ARC giải phóng rồi mở lại từ cùng file URL *(hành vi đóng kết nối ngay khi hết reference phụ thuộc vòng đời container — dùng helper scope nhỏ để bảo đảm không còn tham chiếu giữ lại)* |

## API và cú pháp cần biết

- `enum AppMigrationPlan: SchemaMigrationPlan`: dùng `static var schemas` và `static var stages` dạng computed property (`{ [AppSchemaV1.self] }`) để tránh lỗi concurrency với biến toàn cục thay đổi được trong Swift 6.
- `ModelConfiguration(schema: schema, url: url, cloudKitDatabase: .none)`: cấu hình lưu trên đĩa tại `url` cố định và tắt CloudKit trong MVP.
- `FileManager.default.createDirectory(at:withIntermediateDirectories:)` và `try? FileManager.default.removeItem(at:)`: tạo và dọn thư mục tạm an toàn trong `defer`.

Ví dụ minh họa (khung migration V1 và mở store tạm cho bài toán sổ ghi chú, khác bài toán của task):

```swift
enum NoteMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] { [NoteSchemaV1.self] }
    static var stages: [MigrationStage] { [] }
}

func makeNoteContainer(at url: URL) throws -> ModelContainer {
    let schema = Schema(versionedSchema: NoteSchemaV1.self)
    let config = ModelConfiguration(schema: schema, url: url, cloudKitDatabase: .none)
    return try ModelContainer(for: schema, migrationPlan: NoteMigrationPlan.self, configurations: [config])
}
```

## Lỗi hay gặp

1. **Khai báo `static var schemas = [...]` dạng stored property trong Swift 6:** Trình biên dịch Swift 6 báo lỗi concurrency vì `static var` có thể bị ghi đồng thời từ nhiều luồng; dùng computed property `static var schemas: [any VersionedSchema.Type] { [SchemaV1.self] }`.
2. **Test trên đĩa dùng chung một đường dẫn cố định:** Swift Testing chạy các test song song; nếu hai test mở cùng một file SQLite sẽ xung đột. Luôn tạo thư mục con mới theo `UUID().uuidString` cho từng test.
3. **Chỉ truyền `migrationPlan:` cho `makeSharedContainer` mà quên `makeInMemoryContainer`:** Khiến test trong bộ nhớ không đi qua `SchemaMigrationPlan`, dễ bỏ sót lỗi cấu hình plan cho tới khi chạy trên thiết bị thật.
4. **Cập nhật ví bằng cách chèn entity mới thay vì sửa entity cũ:** Tạo `createdAt` mới hoặc trùng `id`, làm thay đổi thứ tự danh sách ví.

## Đọc thêm

- `SchemaMigrationPlan`: https://developer.apple.com/documentation/swiftdata/schemamigrationplan
- `MigrationStage`: https://developer.apple.com/documentation/swiftdata/migrationstage
- `ModelConfiguration`: https://developer.apple.com/documentation/swiftdata/modelconfiguration
- `ModelContainer`: https://developer.apple.com/documentation/swiftdata/modelcontainer
- `FileManager.temporaryDirectory`: https://developer.apple.com/documentation/foundation/filemanager/temporarydirectory
- Đối chiếu Android S1-04: `docs/hoc/S1-04-dao-test-migration.md`

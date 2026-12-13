# iS1-02 · SwiftData schema và App Group

## Vì sao cần

`iS1-01` đã có 5 domain model dạng `struct` thuần ở `Core/Model`. Giờ ta cần tầng lưu trữ lâu dài ở `Core/Data` bằng **SwiftData** (tương đương Room ở S1-02 Android) và đặt file database trong **App Group container** ngay từ đầu để sau này Widget (`iS3`) và Share Extension (`iS7`) đọc chung được dữ liệu. Schema cũng phải tuân thủ đầy đủ ràng buộc **CloudKit** ngay từ phiên bản V1 để `iS8` bật đồng bộ iCloud mà không phải đập đi xây lại database.

## Khái niệm chính

- **`@Model` là `final class` (reference type), tách riêng khỏi domain `struct`:** Đặt tên hậu tố `Entity` (`WalletEntity`, `CategoryEntity`, `TransactionEntity`, `BudgetEntity`, `KeywordRuleEntity`) để không trùng tên với `Core/Model`. Trong Swift 6, `@Model` và `ModelContext` **không `Sendable`** và không được truyền ra khỏi actor; mọi dữ liệu ra ngoài tầng `Core/Data` đều chuyển sang domain `struct` qua hàm mapper hai chiều.
- **5 ràng buộc bắt buộc của CloudKit cho SwiftData schema:**
  1. **Không dùng `@Attribute(.unique)`** (CloudKit đồng bộ phân tán nhiều máy, không khóa unique toàn cục được).
  2. **Mọi thuộc tính không optional phải có giá trị mặc định** (ví dụ `var name: String = ""`, `var amount: Int64 = 0`).
  3. **Mọi quan hệ (`@Relationship`) phải là optional**, kể cả quan hệ một-nhiều (`var transactions: [TransactionEntity]?`).
  4. **Khai báo `inverse:` rõ ràng**, nhất là khi có 2 quan hệ trỏ cùng một model (`TransactionEntity` có cả `wallet` và `toWallet` trỏ sang `WalletEntity`) hoặc tự tham chiếu (`CategoryEntity` có `parent` và `children`).
  5. **Không dùng `deleteRule: .deny`** (CloudKit không hỗ trợ quy tắc `Deny` — xem [Creating a Core Data Model for CloudKit](https://developer.apple.com/documentation/coredata/creating-a-core-data-model-for-cloudkit) mà SwiftData dùng bên dưới; chỉ dùng `.nullify`, `.cascade`, `.noAction`). Luật chặn trùng bí danh và chặn xóa danh mục sẽ viết ở Repository (`iS1-07`).
- **`VersionedSchema` (tương đương `exportSchema` ở Room):** Gói toàn bộ 5 `@Model` vào `enum SchemaV1: VersionedSchema` với `versionIdentifier = Schema.Version(1, 0, 0)` để khóa "ảnh chụp" V1 cho migration ở `iS1-04`.
- **Enum, tiền tệ và xóa mềm trong SwiftData:** Lưu enum bằng `rawValue: String` (ổn định khi đổi schema và khớp NFR-16), tiền tệ bằng `Int64` (NFR-06), và thêm cột `deletedAt: Date?` trên `TransactionEntity` cho xóa mềm 5 giây. Dùng `#Index` (iOS 18+) cho các cột hay lọc như `occurredAt`, `deletedAt`, `id`.
- **App Group & `ModelConfiguration`:** Bật capability **App Groups** trong Signing & Capabilities của target `ChiTieu` (dùng được với Personal Team miễn phí, kể cả trên iPhone thật; lưu ý app cài bằng Personal Team hết hạn sau khoảng 7 ngày). Đặt `groupContainer: .identifier(...)` lấy từ **một hằng duy nhất** và `cloudKitDatabase: .none` (tới `iS8` mới bật CloudKit).

## So với cách cũ bạn quen

| Android / Room (S1-02) | iOS / SwiftData (iS1-02) | Khác biệt chính |
| --- | --- | --- |
| `@Entity data class WalletEntity` | `@Model final class WalletEntity` | `@Model` bắt buộc là `class`, có định danh tham chiếu và theo dõi thay đổi |
| `@ForeignKey(..., onDelete = RESTRICT)` | `@Relationship(deleteRule: .nullify, inverse: \...)` | CloudKit cấm `.deny` (tương đương `RESTRICT`); luật chặn xóa đẩy lên Repository |
| `@Index(unique = true)` | `#Index<Model>([\.prop])` (không unique) | CloudKit cấm `@Attribute(.unique)`; vẫn đánh index tìm kiếm được bằng `#Index` |
| `@TypeConverter` cho `List<String>` | Mảng `[String]` lưu trực tiếp (hoặc JSON) | SwiftData lưu trực tiếp thuộc tính `Codable` đơn giản như `[String]` |
| `exportSchema = true` (file JSON) | `enum SchemaV1: VersionedSchema` | Ảnh chụp schema viết trực tiếp bằng Swift thay vì file JSON ngoài |
| `Room.databaseBuilder(...)` | `ModelContainer(for:configurations:)` | `ModelConfiguration` chọn lưu in-memory (test) hoặc App Group (app thật) |

## API và cú pháp cần biết

- `@Model final class ...`: macro biến class thành thực thể SwiftData (`PersistentModel`).
- `#Index<Model>([\.colA], [\.colA, \.colB])`: khai báo index đơn và index ghép trong thân `@Model` (iOS 18+).
- `@Relationship(deleteRule: .nullify, inverse: \Parent.children)`: chỉ rõ luật xóa và quan hệ đảo chiều.
- `VersionedSchema`: yêu cầu `static let versionIdentifier` và `static var models: [any PersistentModel.Type]`.
- `ModelConfiguration(schema:isStoredInMemoryOnly:groupContainer:cloudKitDatabase:)`: cấu hình nơi lưu store.

Ví dụ minh họa (bài toán tác giả – sách, khác bài toán của task):

```swift
enum LibrarySchemaV1: VersionedSchema {
    static let versionIdentifier = Schema.Version(1, 0, 0)
    static var models: [any PersistentModel.Type] { [AuthorRecord.self, BookRecord.self] }

    @Model final class AuthorRecord {
        var id: UUID = UUID()
        var name: String = ""
        @Relationship(deleteRule: .nullify, inverse: \BookRecord.author)
        var books: [BookRecord]?
        init(id: UUID = UUID(), name: String) { (self.id, self.name) = (id, name) }
    }
}
```

## Lỗi hay gặp

1. **Dùng `static var` thay vì `static let` / computed `static var` trong `VersionedSchema`:** Swift 6 strict concurrency báo lỗi dữ liệu tĩnh có thể bị sửa đồng thời (`nonisolated global shared mutable state`).
2. **Đặt `@Relationship(inverse:)` ở cả hai phía hoặc quên `inverse:` khi có 2 quan hệ tới cùng model:** Chỉ đặt `inverse:` ở **một** phía; với `TransactionEntity.wallet` và `TransactionEntity.toWallet` bắt buộc có 2 mảng đảo chiều riêng trên `WalletEntity`.
3. **Khai báo mảng quan hệ non-optional `var items: [Item] = []`:** Không đạt chuẩn CloudKit — phải là `var items: [Item]?` (khi đọc dùng `items ?? []`).
4. **Quên đặt `cloudKitDatabase: .none` trong `ModelConfiguration`:** Mặc định là `.automatic`, dễ gây lỗi không mong muốn nếu project có entitlement iCloud về sau mà chưa cấu hình xong.
5. **Dùng `ModelContainer` App Group trong unit test `swift test`:** Chạy `swift test` trên macOS không có App Group entitlement nên sẽ fail — test phải truyền `isStoredInMemoryOnly: true` và `groupContainer: .none`.

## Đọc thêm

- [Apple Developer – Syncing model data across a person's devices (CloudKit + SwiftData)](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices)
- [Apple Developer – Creating a Core Data Model for CloudKit (quy tắc Deny)](https://developer.apple.com/documentation/coredata/creating-a-core-data-model-for-cloudkit)
- [Apple Developer – Schema.Relationship.DeleteRule](https://developer.apple.com/documentation/swiftdata/schema/relationship/deleterule-swift.enum)
- [Apple Developer – VersionedSchema](https://developer.apple.com/documentation/swiftdata/versionedschema)
- [Apple Developer – ModelConfiguration](https://developer.apple.com/documentation/swiftdata/modelconfiguration)
- [Apple Developer – Index macro (`#Index`)](https://developer.apple.com/documentation/swiftdata/index(_:))

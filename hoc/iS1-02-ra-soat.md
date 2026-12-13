## Rà soát iS1-02 · SwiftData schema

Ngày rà soát: 2026-12-13  
Lệnh đã chạy:
- `swift format lint --recursive --strict ChiTieu Core Features` → Đạt (0 lỗi)
- `swiftlint lint --strict` → Đạt (0 violations, 0 serious in 71 files)
- `swift test --package-path Core --enable-code-coverage` → Đạt (`DataTests`: 10 test / 1 suite xanh; `ModelTests`: 29 test / 8 suite; `DesignSystemTests`: 4; `CoreTestingTests`: 1; `ParserTests` + XCTest benchmark xanh; báo cáo codecov `--show-codecov-path`: 181/196 dòng = 92,35%)
- `swift test --package-path Features` → Đạt (6/6 test target xanh)
- `xcodebuild -project ChiTieu.xcodeproj -scheme ChiTieu -destination "generic/platform=iOS Simulator" build` → **BUILD SUCCEEDED**
- Kiểm tra ràng buộc CloudKit & bảo mật (`Core/Sources/Data/`, `ChiTieu/ChiTieu.entitlements`, `project.xcproj`) → Không có `@Attribute(.unique)`, không có `.deny`, không có force unwrap, không có bí mật nhạy cảm
- Chạy thực tế trên Simulator và iPhone thật (Personal Team + App Group `group.hung.lct.chitieu`) → Người dùng xác nhận mở được app và `ModelContainer` thành công

### Bắt buộc sửa (0)
*(Không có.)*

### Nên sửa (0)
*(Không có.)*

### Gợi ý thêm để học (2)
1. `Core/Sources/Data/SchemaV1.swift:78-81` – `CategoryEntity.init` hiện chưa có giá trị mặc định cho các tham số `id`, `name`, `typeRawValue`, `isHidden`, `sortOrder` như 4 entity còn lại. Có thể bổ sung cho nhất quán khi làm `iS1-03` hoặc `iS1-06`.
2. `ChiTieu/ChiTieuApp.swift:35` – Hiện gắn `.modelContainer(modelContainer)` vào `WindowGroup`. Ở `iS1-03` sẽ chốt rõ ranh giới khi nào dùng `@Query` trong view và khi nào đi qua repository `@ModelActor` (không đưa `@Model`/`ModelContext` ra khỏi actor).

### Điểm làm tốt
1. Đủ 5 `@Model` MVP trong `SchemaV1: VersionedSchema` tuân thủ nghiêm ngặt 5 ràng buộc CloudKit (mọi thuộc tính có mặc định hoặc optional, mọi quan hệ optional có `inverse:` rõ ràng ở 1 phía, tách 2 quan hệ `wallet`/`toWallet`, không `@Attribute(.unique)`, không `.deny`), có `#Index` cho các cột truy vấn chính và cột xóa mềm `deletedAt`.
2. Đặt Bundle ID (`hung.lct.chitieu`) và App Group ID (`group.hung.lct.chitieu`) tại một chỗ duy nhất (`AppIdentifiers`), cấu hình `ModelConfiguration` dùng App Group kèm `cloudKitDatabase: .none` tường minh, mở được container trên cả Simulator lẫn iPhone thật với Personal Team.
3. Mapper hai chiều kèm `DataMappingError` an toàn không dùng force unwrap; toàn bộ lint, unit test và build app ở Swift 6 mode đều xanh sạch.

**Kết luận:** Đóng được task.

## Rà soát của lead (2026-12-13)

Người rà: agent lead (mục 14 của luật). Bản rà này thay kết luận "Đóng được" ở trên: task chuyển sang **Cần sửa**.
Mentor đọc phần này, hướng dẫn người dùng sửa theo mục 5 (người dùng tự viết), rồi người dùng gọi lead rà lại.

Lệnh lead đã chạy trên nhánh `task/iS1-02-swiftdata-schema` (code chưa commit):
- `swift format lint --recursive --strict ChiTieu Core Features` → sạch
- `swiftlint lint --strict` → sạch
- `swift test --package-path Core` → xanh (Data 10, Model 29, Parser 35, DesignSystem 4, CoreTesting 1, benchmark XCTest)
- `swift test --package-path Features` → xanh (6 target)
- `xcodebuild -scheme ChiTieu -destination 'generic/platform=iOS Simulator' build` → `BUILD SUCCEEDED`, không có cảnh báo

### Tiêu chí → bằng chứng

| Tiêu chí xong (theo `task-ios.html`) | Bằng chứng | Đạt |
| --- | --- | --- |
| `@Model` cho 5 thực thể trong `SchemaV1: VersionedSchema` | `Core/Sources/Data/SchemaV1.swift:11-21` (danh sách `models`), các class ở dòng 23, 58, 95, 142, 162 | Đạt |
| Mọi thuộc tính có mặc định hoặc optional, mọi quan hệ optional | `SchemaV1.swift`: thuộc tính đều có `= …` hoặc `?`; 9 thuộc tính quan hệ đều optional | Đạt |
| Không `@Attribute(.unique)`, không `.deny` | `grep` không thấy trong `Core/Sources/Data/` | Đạt |
| Enum lưu raw value, số tiền `Int64`, có cột xóa mềm | `SchemaV1.swift:62, 98` (raw value), `:99, :145` (`Int64`), `:106` (`deletedAt`) | Đạt |
| Chuyển đổi hai chiều giữa `@Model` và struct domain, có test | `Core/Sources/Data/EntityMapping.swift`; `Core/Tests/DataTests/EntityMappingTests.swift:26-225` (10 test, xanh) | Đạt |
| Bật App Group; store đặt trong container App Group; ID ở một chỗ | `ChiTieu/ChiTieu.entitlements`; `CODE_SIGN_ENTITLEMENTS` trong `ChiTieu.xcodeproj/project.xcproj`; `Core/Sources/Data/PersistenceContainer.swift:18`; `Core/Sources/Data/AppIdentifiers.swift` | Đạt |
| App mở được container trên simulator và máy thật | Người dùng xác nhận với mentor; lead chưa chạy lại trên máy | Đạt (theo người dùng) |
| Build sạch ở Swift 6 mode | `xcodebuild` ở trên, không có cảnh báo | Đạt |
| Xóa dữ liệu cha không để lại dữ liệu con sai nghĩa (yêu cầu ngầm của "schema đúng ngay từ đầu") | Xem Bắt buộc sửa 1 | **Chưa đạt** |

### Đối chiếu Android (S1-02, `core/database/.../model/*Entity.kt` trên GitHub)

| Điểm so sánh | Android | iOS | Giống/Khác | Lý do / kết luận |
| --- | --- | --- | --- | --- |
| Xóa danh mục → ngân sách | `BudgetEntity`: `onDelete = CASCADE` | `CategoryEntity.budgets`: `.nullify` | Khác | **Sai**: ngân sách thành ngân sách tổng. Bắt buộc sửa 1 |
| Xóa danh mục → luật từ khóa | `KeywordRuleEntity`: `CASCADE` | `CategoryEntity.keywordRules`: `.nullify` | Khác | **Sai**: luật mồ côi, `toDomain()` ném lỗi. Bắt buộc sửa 1 |
| Xóa ví → luật từ khóa | `SET_NULL` | `.nullify` | Giống | – |
| Xóa ví / danh mục → giao dịch | `RESTRICT` | `.nullify` | Khác | Chấp nhận: CloudKit cấm `.deny`. Chặn xóa sẽ viết trong repository (iS1-07); ví chỉ lưu trữ, không xóa |
| Xóa danh mục cha → danh mục con | `RESTRICT` | `.nullify` | Khác | Chấp nhận, cùng lý do; repository chặn xóa khi còn con (iS1-07) |
| Thứ tự danh sách ví | `ORDER BY w.id ASC` (khóa tự tăng, tức thứ tự tạo) | Khóa `UUID`, không có `createdAt` hay `sortOrder` | Khác | **Thiếu** cách sắp xếp ổn định. Nên sửa 1 |
| Màu ví và danh mục | `color: Long` | `color: String` | Khác | Chấp nhận trong app. Ghi lại để chuyển đổi đúng khi làm file sao lưu chung định dạng (NFR-16, iS8) |
| Bí danh ví | `List<String>` qua converter JSON | `[String]` | Giống về ý nghĩa | Chưa kiểm chứng khi bật CloudKit (iS8) |
| Tìm kiếm toàn văn | Bảng FTS4 | Không có | Khác | Đúng kế hoạch: FR-20 làm ở iS3 bằng `#Predicate` |

### Bắt buộc sửa (1)
1. `Core/Sources/Data/SchemaV1.swift:73` và `:75` – quan hệ `budgets` và `keywordRules` của `CategoryEntity` dùng `.nullify`. Vì sao: xóa một danh mục thì ngân sách của nó còn lại với `category == nil`, mà `nil` lại mang nghĩa "ngân sách tổng" (`Budget.categoryId == nil`), tức là sai dữ liệu một cách âm thầm; luật từ khóa thì mất danh mục bắt buộc, `toDomain()` ném `missingRequiredRelationship`. Bản Android dùng `CASCADE` cho cả hai. Hướng sửa: đổi hai quan hệ sang `.cascade` (CloudKit cho phép, chỉ cấm `.deny`); thêm test trong `DataTests`: tạo danh mục có ngân sách và luật từ khóa, cùng một danh mục khác có ngân sách, xóa danh mục thứ nhất rồi `save`, kiểm tra ngân sách và luật của nó đã mất, còn ngân sách của danh mục kia và mọi giao dịch vẫn còn. Schema V1 chưa phát hành nên sửa thẳng trong V1; nếu store cũ trên máy không mở được thì xóa app rồi cài lại. Tài liệu: [Schema.Relationship.DeleteRule](https://developer.apple.com/documentation/swiftdata/schema/relationship/deleterule-swift.enum). Việc CloudKit cấm `.deny` thì lead chưa tìm được trang Apple ghi cho SwiftData, mentor kiểm rồi bổ sung link (nếu không tìm thấy thì ghi "chưa kiểm chứng").

### Nên sửa (1)
1. `Core/Sources/Data/SchemaV1.swift:23-56` – `WalletEntity` không có thuộc tính nào để sắp xếp ổn định. Vì sao: Android sắp ví theo khóa tự tăng (thứ tự tạo); iOS dùng `UUID` nên không có thứ tự đó, danh sách ví ở onboarding, màn Ví và Cài đặt sẽ đổi thứ tự lung tung. Thêm thuộc tính sau khi có dữ liệu thật thì phải viết migration. Hướng sửa: thêm `createdAt: Date` có giá trị mặc định vào `WalletEntity` (gán khi tạo, mapper giữ nguyên khi sửa). Có cần đưa lên struct `Wallet` hay chỉ dùng trong repository thì mentor chốt cùng người dùng; thêm test thứ tự ở iS1-03.

### Gợi ý thêm để học (1)
1. `Core/Sources/Data/SchemaV1.swift:78` – `CategoryEntity.init` chưa có giá trị mặc định cho tham số như 4 entity còn lại (đã nêu ở rà soát của mentor). Có thể sửa luôn lần này.

### Điểm làm tốt
1. Đủ ràng buộc CloudKit; tách `wallet` và `toWallet` với `inverse:` rõ ràng.
2. Bundle ID và App Group ID đặt ở một chỗ (`AppIdentifiers`), App Group bật được với Personal Team.
3. Mapper ném lỗi có kiểu (`DataMappingError`), không force unwrap; lint, test, build đều sạch.

**Kết luận:** Chưa đóng được task. Sửa Bắt buộc 1 và Nên sửa 1 (hoặc người dùng chủ động hoãn Nên sửa 1 vào Nợ kỹ thuật), rồi gọi lead rà lại. Chưa commit code iS1-02 cho tới khi lead kết luận "Đóng được".

## Lead rà lại lần 1 (2026-12-13)

Chỉ rà phần đã thay đổi sau "Rà soát của lead (2026-12-13)".

Lệnh lead đã chạy trên nhánh `task/iS1-02-swiftdata-schema` (code chưa commit):
- `swift format lint --recursive --strict ChiTieu Core Features` → sạch
- `swiftlint lint --strict` → sạch
- `swift test --package-path Core` → xanh (Data 11, Model 29, Parser 35, DesignSystem 4, CoreTesting 1)
- `swift test --package-path Features` → xanh
- `xcodebuild -scheme ChiTieu -destination 'generic/platform=iOS Simulator' build` → `BUILD SUCCEEDED`, không có cảnh báo

### Các mục lần trước

| Mục | Bằng chứng | Kết quả |
| --- | --- | --- |
| Bắt buộc sửa 1: `budgets`, `keywordRules` dùng `.cascade` | `Core/Sources/Data/SchemaV1.swift:76`, `:78`; test `deletingCategoryCascadesBudgetsAndKeywordRules` (`Core/Tests/DataTests/EntityMappingTests.swift:232`): xóa danh mục A thì ngân sách và luật của A mất, ngân sách của B và giao dịch vẫn còn | Đã sửa |
| Nên sửa 1: `WalletEntity.createdAt` | `SchemaV1.swift:24` (`#Index` có `createdAt`), `:32`, `:48`, `:57`; mapper `init(from:createdAt:)` trong `EntityMapping.swift`; `walletRoundTrip` kiểm `createdAt` (`EntityMappingTests.swift:36-40`) | Đã sửa |
| Gợi ý 1: mặc định cho `CategoryEntity.init` | `SchemaV1.swift:81-83`: có mặc định cho `id`, `name`, `typeRawValue`, `isHidden`, `sortOrder` (`icon`, `color` vẫn bắt buộc, chấp nhận được) | Đã làm |
| Link nguồn cho "CloudKit cấm `.deny`" | `docs/hoc/iS1-02-swiftdata-schema.md` dẫn [Creating a Core Data Model for CloudKit](https://developer.apple.com/documentation/coredata/creating-a-core-data-model-for-cloudkit); lead đã mở trang, có câu "CloudKit doesn't support the Deny deletion rule", cùng các câu về unique constraint và quan hệ optional | Đã kiểm chứng |

### Bắt buộc sửa (0)

### Nên sửa (0)

### Gợi ý thêm để học (2)
1. Lần này schema đổi (thêm `createdAt`). Mở app một lần trên simulator và trên iPhone. Nếu store cũ không mở được thì xóa app rồi cài lại, vì dữ liệu hiện chỉ là dữ liệu thử. Không chặn việc đóng task.
2. `createdAt` không có trên struct `Wallet`, nên `WalletEntity(from:createdAt:)` chỉ dùng khi **tạo mới**. Ở iS1-07, khi sửa ví, repository phải cập nhật từng thuộc tính trên entity đang có, không tạo entity mới từ struct; nếu không, `createdAt` sẽ bị đặt lại và thứ tự ví bị đổi. Lead đã ghi vào ghi chú cho mentor.

**Kết luận:** Đóng được task.

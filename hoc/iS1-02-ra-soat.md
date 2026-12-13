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

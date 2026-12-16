# Rà soát iS1-04 · Test dữ liệu và khung migration

## Rà soát của lead (2026-12-16)

Người rà: agent lead (mục 14 của luật). Code của task do mentor viết theo ngoại lệ của người dùng (2026-12-15), người dùng tự dán và chạy.

Lệnh lead đã chạy trên nhánh `task/iS1-04-test-migration` (code chưa commit):
- `swift format lint --recursive --strict ChiTieu Core Features` → sạch
- `swiftlint lint --strict` → sạch
- `swift test --package-path Core` → xanh (Data 22 test / 4 suite, Model 29, Parser 35, DesignSystem 4, CoreTesting 1)
- `swift test --package-path Core --filter DataTests`, chạy 3 lần liền → cả 3 lần xanh (kiểm test trên đĩa không chập chờn)
- `swift test --package-path Features` → xanh
- `xcodebuild -scheme ChiTieu -destination 'generic/platform=iOS Simulator' build` → `BUILD SUCCEEDED`, không có cảnh báo

### Tiêu chí → bằng chứng

| Tiêu chí xong (theo `task-ios.html` và phạm vi lead nhắc ngày 2026-12-15) | Bằng chứng | Đạt |
| --- | --- | --- |
| Test với container trong bộ nhớ: thêm | Các test của iS1-02, iS1-03 và `DataLifecycleTests` đều thêm qua `context.insert` rồi `save` | Đạt |
| Test sửa (riêng ví: `createdAt` và thứ tự không đổi, ghi chú 5a) | `updatingWalletInPlacePreservesCreatedAtAndOrder` (`Core/Tests/DataTests/DataLifecycleTests.swift:24`): đổi tên thành "ZaloPay" (đứng sau "VCB" theo chữ cái) mà thứ tự vẫn theo `createdAt`; `updatingTransactionInPlaceUpdatesQueriesAndBalance` (`:73`): sửa số tiền thì số dư đổi theo | Đạt |
| Xóa mềm theo luồng ghi và hoàn tác | `softDeleteAndUndoLifecycleUpdatesListTotalsAndBalance` (`DataLifecycleTests.swift:115`): đặt `deletedAt` thì giao dịch mất khỏi danh sách, tổng danh mục và số dư; đặt lại `nil` thì quay về đúng như cũ | Đạt |
| Số dư, khoảng ngày, cộng dồn danh mục con | Đã có từ iS1-03 (`DataQueriesTests`), không viết lại, đúng phạm vi | Đạt |
| `SchemaMigrationPlan` chỉ có V1 | `Core/Sources/Data/MigrationPlan.swift:11-14`; test `migrationPlanContainsOnlySchemaV1` (`Core/Tests/DataTests/MigrationTests.swift:19`) | Đạt |
| Ghi chú 5: cả container thật lẫn container trong bộ nhớ dùng migration plan | `Core/Sources/Data/PersistenceContainer.swift:50-59`: ba hàm tạo container đều đi qua một hàm nội bộ truyền `migrationPlan: ChiTieuMigrationPlan.self` | Đạt |
| Test mở store V1 trên đĩa trong thư mục tạm | `reopeningDiskStorePreservesAllV1Data` (`MigrationTests.swift:27`): ghi đủ 5 loại entity qua `PersistenceContainer.makeContainer(at:)`, mở lại cùng file bằng container mới, đọc lại đủ dữ liệu; thư mục tạm riêng theo UUID, dọn cả file `-wal`, `-shm` | Đạt |
| `swift test` cho Core xanh trên máy và CI | Trên máy: xanh (ở trên). CI: chưa chạy vì chưa có PR | Đạt trên máy; CI kiểm khi mở PR |

### Đối chiếu Android (S1-04: cột Ghi chú S1-04 trong `tien-do.md`, `docs/hoc/S1-04-dao-test-migration.md`)

| Điểm so sánh | Android | iOS | Giống/Khác | Lý do / kết luận |
| --- | --- | --- | --- | --- |
| Database cho test | Room in-memory, chạy bằng Robolectric | `isStoredInMemoryOnly: true`, chạy bằng `swift test` trên Mac | Giống về ý nghĩa | – |
| Lưu phiên bản schema | Thư mục `schemas/` chứa file JSON xuất ra mỗi phiên bản, đưa vào assets của test | `VersionedSchema` viết bằng code (`SchemaV1`) | Khác | Chấp nhận: SwiftData giữ phiên bản schema trong code, nên test tạo được store V1 bất cứ lúc nào mà không cần file mẫu |
| Công cụ test migration | `MigrationTestHelper` | Tự mở store trên đĩa trong thư mục tạm | Khác | Chấp nhận. Khi có V2 cần chú ý Gợi ý 2 |
| Kiểm khóa ngoại và delete rule | Test RESTRICT, CASCADE, SET_NULL | Cascade có test từ iS1-02 (`deletingCategoryCascadesBudgetsAndKeywordRules`); chặn xóa (thay RESTRICT) sẽ test ở repository iS1-07 | Khác chỗ đặt | Đúng thiết kế: CloudKit không cho `.deny` |
| Upsert không trùng | Có test | Chưa có | Khác | Chấp nhận: chưa có luồng upsert ở iS1; sẽ thuộc repository (iS1-07) và luật từ khóa (iS6) |
| Trigger FTS | Có test | Không có | Khác | Đúng kế hoạch: tìm kiếm ở iS3 |

### Bắt buộc sửa (0)

### Nên sửa (0)

### Gợi ý thêm để học (2)
1. `Core/Sources/Data/PersistenceContainer.swift:16`, `:28`, `:40` – `Schema(versionedSchema: SchemaV1.self)` lặp lại ở ba hàm. Khi thêm V2, chỉ cần sót một chỗ là container đó mở sai phiên bản. Có thể gom thành một hằng (ví dụ "schema hiện tại") đặt cạnh `ChiTieuMigrationPlan`, để lúc thêm phiên bản chỉ sửa một nơi.
2. `MigrationTests.swift:82-119` – hiện bước ghi dữ liệu và bước mở lại đều dùng `makeContainer(at:)`, tức đều là schema mới nhất (lúc này là V1). Khi có V2, bước ghi phải tạo store bằng **V1** một cách tường minh, còn bước mở lại dùng container thật (V2 kèm migration plan); nếu không, test sẽ không thực sự kiểm migration. Lead đã ghi vào ghi chú cho mentor để nhớ khi có V2.

### Điểm làm tốt
1. Không viết lại test đã có ở iS1-03, chỉ thêm đúng phần còn thiếu.
2. Test sửa ví chọn tên "ZaloPay" để thứ tự theo chữ cái khác thứ tự tạo, nên chứng minh được thứ tự thật sự đi theo `createdAt`.
3. Mọi đường tạo container đi qua một hàm nội bộ, nên migration plan không thể bị quên ở một trong ba chỗ.

**Kết luận:** Đóng được task. Tiêu chí CI sẽ được kiểm khi mở PR (ruleset của `main` bắt buộc CI xanh mới merge được).

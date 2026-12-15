# Rà soát iS1-03 · Truy vấn

## Rà soát của lead (2026-12-14)

Người rà: agent lead (mục 14 của luật). Code của task do mentor viết theo ngoại lệ của người dùng (2026-12-13), người dùng tự dán và chạy.

Lệnh lead đã chạy trên nhánh `task/iS1-03-truy-van` (code chưa commit):
- `swift format lint --recursive --strict ChiTieu Core Features` → sạch
- `swiftlint lint --strict` → sạch
- `swift test --package-path Core` → xanh (Data 17 test / 2 suite, Model 29, Parser 35, DesignSystem 4, CoreTesting 1)
- `swift test --package-path Features` → xanh
- `xcodebuild -scheme ChiTieu -destination 'generic/platform=iOS Simulator' build` → `BUILD SUCCEEDED`, không có cảnh báo

### Tiêu chí → bằng chứng

| Tiêu chí xong (theo `task-ios.html` và ghi chú 1–4 của lead) | Bằng chứng | Đạt |
| --- | --- | --- |
| Ví kèm số dư tính từ giao dịch | `Core/Sources/Data/DataQueries.swift:19-88`; test `walletBalancesIncludeIncomeExpenseTransferAndIgnoreSoftDeleted` (`Core/Tests/DataTests/DataQueriesTests.swift:51`) có thu, chi, chuyển khoản hai chiều và giao dịch đã xóa mềm | Đạt |
| Cây danh mục | `DataQueries.swift:91-140`; test `categoryTreeFiltersTypeHiddenAndPreservesOrder` (`DataQueriesTests.swift:126`) | Đạt (xem Nên sửa 3) |
| Giao dịch theo khoảng ngày | `DataQueries.swift:143-172`, khoảng nửa mở `[start, end)`; test `transactionsInHalfOpenDateRangeAndIgnoreSoftDeleted` (`DataQueriesTests.swift:176`) có giao dịch đúng mốc đầu và mốc cuối | Đạt |
| Tổng theo danh mục, con cộng dồn vào cha | `DataQueries.swift:175-240`; test `categoryTotalsRollUpChildrenIntoParentAndIgnoreIncomeOrDeleted` (`DataQueriesTests.swift:198`), có cha không có giao dịch trực tiếp (`transport`) | Đạt |
| Chốt khi nào dùng `@Query` và cơ chế báo thay đổi, ghi trong `docs/hoc/` | `docs/hoc/iS1-03-truy-van.md`, mục "Quyết định kiến trúc chốt ở iS1-03", ý 1 và 2 | Đạt (xem Nên sửa 2) |
| Ghi chú 2: bản ghi lỗi không làm hỏng cả danh sách, log không lộ nội dung | `compactMap` và `do/catch` ở mọi hàm; log chỉ có tên entity, `id`, loại lỗi; test `skipsCorruptedTransactionsWithoutFailingQueries` (`DataQueriesTests.swift:88`) | Đạt |
| Ghi chú 3: lọc `deletedAt == nil` trong `#Predicate` | `DataQueries.swift:57`, `:150`, `:185`; có test xóa mềm ở số dư và khoảng ngày | Đạt |
| Ghi chú 4: thứ tự ví theo `createdAt` | `DataQueries.swift:29-32`; test `walletsSortedByCreatedAtAndArchiveFilter` (`DataQueriesTests.swift:24`) | Đạt |
| Các truy vấn chạy đúng trên dữ liệu mẫu | 6 test trong `DataQueriesTests`, cùng 11 test cũ của `EntityMappingTests`, đều xanh | Đạt |

### Đối chiếu Android (S1-03: `core/database/.../dao/WalletDao.kt`, `CategoryDao.kt`; cột Ghi chú S1-03 trong `tien-do.md`)

| Điểm so sánh | Android | iOS | Giống/Khác | Lý do / kết luận |
| --- | --- | --- | --- | --- |
| Công thức số dư | `initial_balance` + thu − chi + chuyển đến − chuyển đi, đều lọc `deleted_at IS NULL` | Như Android, tính bằng Swift sau khi lọc | Giống | – |
| Mặc định có lấy ví đã lưu trữ không | `includeArchived: Boolean = false` | `includeArchived: Bool = true` | **Khác** | Không có lý do. Nên sửa 1 |
| Thứ tự ví | `ORDER BY w.id ASC` (thứ tự tạo) | `createdAt`, rồi `name` | Giống về ý nghĩa | Đã xử lý ở iS1-02 |
| Thứ tự danh mục | `sort_order ASC, id ASC` | `sortOrder`, rồi `name` | Khác tiêu chí phụ | Chấp nhận: iOS không có khóa tự tăng |
| Danh mục con của danh mục cha đang ẩn | Lọc `is_hidden` theo từng dòng; hành vi với cha bị ẩn còn để ngỏ (Ghi chú S1-10) | Con của cha đang ẩn không xuất hiện khi `includeHidden == false` (test ở `DataQueriesTests.swift:166-170`) | Khác | Hợp lý, nhưng chưa ghi thành quyết định. Nên sửa 3 |
| Cộng dồn tổng danh mục con vào cha | Tính ở repository (S1-06), hàm thuần `rollUpCategoryTotals` | Tính trong `fetchCategoryTotals` | Khác chỗ đặt | Chấp nhận: iOS chưa có repository; iS1-07 có thể giữ nguyên |
| Tổng hợp số liệu | SQL `SUM`, chạy trong SQLite | Lấy toàn bộ bản ghi đã lọc rồi cộng bằng Swift, có chuyển sang struct từng bản ghi | Khác | Chấp nhận cho MVP. Xem Gợi ý 2 về hiệu năng |
| Bản ghi lỗi | Không có (Room đảm bảo khóa ngoại) | Bỏ qua và ghi log | Khác | Đúng ghi chú 2: CloudKit không đảm bảo thứ tự đồng bộ |

### Bắt buộc sửa (0)

### Nên sửa (3)
1. `Core/Sources/Data/DataQueries.swift:20` – `includeArchived` mặc định là `true`, Android mặc định `false`. Vì sao: phần lớn nơi gọi (onboarding, chọn ví mặc định ở Cài đặt, chọn ví khi nhập giao dịch ở iS2) chỉ cần ví đang dùng; mặc định `true` dễ làm lộ ví đã lưu trữ ở những chỗ quên truyền tham số. Hướng sửa: đổi mặc định sang `false`; test hiện có đã truyền tham số rõ ràng ở cả hai trường hợp, kiểm lại cho chắc.
2. `docs/hoc/iS1-03-truy-van.md:18` – câu nói lắng nghe `ModelContext.didSave` sẽ "nhận cả thay đổi nội bộ lẫn đồng bộ CloudKit về sau" chưa có nguồn. Lead đã mở trang [ModelContext.didSave](https://developer.apple.com/documentation/swiftdata/modelcontext/didsave): trang chỉ nói thông báo được gửi khi **context đó** lưu xong, không nhắc gì tới dữ liệu CloudKit tải về. Vì sao: nếu sai, màn hình sẽ không tự cập nhật khi bật đồng bộ ở iS8. Hướng sửa: giữ quyết định dùng `didSave` cho thay đổi trong app, nhưng sửa câu thành "đồng bộ CloudKit: chưa kiểm chứng, kiểm lại ở iS8".
3. `docs/hoc/iS1-03-truy-van.md`, mục "Quyết định kiến trúc chốt ở iS1-03" – thiếu quyết định về danh mục con khi cha đang ẩn, trong khi code và test đã chọn "ẩn cha thì ẩn cả con" (`DataQueries.swift:127-139`, `DataQueriesTests.swift:166-170`). Vì sao: hành vi này ảnh hưởng màn Danh mục (iS1-11) và chọn danh mục khi nhập (iS2); Android còn để ngỏ, nên iOS cần ghi rõ để hai task sau làm theo. Hướng sửa: thêm ý 5 vào mục quyết định, một đến hai câu.

### Gợi ý thêm để học (2)
1. `DataQueries.swift:45-47` và `:68-70` ghi log trực tiếp, trong khi đã có hàm `logMappingError` (`:243`) làm đúng việc đó. Dùng chung hàm cho gọn.
2. `calculateBalanceDeltas` (`DataQueries.swift:54-88`) lấy **mọi** giao dịch rồi chuyển từng bản ghi sang struct mỗi lần tính số dư. Với 10.000 giao dịch (NFR-03), việc này tốn bộ nhớ và thời gian, nhất là nếu chạy trên `MainActor`. Chưa cần sửa ở iS1. Ở iS1-07, gọi các hàm này bên trong `@ModelActor` (ngoài luồng chính); đo ở iS3 khi có 10.000 giao dịch. Lead đã ghi vào ghi chú cho mentor.

### Điểm làm tốt
1. Xử lý đủ cả 4 ghi chú của lead, mỗi ghi chú có test riêng.
2. Khoảng ngày nửa mở `[start, end)` có test đúng mốc đầu và mốc cuối; chuyển khoản tính đúng cho cả hai ví.
3. Các hàm nhận `ModelContext` làm tham số và chỉ trả struct, nên iS1-07 có thể gọi lại bên trong `@ModelActor` mà không phải viết lại.

**Kết luận:** Chưa đóng được task. Sửa 3 mục Nên sửa (hoặc người dùng chủ động hoãn mục nào thì ghi vào Nợ kỹ thuật), rồi gọi lead rà lại. Ba mục đều nhỏ, khoảng 15 phút.

## Lead rà lại lần 1 (2026-12-14)

Chỉ rà phần đã thay đổi sau "Rà soát của lead (2026-12-14)".

Lệnh lead đã chạy trên nhánh `task/iS1-03-truy-van` (code chưa commit): `swift format lint --strict` sạch; `swiftlint lint --strict` sạch; `swift test` của Core (Data 17, Model 29, Parser 35, DesignSystem 4, CoreTesting 1) và Features xanh; `xcodebuild` cho simulator `BUILD SUCCEEDED`, không có cảnh báo.

### Các mục lần trước

| Mục | Bằng chứng | Kết quả |
| --- | --- | --- |
| Nên sửa 1: `includeArchived` mặc định `false` | `Core/Sources/Data/DataQueries.swift:20`; test `walletsSortedByCreatedAtAndArchiveFilter` truyền rõ cả `true` và `false` (`Core/Tests/DataTests/DataQueriesTests.swift:44`, `:47`) | Đã sửa |
| Nên sửa 2: câu về `didSave` và CloudKit | `docs/hoc/iS1-03-truy-van.md`, quyết định 2: ghi "chưa kiểm chứng", nêu đúng nội dung trang Apple, hẹn kiểm ở iS8 | Đã sửa |
| Nên sửa 3: quyết định "ẩn cha thì ẩn cả con" | `docs/hoc/iS1-03-truy-van.md`, quyết định 5, ghi rõ áp dụng cho iS1-11 và iS2 | Đã sửa |
| Gợi ý 1: dùng chung `logMappingError` | `DataQueries.swift:45`, `:66`, `:117`, `:164`, `:194` đều gọi hàm ở `:239` | Đã làm |
| Gợi ý 2: hiệu năng tính số dư | Đã chuyển thành ghi chú 5b cho mentor (iS1-07) và phép đo ở iS3 | Theo dõi tiếp |

### Bắt buộc sửa (0)

### Nên sửa (0)

### Gợi ý thêm để học (0)

**Kết luận:** Đóng được task.

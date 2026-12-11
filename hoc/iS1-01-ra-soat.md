## Rà soát iS1-01 · Domain model

Ngày rà soát: 2026-12-10  
Lệnh đã chạy:
- `swift format lint --recursive --strict ChiTieu Core Features` → Đạt (0 lỗi)
- `swiftlint lint --strict` → **Không đạt** (2 lỗi nghiêm trọng `opening_brace` trên 66 file)
- `swift test --package-path Core` → Đạt (ModelTests: 29 test / 8 suite xanh; DesignSystemTests: 4 test; DataTests: 1 test; CoreTestingTests: 1 test; ParserTests + XCTest benchmark xanh; độ phủ dòng `Core/Sources/Model`: 162/165 = 98,18%, 7/7 file mới/sửa đạt 100%)
- `swift test --package-path Features` → Đạt (6/6 test target xanh)
- `xcodebuild -project ChiTieu.xcodeproj -scheme ChiTieu -destination "generic/platform=iOS Simulator" build` → **BUILD SUCCEEDED**
- Kiểm tra import trong `Core/Sources/Model/` → chỉ `import Foundation`, không import `SwiftUI` hay `SwiftData`

### Bắt buộc sửa (2)
1. `Core/Sources/Model/Budget.swift:16-18` – Vi phạm SwiftLint `opening_brace`: dấu `{` mở thân `init` bị đẩy xuống dòng 18 riêng biệt. Vì sao: CI chạy `swiftlint lint --strict` sẽ fail và chặn merge PR. Hướng sửa: ngắt từng tham số trong `public init(...)` xuống mỗi tham số một dòng (giống `Wallet.swift`) để `) throws(DomainModelError) {` nằm trên cùng một dòng và vẫn dưới 120 ký tự cho `swift format lint`.
2. `Core/Sources/Model/KeywordRule.swift:17-19` – Vi phạm SwiftLint `opening_brace`: dấu `{` mở thân `init` bị đẩy xuống dòng 19 riêng biệt. Vì sao: CI chạy `swiftlint lint --strict` sẽ fail. Hướng sửa: ngắt từng tham số của `public init(...)` xuống nhiều dòng để `) throws(DomainModelError) {` nằm gọn trên cùng một dòng.

### Nên sửa (0)
*(Không có.)*

### Gợi ý thêm để học (2)
1. `Core/Sources/Model/Wallet.swift:32`, `Core/Sources/Model/Category.swift:38`, `Core/Sources/Model/KeywordRule.swift:29` – Đã kiểm chuỗi rỗng bằng `trimmingCharacters(in: .whitespacesAndNewlines)` nhưng lưu lại chuỗi gốc chưa cắt khoảng trắng đầu/cuối. Nếu muốn chuẩn hóa ngay từ tầng domain (tránh `"  VCB "` khác `"VCB"` ở tầng repository/parser), có thể lưu luôn giá trị đã trim.
2. `Core/Sources/Model/Category.swift:21-25`, `Core/Sources/Model/Transaction.swift:24-28` – Ngắt mỗi tham số của `init` xuống một dòng (như `Wallet.swift`) giúp danh sách nhiều tham số mặc định dễ đọc hơn.

### Điểm làm tốt
1. Đủ 5 thực thể MVP (`Wallet`, `Category`, `Transaction`, `Budget`, `KeywordRule`), các enum nền (`CategoryType`, `TransactionSource` 5 giá trị, `BudgetPeriod`), `MonthStartDay` và mở rộng `Money`; ranh giới module sạch tuyệt đối (chỉ `import Foundation`, không dính `SwiftUI`/`SwiftData`, build sạch Swift 6 mode).
2. Thiết kế `public init(...) throws(DomainModelError)` cùng `private init(unchecked:)` cho `MonthStartDay.defaultDay` và `init(from:)` ủy quyền lại `self.init(raw)` vừa an toàn kiểu, vừa không dùng `try!` hay force unwrap.
3. Độ phủ test đo thực tế trên toàn bộ 7 file mới/sửa của `Core/Sources/Model` đạt 100% (toàn module 98,18%, vượt xa yêu cầu ≥ 80% của NFR-14).

**Kết luận:** Chưa đóng được task.

## Rà lại lần 1 (2026-12-10)

Lệnh đã chạy:
- `swift format lint --recursive --strict ChiTieu Core Features` → Đạt (0 lỗi)
- `swiftlint lint --strict` → Đạt (0 violations, 0 serious in 66 files)
- `swift test --package-path Core` → Đạt (ModelTests: 29 test / 8 suite xanh; các test target khác và benchmark xanh)
- `swift test --package-path Features` → Đạt (6/6 test target xanh)
- `xcodebuild -project ChiTieu.xcodeproj -scheme ChiTieu -destination "generic/platform=iOS Simulator" build` → **BUILD SUCCEEDED**

Đã sửa sạch cả 2 lỗi bắt buộc (`opening_brace` ở `Budget.swift` và `KeywordRule.swift`). Không còn mục Bắt buộc sửa hay Nên sửa.

**Kết luận:** Đóng được task.

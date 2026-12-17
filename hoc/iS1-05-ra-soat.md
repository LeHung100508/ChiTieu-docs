# Rà soát iS1-05 · String Catalog

## Rà soát của lead (2026-12-17)

Người rà: agent lead (mục 14 của luật). Người dùng tự viết cấu hình và code; giá trị chuỗi do mentor điền theo ngoại lệ một phần (2026-12-16), trừ `trên %@` và `Tổng quan` do người dùng tự điền.

Lệnh lead đã chạy trên nhánh `task/iS1-05-string-catalog` (code chưa commit):
- `swift format lint --recursive --strict ChiTieu Core Features` → sạch
- `swiftlint lint --strict` → sạch
- `swift test --package-path Core` → xanh (DesignSystem 6, Data 22, Model 29, Parser 35, CoreTesting 1)
- `swift test --package-path Features` → xanh
- `xcodebuild -scheme ChiTieu -destination 'generic/platform=iOS Simulator' build` → `BUILD SUCCEEDED`, không có cảnh báo
- Kiểm bản build: `ChiTieu.app` có `en.lproj`, `vi.lproj`; `Core_DesignSystem.bundle` trong app cũng có `en.lproj`, `vi.lproj`. `CFBundleDevelopmentRegion` của app là `en`, của `Core_DesignSystem.bundle` là `vi` (xem Nên sửa 1)
- Chạy thử `Int.formatted(.percent)` với 38 ở `vi_VN` và `en_US` → đều ra `38%` (không bị nhân 100)

### Tiêu chí → bằng chứng

| Tiêu chí xong (theo `task-ios.html` và phạm vi lead nhắc ngày 2026-12-16) | Bằng chứng | Đạt |
| --- | --- | --- |
| `defaultLocalization` và file `.xcstrings` (vi, en) cho package cần chuỗi | `Core/Package.swift:43`; `Core/Sources/DesignSystem/Resources/Localizable.xcstrings` (nguồn `vi`, có bản `en`) | Đạt |
| Đọc chuỗi qua `Bundle.module` và `LocalizedStringResource` | `AmountText.swift` và `BudgetProgressCard.swift`: `LocalizedStringResource(…, locale: locale, bundle: .atURL(Bundle.module.bundleURL))` | Đạt |
| Trả nợ iS0-06: không còn chuỗi hard-code trong DesignSystem | "Âm … đồng", câu VoiceOver của `BudgetProgressCard`, "trên …" đều đã vào catalog; phần trăm hiển thị bằng `formatted(.percent)`; chuỗi còn lại chỉ nằm trong `#Preview` (ngoài phạm vi) | Đạt |
| Chuỗi có biến dùng placeholder; câu 4 biến có số thứ tự | Catalog: `%1$@ … %2$@ … %3$@ … %4$lld` ở cả vi và en | Đạt |
| Số tiền trong nhãn VoiceOver đọc theo ngôn ngữ | `AmountText.accessibilityDescription` định dạng bằng `.number.locale(locale)`; test: `vi_VN` → "Âm 45.000 đồng", `en_US` → "Minus 45,000 dong" | Đạt |
| Preview đổi đúng ngôn ngữ khi đặt `locale` vi và en | `#Preview("Tiếng Việt")` và `#Preview("Tiếng Anh")` ở `AmountText.swift`, `BudgetProgressCard.swift`, `ContentView.swift`; thêm 2 test kiểm chuỗi thật (`testAmountTextAccessibilityLocalization`, `testBudgetProgressCardLocalization` trong `Core/Tests/DesignSystemTests/DesignSystemTests.swift`) | Đạt |
| 4 tên tab trong target app vào catalog | `ChiTieu/Localizable.xcstrings`: Tổng quan, Giao dịch, Ngân sách, Thống kê, đủ vi và en; project thêm `vi` vào danh sách ngôn ngữ (`ChiTieu.xcodeproj/project.xcproj`) | Đạt |
| Ghi vào `docs/hoc/` cách khai báo ngôn ngữ để iOS hiện mục chọn ngôn ngữ (cho iS1-12) | `docs/hoc/iS1-05-string-catalog.md:14`, có link Apple; phần điều kiện hiện mục chọn ghi đúng là "chưa kiểm chứng", hẹn thử ở iS1-12 | Đạt |
| Ngôn ngữ dự phòng thống nhất giữa app và package (yêu cầu ngầm của NFR-12) | App `en`, package `vi` | **Chưa đạt** (Nên sửa 1) |

### Đối chiếu Android

Task MỚI, không có task Android tương ứng. Đối chiếu với cách Android làm chuỗi ở S1-05 và S1-08 (cột Ngoại lệ trong `tien-do.md`):

| Điểm so sánh | Android | iOS | Giống/Khác | Lý do / kết luận |
| --- | --- | --- | --- | --- |
| Ngôn ngữ mặc định (dự phòng) | `values/strings.xml` là tiếng Việt, `values-en/` là tiếng Anh, nên máy dùng ngôn ngữ thứ ba thấy tiếng Việt | Package `vi`, app `en` | **Khác, và iOS tự lệch với chính nó** | Nên sửa 1 |
| Nơi đặt chuỗi | Mỗi module có `strings.xml` riêng | Mỗi target có `Localizable.xcstrings` riêng | Giống | – |
| Câu có nhiều biến | `%1$s`, `%2$d` | `%1$@`, `%4$lld` trong catalog | Giống | – |

### Bắt buộc sửa (0)

### Nên sửa (2)
1. **Ngôn ngữ dự phòng không thống nhất.** `ChiTieu.xcodeproj/project.xcproj` có `"development": "en"` (nên `CFBundleDevelopmentRegion` của app là `en`, `ChiTieu/Localizable.xcstrings` có `sourceLanguage` là `en`), còn `Core/Package.swift:43` đặt `defaultLocalization: "vi"`. Vì sao: với người dùng đặt máy bằng một ngôn ngữ ngoài vi và en, tên tab sẽ hiện tiếng Anh còn nhãn VoiceOver và chữ trong component lại hiện tiếng Việt, tức là một màn hình trộn hai thứ tiếng. Bản Android dự phòng về tiếng Việt. Hướng sửa: chọn một ngôn ngữ dự phòng chung cho app và mọi package. Lead đề xuất `vi` cho khớp Android và khớp việc mọi khóa đều viết bằng tiếng Việt: đổi ngôn ngữ phát triển của project sang Vietnamese, rồi kiểm `sourceLanguage` của catalog app thành `vi`. Mentor kiểm cách đổi trong Xcode (Project → Info → Localizations) với tài liệu Apple rồi hướng dẫn. Nếu người dùng muốn dự phòng về `en` thì làm ngược lại: đổi `defaultLocalization` của package sang `en` và điền đủ bản `vi` cho 3 khóa của DesignSystem. Sau khi sửa, ghi quyết định vào `docs/hoc/iS1-05-string-catalog.md`, vì các package sau (`Core/Data` ở iS1-06, các Feature) phải theo cùng một ngôn ngữ.
2. **Ngoại lệ chưa ghi đủ.** Cột Ghi chú của iS1-05 trong `tien-do-ios.md` ghi 2 test bản dịch do mentor viết theo ngoại lệ (2026-12-17), nhưng bảng Ngoại lệ chỉ có dòng 2026-12-16 cho phần giá trị chuỗi. Ngoại lệ ngày 2026-12-16 không bao gồm việc viết test. Vì sao: mục 2 của luật yêu cầu mọi phần viết hộ đều có dòng trong bảng Ngoại lệ, kèm câu xác nhận của người dùng. Hướng sửa: mentor thêm một dòng 2026-12-17 cho iS1-05, ghi rõ phần test được viết hộ và câu `ngoại lệ:` người dùng đã gửi.

### Gợi ý thêm để học (2)
1. `docs/hoc/iS1-05-string-catalog.md` hướng dẫn dùng `Text("…", bundle: .module)`, còn code lại dùng hàm tĩnh trả `LocalizedStringResource` có `locale` và `bundle: .atURL(Bundle.module.bundleURL)`. Cách trong code hợp lý (viết test được cho chuỗi thật), nhưng nên thêm một câu vào tài liệu giải thích vì sao chọn cách này, để các màn hình sau làm theo cùng một cách.
2. Bản tiếng Anh "Minus 45,000 dong" và "45,000 dong" do mentor dịch. VoiceOver tiếng Anh có thể đọc "dong" khó hiểu; cân nhắc "Vietnamese dong" hoặc dùng định dạng tiền tệ theo ngôn ngữ. Người dùng quyết định, không chặn task.

### Điểm làm tốt
1. Đúng bẫy `Bundle.module` đã nhắc: chuỗi trong package đều chỉ rõ bundle, và có test chứng minh bản dịch đọc được cho cả vi và en.
2. Câu VoiceOver 4 biến dùng placeholder có số thứ tự, sẵn cho tiếng Anh đổi trật tự.
3. Phần trăm chuyển sang `formatted(.percent)` theo ngôn ngữ thay vì ghép chuỗi `"\(n)%"`.

**Kết luận:** Chưa đóng được task. Sửa 2 mục Nên sửa (mục 1 khoảng 15 phút, mục 2 chỉ là ghi tiến độ), hoặc người dùng chủ động hoãn mục 1 vào Nợ kỹ thuật, rồi gọi lead rà lại.

## Lead rà lại lần 1 (2026-12-17)

Chỉ rà phần đã thay đổi sau "Rà soát của lead (2026-12-17)".

Lệnh lead đã chạy trên nhánh `task/iS1-05-string-catalog` (code chưa commit): `swift format lint --strict` sạch; `swiftlint lint --strict` sạch; `swift test` của Core (DesignSystem 6, Data 22, Model 29, Parser 35, CoreTesting 1) và Features xanh; `xcodebuild` cho simulator `BUILD SUCCEEDED`, không có cảnh báo. Kiểm bản build: `CFBundleDevelopmentRegion` của `ChiTieu.app` và của `Core_DesignSystem.bundle` đều là `vi`; app có `en.lproj`, `vi.lproj`.

### Các mục lần trước

| Mục | Bằng chứng | Kết quả |
| --- | --- | --- |
| Nên sửa 1: ngôn ngữ dự phòng thống nhất | `ChiTieu.xcodeproj/project.xcproj`: `"development": "vi"`, danh sách hỗ trợ có `en`; `ChiTieu/Localizable.xcstrings` và `Core/Sources/DesignSystem/Resources/Localizable.xcstrings` đều `sourceLanguage: vi`; `Core/Package.swift:43` `defaultLocalization: "vi"`; quyết định ghi ở `docs/hoc/iS1-05-string-catalog.md`, mục quyết định 1, có link `CFBundleDevelopmentRegion` | Đã sửa |
| Nên sửa 2: dòng Ngoại lệ cho phần test | `docs/tien-do-ios.md`, bảng Ngoại lệ: dòng 2026-12-17 cho iS1-05, ghi 2 test và câu `ngoại lệ:` của người dùng | Đã sửa |
| Gợi ý 1: giải thích vì sao dùng hàm trả `LocalizedStringResource` | `docs/hoc/iS1-05-string-catalog.md`, mục quyết định 2 | Đã làm |
| Gợi ý 2: bản tiếng Anh "dong" | Giữ nguyên "dong" | Người dùng giữ, không chặn |

### Bắt buộc sửa (0)

### Nên sửa (0)

### Gợi ý thêm để học (0)

**Kết luận:** Đóng được task.

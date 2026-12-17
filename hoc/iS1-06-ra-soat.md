# Rà soát iS1-06 · Danh mục mặc định

## Rà soát của lead (2026-12-17)

Người rà: agent lead (mục 14 của luật). Code của task do mentor viết theo ngoại lệ của người dùng (2026-12-17), người dùng tự dán và chạy.

Lệnh lead đã chạy trên nhánh `task/iS1-06-danh-muc-mac-dinh` (code chưa commit):
- `swift format lint --recursive --strict ChiTieu Core Features` → sạch
- `swiftlint lint --strict` → sạch
- `swift test --package-path Core` → xanh (Data 27 test / 5 suite, DesignSystem 6, Model 29, Parser 35, CoreTesting 1)
- `swift test --package-path Features` → xanh
- `xcodebuild -scheme ChiTieu -destination 'generic/platform=iOS Simulator' build` → `BUILD SUCCEEDED`, không có cảnh báo; `ChiTieu.app/Core_Data.bundle` có `en.lproj` và `vi.lproj`
- Chạy thử một lớp `final class … : Sendable` giữ `UserDefaults` ở Swift 6 → compiler báo `UserDefaults` không phải `Sendable` (nên `@unchecked Sendable` là cần thiết, xem Nên sửa 3)

### Tiêu chí → bằng chứng

| Tiêu chí xong (theo `task-ios.html` và "Phạm vi iS1-06" ngày 2026-12-17) | Bằng chứng | Đạt |
| --- | --- | --- |
| 13 chi và 5 thu, `seedKey` khớp từ điển parser (`other_expense` là khóa dự phòng) | `Core/Sources/Data/DefaultCategories.swift:49-110`; test `seededKeysMatchParserDictionaryPlusExpenseFallback` (`Core/Tests/DataTests/CategorySeederTests.swift:38`) đọc thẳng `docs/shared/parser/category_keywords.json` qua `#filePath` (`:150-156`), kiểm 18 khóa, 13 chi, 5 thu, không trùng | Đạt |
| Không có danh mục con mặc định | Cùng test, `parentId == nil` cho cả 18 (`CategorySeederTests.swift:52`) | Đạt |
| Lưu `seedKey`, `name` để trống; tên lấy từ String Catalog (vi, en) | `DefaultCategorySeed.makeEntity()` (`DefaultCategories.swift:34-44`); `Core/Sources/Data/Resources/Localizable.xcstrings` có 18 khóa `category.<seedKey>`, đủ vi và en; `Core/Package.swift` thêm `resources` cho `Data`; test `everySeedKeyHasLocalizedDisplayNameInVietnameseAndEnglish` (`:99`) | Đạt (xem Nên sửa 1) |
| Tên người dùng đã đổi được ưu tiên | `Category.displayName(locale:)` (`DefaultCategories.swift:135-146`); test `categoryDisplayNamePrefersCustomNameOverSeedKey` (`:125`) | Đạt |
| Icon SF Symbols, màu | `DefaultCategories.swift:49-108` | Đạt (xem Nên sửa 2) |
| Chỉ seed một lần, bằng cờ qua protocol | `CategorySeedFlag`, `UserDefaultsCategorySeedFlag` (App Group), `CategorySeeder.seedIfNeeded` chỉ bật cờ sau khi `save()` thành công (`Core/Sources/Data/CategorySeeder.swift:12-64`); test `seedingTwiceDoesNotDuplicateCategories` (`:63`) | Đạt |
| Xóa một danh mục rồi seed lại thì không quay lại | Test `deletingSeededCategoryAndReseedingDoesNotRecreateIt` (`:76`) | Đạt |
| Gọi seeder khi mở app | `ChiTieu/ChiTieuApp.swift`: `seedDefaultCategoriesIfNeeded(in:)` sau khi mở container, lỗi thì ghi log, không làm sập app | Đạt |
| Ngôn ngữ dự phòng `vi` (ghi chú 5e) | Catalog `sourceLanguage: vi`; `Core/Package.swift` vẫn `defaultLocalization: "vi"` | Đạt |

### Đối chiếu Android (S1-05: `core/database/.../seed/DefaultCategories.kt`, `CategorySeeder.kt`, `core/ui/src/main/res/values*/strings.xml`)

| Điểm so sánh | Android | iOS | Giống/Khác | Lý do / kết luận |
| --- | --- | --- | --- | --- |
| Danh sách và thứ tự 18 `seedKey` | food_dining, groceries, transportation, … , other_expense; 5 thu | Như Android | Giống | – |
| `name` của danh mục mặc định | `null`, tên lấy từ resource theo `seedKey` | `""`, tên lấy từ catalog theo `seedKey` | Giống về ý nghĩa | – |
| Chỉ seed một lần | Ràng buộc unique `seed_key` + `IGNORE`, gọi trong `onCreate` của database | Cờ trong UserDefaults App Group | Khác | Đúng thiết kế: CloudKit cấm unique, SwiftData không có `onCreate` |
| Tên "Thu khác" / "Other Income" | `category_other_income` = "Thu khác" / "Other Income" | "Khác" / "Other", trùng hẳn với `other_expense` | **Khác** | Nên sửa 1 |
| Các tên khác | "Đi chợ", "Nhà cửa", "Tiền lương", "Tiền thưởng"; "Bills & Utilities", "Personal Care", "Gifts" | "Đi chợ & Siêu thị", "Nhà ở", "Lương", "Thưởng"; "Bills", "Personal", "Gift" | Khác | Không sai, nhưng hai bản của cùng một sản phẩm nên cùng tên. Gợi ý 1 |
| Màu | Bảng màu riêng (ví dụ food_dining `#E65100`, bills `#F9A825`, pets `#8D6E63`) | Bảng màu khác hẳn (food_dining `#1E7A4E`, bills `#B25000`, pets `#00838F`), chỉ trùng groceries và family | **Khác, không có lý do ghi lại** | Nên sửa 2 |
| Kiểu màu | ARGB `Long` | Hex `String` | Khác | Chấp nhận; nhớ chuyển đổi khi làm file sao lưu chung (NFR-16, iS8) |

### Bắt buộc sửa (0)

### Nên sửa (3)
1. `Core/Sources/Data/Resources/Localizable.xcstrings`, khóa `category.other_income` – tên vi "Khác" và en "Other" trùng hẳn với `category.other_expense`. Vì sao: ở những chỗ hiện cả chi lẫn thu (danh sách giao dịch, thống kê, kết quả tìm kiếm), người dùng thấy hai dòng "Khác" mà không phân biệt được. Android đặt "Thu khác" / "Other Income" để tránh đúng việc này. Hướng sửa: đổi giá trị vi và en của `category.other_income` cho khớp Android; thêm một kiểm tra trong test bản dịch: không có hai `seedKey` nào cùng tên trong cùng một ngôn ngữ.
2. `Core/Sources/Data/DefaultCategories.swift:49-108` – bảng màu khác Android, trong khi "Phạm vi iS1-06" ghi "lấy lại bảng màu Android"; `docs/hoc/iS1-06-danh-muc-mac-dinh.md` không ghi lý do. Ngoài ra `food_dining` (`#1E7A4E`, trùng màu thương hiệu) và `groceries` (`#2E7D32`) là hai màu xanh lá gần như nhau lại đứng cạnh nhau trong danh sách. Vì sao: màu là cách nhận diện danh mục nhanh nhất trên biểu đồ và danh sách; hai màu gần nhau làm mất tác dụng đó, và lệch Android mà không có lý do thì người sau không biết nên theo bên nào. Hướng sửa: chọn một trong hai. (a) Lấy lại bảng màu Android. (b) Giữ bảng màu iOS nếu có lý do (ví dụ chọn tông đậm để biểu tượng trắng đạt tương phản), ghi lý do vào `docs/hoc/iS1-06-danh-muc-mac-dinh.md`, và đổi một trong hai màu xanh lá để `food_dining` và `groceries` phân biệt được.
3. `Core/Sources/Data/CategorySeeder.swift:18` – `UserDefaultsCategorySeedFlag` dùng `@unchecked Sendable` mà không ghi lý do (mục 13.8 của luật). Lead đã kiểm: `UserDefaults` không phải `Sendable` ở Swift 6 nên không bỏ được `@unchecked`, nhưng tài liệu Apple ghi rõ "The UserDefaults type is thread-safe" ([UserDefaults](https://developer.apple.com/documentation/foundation/userdefaults)). Hướng sửa: thêm một dòng chú thích ngay trên khai báo, nêu lý do và link đó. Ví dụ tương tự trong `docs/hoc/iS1-06-danh-muc-mac-dinh.md` (`UserDefaultsOnboardingFlag`) cũng nên có cùng chú thích để iS1-08 làm theo.

### Gợi ý thêm để học (3)
1. Các tên khác lệch Android (xem bảng đối chiếu). Người dùng chọn một bộ tên chung cho cả hai bản; nếu chọn tên Android thì sửa catalog iOS, nếu chọn tên iOS thì báo lead để ghi việc sửa bên Android.
2. `CategorySeeder.swift:28` – `UserDefaults(suiteName:) ?? .standard` lặng lẽ chuyển về UserDefaults thường nếu App Group lỗi, khi đó widget sau này sẽ không đọc được cờ. Nên ghi log khi rơi vào nhánh này.
3. Nếu app bị tắt đúng lúc giữa `save()` và việc bật cờ, lần mở sau sẽ seed thêm một bộ. Khả năng rất thấp; việc gộp danh mục trùng theo `seedKey` đã hẹn ở iS8 sẽ xử lý luôn trường hợp này.

### Điểm làm tốt
1. Test đọc thẳng từ điển parser dùng chung, nên nếu sau này ai thêm danh mục vào từ điển mà quên seed thì test đỏ ngay.
2. Cờ chỉ bật sau khi lưu thành công, và có test cho đúng lỗi mà Android từng ghi lại: xóa danh mục rồi mở lại app thì danh mục không quay lại.
3. Seed lỗi chỉ ghi log, không làm sập app lúc khởi động.

**Kết luận:** Chưa đóng được task. Sửa 3 mục Nên sửa (khoảng 15–20 phút; ngoại lệ của iS1-06 vẫn áp dụng), hoặc người dùng chủ động hoãn mục nào thì ghi vào Nợ kỹ thuật, rồi gọi lead rà lại.

## Lead rà lại lần 1 (2026-12-17)

Chỉ rà phần đã thay đổi sau "Rà soát của lead (2026-12-17)".

Lệnh lead đã chạy trên nhánh `task/iS1-06-danh-muc-mac-dinh` (code chưa commit): `swift format lint --strict` sạch; `swiftlint lint --strict` sạch; `swift test` của Core (Data 27, DesignSystem 6, Model 29, Parser 35, CoreTesting 1) và Features xanh; `xcodebuild` cho simulator `BUILD SUCCEEDED`, không có cảnh báo.

### Các mục lần trước

| Mục | Bằng chứng | Kết quả |
| --- | --- | --- |
| Nên sửa 1: `other_income` trùng tên "Khác" | Catalog: `category.other_income` = "Thu khác" / "Other Income"; test `everySeedKeyHasLocalizedDisplayNameInVietnameseAndEnglish` thêm kiểm 18 tên vi và 18 tên en đều khác nhau (`Core/Tests/DataTests/CategorySeederTests.swift`, `Set(viNames).count`, `Set(enNames).count`) | Đã sửa |
| Nên sửa 2: bảng màu | Người dùng chọn giữ bảng màu iOS; lý do ghi ở `docs/hoc/iS1-06-danh-muc-mac-dinh.md`, quyết định 3 (biểu tượng trắng trên ô màu đặc, tông đậm đạt tương phản). Lead đã đối chiếu: `#1E7A4E`, `#0062CC`, `#8944AB`, `#B25000`, `#C93400`, `#636366` đều có trong `docs/mockup/ios-home.html`, `ios-budget.html`, `ios-transactions.html`. `groceries` đổi sang `#00796B`, tách khỏi `food_dining` (`Core/Sources/Data/DefaultCategories.swift:51`) | Đã sửa |
| Nên sửa 3: lý do cho `@unchecked Sendable` | `Core/Sources/Data/CategorySeeder.swift`, chú thích ngay trên `UserDefaultsCategorySeedFlag`, kèm link tài liệu Apple | Đã sửa |
| Gợi ý 1: tên lệch Android | Người dùng chọn theo Android: 18 tên vi và en giờ khớp `core/ui/src/main/res/values*/strings.xml` | Đã làm |
| Gợi ý 2: log khi App Group lỗi | `CategorySeeder.swift`: `logger.warning` trước khi rơi về `.standard` | Đã làm |
| Gợi ý 3: tắt app giữa lúc lưu và bật cờ | Để iS8 gộp theo `seedKey` | Theo dõi tiếp |

### Bắt buộc sửa (0)

### Nên sửa (0)

### Gợi ý thêm để học (0)

**Kết luận:** Đóng được task.

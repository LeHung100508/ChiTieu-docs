# iS1-06 · Danh mục mặc định và cơ chế seed một lần

## Vì sao cần

Khi người dùng cài mới app, bộ phân tích câu (`Core/Parser`) và các màn hình Onboarding, Nhập nhanh, Danh mục cần sẵn 18 danh mục chuẩn (13 chi, 5 thu) khớp với từ điển `docs/shared/parser/category_keywords.json`. Nếu lưu tên tiếng Việt cứng vào cột `name` trong SwiftData, khi người dùng chuyển ngôn ngữ sang tiếng Anh (NFR-12, FR-35) danh mục mặc định sẽ không đổi tên theo. Đồng thời, nếu mỗi lần mở app lại kiểm tra "thiếu `seedKey` nào thì chèn lại", danh mục mà người dùng đã chủ động xóa sẽ tự mọc lại ngoài ý muốn.

## Khái niệm chính

- **Tách định danh (`seedKey`) và tên hiển thị:** Danh mục mặc định lưu `seedKey` (ví dụ `"food_dining"`) và để `name = ""` (`Category` đã cho phép từ `iS1-01`). Khi hiển thị, nếu `name` có chữ (người dùng đã tự đặt tên mới) thì ưu tiên `name`; ngược lại tra bản dịch từ String Catalog của `Core/Data` theo `seedKey` (dùng [`LocalizedStringResource`](https://developer.apple.com/documentation/foundation/localizedstringresource) với `bundle: .atURL(Bundle.module.bundleURL)` theo chuẩn đã chốt ở `docs/hoc/iS1-05-string-catalog.md`).
- **Tài nguyên trong `Core/Data` (`Bundle.module`):** Theo tài liệu [Localizing package resources](https://developer.apple.com/documentation/xcode/localizing-package-resources), target `Data` trong `Core/Package.swift` cần khai báo `resources: [.process("Resources")]` để SwiftPM biên dịch `Core/Sources/Data/Resources/Localizable.xcstrings` (ngôn ngữ gốc `vi`, khớp `defaultLocalization: "vi"` của package `Core` ở `iS1-05`) vào `Bundle.module` của riêng `Data`.
- **Cờ "đã seed" trong [`UserDefaults(suiteName:)`](https://developer.apple.com/documentation/foundation/userdefaults/init(suitename:)) của App Group:** `UserDefaults(suiteName: AppIdentifiers.appGroupIdentifier)` lưu cặp khóa–giá trị chia sẻ giữa app chính và các extension (widget, shortcut). Vì `init(suiteName:)` trả về `UserDefaults?` (trả `nil` nếu `suiteName` sai hoặc thiếu entitlement), ta bọc cờ `"hasSeededDefaultCategories"` sau một `protocol CategorySeedFlag` (`Sendable`) để unit test tiêm bản giả trong bộ nhớ (in-memory fake) thay vì chạm vào `UserDefaults` thật trên máy.
- **Seed một lần (one-shot seeding):** `CategorySeeder` kiểm tra cờ trước tiên — nếu cờ đã `true` thì thoát ngay mà không đụng tới SwiftData. Chỉ khi cờ là `false`, seeder chèn đủ 18 `CategoryEntity`, gọi [`ModelContext.save()`](https://developer.apple.com/documentation/swiftdata/modelcontext/save()), rồi mới đặt cờ thành `true`. Nhờ lưu xong mới bật cờ, nếu `save()` ném lỗi giữa chừng thì lần mở sau vẫn thử lại được; ngược lại sau khi đã seed thành công, xóa một danh mục rồi gọi seed lần hai sẽ không tạo lại danh mục đã xóa.
- **Đối chiếu 1-1 với từ điển parser trong test:** Đọc thẳng file `docs/shared/parser/category_keywords.json` bằng `#filePath` (cùng kỹ thuật với `ParserTests` ở `iS0-07`) để chứng minh tập `seedKey` của 18 danh mục mặc định bằng đúng các khóa trong từ điển parser cộng `other_expense` (`CategoryDictionary.expenseFallback`).
- **Ghi chú tương lai (CloudKit ở `iS8`):** Khi bật đồng bộ iCloud sau MVP, hai thiết bị cùng cài mới có thể cùng seed 18 danh mục dẫn tới trùng `seedKey`; lúc đó sẽ cần bước gộp bản ghi theo `seedKey` (ngoài phạm vi `iS1-06`).

## Quyết định thiết kế chốt ở iS1-06

1. **Chỗ đặt hàm lấy tên hiển thị (Phương án 1A):** Đặt `Localizable.xcstrings` (ngôn ngữ gốc `vi`, đủ bản `en`) và hàm tra tên hiển thị ngay trong **`Core/Data`** (gồm `DefaultCategories.displayNameResource(for:locale:)` và `extension Model.Category` cung cấp `displayName(locale:)` / `displayNameResource(locale:)`). Cách này giữ đúng luật phụ thuộc (`DesignSystem` không phụ thuộc `Data`), dễ test đối chiếu 18 `seedKey` ngay trong `DataTests`, và từ `iS1-07` mọi Feature đều import `Data` qua Repository.
2. **Chỗ gọi seeder lúc chạy app (Phương án 2A):** Gọi `CategorySeeder.seedIfNeeded(in:flag:)` ngay trong `ChiTieuApp.init()` sau khi mở `modelContainer` thành công (ghi `Logger.error` nếu lỗi chứ không crash app). Nhờ chạy đồng bộ trước khi `ContentView` dựng khung hình đầu tiên, mọi màn hình đều chắc chắn đã có đủ 18 danh mục mà không gặp race condition. Sang `iS1-08`, cờ này có thể gộp vào `UserPreferences`.
3. **Bảng màu 18 danh mục mặc định trên iOS (khác bảng màu Android):** Mockup iOS (`docs/mockup/ios-home.html`, `ios-budget.html`, `ios-transactions.html`) vẽ biểu tượng danh mục **màu trắng trên ô màu đặc**, nên bảng màu iOS chọn toàn bộ tông đậm đạt tương phản WCAG AA trên chữ/icon trắng — giữ đúng 5 màu mockup chính thức (`#1E7A4E` Ăn uống, `#0062CC` Di chuyển, `#B25000` Hóa đơn, `#8944AB` Mua sắm, `#636366` Khác) và đặt `groceries` sang xanh ngọc đậm `#00796B` để tách biệt rõ với `food_dining` (`#1E7A4E`) đứng ngay cạnh. Còn bộ tên hiển thị `vi`/`en` đồng bộ hoàn toàn với Android (gồm `"Thu khác"` / `"Other Income"` tách khỏi `"Khác"` / `"Other"`).

## So với cách cũ bạn quen

| Android / Room (S1-05) | iOS / SwiftData (iS1-06) | Khác biệt chính |
| --- | --- | --- |
| `values/strings.xml` + `values-en/strings.xml` + ánh xạ `when (seedKey) -> R.string.*` | `Core/Sources/Data/Resources/Localizable.xcstrings` + `LocalizedStringResource(..., bundle: .atURL(Bundle.module.bundleURL))` | Dùng một file `.xcstrings` cho cả `vi`/`en`; tra theo khóa có tiền tố rõ ràng (ví dụ `category.food_dining`) |
| `UNIQUE(seed_key)` + `OnConflictStrategy.IGNORE` trong `RoomDatabase.Callback.onCreate` | Cờ `Bool` trong `UserDefaults(suiteName:)` sau `protocol` + kiểm tra cờ trước khi `insert` | SwiftData chuẩn CloudKit không có `@Attribute(.unique)`, và kiểm tra bằng cờ giúp không tạo lại danh mục người dùng đã xóa |
| Icon Material (`Icons.Rounded.*`) + màu ARGB `Long` | Tên biểu tượng SF Symbols (`String`) + màu hex (`"#1E7A4E"`) | Khớp kiểu `icon: String` và `color: String` đã chốt trong `SchemaV1` (`iS1-02`) |

## API và cú pháp cần biết

- `.target(name: "Data", dependencies: ["Model"], resources: [.process("Resources")])`: bật `Bundle.module` cho target `Data`.
- `UserDefaults(suiteName: AppIdentifiers.appGroupIdentifier)`: mở vùng lưu cấu hình chung của App Group.
- `String(localized: LocalizedStringResource(..., locale: locale, bundle: .atURL(Bundle.module.bundleURL)))`: tra bản dịch theo `Locale` cụ thể (kể cả trong unit test).

Ví dụ minh họa (bọc cờ `Bool` sau protocol để test không đụng `UserDefaults` thật, khác bài toán của task):

```swift
public protocol OnboardingFlag: Sendable {
    var hasCompleted: Bool { get }
    func markCompleted()
}

// `@unchecked Sendable` an toàn vì `defaults` là hằng `let` bất biến và tài liệu Apple khẳng định
// `UserDefaults` là thread-safe: https://developer.apple.com/documentation/foundation/userdefaults
public final class UserDefaultsOnboardingFlag: OnboardingFlag, @unchecked Sendable {
    private let defaults: UserDefaults
    public init(defaults: UserDefaults) { self.defaults = defaults }
    public var hasCompleted: Bool { defaults.bool(forKey: "onboarding_done") }
    public func markCompleted() { defaults.set(true, forKey: "onboarding_done") }
}
```

## Lỗi hay gặp

1. **Quên thêm `resources: [.process("Resources")]` cho target `Data` trong `Core/Package.swift`:** Trình biên dịch báo không tìm thấy `Bundle.module` trong `Core/Data`.
2. **Đặt cờ `hasSeeded = true` trước khi gọi `context.save()`:** Nếu `save()` ném lỗi, cờ vẫn bị đánh dấu đã seed nên app chạy tiếp với danh mục rỗng vĩnh viễn.
3. **Seed bằng cách kiểm tra `seedKey` đã có trong DB hay chưa:** Mỗi khi người dùng xóa một danh mục mặc định không dùng tới (ví dụ "Thú cưng"), lần mở app sau danh mục đó sẽ tự mọc lại.
4. **Điền cả `name` lẫn `seedKey` cho danh mục mặc định:** Khi người dùng chuyển sang tiếng Anh, hàm `displayName` thấy `name` khác rỗng sẽ luôn hiện chữ tiếng Việt cũ thay vì tra catalog.

## Đọc thêm

- `UserDefaults.init(suiteName:)`: https://developer.apple.com/documentation/foundation/userdefaults/init(suitename:)
- Localizing package resources: https://developer.apple.com/documentation/xcode/localizing-package-resources
- `LocalizedStringResource`: https://developer.apple.com/documentation/foundation/localizedstringresource
- `ModelContext.save()`: https://developer.apple.com/documentation/swiftdata/modelcontext/save()
- Chuẩn String Catalog đã chốt ở `iS1-05`: `docs/hoc/iS1-05-string-catalog.md`
- Đối chiếu Android `S1-05`: `docs/hoc/S1-05-danh-muc-mac-dinh.md`

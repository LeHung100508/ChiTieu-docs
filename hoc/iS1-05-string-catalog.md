# iS1-05 · String Catalog và đa ngôn ngữ trong Swift Package

## Vì sao cần

Theo NFR-12, mọi chuỗi hiển thị cho người dùng (kể cả nhãn VoiceOver) phải nằm trong tài nguyên bản địa hóa có đủ tiếng Việt (`vi`) và tiếng Anh (`en`), và số tiền đọc theo locale thay vì gắn cứng. Ở `iS0-06`, ba chuỗi trong `Core/DesignSystem` (`AmountText`, `BudgetProgressCard`) đang viết cứng tiếng Việt, còn 4 tên tab trong `ChiTieu/ContentView.swift` chưa có bản tiếng Anh. Dựng nền **String Catalog (`.xcstrings`)** ngay ở `iS1-05` giúp các task tiếp theo (`iS1-06` danh mục mặc định, `iS1-09`–`iS1-12` màn hình) dùng chung một quy chuẩn sạch.

## Khái niệm chính

- **[String Catalog (`.xcstrings`)](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog):** Định dạng JSON quản lý toàn bộ chuỗi đa ngôn ngữ trong một file duy nhất thay cho nhiều cặp `.strings` / `.stringsdict` rời rạc. Xcode tự quét code khi build (nhờ `SWIFT_EMIT_LOC_STRINGS`) để trích xuất khóa mới, theo dõi tỷ lệ dịch và hỗ trợ placeholder (ví dụ `%@`, `%lld`).
- **[`defaultLocalization` trong `Package.swift`](https://developer.apple.com/documentation/xcode/localizing-package-resources):** Khai báo bắt buộc ở cấp `Package(name: ..., defaultLocalization: "vi", ...)` để Swift Package Manager bật hỗ trợ bản địa hóa tài nguyên trong các target thuộc package và sinh ra `Bundle.module`. Nếu thiếu `defaultLocalization`, SwiftPM không biên dịch tài nguyên đa ngôn ngữ cho package.
- **Bẫy `Bundle.main` vs `Bundle.module`:** Trong SwiftUI, `Text("...")` hay `String(localized: "...")` mặc định tìm bản dịch trong **`Bundle.main`** (bundle của app chính). Khi viết code bên trong một **Swift Package** như `Core/DesignSystem`, nếu quên truyền `bundle: .module`, app và `#Preview` vẫn hiện nguyên chuỗi gốc mà **không báo lỗi biên dịch hay lỗi runtime** — chỉ âm thầm không đổi sang tiếng Anh.
- **[`Text(_:bundle:)`](https://developer.apple.com/documentation/swiftui/text) và [`accessibilityLabel(_:)`](https://developer.apple.com/documentation/swiftui/view/accessibilitylabel(_:)) trong SwiftUI:** `Text("...", bundle: .module)` tự động đọc ngôn ngữ từ `@Environment(\.locale)` nên đổi ngôn ngữ tức thì trong `#Preview` khi gắn `.environment(\.locale, Locale(identifier: "en"))`. Ngược lại, `String(localized: "...", bundle: .module)` mặc định tra bản dịch theo ngôn ngữ của tiến trình chứ không đọc `@Environment(\.locale)` của SwiftUI.
- **[`LocalizedStringResource`](https://developer.apple.com/documentation/foundation/localizedstringresource):** Kiểu trì hoãn việc tra bản dịch, mang theo khóa, `table`, `locale` và [`BundleDescription`](https://developer.apple.com/documentation/foundation/localizedstringresource/bundledescription). Dùng rất tiện khi truyền chuỗi từ model/view model sang view hoặc khi viết unit test kiểm tra bản dịch theo `Locale` bất kỳ qua `String(localized: resource)`. Lưu ý `BundleDescription` chỉ có `.main`, `.forClass(_:)` và `.atURL(_:)`, nên trong Swift Package cần truyền `.atURL(Bundle.module.bundleURL)`.
- **Mục chọn ngôn ngữ riêng cho app trong Cài đặt iOS (chuẩn bị cho `iS1-12`):** Theo tài liệu Apple ([Adding support for languages and regions](https://developer.apple.com/documentation/xcode/adding-support-for-languages-and-regions) và [`CFBundleLocalizations`](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundlelocalizations)), ứng dụng khai báo các ngôn ngữ hỗ trợ bằng cách thêm ngôn ngữ (ví dụ `vi`, `en`) trong **Project → Info → Localizations** kèm tài nguyên bản địa hóa (`.xcstrings` được Xcode biên dịch thành các thư mục `.lproj` trong app bundle), hoặc khai báo mảng `CFBundleLocalizations` trong `Info.plist` nếu tự quản lý chuỗi ngoài `.lproj`. Khi người dùng đổi ngôn ngữ riêng cho app, hệ điều hành cập nhật [`Locale.preferredLanguages`](https://developer.apple.com/documentation/foundation/locale/preferredlanguages) cho tiến trình của app. *(Riêng điều kiện chính xác để màn hình Cài đặt iOS hiển thị dòng chọn Ngôn ngữ — thông thường yêu cầu app hỗ trợ từ 2 ngôn ngữ trở lên — hiện **chưa kiểm chứng** trên một trang tài liệu Apple nói trực tiếp; sẽ kiểm nghiệm thực tế trên Simulator/iPhone ở `iS1-12`.)*

## Quyết định chốt ở iS1-05

1. **Ngôn ngữ dự phòng thống nhất là `vi`:** Cả target app (`ChiTieu.xcodeproj` — [`CFBundleDevelopmentRegion`](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundledevelopmentregion) = `vi`, `ChiTieu/Localizable.xcstrings` đặt `"sourceLanguage": "vi"`) lẫn mọi Swift Package (`Core/Package.swift` đặt `defaultLocalization: "vi"`, và các package về sau như `Core/Data` ở `iS1-06` hay `Features`) đều dùng chung tiếng Việt (`vi`) làm ngôn ngữ phát triển / dự phòng. Quyết định này khớp với Android (`values/strings.xml` là tiếng Việt), khớp việc toàn bộ khóa catalog viết bằng tiếng Việt, và tránh trộn hai thứ tiếng trên cùng một màn hình khi máy dùng ngôn ngữ thứ ba ngoài `vi`/`en`.
2. **Dùng hàm `static` trả về `LocalizedStringResource` cho chuỗi cần kiểm thử đơn vị:** Với chữ tĩnh đơn giản trong View thuộc Swift Package có thể dùng `Text("...", bundle: .module)`. Tuy nhiên, với nhãn VoiceOver hoặc chuỗi có định dạng số động cần kiểm chứng tự động trên CI (như `AmountText` và `BudgetProgressCard`), ta tách thành hàm `static` trả về `LocalizedStringResource(..., locale: locale, bundle: .atURL(Bundle.module.bundleURL))` để cả View (`Text(...)` / `.accessibilityLabel(...)`) lẫn unit test (`String(localized:)`) cùng gọi vào một nguồn duy nhất. Các màn hình và package tiếp theo ưu tiên áp dụng thống nhất cách này cho mọi chuỗi cần unit test.

## So với cách cũ bạn quen

| Android (`strings.xml`) | iOS (String Catalog `.xcstrings`) | Khác biệt chính |
| --- | --- | --- |
| Hai file tách biệt `values/strings.xml` và `values-en/strings.xml` | Một file `Localizable.xcstrings` chứa mọi ngôn ngữ | Quản lý tập trung trên bảng của Xcode, tự đánh dấu chuỗi chưa dịch |
| `stringResource(R.string.of_limit, budget)` với `%1$s`, `%2$d` | `Text("trên \(formattedBudget)", bundle: .module)` (khóa trong catalog là `trên %@`, số nguyên là `%lld`) | Viết tự nhiên bằng string interpolation, SwiftUI tự ghép placeholder |
| Mỗi module Gradle có `R.string` riêng, không lo nhầm bundle | Trong Swift Package phải truyền tường minh `bundle: .module` | Quên `bundle: .module` không báo lỗi compile, chỉ im lặng không dịch |
| `AppCompatDelegate.setApplicationLocales(...)` đổi ngôn ngữ trong app | Khai báo ≥ 2 ngôn ngữ cho project và mở trang Cài đặt iOS của app (`iS1-12`) | iOS giao việc chọn ngôn ngữ riêng cho app Settings hệ thống |

## API và cú pháp cần biết

- `Package(name: "Core", defaultLocalization: "vi", ...)`: khai báo ngôn ngữ mặc định cho Swift Package.
- `Text("...", bundle: .module)`: hiển thị chuỗi dịch trong Swift Package, tự ăn theo `@Environment(\.locale)`.
- `.accessibilityLabel(Text("...", bundle: .module))`: gắn nhãn VoiceOver tự đổi theo `@Environment(\.locale)` trong `#Preview` và app thật.
- `amount.formatted(.number.locale(locale))`: định dạng số nguyên có dấu phân cách hàng nghìn theo `locale` cho câu VoiceOver (thay vì in số trần `1000000`).

Ví dụ minh họa (component hiển thị số trang sách trong một Swift Package, khác bài toán của task):

```swift
struct PageCounterView: View {
    @Environment(\.locale) private var locale
    let currentPage: Int
    let totalPages: Int

    var body: some View {
        let formattedTotal = totalPages.formatted(.number.locale(locale))
        Text("Trang \(currentPage) / \(formattedTotal)", bundle: .module)
            .accessibilityLabel(Text("Đang ở trang \(currentPage) trên tổng \(formattedTotal) trang", bundle: .module))
    }
}
```

## Lỗi hay gặp

1. **Quên `bundle: .module` trong Swift Package:** `#Preview` tiếng Việt trông vẫn bình thường nên rất khó phát hiện cho tới khi thử `.environment(\.locale, Locale(identifier: "en"))`.
2. **Dùng `String(localized: "...", bundle: .module)` trong SwiftUI View rồi thử đổi locale ở `#Preview`:** `String(localized:)` đọc ngôn ngữ hệ thống chứ không đọc `@Environment(\.locale)`, khiến `#Preview("English")` vẫn hiện tiếng Việt. Hãy dùng `Text("...", bundle: .module)` (hoặc `LocalizedStringResource(..., locale: locale, bundle: .atURL(Bundle.module.bundleURL))`).
3. **Quên thêm ngôn ngữ `Vietnamese` ở cấp Project (`ChiTieu.xcodeproj` → Info → Localizations):** File `.xcstrings` trong target app chưa có ngôn ngữ `vi` để hệ điều hành nhận diện app hỗ trợ song ngữ.
4. **Dùng `Int` làm placeholder `%@` thay vì `%lld` (hoặc ngược lại):** Trong Swift interpolation, `String` sinh khóa `%@`, còn `Int` sinh khóa `%lld`. Nếu khóa trong `.xcstrings` lệch kiểu placeholder, bản dịch sẽ không khớp.

## Đọc thêm

- Localizing and varying text with a string catalog: https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog
- Localizing package resources: https://developer.apple.com/documentation/xcode/localizing-package-resources
- Adding support for languages and regions: https://developer.apple.com/documentation/xcode/adding-support-for-languages-and-regions
- `LocalizedStringResource`: https://developer.apple.com/documentation/foundation/localizedstringresource
- `LocalizedStringResource.BundleDescription`: https://developer.apple.com/documentation/foundation/localizedstringresource/bundledescription
- `CFBundleDevelopmentRegion`: https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundledevelopmentregion
- `CFBundleLocalizations`: https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundlelocalizations
- `Locale.preferredLanguages`: https://developer.apple.com/documentation/foundation/locale/preferredlanguages

# S1-11 · Cài đặt cơ bản (DataStore & Ngôn ngữ riêng cho ứng dụng)

## Vì sao cần
**Cài đặt cơ bản (`FR-35`)** là nơi người dùng tùy biến 5 thiết lập nền tảng: **chế độ giao diện**, **Dynamic Color**, **ngày bắt đầu tháng tài chính (1–28)**, **ví mặc định**, và **ngôn ngữ riêng cho app (vi/en)**. Riêng phần ngôn ngữ không lưu vào DataStore mà phải dùng chuẩn **Per-App Language** của Android để đồng bộ hai chiều với Cài đặt hệ thống từ Android 13 trở lên và tự đổi tên danh mục mặc định (`seedKey`) theo ngôn ngữ mới.

*(Phần cơ bản về DataStore `UserDataRepository`, `combine` + `stateIn` và UDF Compose xem lại trong [S1-07 · DataStore](./S1-07-datastore.md) và [S1-09 · Màn Ví](./S1-09-man-vi-flow-combine.md).)*

## Khái niệm chính
- **Per-App Language với `locales_config.xml` và `AppCompatDelegate`:**
  - Khai báo danh sách ngôn ngữ hỗ trợ trong `res/xml/locales_config.xml` và gắn `android:localeConfig="@xml/locales_config"` trong `AndroidManifest.xml`.
  - Trên Android 13+ (API 33+), hệ thống dùng `LocaleManager` quản lý ngôn ngữ riêng từng app. Để tương thích ngược xuống `minSdk = 26` (Android 8–12), dùng `AppCompatDelegate.setApplicationLocales()` kết hợp `AppLocalesMetadataHolderService` (`autoStoreLocales = true`) — AndroidX tự chọn `LocaleManager` trên API ≥ 33 và tự bọc context trên API ≤ 32.
  - **Điều kiện bắt buộc trên API ≤ 32:** Activity chính (`MainActivity`) phải kế thừa `AppCompatActivity` thay vì `ComponentActivity`, và theme khởi động trong `themes.xml` phải kế thừa `Theme.AppCompat.*` (ví dụ `Theme.AppCompat.DayNight.NoActionBar`).
- **Ngôn ngữ là "hệ thống" vs chỉ định cụ thể:** `AppCompatDelegate.getApplicationLocales()` trả về `LocaleListCompat`. Nếu `isEmpty == true`, app đang theo ngôn ngữ hệ thống; đặt về hệ thống bằng `LocaleListCompat.getEmptyLocaleList()`.
- **4 cài đặt còn lại đi qua `UserDataRepository`:** `ThemeMode` (`SYSTEM`, `LIGHT`, `DARK`), `useDynamicColor`, `monthStartDay` (`1..28`), và `defaultWalletId` đều đã có sẵn trong DataStore từ `S1-07`. Vì `MainActivity` đang quan sát `userPreferences`, mọi thay đổi có hiệu lực ngay lập tức trên toàn app.
- **Tích hợp màn Ví (`S1-09`) và Danh mục (`S1-10`):** Màn Cài đặt chỉ nhận callback điều hướng (`onNavigateToWallets`, `onNavigateToCategories`, `onNavigateBack`), giữ `feature:settings` độc lập với thư viện Navigation 3 cho tới khi ghép khung ở `S2-01`.

## So với cách cũ bạn quen

| Cũ (`SharedPreferences` + tự bọc `attachBaseContext`) | Mới (`DataStore` + `AppCompatDelegate` + `locales_config`) | Khác biệt chính |
| --- | --- | --- |
| Tự lưu mã `"vi"`/`"en"` vào `SharedPreferences` và ghi đè `Configuration` trong `attachBaseContext` | `AppCompatDelegate.setApplicationLocales` + `autoStoreLocales` | Không tự viết code hack `Resources`; tự đồng bộ với mục Ngôn ngữ trong Cài đặt Android 13+ |
| Phải tự gọi `recreate()` khắp nơi | `AppCompatActivity` tự recreate khi locale thay đổi | Hệ thống tự re-bind toàn bộ `stringResource` (kể cả `seedKey` danh mục) |
| Lưu theme/ngày bắt đầu tháng đồng bộ vào XML prefs | Lưu reactive vào `UserDataRepository` (`Flow<UserPreferences>`) | `MainViewModel` nhận ngay `Flow` mới để đổi `ChiTieuTheme` tức thì |

## API và cú pháp cần biết
- `LocaleListCompat.forLanguageTags("fr")` / `LocaleListCompat.getEmptyLocaleList()`: tạo danh sách locale hoặc reset về ngôn ngữ hệ thống.
- `AppCompatDelegate.setApplicationLocales(locales)` / `AppCompatDelegate.getApplicationLocales()`: cập nhật và đọc locale hiện tại trên main thread.
- `ListItem`, `Switch`, `AlertDialog` / `ModalBottomSheet` (Material 3): dựng danh sách cài đặt chuẩn Android thay cho `PreferenceFragmentCompat` (XML).

```kotlin
fun applyPreferredTag(tag: String?) {
    val locales = if (tag == null) {
        LocaleListCompat.getEmptyLocaleList()
    } else {
        LocaleListCompat.forLanguageTags(tag)
    }
    AppCompatDelegate.setApplicationLocales(locales)
}
```

## Lỗi hay gặp
- **Quên đổi `ComponentActivity` sang `AppCompatActivity`:** trên Android 13+ vẫn đổi ngôn ngữ được nên dễ lọt test, nhưng trên máy Android 8–12 (API 26–32) hàm `setApplicationLocales` không đổi giao diện.
- **Đổi sang `AppCompatActivity` nhưng quên sửa `Theme.ChiTieu` sang `Theme.AppCompat.*`:** app crash ngay lúc mở màn hình với lỗi `IllegalStateException: You need to use a Theme.AppCompat theme`.
- **Cho phép chọn ví đã lưu trữ (`isArchived = true`) làm ví mặc định:** làm lệch luồng Nhập nhanh ở S2; luôn lọc `includeArchived = false`.
- **Cho chọn ngày bắt đầu tháng 29–31:** sẽ sai ở tháng 2; giữ đúng giới hạn `1..28` của `UserPreferences`.

## Đọc thêm
- [Android Developers · Per-app language preferences](https://developer.android.com/guide/topics/resources/app-languages)
- [Đặc tả · FR-35 & Wireframe 10](../wireframe.html#10-cài-đặt-fr-11-fr-30-đến-fr-33-fr-35-fr-36)
- [Tài liệu học · S1-07 DataStore](./S1-07-datastore.md)

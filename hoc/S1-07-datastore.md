# S1-07 · DataStore

## Vì sao cần
App cần lưu các tùy chọn cá nhân nhẹ như ví mặc định, ngày bắt đầu chu kỳ tháng (`FR-35`), chế độ giao diện Sáng/Tối/Theo hệ thống, công tắc Dynamic Color và cờ đã hoàn thành Onboarding (`FR-34`). `SharedPreferences` cũ đọc ghi đồng bộ (dễ gây giật khung hình hoặc ANR khi `QueuedWork` flush lúc chuyển vòng đời) và thiếu luồng phản ứng chuẩn. Preferences DataStore giải quyết trọn vẹn bằng API bất đồng bộ dựa trên Kotlin Coroutines và `Flow`.

## Khái niệm chính
- **Preferences DataStore vs Proto DataStore:** Với 5 cặp khóa–giá trị đơn giản, `androidx.datastore:datastore-preferences` gọn nhẹ hơn Proto DataStore vì không cần khai báo `.proto` hay plugin sinh code protobuf.
- **Đặt model cấu hình ở `core:model`:** Định nghĩa `ThemeMode` (`SYSTEM`, `LIGHT`, `DARK`) và `UserPreferences` (chứa đủ 5 trường với giá trị mặc định) trong `core:model` giúp các module `feature:*`, `:app` và `core:testing` dùng chung mà không kéo dependency DataStore vào tầng domain.
- **Đọc reactive qua `Flow` và xử lý `IOException`:** `dataStore.data` phát ra `Preferences` mỗi khi có thay đổi. Cần gắn `.catch { e -> if (e is IOException) emit(emptyPreferences()) else throw e }` trước `.map { ... }` để lỗi đọc đĩa tạm thời không làm gãy luồng thu thập của UI.
- **Ghi nguyên tử (atomic) bằng `edit`:** Khối `dataStore.edit { prefs -> ... }` đảm bảo đọc–sửa–ghi diễn ra tuần tự, không bị race condition khi nhiều màn hình cùng cập nhật cài đặt. Dùng `prefs.remove(key)` khi muốn đặt lại `defaultWalletId = null`.
- **Dùng `PreferenceDataStoreFactory.create` để dễ test và inject Hilt:** Thay vì delegate `by preferencesDataStore(...)` gắn cứng vào `Context`, dùng `PreferenceDataStoreFactory.create` (kèm `ReplaceFileCorruptionHandler`) trong Hilt `@Singleton` module cho phép unit test tạo `DataStore<Preferences>` độc lập trên `TemporaryFolder` của JUnit mà không đụng lỗi trùng file.

## So với cách cũ bạn quen

| Cũ (`SharedPreferences`) | Mới (Preferences DataStore) | Khác biệt chính |
| --- | --- | --- |
| `prefs.getBoolean(...)`, `apply()` / `commit()` | `dataStore.data.map { ... }`, `suspend fun` gọi `dataStore.edit { ... }` | Bất đồng bộ 100%, không chặn main thread (`NFR-01`) |
| Đăng ký `OnSharedPreferenceChangeListener` thủ công, dễ rò memory | Thu thập trực tiếp `Flow<UserPreferences>` | Tự hủy theo coroutine scope, kết hợp mượt với `StateFlow` |
| Dễ crash/hỏng dữ liệu khi ghi song song | `edit` là transaction nguyên tử + `ReplaceFileCorruptionHandler` | An toàn concurrency và tự phục hồi nếu file bị hỏng |

## API và cú pháp cần biết
- `longPreferencesKey`, `intPreferencesKey`, `booleanPreferencesKey`, `stringPreferencesKey`: tạo khóa có kiểu rõ ràng (`Preferences.Key<T>`).
- `PreferenceDataStoreFactory.create(corruptionHandler, scope, produceFile)`: khởi tạo `DataStore<Preferences>` linh hoạt cho cả Hilt và unit test.
- `dataStore.data`: trả `Flow<Preferences>`, tự emit lại mỗi khi `edit` hoàn tất.
- `dataStore.edit { mutablePrefs -> ... }`: hàm `suspend` cập nhật dữ liệu an toàn theo transaction.

```kotlin
private val SAMPLE_FLAG = booleanPreferencesKey("sample_flag")

val sampleFlow: Flow<Boolean> = dataStore.data
    .catch { if (it is IOException) emit(emptyPreferences()) else throw it }
    .map { prefs -> prefs[SAMPLE_FLAG] ?: false }

suspend fun setSampleFlag(enabled: Boolean) {
    dataStore.edit { prefs -> prefs[SAMPLE_FLAG] = enabled }
}
```

## Lỗi hay gặp
- **Dùng `by preferencesDataStore` trong nhiều instance hoặc nhiều test song song:** ném `IllegalStateException: There are multiple DataStores active for the same file`. Trong test, luôn tạo file mới trong `@Rule val tmpFolder = TemporaryFolder()` với `PreferenceDataStoreFactory.create(scope = backgroundScope, ...)`.
- **Lưu `enum.toString()` hoặc `ordinal` không phòng thủ khi đọc:** đổi tên/thứ tự enum là crash `IllegalArgumentException`; nên map an toàn (`entries.firstOrNull { it.name == raw } ?: ThemeMode.SYSTEM`).
- **Dùng `runTest` nhưng không truyền `backgroundScope` cho `PreferenceDataStoreFactory`:** DataStore chạy coroutine nền vô hạn để lắng nghe file, khiến `runTest` bị treo (`UncompletedCoroutinesError`) khi kết thúc test nếu scope không tự hủy theo `backgroundScope`.
- **Nuốt sạch mọi `Throwable` trong `.catch`:** chỉ nên fallback `emptyPreferences()` với `IOException`, các lỗi lập trình khác phải ném lại để phát hiện sớm.

## Đọc thêm
- [Android Developers · Preferences DataStore](https://developer.android.com/topic/libraries/architecture/datastore#preferences-datastore)
- [Android Developers · DataStore test guidance](https://developer.android.com/topic/libraries/architecture/datastore#testing)
- [Đặc tả · FR-34 và FR-35](../dac-ta-android.html)

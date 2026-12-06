# S1-08 · Onboarding (Compose, ViewModel & UDF)

## Vì sao cần
`S1-08` là màn hình `feature:*` đầu tiên của dự án, kết hợp Jetpack Compose, `@HiltViewModel`, `StateFlow` và luồng dữ liệu một chiều (UDF). Onboarding (`FR-34`) gồm tối đa 3 bước — giới thiệu, tạo ví đầu tiên và thử gõ một câu mẫu — giúp người dùng vào app dùng ngay trong vòng 60 giây mà không cần tạo tài khoản.

## Khái niệm chính
- **Luồng dữ liệu một chiều (UDF) và `UiState` bất biến:** Màn hình nhận duy nhất một `OnboardingUiState` (chỉ bước hiện tại, tên ví, số dư ban đầu, câu mẫu đang thử, bản xem trước nháp, trạng thái lưu/lỗi) và gửi hành động người dùng (`onNext`, `onBack`, `onSkip`, `onFinish`) lên `OnboardingViewModel`.
- **Tách `OnboardingRoute` (stateful) và `OnboardingScreen` (stateless):** `OnboardingRoute` tiêm `@HiltViewModel` qua `hiltViewModel()`, thu thập state bằng `collectAsStateWithLifecycle()`, còn `OnboardingScreen` chỉ nhận state + callback. Nhờ vậy `@Preview` sáng/tối và UI test không cần Hilt hay database thật.
- **Thu thập `StateFlow` an toàn vòng đời:** Dùng `collectAsStateWithLifecycle()` (thay cho `collectAsState()`) để Compose tự dừng thu thập khi app xuống nền.
- **Điều khiển bước bằng state (`AnimatedContent`) và xử lý hoàn tất:** Chuyển đổi giữa 3 bước dựa trên `currentStep` trong `UiState` giúp kiểm tra hợp lệ tên ví ở bước 2 trước khi sang bước 3. Khi lưu xong và đánh dấu `onboardingCompleted = true`, dùng cờ trạng thái trong `UiState` kết hợp `LaunchedEffect` để điều hướng ra khỏi Onboarding mà không bị mất sự kiện khi xoay màn hình.
- **Thử câu mẫu bằng `core:parser` chỉ để xem trước:** Ở bước 3, gọi `VietnameseNormalizer.normalize(...)` và `TransactionParser.parse(...)` với `Clock` được inject để hiển thị nháp (số tiền qua `AmountText`, danh mục qua `ChiTieuChip` + `CategoryNameResources`), **không** lưu giao dịch nháp đó vào Room.

## So với cách cũ bạn quen

| Cũ (XML / LiveData / Dagger 2) | Mới (Compose / StateFlow / Hilt) | Khác biệt chính |
| --- | --- | --- |
| Fragment + XML + nhiều `LiveData.observe(...)` rời | `@Composable` + một `StateFlow<UiState>` + `collectAsStateWithLifecycle()` | Một nguồn trạng thái duy nhất, UI tự cập nhật khi state thay đổi |
| Tạo `ViewModelProvider.Factory` thủ công với Dagger 2 | `@HiltViewModel` + `hiltViewModel()` | Hilt tự inject Repository, `UserDataRepository`, `Clock` vào ViewModel |
| `SingleLiveEvent` phát tín hiệu điều hướng | Cờ trong `UiState` + `LaunchedEffect` | An toàn khi đổi cấu hình (xoay màn hình), không rớt sự kiện |

## API và cú pháp cần biết
- `@HiltViewModel` + `@Inject constructor(...)`: khai báo ViewModel cho Hilt.
- `MutableStateFlow` + `asStateFlow()`: giữ và phát trạng thái UI từ ViewModel.
- `collectAsStateWithLifecycle()`: đọc `StateFlow` trong Composable đúng theo `Lifecycle`.
- `LaunchedEffect(key)`: chạy hành động điều hướng một lần khi cờ hoàn tất chuyển sang `true`.

```kotlin
@Composable
fun StepRoute(
    onFinished: () -> Unit,
    viewModel: StepViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    LaunchedEffect(uiState.isDone) { if (uiState.isDone) onFinished() }
    StepScreen(uiState = uiState, onSubmit = viewModel::submit)
}
```

## Lỗi hay gặp
- **Dùng `var` hoặc list khả biến trong `UiState`:** phá vỡ tính bất biến và làm Compose recomposition thừa; mọi trường trong `UiState` phải là `val`.
- **Hard-code chuỗi tiếng Việt trong Composable hay ViewModel:** vi phạm `NFR-12`; toàn bộ tiêu đề, gợi ý, nhãn nút và thông báo lỗi phải đặt trong `strings.xml` và `values-en/strings.xml` của `feature:onboarding`.
- **Lưu nhầm giao dịch thử ở bước 3 vào database:** tiêu chí `S1-08` chỉ hiện nháp để xem; chỉ lưu ví đầu tiên + đặt làm ví mặc định + đặt `onboardingCompleted = true`.
- **Không truyền `Clock` qua constructor/Hilt:** khiến unit test cho câu thử chứa thời gian tương đối (`"sáng nay"`, `"hôm qua"`) khó cố định kết quả.
- **Bỏ qua khoảng chạm hoặc nhãn truy cập (`NFR-11`):** nút bấm, icon hoặc chip thiếu `contentDescription` / chiều cao tối thiểu 48 dp.

## Đọc thêm
- [Android Developers · State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state)
- [Android Developers · ViewModel & Hilt](https://developer.android.com/training/dependency-injection/hilt-jetpack#viewmodel)
- [Đặc tả · FR-34 và NFR-11, NFR-12, NFR-13](../dac-ta-android.html)
- [Wireframe · Mục 1 Onboarding](../wireframe.html#1-onboarding-fr-34)

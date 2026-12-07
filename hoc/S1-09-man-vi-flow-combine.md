# S1-09 · Màn Ví (combine Flow, LazyColumn & ModalBottomSheet)

## Vì sao cần
Khác với Onboarding chỉ giữ state nhập liệu cục bộ, màn **Quản lý Ví (`FR-23`)** phải hiển thị dữ liệu thật từ nhiều nguồn phản ứng (`Flow` danh sách ví kèm số dư từ Room và `Flow` ví mặc định từ DataStore), cho phép thêm/sửa/lưu trữ ví ngay trên một màn và quản lý danh sách bí danh (`aliases`) để bộ phân tích câu nhận diện ví ở S2.

*(Phần cơ bản về Compose, `@HiltViewModel`, `StateFlow`, `collectAsStateWithLifecycle()` và tách `Route`/`Screen` xem lại trong [S1-08 · Onboarding](./S1-08-onboarding-compose-udf.md).)*

## Khái niệm chính
- **Gộp nhiều nguồn dữ liệu bằng `combine` + `stateIn`:** Màn Ví cần cả danh sách `WalletWithBalance` lẫn `defaultWalletId` trong `UserPreferences`. Dùng `combine(flowA, flowB) { ... }` biến hai luồng độc lập thành một `WalletsUiState` duy nhất, rồi chuyển sang `StateFlow` bằng `stateIn(scope = viewModelScope, started = SharingStarted.WhileSubscribed(STOP_TIMEOUT_MS), initialValue = ...)` để tự ngắt thu thập khi màn hình xuống nền.
- **Tách state danh sách và state hộp thoại thêm/sửa (`editorState`):** Giữ trạng thái form (đang thêm mới hay sửa ví nào, tên, số dư ban đầu, icon, màu, danh sách bí danh, lỗi tên rỗng) trong một `WalletEditorState?` riêng biệt (`null` khi đóng sheet). Khi bấm **+ Thêm ví** hoặc chạm vào một ví, ViewModel mở sheet với dữ liệu tương ứng và cập nhật lại khi bấm Lưu.
- **Danh sách hiệu năng với `LazyColumn` và `key`:** Khi hiển thị danh sách ví có thao tác thêm, sửa, lưu trữ hoặc khôi phục, luôn truyền `key = { it.wallet.id }` vào `items(...)` để Compose theo dõi đúng từng dòng, tránh nhầm animation hoặc tái sử dụng sai trạng thái.
- **Quản lý bí danh (`aliases: List<String>`) và chuẩn hóa khi lưu:** Người dùng nhập từng bí danh (vd. `"vcb"`, `"thẻ"`), cắt khoảng trắng hai đầu, bỏ chuỗi rỗng và loại trùng không phân biệt hoa thường trước khi lưu vào `Wallet.aliases`.
- **Bảo vệ ràng buộc ví mặc định khi lưu trữ:** Vì `DataStore` không tự đồng bộ với `Room`, khi lưu trữ một ví đang là `defaultWalletId`, ViewModel phải chọn một ví hoạt động khác còn lại làm mặc định (hoặc đặt về `null` nếu không còn ví hoạt động nào), tránh lỗi khóa/thiếu ví mặc định ở S2.

## So với cách cũ bạn quen

| Cũ (RecyclerView / nhiều Observer rời) | Mới (LazyColumn / `combine` + `StateFlow`) | Khác biệt chính |
| --- | --- | --- |
| Gọi `observe` hai `LiveData` rồi tự ghép tay trên Fragment | `combine(walletsFlow, prefsFlow) { ... }.stateIn(...)` | Một nguồn `UiState` đồng nhất, không lo lệch nhịp giữa 2 observer |
| Viết `Adapter` + `DiffUtil.ItemCallback` | `LazyColumn { items(items, key = { it.wallet.id }) { ... } }` | Khai báo trực tiếp theo dữ liệu, chỉ định `key` giúp diff tự động |
| Mở `DialogFragment` và truyền kết quả qua `FragmentResultListener` | `WalletEditorState?` trong `UiState` + `ModalBottomSheet` | Mọi tương tác mở/đóng/lưu/lỗi đi qua một ViewModel duy nhất |

## API và cú pháp cần biết
- `combine(flow1, flow2) { a, b -> ... }`: phát giá trị mới mỗi khi một trong các `Flow` nguồn thay đổi.
- `stateIn(scope, started, initialValue)`: biến `Flow` lạnh thành `StateFlow` nóng chia sẻ cho UI.
- `LazyColumn { items(list, key = { it.id }) { item -> ... } }`: danh sách cuộn lười gắn định danh ổn định cho từng phần tử.
- `ModalBottomSheet(onDismissRequest = ..., sheetState = ...)`: sheet nổi của Material 3 cho form thêm/sửa nhanh.

```kotlin
val uiState: StateFlow<CatalogUiState> = combine(
    repo.observeItems(),
    prefsRepo.selectedId,
) { items, selectedId ->
    CatalogUiState.Success(items = items, selectedId = selectedId)
}.stateIn(
    scope = viewModelScope,
    started = SharingStarted.WhileSubscribed(STOP_TIMEOUT_MS),
    initialValue = CatalogUiState.Loading,
)
```

## Lỗi hay gặp
- **Quên truyền `key` trong `LazyColumn`:** khiến animation giật hoặc state của item bị gán nhầm khi lưu trữ/khôi phục một ví ở giữa danh sách.
- **Để `defaultWalletId` trỏ tới ví vừa lưu trữ:** khi sang S2, nháp giao dịch chọn mặc định phải một ví đã bị ẩn.
- **Cho phép sửa làm mất dữ liệu khi không phân biệt ví mới và ví đang sửa:** cần giữ `id = editingId ?: 0L` và giữ nguyên `isArchived` khi cập nhật ví cũ.
- **Hiển thị hàng ví quá chật hoặc thiếu vùng chạm tối thiểu (`NFR-11`):** nút đặt mặc định, nút lưu trữ/khôi phục hoặc nút xóa chip bí danh dưới `48 dp` hay thiếu `contentDescription`.

## Đọc thêm
- [Android Developers · Lists and grids in Compose](https://developer.android.com/develop/ui/compose/lists)
- [Android Developers · Bottom sheets (Material 3)](https://developer.android.com/develop/ui/compose/components/bottom-sheets)
- [Kotlin Coroutines · Flow `combine`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/combine.html)
- [Wireframe · 8. Ví và danh mục](../wireframe.html#8-ví-và-danh-mục-fr-09-fr-23-fr-24)

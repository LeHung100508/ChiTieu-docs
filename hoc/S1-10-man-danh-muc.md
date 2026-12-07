# S1-10 · Màn Danh mục (CategoryNode, Phân cấp 1 cấp & Icon hệ thống)

## Vì sao cần
Khác với Ví là danh sách phẳng, **Màn Danh mục (`FR-24`)** quản lý một cây **tối đa 2 tầng (cha → con 1 cấp)** chia theo hai nhóm **Chi (`EXPENSE`) / Thu (`INCOME`)**, kết hợp 18 danh mục mặc định đa ngôn ngữ (`seedKey`) với danh mục người dùng tự thêm, đồng thời bảo vệ dữ liệu giao dịch khi ẩn hoặc xóa.

*(Phần cơ bản về Compose, UDF, `@HiltViewModel`, `combine` + `stateIn`, `LazyColumn` và `ModalBottomSheet` xem lại trong [S1-08 · Onboarding](./S1-08-onboarding-compose-udf.md) và [S1-09 · Màn Ví](./S1-09-man-vi-flow-combine.md).)*

## Khái niệm chính
- **Cây 1 cấp `CategoryNode` và lọc theo `CategoryType`:** `CategoryRepository.observeCategoryTree()` phát sẵn danh sách cha kèm `children`. Khi đổi tab `Chi` / `Thu` (dùng `SingleChoiceSegmentedButtonRow` của Material 3), ViewModel chỉ lọc các node khớp `selectedType`, rồi render danh mục cha và các danh mục con thụt lề bên dưới với `key = { category.id }` riêng biệt.
- **Ràng buộc `seedKey` vs `name` trong `Category`:** Model [Category](../../core/model/src/main/kotlin/hung/lct/chitieu/core/model/Category.kt) bắt buộc mỗi bản ghi chỉ có **đúng một** trong hai: `seedKey` (18 danh mục mặc định, tra tên song ngữ qua `CategoryNameResources.nameResFor`) hoặc `name` (danh mục người dùng tự tạo). Khi sửa danh mục mặc định, nếu người dùng chỉ đổi icon/màu (hoặc giữ nguyên tên hiển thị), giữ nguyên `seedKey`; chỉ chuyển sang `seedKey = null, name = customName` khi người dùng thực sự đặt tên mới.
- **Bảo toàn cấu trúc tối đa 1 cấp (`parentId`):**
  - Chỉ các danh mục gốc (`parentId == null`, cùng `type`, khác chính danh mục đang sửa) mới hợp lệ làm danh mục cha.
  - Nếu một danh mục cha đã có danh mục con, không cho chọn cha mới cho nó (tránh thành cây 3 tầng) và không cho đổi `CategoryType` (`EXPENSE` ↔ `INCOME`).
- **Phân biệt Ẩn (`isHidden`) và Xóa (`deleteCategoryIfUnused`):**
  - Mọi danh mục đều ẩn/hiện lại được (`setCategoryHidden`) mà không làm mất lịch sử giao dịch cũ.
  - Chỉ xóa được khi `deleteCategoryIfUnused(id)` trả về `true` (không có giao dịch nào trỏ tới và không còn danh mục con). Nếu trả `false`, ViewModel giữ nguyên danh mục và bật thông báo gợi ý người dùng dùng nút **Ẩn** thay thế.

## So với cách cũ bạn quen

| Cũ (ExpandableListView / Adapter lồng) | Mới (`CategoryNode` + `LazyColumn` phẳng có thụt lề) | Khác biệt chính |
| --- | --- | --- |
| Adapter lồng RecyclerView trong RecyclerView | `items(nodes)` + từng `children` vẽ trong `LazyColumn` | Một luồng cuộn duy nhất, không xung đột đo chiều cao, có `key` ổn định |
| `TabLayout` + 2 `Fragment` cho Chi/Thu | `SingleChoiceSegmentedButtonRow` + `selectedType` trong `UiState` | Dùng chung một ViewModel và một sheet thêm/sửa |
| Kiểm tra khóa ngoại ở tầng UI trước khi xóa | Gọi `deleteCategoryIfUnused(id): Boolean` ở repository | Ràng buộc DB nằm trọn ở `core:data` / `core:database` |

## API và cú pháp cần biết
- `SingleChoiceSegmentedButtonRow` + `SegmentedButton`: nút chuyển đổi 2 trạng thái **Chi | Thu** chuẩn Material 3 Expressive.
- `CategoryRepository.observeCategoryTree()`: trả về `Flow<List<CategoryNode>>`.
- `CategoryRepository.deleteCategoryIfUnused(id)`: trả về `false` nếu còn giao dịch hoặc còn danh mục con.

```kotlin
SingleChoiceSegmentedButtonRow(modifier = Modifier.fillMaxWidth()) {
    CategoryType.entries.forEachIndexed { index, type ->
        SegmentedButton(
            selected = selectedType == type,
            onClick = { onSelectType(type) },
            shape = SegmentedButtonDefaults.itemShape(
                index = index,
                count = CategoryType.entries.size,
            ),
        ) {
            Text(text = stringResource(labelFor(type)))
        }
    }
}
```

## Lỗi hay gặp
- **Gán `seedKey` lẫn `name` cùng lúc khi sửa danh mục mặc định:** vi phạm `require` trong `init` của `Category` và làm crash ngay lúc khởi tạo object.
- **Cho phép chọn một danh mục con làm cha hoặc sửa danh mục đã có con thành danh mục con:** phá vỡ giới hạn cây 1 cấp của `FR-24` và khiến danh mục cháu biến mất khỏi `observeCategoryTree()`.
- **Cho phép đổi `EXPENSE` → `INCOME` khi danh mục đã có con hoặc giao dịch:** làm lệch loại giữa cha và con.
- **Đặt `key` trùng giữa danh mục cha và con trong `LazyColumn`:** mọi item cùng dùng `category.id` (duy nhất trong bảng `categories`) mới an toàn.

## Đọc thêm
- [Material 3 Compose · Segmented buttons](https://developer.android.com/develop/ui/compose/components/segmented-button)
- [Đặc tả · FR-24 & Wireframe 8](../wireframe.html#8-ví-và-danh-mục-fr-09-fr-23-fr-24)
- [Tài liệu học · S1-05 Danh mục mặc định](./S1-05-danh-muc-mac-dinh.md)

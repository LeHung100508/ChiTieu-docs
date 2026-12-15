# iS1-03 · Truy vấn SwiftData và kiến trúc đọc dữ liệu

## Vì sao cần

`iS1-02` đã có 5 `@Model` chuẩn CloudKit trong `SchemaV1`. Ở `iS1-03`, ta xây dựng tầng truy vấn trong `Core/Data` (tương đương DAO của Room ở `docs/hoc/S1-03-dao-flow.md`) để tính số dư ví, dựng cây danh mục, lọc giao dịch theo khoảng ngày và cộng dồn tổng chi theo danh mục. Đây cũng là lúc chốt ranh giới dùng `@Query` và cơ chế báo dữ liệu thay đổi cho ViewModel trước khi dựng Repository ở `iS1-07`.

## Khái niệm chính

- **[`FetchDescriptor`](https://developer.apple.com/documentation/swiftdata/fetchdescriptor):** Struct mô tả yêu cầu đọc dữ liệu gồm điều kiện lọc (`predicate`), thứ tự sắp xếp (`sortBy`), giới hạn (`fetchLimit`, `fetchOffset`) và gọi qua [`ModelContext.fetch(_:)`](https://developer.apple.com/documentation/swiftdata/modelcontext/fetch(_:)).
- **[`#Predicate`](https://developer.apple.com/documentation/foundation/predicate):** Macro kiểm tra biểu thức lọc ngay lúc biên dịch (thay chuỗi SQL/NSPredicate). Chỉ hỗ trợ một tập con toán tử/hàm Foundation dịch được sang truy vấn lưu trữ; cần gán giá trị ngoài (như `rawValue` của enum hay mốc `Date`) vào hằng cục bộ trước khi đưa vào `#Predicate`.
- **[`SortDescriptor`](https://developer.apple.com/documentation/foundation/sortdescriptor):** Mô tả thứ tự sắp xếp bằng key-path an toàn kiểu, ví dụ `SortDescriptor(\WalletEntity.createdAt, order: .forward)`.
- **[`@Query`](https://developer.apple.com/documentation/swiftdata/query):** Property wrapper của SwiftUI tự nạp và cập nhật mảng `@Model` khi dữ liệu đổi, nhưng **chỉ dùng được trong `View`** (trên `MainActor`) và làm `View` phụ thuộc trực tiếp vào tầng SwiftData.
- **Tổng hợp số liệu trên SwiftData:** Khác Room viết SQL `SUM(...) GROUP BY` trực tiếp, SwiftData không có API `GROUP BY`/`SUM` tổng quát ở cấp `FetchDescriptor` *(chưa kiểm chứng có API tổng hợp mới trong iOS 26 hay không)*. Cách chuẩn và rõ ràng cho MVP là lọc chặt bằng `#Predicate` (theo `deletedAt == nil`, khoảng ngày `[start, end)`, loại giao dịch) rồi cộng dồn bằng Swift trên kết quả đã lọc.

## Quyết định kiến trúc chốt ở iS1-03

1. **Ranh giới `@Query` vs Repository:** **Feature không dùng `@Query`**, mọi màn hình đều đọc/ghi qua **Repository** (`@ModelActor`, dựng ở `iS1-07`) để không lộ `@Model` ra ngoài `Core/Data`, dễ unit test ViewModel với fake, và tập trung luật nghiệp vụ. Sang `iS1-07`, cân nhắc hạ 5 entity xuống `internal`/`package` và chỉ gắn `.modelContainer` ở app nếu thật sự cần.
2. **Cơ chế báo dữ liệu thay đổi (tương đương `Flow` của Room):** Repository cung cấp [`AsyncStream`](https://developer.apple.com/documentation/swift/asyncstream) phát snapshot struct domain mới mỗi khi dữ liệu thay đổi, kết hợp lắng nghe [`ModelContext.didSave`](https://developer.apple.com/documentation/swiftdata/modelcontext/didsave) qua [`NotificationCenter.Notifications`](https://developer.apple.com/documentation/foundation/notificationcenter/notifications) cho các thay đổi trong app. Với đồng bộ CloudKit: **chưa kiểm chứng** `ModelContext.didSave` có phát khi dữ liệu từ CloudKit tải về hay không (trang tài liệu Apple chỉ nêu thông báo được gửi khi chính `ModelContext` đó lưu xong), sẽ kiểm chứng lại ở `iS8`.
3. **Bản ghi lỗi khi chuyển đổi danh sách:** Vì CloudKit có thể đồng bộ bản ghi trước khi quan hệ tới kịp, hàm truy vấn danh sách dùng `compactMap` + `do/catch`: **bỏ qua bản ghi lỗi**, ghi `Logger.error` chỉ gồm `id` và loại lỗi (**không** ghi số tiền, ghi chú hay câu gốc) để một bản ghi hỏng không làm sập cả màn hình.
4. **Xóa mềm và thứ tự ví:** Mọi `#Predicate` đọc `TransactionEntity` (kể cả tính số dư ví và tổng danh mục) **bắt buộc** lọc `$0.deletedAt == nil`. Danh sách ví luôn sắp xếp ổn định bằng `SortDescriptor(\WalletEntity.createdAt, order: .forward)` (tiêu chí phụ `\WalletEntity.name`).
5. **Danh mục con khi danh mục cha đang ẩn:** Khi truy vấn cây danh mục với `includeHidden == false`, ẩn danh mục cha thì ẩn luôn toàn bộ danh mục con của nó (không hiển thị danh mục con mồ côi). Quy tắc này áp dụng thống nhất cho màn Danh mục (`iS1-11`) và bộ chọn danh mục khi nhập giao dịch (`iS2`).

## So với cách cũ bạn quen

| Android / Room (S1-03) | iOS / SwiftData (iS1-03) | Khác biệt chính |
| --- | --- | --- |
| `@Query("SELECT ... WHERE deleted_at IS NULL")` | `FetchDescriptor` + `#Predicate { $0.deletedAt == nil }` | Biểu thức lọc là Swift có kiểm tra kiểu, không viết chuỗi SQL |
| `ORDER BY w.id ASC` | `SortDescriptor(\WalletEntity.createdAt, order: .forward)` | Khóa `UUID` không có thứ tự tạo nên sắp theo cột `createdAt` |
| `Flow<List<T>>` từ Room DAO | `AsyncStream<[T]>` + `ModelContext.didSave` | Tự kết hợp thông báo lưu với truy vấn lại trên `@ModelActor` |
| SQL `SUM(CASE WHEN ...)` | Lọc bằng `#Predicate` + cộng dồn bằng Swift | Giữ rõ công thức số dư (thu − chi + chuyển đến − chuyển đi) và cộng dồn danh mục con vào cha |

## API và cú pháp cần biết

- `FetchDescriptor<T>(predicate:sortBy:)`: gom điều kiện lọc và mảng `SortDescriptor<T>`.
- `context.fetch(descriptor)`: chạy truy vấn trả về `[T]`.
- Khoảng ngày nửa mở `[start, end)`: `$0.occurredAt >= start && $0.occurredAt < end` (khớp S1-03, không trùng ranh giới 00:00).

Ví dụ minh họa (lọc đơn hàng chưa xóa mềm trong khoảng ngày, khác bài toán của task):

```swift
let statusRaw = OrderStatus.paid.rawValue
let predicate = #Predicate<OrderEntity> { order in
    order.deletedAt == nil && order.statusRawValue == statusRaw
        && order.placedAt >= start && order.placedAt < end
}
let descriptor = FetchDescriptor<OrderEntity>(
    predicate: predicate,
    sortBy: [SortDescriptor(\.placedAt, order: .reverse)]
)
let orders = try context.fetch(descriptor)
```

## Lỗi hay gặp

1. **Gọi `.rawValue` của enum ngay trong `#Predicate`:** Dễ gặp lỗi mở rộng macro; luôn gán `let raw = TransactionType.expense.rawValue` ra biến ngoài trước.
2. **Quên `$0.deletedAt == nil` khi tính số dư ví hoặc tổng danh mục:** Giao dịch đang trong 5 giây xóa mềm vẫn bị tính vào số dư và biểu đồ.
3. **Chỉ cộng giao dịch theo `walletId` khi tính số dư:** Giao dịch `.transfer` ảnh hưởng **hai ví** — trừ ở `walletId` (ví nguồn) và cộng ở `toWalletId` (ví đích).
4. **Cộng nhầm hoặc bỏ sót danh mục con:** Khi tính tổng theo danh mục, giao dịch gắn danh mục con phải được cộng vào chính danh mục con **và** cộng dồn lên danh mục cha (`parentId`); tránh cộng đúp nếu giao dịch đã gắn thẳng vào danh mục cha.

## Đọc thêm

- [Apple Developer – FetchDescriptor](https://developer.apple.com/documentation/swiftdata/fetchdescriptor)
- [Apple Developer – Predicate (`#Predicate`)](https://developer.apple.com/documentation/foundation/predicate)
- [Apple Developer – ModelContext.didSave](https://developer.apple.com/documentation/swiftdata/modelcontext/didsave)
- [Apple Developer – Query (`@Query`)](https://developer.apple.com/documentation/swiftdata/query)
- [Apple Developer – AsyncStream](https://developer.apple.com/documentation/swift/asyncstream)

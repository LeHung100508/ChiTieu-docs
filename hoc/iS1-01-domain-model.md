# iS1-01 · Domain model

## Vì sao cần

Mọi tầng của app iOS (`Core/Data` với SwiftData ở iS1-02, repository `@ModelActor` ở iS1-07, ViewModel `@Observable`, view SwiftUI) cần một bộ kiểu dữ liệu chung, sạch và độc lập ở `Core/Model`. Đặc biệt ở Swift 6, `@Model` và `ModelContext` của SwiftData **không được truyền qua ranh giới actor** — nên domain model dạng `struct` thuần `Sendable` là "cầu nối" bắt buộc để dữ liệu đi an toàn từ tầng database lên `MainActor`.

Thiết kế tổng thể theo cùng mô hình dữ liệu với bản Android (xem lại `docs/hoc/S1-01-domain-model.md` và mục 7 `docs/dac-ta-android.html`). Các khái niệm nền Swift đã học không lặp lại ở đây: `struct`/value type (`iL-03`), `enum` & protocol (`iL-04`), `throws`/typed throws/`Codable` (`iL-05`), `Sendable`/actor isolation (`iL-08`), `Money` và `TransactionType` (`iS0-07`).

## Khái niệm chính

- **Phạm vi và tách biệt tầng:** `Core/Model` chứa 5 thực thể MVP (`Wallet`, `Category`, `Transaction`, `Budget`, `KeywordRule`) cùng các enum phụ trợ (`CategoryType`, `TransactionSource`, `BudgetPeriod`), dùng lại `Money` và `TransactionType` từ `iS0-07`. Target `Model` chỉ `import Foundation`, **không** import `SwiftUI` hay `SwiftData`, và không bật `defaultIsolation(MainActor.self)` trong `Core/Package.swift` để dùng tự do trên mọi actor.
- **Khóa chính `UUID` và `Identifiable`:** Khác Android dùng `Long` tự tăng của Room, iOS dùng `UUID` (quyết định mục 13.5) để tương thích CloudKit không xung đột khóa khi đồng bộ nhiều máy. Mọi thực thể tuân thủ `Identifiable` (`let id: UUID`), `Hashable`, `Sendable` để dùng trực tiếp trong `List`/`ForEach` của SwiftUI và đi xuyên actor.
- **Ép ràng buộc bằng `init throws` thay vì `precondition`:** Trong Kotlin, `init { require(...) }` ném `IllegalArgumentException` và test bắt được dễ dàng. Trong Swift, `precondition(...)` làm **crash hẳn tiến trình** (không bắt được bằng `try`/`catch` hay `#expect(throws:)`). Cách chuẩn Swift để kiểm tra bất biến nghiệp vụ (số tiền > 0, chuyển khoản phải có `toWalletId != walletId`, ngày bắt đầu tháng trong `1...28`, `hitCount >= 0`) là **throwing initializer** (`init(...) throws(DomainError)`) hoặc bọc ràng buộc vào kiểu nhỏ riêng.
- **Raw value ổn định cho `enum`:** Gán raw value `String` tường minh (khớp tên hằng Android, ví dụ `"EXPENSE"`, `"MANUAL"`) để lưu xuống SwiftData (iS1-02) và tương thích chéo file sao lưu JSON giữa Android và iOS (NFR-16).
- **Không lưu giá trị tính được và không hard-code tên danh mục mặc định:** `Wallet` không chứa `balance` (số dư tính từ `initialBalance` + giao dịch ở iS1-03) và không chứa `isDefault` (cài đặt ở iS1-08). `Category` lưu `seedKey: String?` cho danh mục mặc định, tên hiển thị lấy từ String Catalog (iS1-05/iS1-06).

## So với cách cũ bạn quen

| Android / Kotlin (S1-01) | iOS / Swift (iS1-01) | Khác biệt chính |
| --- | --- | --- |
| `data class` với toàn `val` | `public struct` với `let` | Cả hai bất biến, tự sinh `Equatable`/`Hashable`; Swift **không** tự sinh `public init` cho `public struct`, phải tự viết `public init` |
| `obj.copy(name = "Mới")` | Tạo `struct` mới hoặc viết helper | Swift không có `.copy(...)` sinh sẵn; cần lưu ý khi sửa một trường |
| Khóa chính `id: Long = 0` | `public let id: UUID` + `Identifiable` | `UUID` sinh ngay ở client, an toàn cho CloudKit và SwiftUI `ForEach` |
| `init { require(x > 0) { ... } }` | `public init(...) throws(MyError)` | `precondition` làm crash process; `init throws` cho phép bắt lỗi và test bằng `#expect(throws:)` |
| `java.time.Instant` | `Foundation.Date` | `Date` biểu diễn một thời điểm tuyệt đối (tương đương `Instant`, không gắn múi giờ) |
| `@JvmInline value class Money` | `public struct Money` | `struct` ở Swift vốn là value type, đã xây từ `iS0-07` |

## API và cú pháp cần biết

- `Identifiable`: protocol yêu cầu `var id: ID { get }` giúp SwiftUI theo dõi danh tính phần tử ổn định.
- `public init(...) throws(MyError)`: hàm khởi tạo ném lỗi định kiểu (Swift 6), caller buộc phải xử lý bằng `try`.
- `#expect(throws: MyError.invalidWeight) { ... }`: macro của Swift Testing kiểm tra chính xác trường hợp lỗi được ném ra.
- `prefix static func - (value: Self) -> Self`: khai báo toán tử đổi dấu một ngôi (nếu cần bổ sung cho `Money`).

Ví dụ minh họa (bài toán vận chuyển đơn hàng, khác bài toán của task):

```swift
public enum ShipmentError: Error, Equatable, Sendable { case nonPositiveWeight, sameCity }

public struct Shipment: Identifiable, Hashable, Sendable {
    public let id: UUID, fromCity: String, toCity: String, weightGrams: Int
    public init(id: UUID = UUID(), fromCity: String, toCity: String, weightGrams: Int) throws(ShipmentError) {
        guard weightGrams > 0 else { throw .nonPositiveWeight }
        guard fromCity != toCity else { throw .sameCity }
        (self.id, self.fromCity, self.toCity, self.weightGrams) = (id, fromCity, toCity, weightGrams)
    }
}
```

## Lỗi hay gặp

1. **Quên viết `public init` cho `public struct`:** Memberwise initializer do Swift tự sinh chỉ có mức `internal`. Khi target khác (`Data`, `Features`) gọi `Wallet(...)` sẽ báo lỗi biên dịch nếu không khai báo `public init`.
2. **Dùng `precondition` cho ràng buộc cần unit test:** `precondition` dừng hẳn test runner; chỉ dùng cho lỗi lập trình bất khả kháng, còn ràng buộc dữ liệu đầu vào nên dùng `init throws`.
3. **Để `var` bừa bãi hoặc trả về kiểu chưa `Sendable`:** `struct` có `let` là tốt nhất; nếu dùng thuộc tính kiểu chưa `Sendable` (như `NSObject`), Swift 6 sẽ báo lỗi khi truyền qua `@ModelActor`.
4. **Nhét tên tiếng Việt hoặc `Color` của SwiftUI vào `Model`:** Màu trong domain chỉ lưu chuỗi mã hex hoặc khóa token (ví dụ `String`), icon lưu tên SF Symbol (`String`), không `import SwiftUI`.
5. **Quên kiểm tra cả 2 chiều chuyển khoản:** Không chỉ kiểm `toWalletId != nil` khi `.transfer`, mà còn cần chặn `toWalletId == walletId` (tự chuyển cho chính mình) và chặn `toWalletId != nil` khi là `.expense`/`.income`.

## Đọc thêm

- [Apple Developer – Identifiable](https://developer.apple.com/documentation/swift/identifiable)
- [Apple Developer – Swift Testing: Expecting Errors](https://developer.apple.com/documentation/testing/expect(throws:_:sourcelocation:performing:))
- [The Swift Programming Language – Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/)
- [The Swift Programming Language – Error Handling (Typed Throws)](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/errorhandling/)

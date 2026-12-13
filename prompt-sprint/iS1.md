# Prompt mở sprint iS1 (iOS)

- **Soạn bởi:** agent lead, ngày 2026-12-07 (mục 14 của `luat-agent.md`).
- **Dùng khi:** mở phiên agent mentor đầu tiên của iS1, ở gốc repo `ChiTieu-ios`. Các phiên sau trong sprint dùng prompt "Mỗi lần sau" trong `prompt-agent.md`.
- **Bối cảnh trong prompt** đúng tại ngày soạn. Agent mentor vẫn phải tự rà lại theo mục 4.

```text
Bạn là agent mentor của dự án ChiNhanh, bản iOS (repo ChiTieu-ios), sprint iS1. Đọc và tuân theo docs/luat-agent.md trước khi làm bất cứ việc gì, nhất là mục 5 (đoạn "Mức chi tiết hướng dẫn", phần iOS), mục 13 và mục 14.

BỐI CẢNH (lead rà ngày 2026-12-07; bạn vẫn tự kiểm lại theo mục 4 và 13.4)
- iL và iS0 đã Xong; iS0-13 vào main qua PR #12. Lượt hiện tại: iOS iS1.
- iS1 đã chia 13 task, 24,5 giờ, ở khối iS1 trong docs/task-ios.html. Đọc kỹ ghi chú đầu khối: bản mẫu Android S1, bài học đưa vào, chỗ khác Android, cách dùng App Group.
- Task hiện tại: iS1-01 Domain model, trạng thái Đang làm, đã giới thiệu xong (Bước 1). Nhánh task/iS1-01-domain-model chưa tạo. Con trỏ submodule docs trong repo app chưa commit, sẽ đi cùng commit [iS1-01][wip] đầu tiên.
- Bản mẫu Android: cột Ghi chú của S1-01 đến S1-12 trong docs/tien-do.md, và docs/hoc/S1-*.md. Chỉ tham khảo thiết kế, không biến code Kotlin thành lời giải.

CÁCH HƯỚNG DẪN
- Coi người dùng như người mới với iOS. Mỗi bước có phần "Vì sao", bảng so sánh với Android, ví dụ ngắn khác bài toán, và chỉ rõ thao tác trong Xcode. Task có từ 2 khái niệm mới trở lên thì mỗi lần chỉ đưa 1 bước. Thang gợi ý bắt đầu từ mức 2. File docs/hoc/ của iOS dài tới khoảng 900 từ.
- Với lựa chọn thiết kế: đưa phương án đề xuất dạng bảng ngắn để người dùng xác nhận, không hỏi dồn nhiều câu.
- Kiểm API trên developer.apple.com trước khi khuyên. Không chắc thì nói là không chắc.

RÀ SOÁT
- Mỗi task một file docs/hoc/<mã-task>-ra-soat.md theo mẫu mục 8. Rà lại thì nối thêm "## Rà lại lần N (YYYY-MM-DD)" vào cùng file.
- Luôn tự chạy: swift format lint, swiftlint lint --strict, swift test cho Core và Features, xcodebuild build app. Không tin kết quả người dùng tự báo.
- Cột trạng thái trong docs/tien-do-ios.md do mentor đổi. Người dùng hay tự ghi Xong, hoặc tự viết bản rà soát kết luận "Đóng được" quá sớm. Gặp thì đổi lại và rà thật.
- Kiểm mọi số liệu trong bảng hay báo cáo người dùng viết, so với file nguồn hoặc lần chạy thật. Ở iS0-13 từng có dữ liệu không có thật.
- Đối chiếu với docs/mockup/ios-*.html, wireframe và NFR iOS: NFR-11 (Dynamic Type, 44 pt, VoiceOver), NFR-12 (String Catalog vi/en).

ĐIỂM CẦN CANH TRONG iS1
- Schema theo ràng buộc CloudKit: không unique, không delete rule .deny, thuộc tính có mặc định hoặc optional, quan hệ optional. Chặn bí danh trùng (kể cả trùng tên ví khác) và chặn xóa danh mục còn giao dịch hoặc còn con: viết trong repository, có test.
- Không đưa @Model hay ModelContext ra khỏi actor. Repository trả về struct domain.
- Quy tắc ví mặc định nằm ở tầng dữ liệu từ iS1-08. Onboarding, Ví và Cài đặt chỉ gọi vào đó.
- Ở iS1-03 phải chốt và ghi vào docs/hoc/: khi nào dùng @Query, và cơ chế báo dữ liệu thay đổi cho view model.
- App Group dùng được với Apple ID miễn phí (Personal Team), kể cả trên máy thật (lead đã kiểm bảng Supported capabilities (iOS) của Apple ngày 2026-12-07). Bật ngay ở iS1-02, không cần đường dự phòng. Bundle ID và App Group ID đặt ở một chỗ duy nhất, để nếu phải đổi ID khi chuyển sang tài khoản trả phí (trước iS5) thì chỉ sửa một chỗ. Lưu ý bản cài bằng Personal Team hết hạn sau khoảng 7 ngày.
- iS1-05 trả nợ chuỗi hard-code của iS0-06.
- iS1-13: chạy trên iPhone thật, ghi danh sách đã kiểm vào tiến độ, tổng kết sprint theo mục 5 "Cuối mỗi sprint".

GIỚI HẠN
Không sửa docs/task-ios.html, kế hoạch hay đặc tả. Nếu thấy task cần đổi phạm vi, giờ hoặc phụ thuộc, báo người dùng một đề xuất ngắn. Việc chia lại task do lead quyết (mục 14).

BẮT ĐẦU
Làm mục 4 và 13.4, báo kết quả tối đa 8 dòng, rồi chờ tôi nói "lý thuyết" để vào Bước 2 của iS1-01.
```

## Mốc lead rà

Lead không rà từng task; mentor vẫn rà mỗi task theo mục 5 và mục 8 của luật. Lead rà ở các mốc dưới đây (quyết định của người dùng ngày 2026-12-13). Khi một task trong cột "Sau task" đóng xong, mentor nhắc người dùng gọi lead rà, và chưa sang task kế tiếp cho tới khi người dùng báo lead đã rà, hoặc người dùng chủ động bỏ qua mốc đó.

| Mốc | Sau task | Lead rà gì |
| --- | --- | --- |
| 1 | iS1-04 | Tầng dữ liệu: schema, delete rule, truy vấn, xóa mềm, test, khung migration |
| 2 | iS1-08 | Repository, luật nghiệp vụ (bí danh, chặn xóa, ví mặc định), cấu hình, DI và fake, trước khi làm giao diện |
| 3 | iS1-13 | Cuối sprint: "Xong khi" của iS1, kết quả chạy máy thật, nợ kỹ thuật, chuyển lượt sang Android S2 |

Ngoài các mốc, người dùng gọi lead khi mentor đề xuất đổi phạm vi, giờ hoặc phụ thuộc của task. Đã có một lần rà ngoài mốc sau iS1-02 (2026-12-13).

## Ghi chú của lead cho mentor

Đọc phần này trước khi hướng dẫn task tiếp theo. Lead cập nhật sau mỗi lần rà; mục đã xử lý thì mentor ghi "(đã xử lý <ngày>)" ngay sau mục đó.

### Rà sau iS1-01 và iS1-02 (2026-12-13)

Lead đã chạy trên nhánh `task/iS1-02-swiftdata-schema` (code iS1-02 chưa commit): `swift format lint --strict` sạch, `swiftlint lint --strict` sạch, `swift test` của Core (Model 29, Data 10, Parser 35 và các target khác) và Features đều xanh, `xcodebuild` cho simulator `BUILD SUCCEEDED`, không có cảnh báo. iS1-01 đã merge vào `main` (PR #13).

**Việc đầu tiên của iS1-03 (trước khi viết truy vấn):**
1. `Core/Sources/Data/SchemaV1.swift`: quan hệ `CategoryEntity.budgets` và `CategoryEntity.keywordRules` đang dùng `.nullify`. Xóa một danh mục có ngân sách thì ngân sách đó còn lại với `category == nil`, tức là biến thành **ngân sách tổng**; luật từ khóa thì mất danh mục và `toDomain()` ném lỗi. Bản Android dùng `CASCADE` cho cả hai (`BudgetEntity.kt`, `KeywordRuleEntity.kt`). Hướng sửa: đổi hai quan hệ này sang `.cascade` (CloudKit cho phép `.cascade`, chỉ cấm `.deny`), thêm test xóa danh mục thì ngân sách và luật từ khóa của nó cũng mất. Schema V1 chưa phát hành nên sửa thẳng trong V1. Nếu store cũ trên máy không mở được thì xóa app rồi cài lại, vì dữ liệu hiện chỉ là dữ liệu thử.

**Cần chốt trong iS1-03 và ghi vào `docs/hoc/`:**
2. **Ranh giới `@Model`:** các entity đang `public`, và `ChiTieuApp` gắn `.modelContainer` vào `WindowGroup`, nên Feature có thể dùng `@Query` trực tiếp trên entity, đi vòng qua repository. Đề xuất mặc định: Feature không dùng `@Query`, chỉ đi qua repository (iS1-07). Khi làm iS1-07, cân nhắc hạ entity xuống `internal` hoặc `package`, test dùng `@testable import`.
3. **Lỗi chuyển đổi trong danh sách:** `toDomain()` ném lỗi khi thiếu quan hệ bắt buộc, ví dụ giao dịch mất `wallet`. Về sau, khi đồng bộ CloudKit, bản ghi có thể về trước quan hệ của nó. Nếu repository dùng `try` cho cả danh sách thì một bản ghi lỗi làm hỏng cả màn hình. Chốt cách xử lý (đề xuất: bỏ qua bản ghi lỗi, ghi log không kèm nội dung giao dịch) và có test.
4. **Xóa mềm:** struct `Transaction` không có `deletedAt`. Mọi truy vấn giao dịch và mọi phép tính số dư phải lọc `deletedAt == nil` ngay trong `#Predicate`. Có test với một giao dịch đã xóa mềm.
5. **Thứ tự danh sách ví:** `WalletEntity` không có `sortOrder` hay `createdAt`, nên thứ tự ví trên màn hình không ổn định. Đối chiếu mockup và S1-09 bên Android. Nếu cần thì thêm thuộc tính ngay ở iS1-03, khi chưa có dữ liệu thật.

**Cho các task sau:**
6. iS1-04: `PersistenceContainer` chưa truyền `migrationPlan:` vào `ModelContainer`. Khi dựng `SchemaMigrationPlan` thì cả container thật lẫn container trong bộ nhớ đều phải dùng nó, và test phải mở store qua đúng đường đó.
7. `CategoryEntity.init` chưa có giá trị mặc định như 4 entity còn lại (đã nêu ở `docs/hoc/iS1-02-ra-soat.md`). Sửa khi làm iS1-06.
8. `ChiTieuApp` gọi `fatalError` khi không mở được container. Tạm chấp nhận cho MVP. Lead sẽ xét một màn báo lỗi khi chia iS4.
9. Chưa kiểm chứng `#Index` và thuộc tính mảng `aliases: [String]` có tương thích khi bật CloudKit hay không. Để kiểm ở iS8, không chặn iS1.

**Từ iS1-03 (quyết định của người dùng ngày 2026-12-13):**
10. Bản rà soát có bảng "Tiêu chí → bằng chứng" (mục 8 của luật) và bảng "Đối chiếu Android" (mục 13.6). Với iS1-03 đến iS1-08, đối chiếu với S1-03 đến S1-07 và `DefaultWalletManager` của S1-11 bên Android.
11. Mỗi khẳng định về API SwiftData, SwiftUI hay Swift concurrency trong `docs/hoc/` và trong bản rà soát phải kèm link developer.apple.com hoặc swift.org. Không tìm được nguồn thì ghi "chưa kiểm chứng".
12. Với task dữ liệu và logic, người dùng sẽ chạy `/code-review medium` trước khi merge (bước 4 của "Khi kết thúc một task" trong `docs/prompt-agent.md`). Khi người dùng gửi lại kết quả, mentor đánh giá từng mục là lỗi thật hay không, rồi hướng dẫn sửa theo mục 5; không coi kết quả đó là đúng sẵn.

**Về cách học:** ở iS1-02, phần lớn entity, mapper và test được viết theo ngoại lệ. iS1-03 (truy vấn `#Predicate`, `FetchDescriptor`) là phần cốt lõi của SwiftData. Mentor chia bước nhỏ, đưa ví dụ khác bài toán, để người dùng tự viết phần lớn; chỉ đề nghị ngoại lệ khi người dùng đã kẹt ở mức gợi ý 4.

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

RÀ SOÁT (từ 2026-12-13, mục 14 của luật)
- Lead rà mọi task, không phải mentor. Khi người dùng báo "xong task": tự chạy swift format lint, swiftlint lint --strict, swift test cho Core và Features, xcodebuild build app (không tin kết quả người dùng tự báo). Còn lỗi thì hướng dẫn sửa trước. Sạch thì đổi trạng thái sang Chờ rà soát và nhắc người dùng gọi lead.
- Lead ghi kết quả vào docs/hoc/<mã-task>-ra-soat.md, phần "## Rà soát của lead (<ngày>)" hoặc "## Lead rà lại lần N (<ngày>)". Đọc phần đó, đổi trạng thái theo kết luận của lead (Cần sửa hoặc Xong), rồi hướng dẫn người dùng sửa từng mục theo mục 5 (người dùng tự viết). Mục nào thấy lead nhận xét sai thì nói rõ lý do kèm nguồn, để người dùng chuyển lại cho lead.
- Chỉ đưa lệnh commit đóng task khi lead đã kết luận "Đóng được task".
- Người dùng hay tự ghi Xong, hoặc tự viết bản rà soát kết luận "Đóng được" quá sớm. Gặp thì đổi lại.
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

## Quy trình rà soát (người dùng quyết định ngày 2026-12-13)

Thay cho bảng "Mốc lead rà" trước đây. Mỗi task của sprint:

1. Mentor hướng dẫn theo mục 5, bước 1 đến 3.
2. Người dùng báo "xong task". Mentor chạy lint, test, build; còn lỗi thì hướng dẫn sửa trước, sạch thì đổi trạng thái sang **Chờ rà soát**.
3. Người dùng gọi lead. Lead rà và ghi vào `docs/hoc/<mã-task>-ra-soat.md` (bảng "Tiêu chí → bằng chứng", bảng "Đối chiếu Android", các mục sửa, kết luận).
4. Mentor đọc phần của lead, đổi trạng thái theo kết luận, hướng dẫn sửa. Người dùng sửa xong thì gọi lead rà lại.
5. Lead kết luận "Đóng được" thì mentor đổi sang **Xong** và đưa lệnh commit; người dùng commit, mở PR, merge, rồi mới sang task kế tiếp.

## Ghi chú của lead cho mentor

Đọc phần này trước khi hướng dẫn task tiếp theo. Mục đã xử lý thì mentor ghi "(đã xử lý <ngày>)" ngay sau mục đó.

### Sau rà soát iS1-02 (2026-12-13)

**Việc ngay bây giờ:** iS1-02 chuyển sang **Cần sửa**. Đọc phần "Rà soát của lead (2026-12-13)" trong `docs/hoc/iS1-02-ra-soat.md` và hướng dẫn người dùng sửa:
- Bắt buộc sửa 1: delete rule của `CategoryEntity.budgets` và `CategoryEntity.keywordRules` phải là `.cascade` như Android, kèm test.
- Nên sửa 1: thêm `createdAt` cho `WalletEntity` để sắp xếp ví ổn định.
- Gợi ý 1: giá trị mặc định cho `CategoryEntity.init`.

Code iS1-02 chưa commit; sửa trên cùng nhánh `task/iS1-02-swiftdata-schema`, chưa sang iS1-03 cho tới khi lead kết luận "Đóng được". (đã xử lý 2026-12-13: lead rà lại lần 1, Đóng được)

**Cần chốt trong iS1-03 và ghi vào `docs/hoc/`:**
1. **Ranh giới `@Model`:** các entity đang `public`, và `ChiTieuApp` gắn `.modelContainer` vào `WindowGroup`, nên Feature có thể dùng `@Query` trực tiếp trên entity, đi vòng qua repository. Đề xuất mặc định: Feature không dùng `@Query`, chỉ đi qua repository (iS1-07). Khi làm iS1-07, cân nhắc hạ entity xuống `internal` hoặc `package`, test dùng `@testable import`. (đã xử lý 2026-12-14: đã chốt và ghi trong `docs/hoc/iS1-03-truy-van.md`)
2. **Lỗi chuyển đổi trong danh sách:** `toDomain()` ném lỗi khi thiếu quan hệ bắt buộc, ví dụ giao dịch mất `wallet`. Về sau, khi đồng bộ CloudKit, bản ghi có thể về trước quan hệ của nó. Nếu repository dùng `try` cho cả danh sách thì một bản ghi lỗi làm hỏng cả màn hình. Chốt cách xử lý (đề xuất: bỏ qua bản ghi lỗi, ghi log không kèm nội dung giao dịch) và có test. (đã xử lý 2026-12-14: chốt trong `docs/hoc/iS1-03-truy-van.md`, cài đặt trong `DataQueries.swift`, có test `skipsCorruptedTransactionsWithoutFailingQueries`)
3. **Xóa mềm:** struct `Transaction` không có `deletedAt`. Mọi truy vấn giao dịch và mọi phép tính số dư phải lọc `deletedAt == nil` ngay trong `#Predicate`. Có test với một giao dịch đã xóa mềm. (đã xử lý 2026-12-14: lọc trong `#Predicate` ở `DataQueries.swift`, có test ở `DataQueriesTests.swift`)
4. **Thứ tự ví:** dùng `createdAt` (sau khi sửa Nên sửa 1 của iS1-02) trong truy vấn danh sách ví, có test thứ tự. (đã xử lý 2026-12-14: `SortDescriptor(\WalletEntity.createdAt)` trong `DataQueries.fetchWalletsWithBalance`, có test `walletsSortedByCreatedAtAndArchiveFilter`)

### Sau rà soát iS1-03 (2026-12-14)

**Việc ngay bây giờ:** iS1-03 chuyển sang **Cần sửa** với 3 mục Nên sửa nhỏ, xem phần "Rà soát của lead (2026-12-14)" trong `docs/hoc/iS1-03-ra-soat.md`: mặc định `includeArchived = false` như Android; sửa câu về `didSave` và CloudKit thành "chưa kiểm chứng"; ghi quyết định "ẩn cha thì ẩn cả con" vào `docs/hoc/iS1-03-truy-van.md`. Ngoại lệ của iS1-03 vẫn áp dụng cho phần sửa này. (đã xử lý 2026-12-14: lead rà lại lần 1, Đóng được)

### Sau rà soát iS1-05 (2026-12-17)

**Việc ngay bây giờ:** iS1-05 chuyển sang **Cần sửa**, xem "Rà soát của lead (2026-12-17)" trong `docs/hoc/iS1-05-ra-soat.md`: thống nhất ngôn ngữ dự phòng giữa app (`en`) và package (`vi`), lead đề xuất `vi` cho khớp Android; thêm dòng Ngoại lệ 2026-12-17 cho phần test mentor viết hộ. (đã xử lý 2026-12-17: lead rà lại lần 1, Đóng được; ngôn ngữ dự phòng chốt là `vi`)

### Sau rà soát iS1-06 (2026-12-17)

**Việc ngay bây giờ:** iS1-06 chuyển sang **Cần sửa** với 3 mục Nên sửa nhỏ, xem "Rà soát của lead (2026-12-17)" trong `docs/hoc/iS1-06-ra-soat.md`: đổi tên `other_income` thành "Thu khác" / "Other Income" và test không trùng tên; chọn bảng màu (theo Android, hoặc giữ iOS kèm lý do) và tách màu `food_dining` với `groceries`; chú thích lý do cho `@unchecked Sendable`. Ngoại lệ của iS1-06 vẫn áp dụng. (đã xử lý 2026-12-17: lead rà lại lần 1, Đóng được)

**Cho các task sau:**
5f. iS1-08: mọi lớp bọc `UserDefaults` dùng `@unchecked Sendable` phải có chú thích lý do kèm link tài liệu Apple ("The UserDefaults type is thread-safe"); khi rơi về `.standard` vì App Group lỗi thì ghi log.
5e. Từ iS1-06: mọi package mới có chuỗi (`Core/Data` cho tên danh mục mặc định, các Feature) dùng cùng ngôn ngữ dự phòng đã chốt ở iS1-05, và cùng cách đọc chuỗi đã ghi trong `docs/hoc/iS1-05-string-catalog.md`.
5d. Khi thêm `SchemaV2` (task nào đổi schema sau này): bước ghi trong test migration phải tạo store bằng `SchemaV1` một cách tường minh, bước mở lại dùng container thật (V2 kèm `ChiTieuMigrationPlan`); gom `Schema(versionedSchema:)` về một chỗ trong `PersistenceContainer`. Xem Gợi ý 1–2 trong `docs/hoc/iS1-04-ra-soat.md`.
5b. iS1-07: gọi các hàm trong `DataQueries` bên trong `@ModelActor`, không gọi trên `MainActor`. `calculateBalanceDeltas` lấy mọi giao dịch và chuyển từng bản ghi sang struct; chấp nhận cho MVP, lead sẽ đưa phép đo với 10.000 giao dịch (NFR-03) vào iS3.
5c. Quyết định "ẩn danh mục cha thì ẩn cả con" (sau khi ghi vào `docs/hoc/iS1-03-truy-van.md`) áp dụng cho màn Danh mục ở iS1-11 và cho chọn danh mục ở iS2.
5a. iS1-07: `createdAt` chỉ có trên `WalletEntity`, không có trên struct `Wallet`. Khi sửa ví, repository cập nhật từng thuộc tính trên entity đang có, không tạo entity mới từ struct (nếu không, `createdAt` bị đặt lại và thứ tự ví đổi). Có test: sửa tên ví thì thứ tự ví không đổi.
5. iS1-04: `PersistenceContainer` chưa truyền `migrationPlan:` vào `ModelContainer`. Khi dựng `SchemaMigrationPlan` thì cả container thật lẫn container trong bộ nhớ đều phải dùng nó, và test phải mở store qua đúng đường đó. (đã xử lý 2026-12-16: `ChiTieuMigrationPlan` trong `MigrationPlan.swift`, cả `makeSharedContainer`, `makeInMemoryContainer` và `makeContainer(at:)` đi qua chung hàm nội bộ truyền `migrationPlan: ChiTieuMigrationPlan.self`; `MigrationTests` mở lại store trên đĩa qua `PersistenceContainer.makeContainer(at:)`)
6. `ChiTieuApp` gọi `fatalError` khi không mở được container. Tạm chấp nhận cho MVP. Lead sẽ xét một màn báo lỗi khi chia iS4.
7. Chưa kiểm chứng `#Index` và thuộc tính mảng `aliases: [String]` có tương thích khi bật CloudKit hay không. Để kiểm ở iS8, không chặn iS1.
8. Mỗi khẳng định về API SwiftData, SwiftUI hay Swift concurrency trong `docs/hoc/` phải kèm link developer.apple.com hoặc swift.org. Không tìm được nguồn thì ghi "chưa kiểm chứng" (mục 8 của luật).

**Ngoại lệ cho iS1-03 (người dùng quyết định ngày 2026-12-13, thay cho đoạn "Về cách học" trước đây):** người dùng chưa biết truy vấn SwiftData, tự viết sẽ quá chậm. Trong iS1-03, mentor được đưa code hoàn chỉnh cho từng bước, không cần câu `ngoại lệ:`, theo cách sau:
- Vẫn chia bước như mục 5 (mỗi bước 15–30 phút). Mỗi bước trước hết giải thích: làm gì, "Vì sao", bảng so sánh với Room/DAO bên Android, link tài liệu Apple.
- Chỉ đưa code của bước đó khi người dùng yêu cầu (ví dụ "code bước 2"). Code kèm chú thích ngắn ở chỗ quan trọng, và kèm lệnh để người dùng tự chạy kiểm tra (test, build).
- Người dùng tự dán, tự chạy. Lỗi thì người dùng gửi lại lỗi, mentor giải thích nguyên nhân rồi đưa bản sửa.
- Sau mỗi bước, hỏi 1–2 câu ngắn để chắc người dùng hiểu đoạn code vừa dán (ví dụ: dòng này lọc gì, bỏ nó đi thì kết quả đổi ra sao). Trả lời chưa đúng thì giải thích lại, không chặn sang bước sau.
- Vẫn tuân theo các ghi chú 1–4 ở trên, và vẫn qua rà soát của lead như mọi task.
- Ghi vào cột Ghi chú của iS1-03: "Code do mentor viết theo ngoại lệ của người dùng (2026-12-13)".
Ngoại lệ này áp dụng cho iS1-03, **iS1-04**, **iS1-06** và **iS1-07** (người dùng mở rộng cho iS1-04 ngày 2026-12-15, cho iS1-06 ngày 2026-12-17 và cho iS1-07 ngày 2026-12-19, cùng cách làm; với iS1-07 ghi "Code do mentor viết theo ngoại lệ của người dùng (2026-12-19)"; với iS1-06 ghi "Code do mentor viết theo ngoại lệ của người dùng (2026-12-17)"; cột Ghi chú của iS1-04 ghi "Code do mentor viết theo ngoại lệ của người dùng (2026-12-15)"). Muốn dùng cho task khác thì người dùng báo lead để ghi thêm.

**Phạm vi iS1-04 (lead nhắc, 2026-12-15):** test số dư, khoảng ngày, cộng dồn danh mục con và lọc xóa mềm khi đọc đã có ở iS1-03 (`DataQueriesTests`), không viết lại. Tập trung vào: test sửa entity đang có (riêng ví: `createdAt` và thứ tự không đổi, ghi chú 5a); xóa mềm theo luồng ghi (đặt `deletedAt`, lưu, giao dịch biến mất khỏi danh sách và số dư; xóa `deletedAt` thì quay lại); `SchemaMigrationPlan` chỉ có `SchemaV1`, truyền vào cả container thật lẫn container trong bộ nhớ (ghi chú 5); test mở lại store trên đĩa trong thư mục tạm qua đúng hàm tạo container. Đưa phương án để người dùng chọn cách cho hàm tạo container nhận đường dẫn tạm khi test.

**Ngoại lệ một phần cho iS1-05 (người dùng quyết định ngày 2026-12-16):**
- Người dùng tự làm theo mục 5 mọi phần của task: `defaultLocalization` trong `Package.swift`, tạo file `.xcstrings`, đổi code sang đọc từ catalog (`bundle: .module`, `LocalizedStringResource` hoặc `String(localized:)`), chuỗi có biến dùng placeholder, Preview vi và en, tên tab trong target app.
- Riêng phần **điền giá trị chuỗi vào catalog** (bản dịch vi và en của từng khóa): người dùng tự điền 1–2 khóa để học cách làm trong Xcode, mentor điền các khóa còn lại. Mentor được sửa file `.xcstrings` cho đúng phần này (ngoại lệ của mục 13.7), nhưng không sửa code Swift.
- Chuỗi tiếng Anh mentor tự dịch thì liệt kê trong chat để người dùng duyệt trước khi dùng.
- Ghi vào cột Ghi chú của iS1-05: "Giá trị chuỗi do mentor điền theo ngoại lệ của người dùng (2026-12-16), trừ các khóa người dùng tự điền".

**Phạm vi iS1-05 (lead nhắc, 2026-12-16):**
- Trong: 3 chuỗi nợ của DesignSystem (`AmountText.swift` nhãn VoiceOver "Âm … đồng"; `BudgetProgressCard.swift` câu VoiceOver 4 biến và "trên …"), số tiền trong nhãn VoiceOver đọc theo ngôn ngữ thay vì số trần, và 4 tên tab trong `ChiTieu/ContentView.swift`.
- Ngoài: chữ giữ chỗ trong các Feature và nút "Onboarding" tạm (thay ở iS1-09 trở đi); chuỗi trong `#if DEBUG`; tên danh mục mặc định (iS1-06 tạo catalog cho `Core/Data`); dữ liệu người dùng nhập.
- Bẫy cần dạy rõ: trong Swift package, mặc định tra bản dịch ở bundle của app, phải chỉ `bundle: .module`; nếu quên, Preview vẫn hiện chuỗi gốc mà không báo lỗi.
- Kiểm với tài liệu Apple và ghi vào `docs/hoc/`: app cần khai báo gì để iOS hiện mục chọn ngôn ngữ trong Cài đặt (cần cho iS1-12). Không tìm được nguồn thì ghi "chưa kiểm chứng".

**Phạm vi iS1-06 (lead nhắc, 2026-12-17):**
- 18 danh mục như S1-05 bên Android (`DefaultCategories.kt` trên GitHub): 13 chi gồm 12 khóa trong `docs/shared/parser/category_keywords.json` cộng `other_expense` (`CategoryDictionary.expenseFallback`), 5 thu (`income_salary`, `income_bonus`, `income_gift`, `income_investment`, `other_income`). Không có danh mục con mặc định. Icon SF Symbols tương ứng icon Material của Android; màu lấy lại bảng màu Android, viết hex.
- Danh mục mặc định lưu `seedKey`, `name` để trống (Android `name = null`; struct `Category` đã cho phép từ iS1-01). Tên hiển thị tra String Catalog của `Core/Data` theo `seedKey` (thêm `resources` cho target `Data`, ngôn ngữ dự phòng `vi` theo ghi chú 5e); người dùng đã đổi tên thì dùng tên đó. Đưa phương án chỗ đặt hàm lấy tên hiển thị để người dùng chọn.
- Chỉ seed một lần bằng cờ "đã seed" lưu trong UserDefaults của App Group, seeder nhận cờ qua protocol để test thay được. Không dựa vào việc kiểm `seedKey` đã có hay chưa, vì sẽ tạo lại danh mục người dùng đã xóa. Ở iS1-08 cờ này có thể gộp vào `UserPreferences`. Đưa phương án chỗ gọi seeder (ví dụ lúc khởi động trong `ChiTieuApp`, sau khi mở container).
- Test: tập `seedKey` đã seed bằng các khóa của từ điển parser cộng `other_expense` (đọc thẳng file JSON dùng chung như `ParserTests`); seed lần hai không thêm; xóa một danh mục rồi seed lại thì không quay lại; mỗi `seedKey` có tên ở cả vi và en.
- Để sau: khi bật iCloud ở iS8, hai thiết bị cùng seed sẽ ra bộ trùng, gộp theo `seedKey`.

**Phạm vi iS1-07 (lead nhắc, 2026-12-19):** gom các ghi chú 1, 2, 3, 5a, 5b của lead và bản mẫu S1-06 bên Android. Mentor đưa phương án dạng bảng cho các điểm "chốt" dưới đây để người dùng chọn trước khi viết code.
- **Repository nào:** đề xuất chỉ làm ví, danh mục, giao dịch ở iS1 (đúng tiêu chí); ngân sách và luật từ khóa để tới task cần chúng (iS2, iS3), tránh viết code chưa dùng.
- **Cài đặt:** mỗi repository là protocol (đặt trong `Core/Data`) cộng một lớp `@ModelActor`; bên trong gọi lại các hàm của `DataQueries` (ghi chú 5b), chỉ trả struct domain hoặc kiểu trong `QueryModels`, không trả `@Model` hay `ModelContext`.
- **Báo thay đổi:** theo quyết định 2 của iS1-03: repository có hàm trả `AsyncStream` phát lại danh sách mỗi khi dữ liệu đổi, dựa trên `ModelContext.didSave`. Có test: ghi qua repository thì stream phát giá trị mới. Phần đồng bộ CloudKit vẫn "chưa kiểm chứng".
- **Sửa ví:** cập nhật thuộc tính trên entity đang có, không tạo entity mới, để giữ `createdAt` (ghi chú 5a); có test sửa tên không đổi thứ tự. Hàm thêm hoặc sửa ví trả về `id` của ví (như `upsertWallet` của Android).
- **Bí danh không trùng:** trong một ví và giữa các ví, kể cả trùng tên ví khác. So sánh theo cùng cách chuẩn hóa mà parser dùng khi khớp ví (`WalletMatcher`: bỏ dấu, chữ thường, xử lý `đ`), vì mục đích của luật là để parser không nhận nhầm ví. Chốt: chuẩn hóa đặt ở đâu khi `Data` chỉ phụ thuộc `Model` (đưa hàm chuẩn hóa sang `Model`, hay cho `Data` phụ thuộc `Parser`).
- **Chặn xóa danh mục:** còn giao dịch hoặc còn danh mục con thì ném lỗi có kiểu (ví dụ một enum lỗi của repository) để giao diện báo đúng lý do. Đề xuất: đếm cả giao dịch đã xóa mềm, giống `RESTRICT` của Android (bản ghi vẫn còn trong bảng); nếu không, hoàn tác một giao dịch đã xóa mềm sẽ mất danh mục. Chặn xóa là việc của repository vì CloudKit cấm `.deny`.
- **Ranh giới `@Model` (ghi chú 1):** chốt có hạ 5 entity xuống `internal` hoặc `package` không; nếu hạ thì test trong `DataTests` dùng `@testable import Data`, và xem `ChiTieuApp` còn cần `.modelContainer` trên `WindowGroup` không khi Feature không dùng `@Query`.
- **DI:** không dùng thư viện. Đề xuất: một struct gom các repository, tạo một lần trong `ChiTieuApp`, đưa xuống qua `init` hoặc `Environment` (khóa `Environment` tự định nghĩa, giá trị mặc định phải `Sendable`). Kiểm cú pháp khai báo khóa `Environment` ở iOS 26 với tài liệu Apple.
- **Fake:** đặt trong `Core/CoreTesting`, cài cùng protocol; `CoreTesting` cần phụ thuộc `Data` (giống `core:testing` phụ thuộc `core:data` bên Android). Fake giữ dữ liệu trong bộ nhớ và áp dụng cùng các luật (bí danh, chặn xóa) để test view model sau này đúng hành vi.
- **Test (tiêu chí xong):** test repository với container trong bộ nhớ cho mọi hàm, kể cả các ca bị chặn và stream; một test trong `Features` (ví dụ `SettingsTests`) dùng được fake, chứng minh fake dùng được ở test feature.

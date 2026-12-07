# Tiến độ ChiTieu Android

- **Repo GitHub:** https://github.com/LeHung100508/ChiTieu.git
- **Task hiện tại:** iS1 (lượt iOS; task iS1 chưa chia). Android kế tiếp: S2-01, có thể làm song song theo mục 13.3
- **Lượt hiện tại:** iOS iS1 (Android S1 đóng 2026-12-07; lượt sau: Android S2). Ngày 2026-11-12 người dùng đổi thứ tự luân phiên thành iSn ngay sau Sn, để giữ nhịp iOS sau iL. iS0 đóng ngày 2026-11-21, đạt Cổng 1. iL đóng ngày 2026-11-12. S0 đóng ngày 2026-11-01, S0-15 dời sang trước S5. Thứ tự luân phiên xem mục 13.3 của `docs/luat-agent.md`
- **Cập nhật lần cuối:** 2026-12-07

Trạng thái: Chưa làm · Đang làm · Chờ rà soát · Cần sửa · Xong. Quy trình xem `docs/luat-agent.md`.

> File này chỉ là bản ghi phụ. Căn cứ chính để xác định tiến độ là source code và lịch sử git (commit `[Sx-yy]`), xem mục 4 và 9 của luật.

## S0 Tuần 1–2 · Khung dự án và bộ phân tích câu

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S0-01 | Tạo project | 1 | Xong | 2026-10-13 | Đã chốt hung.lct.chitieu, JDK 17, Compose, AGP 9 |
| S0-02 | Version Catalog | 1 | Xong | 2026-10-14 | Đầy đủ thư viện dự kiến, KSP, Hilt, Room, Nav3, bundles |
| S0-03 | Convention plugins | 3 | Xong | 2026-10-14 | Đủ 6 plugin chitieu.*, build-logic, SDK 37, AGP 9 |
| S0-04 | Khung module | 1,5 | Xong | 2026-10-15 | Đủ 15 module (8 core, 6 feature, benchmarks), compileSdk 37, assembleDebug thành công |
| S0-05 | Chất lượng mã | 1 | Xong | 2026-10-19 | Spotless (ktlint), Detekt (Compose rules), ./gradlew check chạy sạch 100% |
| S0-06 | CI | 1,5 | Xong | 2026-10-21 | GitHub Actions một lệnh Gradle, Kover (skipProjects benchmarks), ruleset main bắt buộc PR và check Build & Verify; PR #1 xanh |
| S0-07 | Design system: màu và chữ | 1,5 | Xong | 2026-10-21 | ColorScheme đủ role (kể cả surfaceContainer*) từ #1B6B4A, Roboto Flex đóng gói với 4 weight qua FontVariation, 15 style Typography, Shapes, công tắc Dynamic Color; app dùng ChiTieuTheme chung |
| S0-08 | Design system: component | 1,5 | Xong | 2026-10-23 | AmountText (định dạng theo locale, dấu −, có unit test), ChiTieuChip, SummaryCard (style summaryAmount khớp mockup), CategoryIcon; mỗi component có Preview sáng và tối |
| S0-09 | Bộ câu mẫu | 2 | Xong | 2026-10-24 | 200 câu tại docs/shared/parser/ (version, referenceTime, seedKey, mockWallets kèm bí danh); README có quy tắc giờ trong ngày, ưu tiên bí danh, note; TestCaseDatasetTest kiểm cấu trúc và ràng buộc; CI checkout submodule |
| S0-10 | Parser: chuẩn hóa và tách từ | 1,5 | Xong | 2026-10-24 | VietnameseNormalizer: NFC, regex quét trên câu gốc ra Token (WORD, NUMBER, PUNCTUATION, NEWLINE) kèm vị trí theo raw, chữ thường và bản bỏ dấu từng token; 8 test |
| S0-11 | Parser: số tiền (FR-02) | 2 | Xong | 2026-10-25 | AmountParser đạt 200/200 bộ mẫu (Cổng 1); số phụ sau k/tr chỉ gộp khi viết liền, luật dấu chấm/phẩy theo nhóm 3 chữ số, lọc số điện thoại và số sau từ ngữ cảnh, hiểu số đọc ghép; unit test cho các câu ngoài bộ mẫu |
| S0-12 | Parser: thời gian (FR-03) | 1,5 | Xong | 2026-10-31 | DateTimeParser: giờ động theo Clock, YearMonth.isValidDay chống crash, chống ngày tương lai, hỗ trợ cụm buổi qua/hôm qua/hôm nay; 28 tests; Spotless & Detekt sạch |
| S0-13 | Parser: danh mục và tách khoản (FR-04, FR-07) | 1,5 | Xong | 2026-11-01 | TransactionParser: tách khoản giữa các số tiền, từ điển có dấu (version 1) làm resource main, độ tin cậy cho số tiền/thời gian/danh mục, note cắt từ raw, lan thời gian theo loại mốc; 221/221 khoản đúng cả 4 trường (8 câu chuyển khoản hoãn sang S2-08) |
| S0-14 | Đo parser trên JVM (NFR-02) | 1 | Xong | 2026-11-01 | Rà soát lần 2: Dùng strict Json cho TestDatasetLoader; đo cold start bằng số thực tế kèm lệnh chạy JVM độc lập, ghi Nợ kỹ thuật preload ở S2-05; sau warm-up p95 đạt 0,16 ms (NFR-02 < 50 ms); 100% check pass |
| S0-15 | Tài khoản Google Play | 1 | Chưa làm | | Hoãn theo quyết định của người dùng ngày 2026-11-01: làm khi MVP hoàn thiện (sau Cổng 2, trước S5-01); xem Nợ kỹ thuật |

## S1 Tuần 3–4 · Dữ liệu, ví, danh mục, onboarding

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S1-01 | Domain model | 1 | Xong | 2026-11-23 | Bản mẫu cho iS1. core:model là JVM library; Money (value class, sum), CategoryType riêng; Wallet bỏ type/isDefault (ví mặc định ở DataStore), thêm icon/color; Transaction amount > 0, TransactionSource 5 giá trị (MANUAL tách TEXT); Budget lặp lại mỗi kỳ, chỉ MONTHLY; KeywordRule hitCount theo FR-09; 32 test, rà soát 2 lần |
| S1-02 | Room: entity và schema | 2 | Xong | 2026-11-25 | Bản mẫu cho iS1. 5 bảng MVP + FTS4 (contentEntity, unicode61, auto-sync triggers), 7 FK (RESTRICT/CASCADE/SET_NULL), index ghép & unique seed_key/keyword, cột xóa mềm deleted_at, ngân sách tổng giữ chung bảng budgets (chặn trùng bằng @Transaction ở S1-03/test S1-04), bí danh JSON, 12/12 test, 0 KSP warning, rà soát 4 lần |
| S1-03 | DAO trả về Flow | 2 | Xong | 2026-11-26 | Bản mẫu cho iS1. Chốt: danh mục con cộng dồn vào cha, tính tại repository (S1-06); FR-09 đổi danh mục thì hit_count về 1; upsert theo khóa nghiệp vụ bằng @Transaction (budgets, keyword_rules), không dùng @Upsert trên bảng có unique index ngoài khóa chính. 6 DAO, 15 test, rà soát 3 lần |
| S1-04 | Test DAO và khung migration | 1,5 | Xong | 2026-11-30 | Bản mẫu cho iS1. Room in-memory + Robolectric (@Config sdk 35) + Turbine + MigrationTestHelper (schemas/ là assets của test); 34/34 test, chứng minh FK RESTRICT/CASCADE/SET_NULL, upsert không trùng, FTS trigger. Coroutines 1.11.0: catalog trước ghi 1.11.1, bản này không tồn tại trên Maven Central. Rà soát 1 lần + rà lại |
| S1-05 | Danh mục mặc định | 1,5 | Xong | 2026-11-30 | Bản mẫu cho iS1. 13 chi + 5 thu, seedKey khớp từ điển parser (other_expense là khóa dự phòng), tên vi/en trong resource của core:database, CategorySeeder dùng IGNORE; 39/39 test. Chốt: MVP không có danh mục con mặc định ("Ăn uống › Cà phê" trong mockup là danh mục người dùng tạo); tên "Khác" theo FR-04. Cho S1-06: chỉ seed một lần (không seed mỗi lần mở app vì sẽ tạo lại danh mục đã xóa); chuyển ánh xạ seedKey → StringRes ra khỏi core:database. Rà soát 1 lần + 2 lần rà lại |
| S1-06 | Repository và Hilt | 2 | Xong | 2026-12-04 | Bản mẫu cho iS1. 6 Repository + OfflineFirst*Repository (hàm thuần rollUpCategoryTotals cộng dồn danh mục con vào cha dùng chung với FakeTransactionStatsRepository, minHits = 2 ở KeywordRuleRepository, chặn xóa danh mục còn giao dịch/con ở CategoryRepository, upsertWallet luôn trả id ví); DispatchersModule + DatabaseModule (seed onCreate 1 lần qua Provider) + DataModule (@Binds) + ChiTieuApplication; strings & CategoryNameResources ở core:ui (test đối chiếu tập seedKey với DefaultCategories); 6 Fake*Repository trong core:testing; test: data 13, ui 3, database 37; ./gradlew check --rerun-tasks xanh 100%. Đã xử lý đủ 3 mục Nên sửa sau rà soát lần 1 (ra-soat/S1-06-ra-soat-lan-1.md) |
| S1-07 | DataStore | 1,5 | Xong | 2026-12-05 | Bản mẫu cho iS1. ThemeMode + UserPreferences (monthStartDay 1..28) trong core:model (4 test); UserPreferencesDataSource + DataStoreUserPreferencesDataSource + DataStoreModule (ReplaceFileCorruptionHandler) trong core:datastore (5 test JVM, TemporaryFolder + Turbine); UserDataRepository bọc data source trong core:data, feature chỉ cần core:data; FakeUserDataRepository trong core:testing. Chốt: Dynamic Color mặc định tắt (khớp S0-07), theme mặc định SYSTEM. Nên sửa 1 do agent viết theo ngoại lệ. check + assembleDebug xanh. Rà soát 1 lần + rà lại |
| S1-08 | Onboarding (FR-34) | 3 | Xong | 2026-12-06 | Bản mẫu cho iS1. TimeModule (`@Provides @Singleton Clock`); OnboardingViewModel với enum OnboardingStep: tạo ví, đặt ví mặc định, đặt cờ onboarding; Bỏ qua cũng tạo ví "Tiền mặt" số dư 0 (luôn có ví mặc định); thử lại sau lỗi dùng lại ví đã tạo; nháp câu mẫu parse trên dispatcher Default, không lưu DB. OnboardingRoute/Screen/Steps (Compose UDF, Preview sáng/tối); MainViewModel + MainActivity chọn onboarding hoặc màn chính, áp themeMode và useDynamicColor. 8 test. Tiêu chí "ghi giao dịch đầu tiên trong 60 giây" đo ở cuối S2. Rà soát 2 lần; phần sửa sau lần 2 do agent viết theo ngoại lệ |
| S1-09 | Màn Ví (FR-23) | 2 | Xong | 2026-12-07 | Bản mẫu cho iS1. `WalletsViewModel` (`combine` Room + DataStore + state cục bộ, `WalletsAction`): thêm và sửa ví giữ `id`/`isArchived`; bí danh không trùng trong ví và giữa các ví (so cả tên ví khác); luôn giữ ít nhất một ví hoạt động; lưu trữ ví mặc định thì chuyển mặc định; khôi phục khi mặc định đang null. `WalletScreen` (số dư âm có dấu trừ, huy hiệu Mặc định chỉ hiển thị) + `WalletEditorSheet` + `WalletAppearance`, Preview sáng/tối. 9 test. Rà soát 2 lần; phần sửa sau lần 2 do agent viết theo ngoại lệ. Để ngỏ: quy tắc ví mặc định vào `core:data` (S1-11), cách lấy icon (S1-10) |
| S1-10 | Màn Danh mục (FR-24) | 2 | Xong | 2026-12-07 | Bản mẫu cho iS1. `CategoriesViewModel` (`combine` cây danh mục + state cục bộ, `CategoriesAction`): tab Chi/Thu; thêm/sửa tên, icon, màu, cha; giữ `seedKey` khi không đổi tên; con 1 cấp; khóa đổi loại với danh mục đã có hoặc có con; ẩn/hiện; xóa có hộp thoại xác nhận, repository chặn khi còn giao dịch hoặc con; ô "Màu gốc" cho màu seed ngoài bảng. `material-icons-extended` qua catalog (api trong `core:designsystem`). 6 test. Rà soát 1 lần + rà lại. Để ngỏ: ánh xạ icon vào `core:ui` (S2-04), hành vi ẩn danh mục cha |
| S1-11 | Cài đặt cơ bản (FR-35) | 2 | Xong | 2026-12-07 | Bản mẫu cho iS1. `SettingsViewModel` (`combine` UserPreferences + ví hoạt động + state cục bộ, `SettingsAction`): giao diện, Dynamic Color (tắt dưới API 31), ngày bắt đầu tháng 1–28, ví mặc định; ngôn ngữ riêng qua `AppLanguageManager` (`AppCompatDelegate.setApplicationLocales`, `locales_config`, `autoStoreLocales`, `MainActivity` chuyển sang `AppCompatActivity`). `RadioChoiceDialog<T>` dùng chung. Quy tắc ví mặc định gom vào `DefaultWalletManager` trong `core:data` (4 test Robolectric), Onboarding/Ví/Cài đặt gọi vào đó. Rà soát 1 lần + rà lại. Để ngỏ: icon thanh trạng thái khi app Tối mà hệ thống Sáng (S2-02); dùng `observeEffectiveDefaultWallet` |
| S1-12 | Test ViewModel | 1 | Xong | 2026-12-07 | Bản mẫu cho iS1. Bổ sung `MainViewModelTest` (2 test `StandardTestDispatcher` + Turbine kiểm tra `Loading -> Ready` và phản ứng reactive từ `FakeUserDataRepository`); gắn `core:testing` & Turbine vào `app/build.gradle.kts`. Đủ unit test dùng Turbine + Fake repository cho cả 5 ViewModel của S1: `MainViewModelTest` (2), `OnboardingViewModelTest` (8), `WalletsViewModelTest` (9), `CategoriesViewModelTest` (6), `SettingsViewModelTest` (4) — tổng 29 ViewModel tests. `./gradlew check :app:assembleDebug` xanh 100%. Cuối S1 (đi kèm commit S1-12): gắn tạm màn Cài đặt, Ví, Danh mục vào app (`TempAppContent`, S2-01 thay bằng Navigation 3); agent chạy thử trên Galaxy A52s và sửa 3 lỗi giao diện (theo ngoại lệ). Rà soát: `ra-soat/S1-12-ra-soat-lan-1.md` |

## S2 Tuần 5–6 · Nhập bằng câu từ đầu đến cuối

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S2-01 | Khung app với Navigation 3 | 2,5 | Chưa làm | | |
| S2-02 | Edge-to-edge và predictive back | 1 | Chưa làm | | |
| S2-03 | Cài Roborazzi | 1 | Chưa làm | | |
| S2-04 | Trang chủ: tổng và gần đây | 2,5 | Chưa làm | | |
| S2-05 | Máy trạng thái Nhập nhanh | 2 | Chưa làm | | |
| S2-06 | Ô nhập và thẻ nháp (FR-01, FR-08) | 3 | Chưa làm | | |
| S2-07 | Bộ chọn cho chip | 2 | Chưa làm | | |
| S2-08 | Parser: loại và ví (FR-05, FR-06) | 2 | Chưa làm | | |
| S2-09 | Nhiều khoản, lưu một lần (FR-07) | 1 | Chưa làm | | |
| S2-10 | Giọng nói (FR-13) | 2 | Chưa làm | | |
| S2-11 | Test luồng nhập | 2 | Chưa làm | | |
| S2-12 | Demo và sửa lỗi | 1 | Chưa làm | | |

## S3 Tuần 7–8 · Giao dịch, ngân sách, widget

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S3-01 | Danh sách giao dịch (FR-18) | 2,5 | Chưa làm | | |
| S3-02 | Dữ liệu mẫu 10.000 giao dịch | 0,5 | Chưa làm | | |
| S3-03 | Tìm kiếm FTS (FR-20) | 1,5 | Chưa làm | | |
| S3-04 | Bộ lọc | 1,5 | Chưa làm | | |
| S3-05 | Màn hình sửa (FR-19) | 2,5 | Chưa làm | | |
| S3-06 | Xóa và hoàn tác | 1,5 | Chưa làm | | |
| S3-07 | Ngân sách: dữ liệu | 1,5 | Chưa làm | | |
| S3-08 | Ngân sách: giao diện (FR-25) | 2,5 | Chưa làm | | |
| S3-09 | Activity Nhập nhanh | 1,5 | Chưa làm | | |
| S3-10 | Widget Glance (FR-14) | 3 | Chưa làm | | |
| S3-11 | Danh sách và chi tiết trên tablet | 1,5 | Chưa làm | | |
| S3-12 | Tuyển tester | 0,5 | Chưa làm | | |
| S3-13 | Test và kiểm tra cuộn | 1 | Chưa làm | | |

## S4 Tuần 9–10 · Thống kê và hoàn thiện MVP

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S4-01 | Truy vấn thống kê | 2 | Chưa làm | | |
| S4-02 | State của kỳ thống kê | 1 | Chưa làm | | |
| S4-03 | Biểu đồ | 2,5 | Chưa làm | | |
| S4-04 | Màn Thống kê (FR-27) | 2 | Chưa làm | | |
| S4-05 | Bộ chọn tháng | 1,5 | Chưa làm | | |
| S4-06 | Xuất CSV (FR-30) | 2 | Chưa làm | | |
| S4-07 | Khóa app (FR-32) | 2,5 | Chưa làm | | |
| S4-08 | Khả năng truy cập (NFR-11) | 2 | Chưa làm | | |
| S4-09 | Đa ngôn ngữ (NFR-12) | 1,5 | Chưa làm | | |
| S4-10 | Hiệu năng (NFR-01 đến NFR-03) | 2,5 | Chưa làm | | |
| S4-11 | Rà tổng thể (Cổng 2) | 2 | Chưa làm | | |

## S5 Tuần 11–12, chờ duyệt tuần 13 · Phát hành lên Google Play

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S5-01 | Ký app | 1 | Chưa làm | | |
| S5-02 | R8 và kích thước (NFR-04) | 2 | Chưa làm | | |
| S5-03 | Crashlytics (NFR-05, NFR-08) | 1,5 | Chưa làm | | |
| S5-04 | Chính sách quyền riêng tư | 1,5 | Chưa làm | | |
| S5-05 | Data safety và phân loại nội dung | 1 | Chưa làm | | |
| S5-06 | Trang giới thiệu trên Play | 2 | Chưa làm | | |
| S5-07 | Phát hành tự động | 2 | Chưa làm | | |
| S5-08 | Internal testing | 0,5 | Chưa làm | | |
| S5-09 | Closed testing | 1,5 | Chưa làm | | |
| S5-10 | Sửa lỗi từ tester | 7 | Chưa làm | | |
| S5-11 | Xin quyền Production (tuần 13) | 1 | Chưa làm | | |
| S5-12 | Theo dõi sau phát hành | 1 | Chưa làm | | |

## S6 Tuần 14–15 · AI trên máy và học từ người dùng

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S6-01 | Migration v1.1 | 1 | Chưa làm | | |
| S6-02 | Học từ chỉnh sửa (FR-09) | 2 | Chưa làm | | |
| S6-03 | Tab Từ điển | 1 | Chưa làm | | |
| S6-04 | Gợi ý tự hoàn thành (FR-12) | 3 | Chưa làm | | |
| S6-05 | Kiểm tra Gemini Nano | 1,5 | Chưa làm | | |
| S6-06 | Prompt và schema (FR-10) | 2,5 | Chưa làm | | |
| S6-07 | Đánh giá AI | 1 | Chưa làm | | |
| S6-08 | Hỏi đáp theo luật (FR-29) | 3 | Chưa làm | | |
| S6-09 | Hỏi đáp với Gemini | 2 | Chưa làm | | |
| S6-10 | Test và phát hành nội bộ | 2 | Chưa làm | | |

## S7 Tuần 16–17 · Nhập từ ảnh và lối tắt

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S7-01 | Ô Cài đặt nhanh (FR-15) | 1,5 | Chưa làm | | |
| S7-02 | App shortcuts (FR-15) | 1 | Chưa làm | | |
| S7-03 | Share target (FR-16) | 1,5 | Chưa làm | | |
| S7-04 | OCR ảnh | 2 | Chưa làm | | |
| S7-05 | Đọc màn hình chuyển khoản | 3 | Chưa làm | | |
| S7-06 | Quét hóa đơn (FR-17) | 2 | Chưa làm | | |
| S7-07 | Lấy dòng tổng tiền | 2 | Chưa làm | | |
| S7-08 | Đính kèm ảnh | 2 | Chưa làm | | |
| S7-09 | So sánh kỳ trước (FR-28) | 2 | Chưa làm | | |
| S7-10 | Test và phát hành nội bộ | 2 | Chưa làm | | |

## S8 Tuần 18–19 · Tự động hóa, sao lưu, phát hành v1.1

| Task | Việc | Giờ | Trạng thái | Ngày xong | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| S8-01 | Giao dịch định kỳ: dữ liệu và giao diện | 2,5 | Chưa làm | | |
| S8-02 | Worker định kỳ (FR-21) | 1,5 | Chưa làm | | |
| S8-03 | Quyền và kênh thông báo | 1 | Chưa làm | | |
| S8-04 | Thông báo ngân sách (FR-26) | 1 | Chưa làm | | |
| S8-05 | Nhắc hằng ngày (FR-36) | 1,5 | Chưa làm | | |
| S8-06 | Định dạng file sao lưu (NFR-16) | 1,5 | Chưa làm | | |
| S8-07 | Mã hóa file (NFR-07) | 1,5 | Chưa làm | | |
| S8-08 | Sao lưu lên Google Drive (FR-31) | 3 | Chưa làm | | |
| S8-09 | Khôi phục | 1,5 | Chưa làm | | |
| S8-10 | Ẩn nội dung trong đa nhiệm (FR-33) | 0,5 | Chưa làm | | |
| S8-11 | Test sao lưu và worker | 2 | Chưa làm | | |
| S8-12 | Phát hành v1.1 | 1,5 | Chưa làm | | |

## Nợ kỹ thuật

| Ngày | Task | Mục hoãn | Xử lý trước task |
| --- | --- | --- | --- |
| 2026-10-20 | S0-06 | Cảnh báo ReportingExtension.file(String) của Detekt 1.23.8 | Khi Detekt 2.0 ổn định hoặc trước khi nâng lên Gradle 10 |
| 2026-11-01 | S0-13 | Nhận diện loại chuyển khoản và note null cho 8 câu TRANSFER (tc_117-tc_124) | S2-08 (FR-05, FR-06) |
| 2026-11-01 | S0-14 | Nạp sẵn từ điển ngoài luồng chính khi mở màn Nhập nhanh (do cold start vượt ngưỡng trên JVM mới). Ngày 2026-12-06 (S1-08): onboarding đã parse trên dispatcher Default, nhưng chưa nạp sẵn | S2-05 (đo lại ở S4-10) |
| 2026-11-01 | S0-15 | Tạo tài khoản Google Play và gửi xác minh danh tính (dời theo quyết định của người dùng). Rủi ro: xác minh lâu hoặc bị từ chối sẽ chặn S5-07 | Ngay sau Cổng 2, trước S5-01 |

## Ngoại lệ (agent viết hộ)

| Ngày | Task | Phần được viết hộ | Lý do |
| --- | --- | --- | --- |
| 2026-10-21 | – (tách docs) | Agent chạy lệnh git: subtree split, push lên ChiTieu-docs, tạo nhánh chore/tach-docs, gắn submodule, commit và push nhánh | Người dùng yêu cầu ngoại lệ "chạy lệnh git tách docs" |
| 2026-10-29 | S0-12 | Viết code ParsedDateTime, DateTimeParser và DateTimeParserTest | Người dùng yêu cầu ngoại lệ "ngoại lệ: S0-12" |
| 2026-10-31 | S0-13 | Viết code từ điển category_keywords.json, ClauseSplitter, CategoryClassifier, trích xuất note và unit test | Người dùng yêu cầu ngoại lệ "task này là ngoại lệ, hãy làm cho tôi" |
| 2026-11-01 | S0-14 | Viết test benchmark đo hiệu năng parser trên JVM (NFR-02) và phân tích thống kê p50, p90, p95 | Người dùng yêu cầu ngoại lệ "Ngoại lệ: S0-14" |
| 2026-11-25 | S1-02 | Viết bổ sung unit test cho ConvertersTest (danh sách rỗng, ký tự đặc biệt) và EntityMapperTest (TRANSFER, danh mục tự tạo, KeywordRule có ví) | Người dùng yêu cầu ngoại lệ "ngoại lệ: viết unit test bổ sung cho ConvertersTest và EntityMapperTest" |
| 2026-11-26 | S1-03 | Viết 2 câu @Query tính số dư ví trong WalletDao (observeActiveWalletsWithBalance, observeAllWalletsWithBalance) | Người dùng yêu cầu ngoại lệ vì chưa quen cú pháp SQL subquery |
| 2026-11-30 | S1-05 | Tạo 2 file resource chuỗi tên danh mục mặc định tiếng Việt (`values/strings.xml`) và tiếng Anh (`values-en/strings.xml`) trong `core:database` | Người dùng xác nhận ngoại lệ "ngoại lệ: tạo strings.xml cho danh mục mặc định (Bước 1)" |
| 2026-11-30 | S1-05 | Tạo `DefaultCategories.kt` định nghĩa 18 danh mục mặc định và ánh xạ `seedKey` sang `@StringRes` | Người dùng xác nhận ngoại lệ "ngoại lệ: viết DefaultCategories.kt cho Bước 2" |
| 2026-12-03 | S1-06 | Sửa format xuống dòng `{ return ... }`, bỏ `launch` thừa trong `withContext` và sửa sắp xếp `observeCategoryTotals` cho các `OfflineFirst*Repository` | Người dùng xác nhận ngoại lệ "ngoại lệ: sửa format và dọn logic cho các OfflineFirstRepository ở Bước 3" |
| 2026-12-03 | S1-06 | Viết 6 Fake Repository trong `core:testing` (Bước 4) và 6 unit test cho các Repository trong `core:data` (Bước 5) | Người dùng xác nhận ngoại lệ "ngoại lệ: làm bước 4 và bước 5" |
| 2026-12-05 | S1-07 | Sửa Nên sửa 1: `UserDataRepository` + `OfflineFirstUserDataRepository` trong `core:data`, `@Binds` trong `DataModule`, `FakeUserDataRepository` thay `FakeUserPreferencesDataSource` trong `core:testing`, Gradle (`core:data` dùng `core:datastore`; bỏ ở `core:testing` và `app`) | Người dùng xác nhận ngoại lệ "ngoại lệ: sửa Nên sửa 1 của S1-07 (UserDataRepository, bản cài đặt, @Binds, fake trong core:testing, dọn Gradle)" |
| 2026-12-05 | S1-08 | Tạo 2 file resource chuỗi song ngữ `feature:onboarding` (`values/strings.xml`, `values-en/strings.xml`) cho Bước 1.3 | Người dùng xác nhận ngoại lệ "ngoại lệ: tạo strings.xml cho feature:onboarding (Bước 1.3)" |
| 2026-12-06 | S1-08 | Sửa Bắt buộc 1 và Nên sửa 1–4 sau rà soát lần 2: Bỏ qua tạo ví mặc định; parse trên dispatcher Default và hủy lần parse cũ; thử lại dùng lại ví đã tạo; enum `OnboardingStep`; dọn comment, chuỗi không dùng, import và Gradle; cập nhật `OnboardingViewModelTest` (8 test) | Người dùng xác nhận ngoại lệ "ngoại lệ: sửa toàn bộ Bắt buộc 1 và Nên sửa 1–4 của S1-08" |
| 2026-12-06 | S1-09 | Tạo 2 file resource chuỗi song ngữ `feature:settings` (`values/strings.xml`, `values-en/strings.xml`) cho Bước 1.2 | Người dùng xác nhận ngoại lệ "ngoại lệ: tạo strings.xml cho feature:settings (Bước 1.2)" |
| 2026-12-07 | S1-09 | Sửa Bắt buộc 1–2 và Nên sửa 1–3 sau rà soát lần 2: dấu trừ cho số dư âm; luôn giữ ít nhất một ví hoạt động (UI và ViewModel); chặn bí danh trùng giữa các ví; huy hiệu Mặc định chỉ hiển thị; dọn chuỗi, import, Gradle; cập nhật `WalletsViewModelTest` | Người dùng xác nhận ngoại lệ "ngoại lệ: sửa toàn bộ Bắt buộc 1–2 và Nên sửa 1–3 của S1-09" |
| 2026-12-07 | S1-10 | Thêm chuỗi song ngữ `categories_*` trong `feature:settings` (`values/strings.xml`, `values-en/strings.xml`) cho Bước 1.2 và phần bổ sung sau rà soát (khóa loại khi sửa, dialog xác nhận xóa, đóng thông báo, màu gốc) | Người dùng xác nhận ngoại lệ "ngoại lệ: thêm strings.xml cho màn Danh mục S1-10 (Bước 1.2)" và "ngoại lệ: thêm strings.xml bổ sung cho S1-10" |
| 2026-12-07 | S1-10 | Sửa Bắt buộc 1–2 và Nên sửa 1–3 sau rà soát: khóa đổi loại khi sửa danh mục đã có (`isTypeLocked`); thêm `AlertDialog` xác nhận xóa theo UDF (`RequestDelete`/`ConfirmDelete`/`DismissDeleteDialog`); bỏ `latestNodes` khỏi `combine`; thêm `contentDescription` nút đóng thông báo lỗi; giữ ô Màu gốc (`initialColor`) khi sửa danh mục seed; bỏ import thừa và cập nhật `CategoriesViewModelTest` | Người dùng xác nhận ngoại lệ "ngoại lệ: sửa toàn bộ Bắt buộc 1–2 và Nên sửa 1–3 của S1-10" |
| 2026-12-07 | S1-11 | Làm Bước 1: tạo `locales_config.xml`, khai báo `localeConfig` và `AppLocalesMetadataHolderService` trong `AndroidManifest.xml`, đổi `Theme.ChiTieu` sang `Theme.AppCompat.DayNight.NoActionBar`, đổi `MainActivity` sang `AppCompatActivity`, và thêm chuỗi song ngữ `settings_*` trong `feature:settings` | Người dùng xác nhận ngoại lệ "ngoại lệ: làm Bước 1 của S1-11 (locales_config, MainActivity và strings.xml)" |
| 2026-12-07 | S1-11 | Sửa Nên sửa 1–2 và Gợi ý 3 sau rà soát: tạo `DefaultWalletManager` + 4 test trong `core:data`, cập nhật `OnboardingViewModel`, `WalletsViewModel`, `SettingsViewModel` và các test tương ứng; dùng chuỗi format `settings_month_start_summary` trong `SettingsScreen`; đồng bộ lại ngôn ngữ khi `ON_RESUME` và `OpenDialog` | Người dùng xác nhận ngoại lệ "ngoại lệ: sửa Nên sửa 1, Nên sửa 2 và Gợi ý 3 của S1-11" |
| 2026-12-07 | Cuối S1 (đi kèm S1-12) | Gắn tạm màn Cài đặt, Ví, Danh mục vào app: `app/.../TempAppContent.kt` (enum đích + `rememberSaveable` + `BackHandler`, trang chủ tạm có nút Mở Cài đặt), `MainActivity` gọi `TempAppContent`, `app` phụ thuộc `feature:settings`, chuỗi vi/en, `app_name` `translatable="false"`. S2-01 xóa file này khi làm Navigation 3 | Người dùng yêu cầu ngoại lệ "gắn tạm màn Cài đặt, Ví, Danh mục vào app" để đạt "Xong khi" của S1 trên máy thật |
| 2026-12-07 | Cuối S1 (đi kèm S1-12) | Sửa 3 lỗi giao diện phát hiện khi agent chạy thử trên Galaxy A52s: huy hiệu Mặc định bị bóp dọc (`WalletScreen.kt`, chuyển xuống dưới tên ví); bỏ dấu "+" trùng trong `wallets_add`/`categories_add` (vi, en); icon ví dùng `material-icons-extended` (`AccountBalanceWallet`, `AccountBalance`, `CreditCard`, `Savings`). Lỗi icon thanh trạng thái khi chọn Sáng mà máy Tối để S2-02 | Người dùng chọn "Ngoại lệ cho agent" để sửa lỗi 1–3 trước khi đóng S1 |

## Nhật ký sprint

(Cuối mỗi sprint: kết quả so với "Xong khi", việc tốt, việc chậm, thay đổi cho sprint sau.)

### S1 · 2026-11-22 → 2026-12-07 (khoảng 2,5 tuần, kế hoạch 2 tuần)
- **Kết quả so với "Xong khi":** đạt. Cài app, qua onboarding, tạo được ví và danh mục (qua điều hướng tạm gắn ở cuối sprint); dữ liệu còn nguyên sau khi tắt hẳn rồi mở lại; có test DAO và 29 test ViewModel bằng Turbine. Agent đã chạy thử trên máy thật (Galaxy A52s): điều hướng, lưu dữ liệu, đổi ngôn ngữ, xác nhận xóa, Back đều đúng; 3 lỗi giao diện tìm được đã sửa. Còn để ngỏ: icon thanh trạng thái khi app Sáng mà máy Tối (S2-02).
- **Việc tốt:** nhìn chung mọi việc đều tốt; 12/12 task xong, mỗi task qua rà soát và sửa đủ trước khi đóng.
- **Việc chậm:** gần như mọi task đều mới lạ và khó với người dùng (Room, Hilt, DataStore, Compose UDF, per-app language), nên cần nhiều vòng rà soát; S1-08, S1-09 và phần cuối sprint phải dùng ngoại lệ viết hộ.
- **Thay đổi cho sprint sau:** agent hướng dẫn và giải thích chi tiết hơn, đặc biệt ở bản iOS: coi người dùng như chưa biết gì về iOS.

### S0 · 2026-10-10 → 2026-11-01 (khoảng 3,5 tuần, kế hoạch 2 tuần)
- **Kết quả so với "Xong khi" (Cổng 1):** đạt. CI xanh, `main` được ruleset bảo vệ; parser đúng số tiền 200/200 câu mẫu; theme và component có Preview sáng/tối. 14/15 task xong; S0-15 dời tới sau Cổng 2 (trước S5-01) theo quyết định của người dùng.
- **Việc tốt:** gần như mọi phần của S0 hoàn thiện tốt; người dùng hiểu rõ những gì mình đang làm.
- **Việc chậm:** phần giải thuật của parser (S0-11 đến S0-14), người dùng chưa nắm vững nên làm chậm; S0-12, S0-13, S0-14 phải dùng ngoại lệ viết hộ.
- **Thay đổi cho sprint sau:** mục tiêu của dự án là học kiến trúc và công nghệ mới trên Android và iOS, không đi sâu vào giải thuật. Từ nay, task thiên về giải thuật xử lý ngôn ngữ tự nhiên do agent viết phần giải thuật, giải thích và đặt câu hỏi mở để kiểm tra người dùng đã hiểu (đã ghi vào mục 2 của `luat-agent.md`, đoạn "Task giải thuật", ngày 2026-11-02).

# Phần đã triển khai

Danh sách những gì đã có trong code trên `develop`, kèm các quyết định triển khai cần nhớ khi sửa
module đó. Mỗi mục một tính năng; tra theo mã FR hoặc tên controller. Mục nào không có ở đây thì
coi là chưa có và kiểm tra code trước.

- **Auth.** Gồm đăng xuất và thu hồi token: claim `tv` so với `users.token_version` ở
  `ActiveUserMiddleware` — D48.
- **Schema ban đầu.**
- **Hồ sơ trẻ.** FR-STU-01.
- **Biểu phí, hóa đơn và báo cáo doanh thu.** FR-TUITION-01, FR-TUITION-02, FR-TUITION-03: `GET
  /api/revenue-reports/current`, kỳ là tháng hiện tại theo giờ Việt Nam, `[periodStartUtc,
  periodEndUtc)`; `unpaidInvoiceCount` đếm mọi hóa đơn còn `unpaid`, không lọc theo tháng; dashboard
  FR-DASH-04 gọi lại `ITuitionService.GetRevenueReportAsync()`.
- **Phụ huynh xem hóa đơn của con.** FR-TUITION-05: `GET /api/children/{childId}/invoices` và
  `.../{invoiceId}` trong `TuitionController`, giờ đặt `[Authorize]` ở mức class và `Roles` ở từng
  action; phạm vi lọc qua `child_guardians` theo `sub` ngay trong truy vấn, Service kiểm liên kết
  trước bằng `IChildGuardianRepository.LinkExistsAsync` để tách trẻ ngoài phạm vi (404) với con mình
  chưa có hóa đơn (danh sách rỗng); hóa đơn không thuộc trẻ trên URL → 404; trả `id`, `amount`,
  `description`, `status`, `issuedAtUtc`, mới lập trước, không phân trang.
- **Kế toán ghi nhận thanh toán.** FR-TUITION-06: `POST /api/invoices/{id}/record-payment` trong
  `TuitionController`, chỉ Kế toán, gửi `{ paymentMethod, externalReference }` → 200; hóa đơn không
  tồn tại → 404, đã `paid` → 409; `TuitionRepository.RecordPaymentAsync` chạy `UPDATE invoices ...
  WHERE status = 'unpaid' RETURNING amount` rồi tạo `payments` trong cùng transaction, nên hai yêu
  cầu cùng lúc chỉ một yêu cầu thành công; số tiền lấy từ `RETURNING`, không từ lần đọc trước;
  commit xong mới ghi `invoice_marked_paid`.
- **Mã thanh toán và thông tin chuyển khoản.** FR-TUITION-07, PR #83: `POST /api/invoices` sinh
  `payment_code` bằng `PaymentCodes.Generate()` (`RandomNumberGenerator`, không thử lại khi trùng,
  UNIQUE ở DB chặn), không nhận từ client, không đổi khi `PUT`; `InvoiceResponse` của Kế toán thêm
  `paymentCode`, `ChildInvoiceResponse` của Phụ huynh không đổi. `GET
  /api/children/{childId}/invoices/{invoiceId}/payment-instruction` trong `TuitionController`, chỉ
  Phụ huynh, phạm vi như FR-TUITION-05 (dùng lại `FindInvoiceOfChildForGuardianAsync`): ngoài phạm
  vi → 404, đã `paid` → 409; trả `bankName`, `accountNumber`, `accountName`, `amount`,
  `transferContent` (bằng `paymentCode`), `qrImageUrl`. Tài khoản nhận là record
  `PaymentAccountSettings` đọc từ mục `PaymentAccount` của `appsettings.json` (tài khoản giả,
  Vietcombank BIN 970436), đăng ký singleton; thiếu trường nào thì app dừng lúc khởi động như
  `Jwt:Key`. `qrImageUrl` dựng ở `TuitionService.BuildQrImageUrl`, từng phần mã hóa bằng
  `Uri.EscapeDataString`, số tiền ghi invariant `0.##` nên hóa đơn có số lẻ cho ra `amount` lẻ (chưa
  chặn ở validator FR-TUITION-02).
- **Webhook giao dịch ngân hàng.** FR-TUITION-08 (phần endpoint), PR #96: `POST
  /api/bank-webhooks/transactions` trong `BankWebhooksController`, `[AllowAnonymous]`, không JWT.
  `Filters/BankWebhookSignatureFilter` là authorization filter gắn bằng `[TypeFilter]` (không có dòng
  DI riêng), chạy trước model binding: header `X-Signature` phải đúng một giá trị, đúng 64 ký tự hex
  (hoa hay thường, không nhận tiền tố kiểu `sha256=`), bằng HMAC-SHA256 của nguyên body với khóa
  `BankWebhook:SecretKey`; bật `EnableBuffering`, tính bằng `HMACSHA256.HashDataAsync` rồi tua body
  về đầu, so bằng `CryptographicOperations.FixedTimeEquals`. Thiếu hoặc sai chữ ký, kể cả JSON hỏng
  không chữ ký → 401 cùng một message, lý do và IP chỉ ghi cảnh báo Serilog (không ghi body hay chữ
  ký). Khóa là record `BankWebhookSettings` (byte UTF-8) đăng ký singleton; thiếu hoặc ngắn hơn 32
  byte thì app dừng lúc khởi động như `Jwt:Key`. `[RequestSizeLimit(16 * 1024)]`: body lớn hơn → 413
  khuôn `ApiResponse` qua `GlobalExceptionHandler`, áp trước khi bộ lọc đọc body. `WebhookPolicy` 60
  request/phút theo IP (D54); `OnRejected` chọn message 429 theo policy, login giữ câu cũ. Body sai
  hoặc JSON hỏng có chữ ký → 400, sai Content-Type → 415, sai method → 405; còn lại gọi logic đối soát
  ở mục dưới.
- **Logic tự đối soát giao dịch ngân hàng.** FR-TUITION-08 (phần logic), PR #94: webhook gọi
  `ITuitionService.ReconcileBankTransactionAsync(BankTransactionNotification)` với record
  `(TransactionId, AccountNumber, Amount, Content, TransactionAtUtc)` ở `DTOs/Tuition`. Controller
  dùng record này làm body và gọi tường minh `IValidator<BankTransactionNotification>` (không viết
  validator thứ hai): đủ trường, `transactionId` ≤ 100, `accountNumber` ≤ 30, `content`
  ≤ 500 (cho phép chuỗi rỗng, lưu `NoInvoiceCode`), `amount > 0` tối đa 2 chữ số thập phân,
  `transactionAtUtc` phải kèm múi giờ và không muộn hơn giờ server quá 5 phút. Kết quả
  `BankReconcileOutcome`: `WrongAccount` (khác `PaymentAccount:AccountNumber`, không lưu) → 400;
  `Accepted` → 200 chỉ báo đã nhận (D45), gồm gửi lại, khớp và không khớp. `transactionId` đã có thì
  bỏ qua; hai lần gửi đồng thời do UNIQUE `ix_bank_transactions_transaction_id` chặn,
  `TuitionRepository.ReconcileBankTransactionAsync` bắt `23505`, rollback cả câu UPDATE hóa đơn và trả
  null. Chuẩn hóa nội dung rồi quét chồng lấn mọi chuỗi `HP` + 8 ký tự (regex dựng từ `PaymentCodes`).
  Khớp đúng một hóa đơn: `UPDATE ... WHERE status = 'unpaid' AND amount = <số tiền> RETURNING amount`,
  tạo `payments` theo đường 2 của D21 (`paid_at` = `transaction_at`, `recorded_by_user_id` rỗng), lưu
  cùng transaction với `bank_transactions`; commit xong ghi `invoice_marked_paid`, actor rỗng, `detail`
  `SecurityEventDetails.BankAuto` (`bank_auto`).
- **Kế toán đối soát giao dịch ngân hàng.** FR-TUITION-09, PR #99: `BankTransactionsController`
  riêng (route `api/bank-transactions`), `[Authorize(Roles = Roles.Accountant)]` ở mức class, gọi
  qua `ITuitionService` / `TuitionRepository`. `GET /api/bank-transactions?status=`: không phân
  trang, mới nhất trước theo `transactionAtUtc` rồi `id`; `status` khác `Matched` / `Unmatched` /
  `Dismissed` (phân biệt hoa thường) → 400. Response `BankTransactionResponse` theo D45: `id`,
  `transactionId`, `amount`, `content`, `transactionAtUtc`, `status`, `unmatchedReason` (giữ nguyên
  sau khi xử lý), `resolutionNote`, `resolvedAtUtc`, `invoiceId`, `invoicePaymentCode`,
  `invoiceDescription`, `invoiceChildFullName` (bốn trường cuối null khi chưa khớp); không có
  `accountNumber`. `POST .../{id}/match` gửi `{ invoiceId }`: thiếu → 400; giao dịch hoặc hóa đơn
  không tồn tại → 404; giao dịch đã xử lý, hóa đơn đã `paid`, lệch số tiền → 409, mỗi lý do một
  message. `POST .../{id}/dismiss` gửi `{ note }`: bắt buộc, ≤ 500 ký tự đo sau Trim, lưu bản đã
  trim; không đổi hóa đơn, không ghi `security_events`. Service đọc trước để chọn 404/409 (kết quả
  `BankTransactionOutcome`), rồi repository ghi bằng câu UPDATE có điều kiện: gán là `UPDATE
  invoices ... WHERE status = 'unpaid' AND amount = ... RETURNING amount`, rồi `ExecuteUpdate` giao
  dịch `WHERE status = 'Unmatched'`, rồi tạo `payments` đường 3 (`BankTransfer`, `external_reference`
  = `transaction_id`, `paid_at` = `transaction_at`, `recorded_by_user_id` = Kế toán) trong một
  transaction, khóa hóa đơn trước giao dịch; câu nào không khớp dòng nào thì rollback → 409 "vừa
  được xử lý ở nơi khác" (đánh dấu thua đồng thời trả message "đã được xử lý"). Cả hai lưu
  `resolved_by_user_id` từ `sub` và `resolved_at` giờ server. Gán xong ghi `invoice_marked_paid`,
  actor là Kế toán, `detail` `SecurityEventDetails.BankMatched` (`bank_matched`).
- **Lập hóa đơn hàng loạt.** FR-TUITION-10, PR #102: `POST /api/invoices/bulk/preview` và `POST
  /api/invoices/bulk` trong `TuitionController`, chỉ Kế toán, body chung `{ tuitionFeeId,
  description, amount, scope: { type, id } }`. `type` là một trong `InvoiceBulkScopeTypes` (`class`,
  `gradeLevel`, `school`, phân biệt hoa thường); `id` là chuỗi: Guid của lớp, id khối dạng `"2"`
  (gửi số → 400), không gửi khi `school`. Mô tả, số tiền như FR-TUITION-02; sai hình dạng → 400;
  biểu phí, lớp hoặc khối không tồn tại → 404 (lớp đã lưu trữ vẫn là tồn tại). Chỉ tính trẻ ở lớp có
  `archived_at_utc` rỗng; trẻ đã có hóa đơn cùng mô tả (so sau `Trim`, phân biệt hoa thường, kể cả
  hóa đơn `paid`) bị bỏ qua với lý do `InvoiceSkipReasons.DuplicateDescription`. Xem trước không ghi gì,
  luôn 200 `{ creatableCount, skipped: [{ childId, childFullName, reason }] }`, kể cả khi số lập được
  là 0. Lập → 201 `{ createdCount, skipped }` không kèm `Location`; không còn trẻ nào để lập → 409.
  `TuitionRepository.AddBulkInvoicesAsync` mở transaction, khóa dòng `tuition_fees` bằng `FOR UPDATE`
  rồi kiểm lại trùng mô tả, nên hai lần lập đồng thời chạy lần lượt và không lập trùng; database không
  có unique `(child_id, description)`, nên hóa đơn lập từng trẻ không bị chặn trùng mô tả. Mã thanh toán
  trùng nhau trong lô thì sinh lại; trùng với hóa đơn đã có thì UNIQUE chặn, cả lô rollback → 500.
  Commit xong gửi `NotifyParentsOfChildAsync` lần lượt từng hóa đơn: lỗi giữa vòng lặp thì trả 500
  dù hóa đơn đã lưu. Không ghi `security_events` (D50). Để chọn phạm vi lớp, Kế toán gọi `GET
  /api/classes` (AC-TUITION-30, PR #117): `ClassesController` bỏ `[Authorize]` ở mức class, gắn quyền
  từng action; chỉ `GET /api/classes` cho Admin và Kế toán, response như của Admin, mọi action khác
  (kể cả `GET /api/grade-levels`) giữ chỉ Admin.
- **Ngân hàng giả lập.** D57, PR #97: `POST /api/mock-bank/transfers` trong `MockBankController`, chỉ
  Phụ huynh, body `{ amount, content }`. `MockBankTransferRequestValidator`: `amount > 0`, số nguyên,
  tối đa 9.999.999.999; `content` không rỗng/toàn khoảng trắng, ≤ 500 ký tự (nằm trong giới hạn của
  validator webhook). Không kiểm phạm vi trẻ hay hóa đơn và không đọc `invoices`. `MockBankService`
  sinh `transactionId` = `MOCK` + `yyyyMMddHHmmss` + 8 ký tự hex ngẫu nhiên, `transactionAtUtc` = giờ
  server, tài khoản nhận là `PaymentAccount`, cắt khoảng trắng hai đầu nội dung, dùng lại
  `BankTransactionNotification` làm body. `MockBankWebhookClient` (Infrastructure, typed `HttpClient`,
  hết giờ sau 10 giây) đổi body sang JSON một lần, ký HMAC-SHA256 đúng mảng byte đó bằng
  `BankWebhook:SecretKey`, gửi `X-Signature` hex thường tới `MockBank:WebhookUrl`. Webhook trả 2xx →
  200 kèm biên lai `{ transactionId, amount, content, transactionAtUtc }`, không kèm kết quả đối soát;
  mã khác, không kết nối được hoặc quá giờ → 502. Log cảnh báo chỉ ghi mã giao dịch và mã trạng thái.
  Chỉ đăng ký khi `IsDevelopment()` **và** `MockBank:Enabled` (mặc định `false` trong
  `appsettings.Development.json`, bật bằng user-secrets); bật cờ mà `MockBank:WebhookUrl` không phải
  địa chỉ http(s) đầy đủ thì app dừng lúc khởi động. Ngoài hai điều kiện đó
  `Services/MockBankControllerRemover` gỡ controller khỏi `ApplicationPartManager`: route không được
  đăng ký, mọi method trả 404, Swagger không liệt kê (AC-SEC-04). Mọi giao dịch giả lập đi vào webhook
  từ loopback nên dùng chung hạn mức `WebhookPolicy` 60/phút.
- **Thực đơn tuần.** FR-MENU-01, FR-MENU-02, PR #62: `MenuController` đặt
  `[Route("api/weekly-menus")]`, `[Authorize]` ở mức class và `Roles` ở từng action; `GET
  ?weekStartDate=` cho Kế toán và Phụ huynh dùng chung một DTO, không lọc theo lớp, tuần
  không phải thứ Hai → 400, tuần chưa có → 404 không tạo bản ghi rỗng; `POST` chỉ Kế toán, tuần đã
  có → 409 nhờ unique `week_start_date` (`23505` dịch ở `MenuRepository`, không kiểm trước); `PUT
  /{id}` gửi lại đủ các ngày: ngày đã có giữ dòng và sửa mô tả, ngày mới thì thêm, ngày không gửi bị
  gỡ — D40 mục 1; `MenuRepository.ReplaceEntriesAsync` khóa dòng thực đơn bằng `SELECT ... FOR
  UPDATE` viết qua `SqlQuery` trong transaction, bỏ khóa thì PUT đồng thời vấp unique
  `(weekly_menu_id, day_of_week)` và trả 500; 1–5 ngày, mô tả ≤ 1000 ký tự sau Trim, `dayOfWeek`
  theo ISO 1–5 (thứ Hai … thứ Sáu, hằng `MaxDays` trong `MenuRuleExtensions`) chỉ do validator giữ
  chưa có CHECK; không có `DELETE` nên trả 405; không ghi `security_events`. Tên ngày lấy từ
  `DayNames.Of` ở
  `NhaTre.Application/common/`, dùng cho cả message validator lẫn thông báo.
- **Thành phần gây dị ứng của thực đơn tuần.** FR-MENU-03, PR #95: mỗi ngày của `POST`/`PUT` có thêm
  `allergenCodes` (mã trong `Allergens`); không gửi hoặc gửi rỗng là ngày đó không có thành phần gây dị ứng, nên
  khi sửa phải gửi lại đủ mã của mọi ngày. Mã sai dạng, mã null, trùng mã hay quá 30 mã trong một ngày
  → 400 ở validator; mã `Other` + id đúng dạng nhưng chưa có trong bảng → 400 do `MenuService` đối chiếu
  `allergens` trước khi ghi (`MenuSaveResult`), không để vấp khóa ngoại. Thành phần gây dị ứng lưu ở `menu_entry_allergens` cùng transaction với thực đơn; ngày bị gỡ thì xóa thành phần gây dị
  ứng của ngày đó trước (FK `Restrict`). `menu_entries.updated_at` chỉ đổi ở ngày có mô tả hoặc tập
  thành phần gây dị ứng thật sự đổi, gửi lại y hệt thì không ngày nào đổi (xác nhận của giáo viên FR-HEALTH-09
  không mất). `GET` trả `allergenCodes` mỗi ngày theo thứ tự danh mục, `matchedAllergenCodes` null;
  `GET ?weekStartDate=&childId=` chỉ Phụ huynh: mỗi ngày có `matchedAllergenCodes` (rỗng là không
  trùng), trẻ không phải con mình → 404 "Không tìm thấy trẻ." kiểm trước cả khi tuần chưa có thực
  đơn; Kế toán gửi `childId` → 403 (D39 mục 19), `childId` sai định dạng → 400. Thông báo: so tập
  (ngày, thành phần gây dị ứng) trùng của từng trẻ trước và sau khi lưu, xét mọi trẻ có thành phần gây dị ứng kể cả chưa có
  lớp; trẻ mới bị trùng hoặc tập trùng khác trước thì phụ huynh của trẻ và mọi Y tế đang hoạt động
  nhận thông báo (Y tế nhận một thông báo cho mỗi trẻ) ghi họ tên trẻ và mọi ngày trùng của tuần, tên
  thành phần gây dị ứng nối bằng `" / "`; tập không đổi hoặc trẻ hết trùng thì không gửi (D39 mục 6). Gọi
  `NotifyParentsOfChildAsync` và `NotifyActiveMedicalUsersAsync` sau khi commit; không ghi
  `security_events`.
- **Điểm danh vào lớp.** FR-ATT-01: phạm vi giáo viên lọc ngay trong truy vấn qua `TeacherScope`
  (GVCN hoặc giáo viên phụ); ngày "hôm nay" theo `Asia/Ho_Chi_Minh` lấy từ `VietnamTime.DateOf`
  (`NhaTre.Application/common/`), riêng `ClassService` còn tự tính; trùng UNIQUE `23505` dịch thành
  409 ở `AttendanceRepository`.
- **Giáo viên xem lịch sử điểm danh lớp mình.** FR-ATT-03: `GET /api/attendances` phải có `childId`
  hoặc `date`, thiếu cả hai → 400; `classId` chỉ thu hẹp; cùng phạm vi lớp phụ trách như FR-ATT-01.
- **Phụ huynh xem lịch sử điểm danh của con.** FR-ATT-02: `GET /api/children/{childId}/attendances`
  nằm trong `AttendanceController`, nên controller đặt `[Route("api")]`, `[Authorize]` ở mức class
  và `Roles` ở từng action; phạm vi lọc qua `child_guardians` theo `sub`, không phụ thuộc lớp; trẻ
  ngoài phạm vi → 404, con mình chưa có bản ghi → danh sách rỗng.
- **Theo dõi trẻ vắng không phép.** FR-ATT-04, PR #92: `AbsenceFollowUpsController` đặt
  `[Route("api")]` vì ba route không chung tiền tố, `[Authorize]` ở mức class, `Roles` ở từng action.
  `GET /api/absence-follow-ups/today` (Giáo viên): trẻ có bản `AbsentUnexcused` hôm nay (giờ Việt Nam,
  `VietnamTime.DateOf`) trong lớp phụ trách qua `TeacherScope`, xếp theo tên lớp rồi họ tên trẻ; mỗi trẻ
  có `attendanceId`, lớp, người đón (chỉ `priority`, họ tên, quan hệ, số điện thoại, người đón chính
  trước; không CCCD, không ảnh) và các lần liên hệ cũ trước; trẻ chưa xếp lớp bị loại, chưa phụ trách
  lớp nào → danh sách rỗng. `POST /api/attendances/{id}/follow-ups` (Giáo viên) gửi
  `{ outcome, note }`: `outcome` chỉ nhận `Reached`/`Unreachable` (hằng số `AbsenceFollowUpOutcomes`),
  `Reached` thì `note` bắt buộc, tối đa 500 ký tự sau Trim → 400; bản điểm danh ngoài phạm vi → 404 kiểm
  trước, không phải vắng không phép của hôm nay → 409 (AC-ATT-15); người ghi lấy từ `sub` (kể cả
  giáo viên phụ, D44 mục 2) và thời điểm do server đặt; 201 không kèm `Location`. Lần liên hệ không
  sửa, không xóa, trạng thái điểm danh không đổi (BR-ATTENDANCE-07). `Unreachable` thì sau khi lưu gọi
  `NotifyActiveAdminsAsync`, nội dung chỉ có họ tên trẻ và lớp. `GET /api/absence-escalations/today`
  (Admin): trẻ có lần liên hệ sau cùng là `Unreachable` (AC-ATT-13), từ 10:00 giờ Việt Nam thêm trẻ
  chưa được liên hệ lần nào (AC-ATT-14); lần sau cùng là `Reached` thì rời danh sách
  (BR-ATTENDANCE-08); mỗi dòng chỉ có họ tên trẻ, tên lớp và các lần liên hệ, không id trẻ hay người
  đón (AC-ATT-14). Cùng PR, FR-ATT-01
  lưu bản `AbsentUnexcused` xong thì gọi `NotifyParentsOfChildAsync` (AC-ATT-12). Bảng
  `absence_follow_ups` tạo ở migration `AddAllergensAndAbsenceFollowUps` (CHECK
  `CK_AbsenceFollowUp_Outcome`, `CK_AbsenceFollowUp_ReachedNote`). Không ghi `security_events`.
- **Kế toán liên kết phụ huynh–trẻ.** FR-STU-02: `ChildGuardiansController` đặt `[Route("api")]` vì
  có hai tài nguyên `parent-accounts` và `children/{childId}/guardians`; trùng khóa chính `23505`
  dịch thành 409 ở `ChildGuardianRepository`; gỡ liên kết là một trong hai endpoint `DELETE`.
- **Kế toán lập và xem hồ sơ giáo viên.** FR-TEACHER-01: `TeachersController` đặt `[Route("api")]`
  vì có hai tài nguyên `teachers` và `teacher-accounts`; chỉ Tạo + Xem, không có `PUT` — D40 mục 1;
  trùng unique `user_id` `23505` dịch thành 409 ở `TeacherRepository`.
- **Quản lý tài khoản và đổi vai trò.** FR-USER-01, FR-USER-02: vô hiệu hóa và đổi vai trò cùng gọi
  `UserRepository.LockActiveAdminIdsAsync`, khóa các Admin đang hoạt động bằng `SELECT ... ORDER BY
  id FOR UPDATE` trong transaction rồi mới xét quy tắc Admin cuối cùng — D39 mục 7; `ORDER BY id` để
  hai transaction khóa cùng thứ tự, không deadlock.
- **Ghi nhận sức khỏe nhanh.** FR-HEALTH-01: `HealthController` dùng chung cho các thẻ FR-HEALTH sau
  nên đặt `[Route("api")]` và route ở từng action; phạm vi lọc qua `TeacherScope` như FR-ATT-01; lưu
  bản ghi xong mới gọi `NotifyParentsOfChildAsync`, tâm trạng trong thông báo viết tiếng Việt.
- **Số đo chiều cao, cân nặng.** FR-HEALTH-02, FR-HEALTH-03: `POST`/`GET
  /api/children/{childId}/growth-measurements` và `GET /api/growth-measurements/{id}` trong
  `HealthController`, chỉ Y tế; trẻ toàn trường nên chỉ trẻ không tồn tại mới 404; ít nhất một giá
  trị, tối đa 2 chữ số thập phân như cột `numeric(5,2)`; `measured_at` là giờ server; không sinh
  thông báo.
- **Xếp lớp và gán giáo viên chủ nhiệm.** FR-CLASS-01: 3 lớp seed bằng `HasData` trong
  `ClassConfiguration`, id cố định; `ClassesController` đặt `[Route("api")]` vì có hai tài nguyên
  `classes` và `class-placements`; tuổi tính ở hàm thuần `ClassAgeRules`; xếp sai nhóm tuổi trả 400
  theo AC-CLASS-03, không phải 409; lưu lớp bằng UPDATE có điều kiện `date_of_birth`, ngày sinh bị
  sửa xen giữa thì 409; GVCN chọn bằng id tài khoản, backend tự tìm hồ sơ `teachers`; `null` nghĩa
  là gỡ lớp/bỏ GVCN nên DTO đánh `[JsonRequired]`, thiếu trường là 400 chứ không bị hiểu thành
  `null`.
- **Phân công giáo viên phụ.** FR-CLASS-02, PR #67: bảng `class_teachers` khóa chính `(class_id,
  teacher_id)`, FK `Restrict`; `PUT /api/classes/{id}/assistant-teachers` trong `ClassesController`,
  chỉ Admin, gửi toàn bộ `{ teacherUserIds }`, rỗng là gỡ hết, không có `DELETE`; id trùng → 400,
  lớp không tồn tại → 404, tài khoản không phải giáo viên đang hoạt động có hồ sơ hoặc là GVCN của
  lớp → 409; gán GVCN cho người đang là giáo viên phụ của lớp → 409; gán GVCN và gán giáo viên phụ
  cùng khóa dòng lớp bằng `SELECT ... FOR UPDATE` trong transaction rồi mới kiểm BR-CLASS-04; `GET
  /api/classes` trả thêm `assistantTeachers: [{ userId, fullName }]`; không ghi `security_events`;
  giáo viên phụ có cùng phạm vi với GVCN qua `TeacherScope`, PR #69.
- **Tạo, sửa, lưu trữ lớp theo khối.** FR-CLASS-03, PR #103: `GET /api/grade-levels` (theo
  `sort_order`), `POST /api/classes` (201, không `Location`), `PUT /api/classes/{id}`, `POST
  /api/classes/{id}/archive` (200) trong `ClassesController`, chỉ Admin (riêng `GET /api/classes`
  mở thêm cho Kế toán, xem FR-TUITION-10). Body tạo và sửa chung
  `SaveClassRequest { gradeLevelId, name, minCapacity, maxCapacity }`, cả 4 trường `[JsonRequired]`,
  sĩ số `null` là không giới hạn; `PUT` ghi đè cả 4 trường. Tên trim, so không phân biệt hoa thường
  (`lower(name)`; unique index chỉ chặn tên giống hệt), trùng kể cả lớp đã lưu trữ → 409; đổi tên
  chỉ khác hoa thường so với tên cũ của chính lớp đó vẫn 200; lỗi `23505` lúc ghi cũng 409. Lớp không
  tồn tại hay khối không tồn tại → 404; đổi khối khi lớp còn trẻ, hạ sĩ số tối đa dưới số trẻ
  (AC-CLASS-11), lưu trữ lớp còn trẻ, thao tác trên lớp đã lưu trữ → 409. Lưu trữ một chiều, trong
  một transaction: xóa `class_teachers`, bỏ GVCN, đặt `archived_at_utc`; ảnh giữ nguyên. Mọi thao tác
  ghi lên một lớp (sửa, lưu trữ, gán GVCN, giáo viên phụ, xếp trẻ) khóa dòng lớp bằng
  `LockClassAsync` rồi mới đọc trạng thái và số trẻ. `GET /api/classes` chỉ trả lớp đang hoạt động,
  xếp khối → tên → id, thêm `gradeLevel { id, name }`, `minCapacity`, `maxCapacity`, `childCount`;
  `minAgeMonths`/`maxAgeMonths` lấy từ khối. Xếp lớp tính tuổi theo khối; lớp đã lưu trữ → 409, khối
  của lớp đổi giữa lúc đọc và lúc ghi → 409. `TeacherScope.ClassIdsInScope` bỏ lớp đã lưu trữ. Không
  ghi `security_events`.
- **Sĩ số tối thiểu, tối đa của lớp.** FR-CLASS-04, PR #105: `PUT /api/class-placements/{childId}`
  vào lớp đã đủ `maxCapacity` → 409 "Lớp đã đủ sĩ số tối đa, không xếp thêm trẻ được.", không ghi
  gì. `ClassRepository.AssignClassAsync` đếm trẻ của lớp sau `LockClassAsync`, trong cùng
  transaction, bằng câu `COUNT` riêng không tính chính trẻ đang xếp, nên hai Admin cùng xếp vào chỗ
  trống cuối cùng chỉ một người thành công (AC-CLASS-10). Thứ tự lỗi: 404 trẻ/lớp → 409 lớp đã lưu
  trữ → 409 trẻ đã ở lớp này → 400 sai tuổi → 409 lớp đã đủ (hoặc 409 khối vừa đổi). Sĩ số tối
  thiểu không chặn xếp hay gỡ trẻ; giao diện tự so `childCount < minCapacity` từ `GET /api/classes`,
  lớp có `minCapacity` null thì không cảnh báo (AC-CLASS-12). Gỡ trẻ khỏi lớp không khóa dòng lớp.
  `PUT /api/classes/{id}` xét lớp đã lưu trữ trước khối: lớp đã lưu trữ kèm `gradeLevelId` không tồn
  tại → 409, không phải 404.
- **Xếp nhiều trẻ vào một lớp.** FR-CLASS-01, PR #109: `PUT /api/class-placements/batch` gửi
  `{ classId, childIds }`, chỉ Admin, tối đa `BatchRequests.MaxItems` (50) trẻ; hai trường
  `[JsonRequired]`, `classId` không nhận `null` vì route này chỉ xếp vào lớp, không gỡ; route từng trẻ
  `{childId:guid}` không khớp chữ `batch`. Tất cả hoặc không (D39 mục 21, AC-CLASS-13), thứ tự lỗi
  như route từng trẻ: 404 một trẻ không tồn tại → 404 lớp → 409 lớp đã lưu trữ → 409 có trẻ đã ở lớp
  này → 400 sai tuổi → 409 lớp không đủ chỗ cho cả lô (hoặc 409 khối của lớp, ngày sinh của trẻ vừa
  đổi); mọi kiểm tra chạy trước khi ghi. Message 400 sai tuổi và 409 đã ở lớp nêu họ tên các trẻ vi
  phạm theo thứ tự gửi; lớp không đủ chỗ thì không nêu số chỗ còn lại (giao diện tự tính từ
  `childCount`, `maxCapacity`). `ClassRepository.AssignClassBatchAsync` chạy trong một transaction:
  `LockClassAsync` → đếm trẻ đang ở lớp không tính trẻ trong lô, cộng số trẻ của lô, vượt
  `maxCapacity` → 409 → khóa dòng các trẻ `ORDER BY id FOR NO KEY UPDATE` rồi đọc lại ngày sinh (thay
  cho điều kiện `date_of_birth` trong `UPDATE` của route từng trẻ) → một câu `UPDATE` cho cả lô. Mỗi
  lô chỉ giữ khóa một lớp rồi khóa trẻ theo id, nên hai lô có trẻ chung chờ nhau chứ không deadlock.
  200 trả `[ClassPlacementResponse]` theo thứ tự `childIds`. Không sinh thông báo, không ghi
  `security_events`.
- **Điểm danh đón về.** FR-PICKUP-01: `POST /api/pickups` gửi `childId`, backend tự tìm bản điểm
  danh hôm nay của trẻ; `Primary`/`Backup` chép họ tên người đón đã đăng ký, bỏ qua `pickerFullName`
  client gửi; `pickupPersonId` không thuộc trẻ → 404; chưa điểm danh hôm nay, trẻ vắng, đã đón hoặc
  cách đón không khớp người được chọn → 409.
- **Giáo viên xem người đón và bản ghi đón về.** FR-PICKUP-02: `GET
  /api/homeroom-children/{childId}/pickup-persons` và `GET /api/pickups?date=` trong
  `PickupController`; người đón trả `id`, `priority`, họ tên, mối liên hệ, SĐT, CCCD và URL ký của
  ảnh ngay trong danh sách, kiểm phạm vi xong mới ký; trẻ lớp mình chưa có người đón → danh sách
  rỗng; đón về trong ngày lọc theo `attendances.attendance_date`, gộp các lớp phụ trách, không phân
  trang, thiếu `date` → 400.
- **Phụ huynh quản lý người đón của con.** FR-PICKUP-03: `GET`/`POST /api/children/{childId}/pickup-persons` và
  `GET`/`PUT`/`DELETE .../{id}` trong `PickupController`, chỉ Phụ huynh; danh sách xếp người đón
  chính trước, con mình chưa có người đón → danh sách rỗng, trẻ ngoài phạm vi → 404; `POST` và `PUT`
  nhận multipart: `POST` gửi `priority`, 4 thông tin, `consentConfirmed` và đúng 1 ảnh ở trường
  `facePhoto` (D24), `PUT` không có `priority`, không gửi ảnh thì giữ ảnh cũ; ảnh kiểm ở tầng Api
  trước khi tới `IFileStorageService` (D39 mục 5); `POST` trả 201 kèm `Location`; `DELETE` chỉ xóa
  người đón dự phòng, là một trong hai endpoint `DELETE` — D40 mục 1.
- **Giáo viên xem lưu ý sức khỏe trẻ lớp mình.** FR-HEALTH-07: `GET /api/homeroom-children` và
  `/{childId}` trong `HealthController`, cũng là danh sách trẻ cho màn hình điểm danh; trả `id`,
  `fullName`, `healthNotes`, lưu ý rỗng → `null`.
- **Danh sách con của phụ huynh.** `GET /api/children/mine` trong `ChildrenController`, giờ đặt
  `[Authorize]` ở mức class và `Roles` ở từng action; lọc qua `child_guardians` theo `sub`; trả
  `id`, `fullName`; chưa liên kết trẻ nào → danh sách rỗng; các route `{id:guid}` còn lại của Kế
  toán, phụ huynh gọi → 403.
- **Danh sách trẻ cho Y tế chọn.** `GET /api/school-children` trong `HealthController`, chỉ Y tế;
  trẻ toàn trường kể cả trẻ chưa xếp lớp, xếp theo họ tên rồi id, không phân trang; trả `id`,
  `fullName`, `dateOfBirth`, `healthNotes`, không kèm lớp; lưu ý rỗng → `null` qua hàm dùng chung
  `HealthNotesOrNull` trong `HealthService`, FR-HEALTH-04 và FR-HEALTH-06 dùng lại.
- **Y tế xem lịch sử gộp của trẻ.** FR-HEALTH-04, PR #56: `GET
  /api/school-children/{childId}/health-history` trong `HealthController`, chỉ Y tế; trẻ toàn trường
  nên chỉ trẻ không tồn tại mới 404; trả `{ child, items }`, `child` cùng dạng `school-children`;
  `items` gộp `incidents`, `quick_health_statuses`, `growth_measurements`, mới nhất trước rồi id
  tăng dần, không phân trang; mỗi phần tử có `type` (`Incident`, `QuickHealthStatus`,
  `GrowthMeasurement`), `id`, `occurredAtUtc` rồi đúng các trường của loại đó, nhờ
  `[JsonPolymorphic]` trên `HealthHistoryItemResponse`; không kèm lớp hay người ghi nhận; PR #60
  thêm `photoCount` cho phần tử `Incident`, đếm `incident_photos` nạp kèm bằng `Include`, lịch sử
  không ký URL.
- **Y tế xem ảnh sự cố.** PR #60: `GET /api/incidents/{id}` nhận cả Giáo viên lẫn Y tế, controller
  rẽ nhánh bằng `User.IsInRole(Roles.Medical)`; Y tế đi qua `GetIncidentForMedicalAsync` →
  `IncidentRepository.FindIncidentAsync`, không lọc lớp, chỉ sự cố không tồn tại mới 404; giáo viên
  giữ luồng lớp phụ trách; thêm vai trò vào `Roles` thì phải thêm nhánh — `api-conventions.md` §7.2;
  Y tế vẫn không đính ảnh.
- **Phụ huynh xem sức khỏe của con.** FR-HEALTH-05, PR #58: `GET /api/children/{childId}/health`
  trong `HealthController`, chỉ Phụ huynh; cả ba truy vấn lọc `child_guardians` theo `sub`, không
  phụ thuộc lớp; trẻ ngoài phạm vi/không tồn tại cùng 404; trả `healthNotes`, `quickHealthStatuses`,
  `growthMeasurements`, mỗi danh sách mới nhất trước rồi id tăng dần, không phân trang; con chưa có
  bản ghi thì hai danh sách rỗng; lưu ý rỗng → `null` qua `HealthNotesOrNull`; route số đo của Y tế
  giữ nguyên chỉ Y tế; sự cố có route riêng của FR-INCIDENT-03, không gộp vào response này; hợp đồng
  chi tiết ở `docs/api/parent-health.md`.
- **Y tế ghi lưu ý sức khỏe.** FR-HEALTH-06, PR #59: `PUT /api/children/{childId}/health-notes`
  trong `HealthController`, chỉ Y tế; trẻ toàn trường nên chỉ trẻ không tồn tại mới 404; ghi đè toàn
  bộ lưu ý; DTO đánh `[JsonRequired]` nên thiếu trường `healthNotes` là 400, không bị hiểu thành xóa
  trắng; `UpdateHealthNotesAsync` là chỗ chuẩn hóa duy nhất: trim rồi đo ≤ 1000 ký tự,
  rỗng/whitespace/`null` → lưu `null`; repository đọc trẻ có theo dõi nên EF chỉ `UPDATE` cột
  `health_notes`; 200 trả trẻ đã sửa cùng dạng `school-children`; không sinh thông báo, không ghi
  `security_events`, không lưu lịch sử.
- **Thành phần gây dị ứng của trẻ.** FR-HEALTH-08, PR #108: bốn action trong `HealthController`. `GET
  /api/allergens` trả danh mục `[{ code, name }]` theo `sort_order` rồi `id`, tên đọc từ bảng `allergens`;
  mở cho Y tế, Kế toán (form thực đơn FR-MENU-03), Giáo viên và Phụ huynh (đổi mã sang tên), Admin →
  403. `POST /api/allergens` (mục "Khác", D39 mục 19) chỉ Y tế và Kế toán, gửi `{ name }`: tên trống
  hay quá 100 ký tự → 400; `HealthService` chuẩn hóa NFC, gộp khoảng trắng rồi so trùng bằng
  `lower(name)` → 409 `data` là mục đã có; mục mới → 201. Cột `allergens.id` là identity bắt đầu ở 11,
  `HealthRepository.AddAllergenAsync` xin trước `nextval` để ghi mã `Other` + id ngay trong lần thêm,
  `sort_order` = id; unique index `ix_allergens_name_lower` trên `lower(name)` (tạo bằng SQL trong
  migration `AllowCustomAllergens`) chặn hai người cùng thêm một tên, `23505` dịch thành 409.
  `Allergens.ToId`/`FromId` đổi mã ↔ id cho cả mục "Khác" nên các repository không phải đọc bảng. `GET /api/children/{childId}/allergens` dùng chung một route cho Y tế (mọi trẻ), Giáo viên
  (lớp mình qua `TeacherScope`) và Phụ huynh (con mình qua `child_guardians`), rẽ nhánh bằng
  `User.IsInRole`, nhánh còn lại là phụ huynh (`api-conventions.md` §7.2); phạm vi và thành phần gây dị ứng đọc
  trong cùng một câu SQL; trẻ không tồn tại hoặc ngoài phạm vi → 404 "Không tìm thấy trẻ.", trẻ chưa
  có thành phần gây dị ứng → `[]`; Kế toán, Admin → 403. `PUT` cùng route chỉ Y tế, gửi toàn bộ `{ allergenCodes
  }`, rỗng là bỏ hết; DTO đánh `[JsonRequired]` nên thiếu trường là 400, không bị hiểu thành bỏ hết;
  validator chạy trước nên `null`, mã sai dạng (phân biệt hoa thường), trùng mã hay quá 30 mã luôn 400
  kể cả khi trẻ không tồn tại, câu lỗi không chép mã client gửi; mã `Other` + id chưa có trong bảng
  cũng 400, `HealthService` đối chiếu trước khi tìm trẻ.
  `HealthRepository.ReplaceAllergensOfChildAsync` khóa dòng trẻ bằng `SELECT ... FOR UPDATE` qua `SqlQuery` trong
  transaction (không có dòng → 404, không ghi gì), chỉ xóa mã bị bỏ và thêm mã mới, mã giữ nguyên thì
  dòng giữ nguyên, bỏ khóa thì hai `PUT` đồng thời vấp khóa chính `(child_id, allergen_id)` và trả
  500; 200 trả danh sách sau khi thay, cùng dạng `GET`. Không sinh thông báo, không ghi
  `security_events`.
- **Cảnh báo dị ứng và giáo viên xác nhận.** FR-HEALTH-09, PR #113: module riêng
  `AllergyWarningsController` → `AllergyWarningService` → `AllergyWarningRepository`, controller đặt
  `[Route("api")]`, `[Authorize]` ở mức class và `Roles` ở từng action; dùng bảng
  `allergy_acknowledgements` có sẵn, không migration. Cảnh báo tính lúc đọc: tập thành phần gây dị ứng của trẻ
  giao tập thành phần gây dị ứng của ngày trong thực đơn tuần chứa ngày đó, "hôm nay" theo `VietnamTime`, ngày
  ISO 1–5 như thực đơn. `GET /api/homeroom-allergy-warnings` chỉ Giáo viên, trẻ lớp mình qua
  `TeacherScope` (lớp hiện tại của trẻ), mỗi trẻ `childId`, `childFullName`, `matchedAllergenCodes`,
  `menuDescription`, `isAcknowledged`, `latestAcknowledgement { allergenCodes,
  acknowledgedByTeacherName, acknowledgedAtUtc }`, không kèm lớp; hôm nay chưa có thực đơn hay không
  ai trùng → `[]`. `latestAcknowledgement` là lần gần nhất của hôm nay kể cả khi đã hết hiệu lực,
  nên FE tô đỏ theo `isAcknowledged`. `POST /api/allergy-acknowledgements` chỉ Giáo viên, gửi `{
  childId }`: kiểm phạm vi trước (404 "Không tìm thấy trẻ.", kể cả khi tài khoản không còn hồ sơ
  `teachers`), rồi mới tới không có cảnh báo hôm nay (409); server đặt ngày, người xác nhận là hồ sơ
  `teachers` của `sub` (D44 mục 2), chép tập thành phần gây dị ứng đang trùng theo thứ tự danh mục; mỗi lần một
  dòng, xác nhận lại vẫn thêm dòng; 201 trả `{ allergenCodes, acknowledgedByTeacherName,
  acknowledgedAtUtc }`, không `Location`. Đã xác nhận khi lần gần nhất của ngày tạo sau
  `menu_entries.updated_at` và gồm đủ thành phần gây dị ứng đang trùng (`AllergyWarningService.IsAcknowledged`,
  D39 mục 19). `GET /api/allergy-warnings?weekStartDate=` chỉ Y tế: thiếu tuần, không phải thứ Hai
  hay sai định dạng → 400; mọi trẻ trong trường kể cả chưa xếp lớp, mỗi ngày có thực đơn một phần tử
  `{ date, dayOfWeek, children }`, mỗi trẻ `{ childId, childFullName, matchedAllergenCodes,
  isAcknowledged }`, không kèm lớp hay người xác nhận; ngày không ai trùng → `children: []`, tuần
  chưa có thực đơn → 200 `[]`; ngày đã qua tính theo thành phần gây dị ứng và thực đơn hiện tại. Không sinh
  thông báo (món trùng đã báo ở FR-MENU-03), không ghi `security_events`.
- **Ghi nhận sự cố.** FR-INCIDENT-01: module riêng `IncidentsController` → `IncidentService` →
  `IncidentRepository`, FR-INCIDENT-02/03 cũng nằm trong module này; controller đặt `[Route("api")]`
  vì có hai tài nguyên `incidents` và `children/{childId}/incidents`, `[Authorize]` ở mức class và
  `Roles` ở từng action; `POST /api/incidents` gửi `{ childId, occurredAtUtc, description }` → 201,
  `GET /api/incidents/{id}` cho `Location`, chỉ Giáo viên (riêng `GET /api/incidents/{id}` mở thêm
  cho Y tế từ PR #60); phạm vi lọc qua `TeacherScope` như FR-ATT-01, `GET` xét theo lớp hiện tại của
  trẻ; `occurredAtUtc` đọc thành `DateTime`, chuỗi không múi giờ có `Kind` `Unspecified` nên
  validator từ chối (D39 mục 17); lưu xong mới gọi `NotifyParentsOfChildAsync` rồi
  `NotifyActiveMedicalUsersAsync`, giờ trong thông báo đổi bằng `VietnamTime.ToVietnamTime`.
- **Phụ huynh xem sự cố của con.** FR-INCIDENT-03, PR #61: `GET /api/children/{childId}/incidents`
  và `.../{incidentId}` trong `IncidentsController`, chỉ Phụ huynh; cả hai truy vấn lọc
  `child_guardians` theo `sub` ngay trong câu SQL, không phụ thuộc lớp; danh sách kiểm liên kết
  trước bằng `IChildGuardianRepository.LinkExistsAsync` như FR-TUITION-05: trẻ ngoài phạm vi → 404
  "Không tìm thấy trẻ.", con mình chưa có sự cố → danh sách rỗng; danh sách trả `id`,
  `occurredAtUtc`, `description`, `photoCount`, mới nhất trước rồi id tăng dần, không phân trang,
  không ký URL; một sự cố trả `id`, `occurredAtUtc`, `description`, `photos` (`id`, `url` ký 60
  phút, xếp theo id), sự cố không tồn tại/của trẻ khác/trẻ không liên kết cùng 404 "Không tìm thấy
  sự cố."; ký URL qua hàm dùng chung `SignPhotosAsync` của `IncidentService`; không kèm trẻ, lớp,
  người ghi nhận hay khóa file — D45; thông báo sự cố không kèm id sự cố.
- **Giáo viên chia sẻ ảnh hoạt động.** FR-MEDIA-01, PR #65: module riêng `MediaController` →
  `MediaService` → `MediaRepository`, controller đặt `[Route("api")]`; `POST
  /api/classes/{classId}/activity-photos`, chỉ Giáo viên, multipart 1–5 ảnh ở trường `photos`, cùng
  giới hạn và cùng thứ tự với đính ảnh sự cố: validator (400) → kiểm lớp (404, trước khi upload) →
  upload `activities/` → thêm `activity_photos` → ký URL → lưu → thông báo, lỗi trước khi lưu xong
  thì xóa mọi ảnh vừa upload; phạm vi lọc qua `TeacherScope` như FR-ATT-01; các ảnh của một lần cùng
  `uploaded_at`; 201 trả `[{ id, uploadedAtUtc, url }]` không kèm `Location` vì giáo viên không có route
  xem lại ảnh —
  ngoại lệ ghi ở `api-conventions.md` §4; lưu xong gọi `NotifyParentsOfClassAsync` một lần cho cả
  lượt chia sẻ; không ghi `security_events`.
- **Phụ huynh xem ảnh hoạt động của lớp con.** FR-MEDIA-02, PR #68: `GET
  /api/children/{childId}/activity-photos?page=&pageSize=` trong `MediaController`, chỉ Phụ huynh;
  kiểm liên kết trước bằng `IChildGuardianRepository.LinkExistsAsync` như FR-TUITION-05: trẻ ngoài
  phạm vi → 404, con mình chưa có ảnh → trang rỗng; phụ huynh không chọn lớp, ảnh luôn là của lớp
  con đang học (BR-MEDIA-02), truy vấn so thẳng `children.class_id` với `activity_photos.class_id`
  và lọc `child_guardians` theo `sub`, trẻ chưa xếp lớp không khớp ảnh nào; `pageSize` mặc định 20;
  trả `{ items, page, pageSize, totalCount }`, mỗi phần tử `id`, `uploadedAtUtc`, `url` ký 60 phút,
  mới nhất trước rồi id tăng dần; chỉ ký URL cho ảnh của trang đang trả.
- **Giáo viên xem lớp mình phụ trách.** PR #78, phục vụ màn hình chia sẻ ảnh FR-MEDIA-01: `GET
  /api/homeroom-classes` trong `MediaController`, chỉ Giáo viên, không tham số; lọc bằng
  `TeacherScope.ClassIdsInScope` (GVCN hoặc giáo viên phụ), cùng phạm vi với route chia sẻ ảnh;
  repository chiếu thẳng sang `HomeroomClassResponse` nên chỉ đọc `id`, `name`; trả `[{ id, name }]`
  xếp theo `min_age_months` như `GET /api/classes`, không phân trang; chưa phụ trách lớp nào → danh
  sách rỗng; không kèm khoảng tuổi, giáo viên hay trẻ — D45; không ghi `security_events`.
- **Xem thông báo của chính mình.** FR-NOTI-01, FR-NOTI-02, FR-NOTI-04: `GET
  /api/notifications?page=&pageSize=` trong `NotificationsController`, Phụ huynh, Y tế và Admin
  (Admin chỉ nhận thông báo phản ánh mới); trả `{ items, page, pageSize, totalCount }`, mới nhất
  trước; khuôn phân trang chung ở `api-conventions.md` §2.1.
- **Kế toán phát thông báo nghỉ học.** FR-NOTI-03, PR #64: `POST /api/notifications/school-closures`
  trong `NotificationsController`, chỉ Kế toán; body `{ content }`, bắt buộc, ≤ 500 ký tự đo sau
  Trim; `NotificationService.BroadcastSchoolClosureAsync` ghép tiền tố "Nhà trường thông báo nghỉ
  học: " rồi gọi `NotifyActiveParentsAsync`, giờ trả `Task<int>` là số người nhận; trả 200 kèm `{
  recipientCount }`, không 201 vì là hành động nghiệp vụ — `api-conventions.md` §4; không chống
  trùng, không ghi `security_events`.
- **Phản ánh của phụ huynh.** FR-COMPLAINT-01, FR-COMPLAINT-02, PR #74: module riêng
  `ComplaintsController` → `ComplaintService` → `ComplaintRepository`, controller đặt
  `[Route("api")]`, `[Authorize]` ở mức class và `Roles` ở từng action; bảng `complaints` có CHECK
  `CK_Complaint_Status`, `CK_Complaint_Resolution`, FK `Restrict`, `status` là `varchar(20)`, trạng
  thái lấy từ `ComplaintStatuses`; phụ huynh `POST`/`GET /api/children/{childId}/complaints`, kiểm
  liên kết bằng `LinkExistsAsync` như FR-TUITION-05, danh sách còn lọc `child_guardians` theo `sub`
  trong câu SQL; trẻ ngoài phạm vi → 404, con mình chưa có phản ánh → danh sách rỗng; nội dung bắt
  buộc, ≤ 2000 ký tự sau Trim, lưu bản đã trim; phản ánh mới luôn `New`, field client gửi thêm bị bỏ
  qua; 201 không kèm `Location` vì chưa có route xem một phản ánh — `api-conventions.md` §4; phụ
  huynh nhận `id`, `content`, `status`, `resolution`, `createdAtUtc`, `resolvedAtUtc`, mới nhất
  trước rồi id tăng dần, không phân trang; Admin `GET /api/complaints?status=&page=&pageSize=` (mặc
  định 20, `status` sai → 400) trả thêm `childId`, `childFullName`, `className` (`null` khi chưa xếp
  lớp), `submittedByFullName`; `PUT /api/complaints/{id}/handling` gửi `{ status, resolution }`,
  `status` chỉ `InProgress`/`Resolved` (`New` → 400), `Resolved` thiếu kết quả hoặc kết quả > 2000
  ký tự → 400, `resolution` gửi kèm `InProgress` bị bỏ qua, `InProgress` → `InProgress` trả 200,
  không tồn tại → 404, đã `Resolved` → 409; PUT là một câu `ExecuteUpdate ... WHERE status <>
  'Resolved'` nên hai Admin xử lý cùng lúc thì người sau nhận 409, không ghi đè kết quả;
  `handled_by_user_id` và `resolved_at` do server đặt; lưu xong mới gọi `NotifyActiveAdminsAsync`
  (phản ánh mới, ghi họ tên phụ huynh và trẻ, không chép nội dung) hoặc `NotifyGuardianOfChildAsync`
  (xử lý xong, chỉ gửi người gửi khi còn hoạt động, còn là Phụ huynh và còn liên kết với trẻ); Giáo
  viên, Kế toán, Y tế → 403; không có `DELETE`, không ghi `security_events`.
- **Thống kê cho Admin.** FR-DASH-02, FR-DASH-03, PR #104: `GET /api/dashboard/children-statistics`
  và `GET /api/dashboard/attendance-statistics` trong `DashboardController`, chỉ Admin; chỉ trả số
  liệu tổng hợp theo 3 khối (`gradeLevels`, đủ 3 khối xếp theo `sortOrder`, khối không có số liệu trả
  0), không lộ dữ liệu từng trẻ — AC-DASH-06. Trẻ và lượt điểm danh tính vào khối của lớp hiện tại;
  khoảng tuổi lấy từ khối; lớp đã lưu trữ không tính, kể cả `totalClasses` — BR-CLASS-05.
  `totalStudents` gồm cả trẻ chưa xếp lớp (tách riêng ở `unassignedStudents`). Điểm danh tính theo
  tháng hiện tại giờ Việt Nam qua `VietnamTime.MonthOf`, không có bộ lọc khoảng ngày — D39 mục 12;
  số toàn trường của điểm danh là tổng các khối, tỉ lệ làm tròn 1 chữ số thập phân. FR-DASH-04, PR #75: `GET
  /api/dashboard/revenue-statistics` cùng controller, chỉ Admin; `DashboardService` gọi
  `ITuitionService.GetRevenueReportAsync()` (FR-TUITION-03), không tự tính lại; trả `year`, `month`,
  `totalCollected`, `unpaidInvoiceCount`, `generatedAtUtc`, không kèm `periodStartUtc`/`periodEndUtc`;
  `unpaidInvoiceCount` đếm mọi hóa đơn còn `unpaid` như báo cáo của Kế toán; không có xuất file — D39
  mục 8.
- **Migration bảo mật gộp.** Cột `users.token_version`, bảng `security_events`, CHECK của D51 trên
  các cột đang có, FK `Restrict`.
- **Migration người đón.**
- **Migration thanh toán chuyển khoản.** `AddBankTransactionsAndPaymentCode`, PR #83, đã chạy lên DB
  dùng chung ngày 20/11/2026: `invoices.payment_code` NOT NULL + UNIQUE + CHECK (hóa đơn cũ sinh mã
  bằng `random()` của Postgres, SQL dựng từ hằng số `PaymentCodes`); bảng `bank_transactions` đủ cột,
  6 CHECK của D51, FK `Restrict`, bật RLS; `payments.recorded_by_user_id` cho phép rỗng, thêm
  `bank_transaction_id` (UNIQUE, FK `Restrict`) và 2 CHECK của D51. Hằng số `BankTransactionStatuses`,
  `UnmatchedReasons`, `PaymentCodes` ở `NhaTre.Domain.Constants`; entity `BankTransaction` dùng ở logic
  tự đối soát FR-TUITION-08 (PR #94, webhook PR #96) và đối soát thủ công FR-TUITION-09 (PR #99).
- **Middleware header bảo mật.** D55.
- **`INotificationService` dùng chung.** D39 mục 6: `NotificationService` ở Application, truy vấn ở
  `NotificationRepository`; module khác chỉ gọi qua interface này, không tự ghi `notifications`.
- **`ISecurityEventService` dùng chung.** D50: module gọi sau khi đã commit, không gọi trong
  transaction; eventType/detail lấy từ `SecurityEventTypes`/`SecurityEventDetails`; hiện ghi
  `login_succeeded`, `login_failed`, `logout`, `account_activation_changed`,
  `password_reset_by_admin`, `guardian_link_changed`, `invoice_marked_paid`, `role_changed` —
  `detail` của sự kiện cuối là tên vai trò mới lấy từ `Roles`, `target_reference` của
  `guardian_link_changed` là id trẻ, của `invoice_marked_paid` là id hóa đơn.
- **`IFileStorageService` dùng chung.** Mô tả ở mục **Ảnh** của `docs/CLAUDE.md`.

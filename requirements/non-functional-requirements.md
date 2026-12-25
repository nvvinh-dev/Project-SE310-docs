# Yêu cầu Phi chức năng — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Các yêu cầu về chất lượng mà hệ thống phải đạt: hiệu năng, bảo mật, tính sẵn sàng, khả năng sử dụng, bảo trì, toàn vẹn dữ liệu và chất lượng API. Yêu cầu chức năng ở `functional-requirements.md`; tiêu chí nghiệm thu tương ứng ở `acceptance-criteria.md`.

Một số hạng mục được mô tả định tính thay vì đặt con số mục tiêu — danh sách đầy đủ ở §13.

---

## 1. Hiệu năng

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-PERF-01 | Hệ thống phải phản hồi các thao tác thường ngày (đăng nhập, điểm danh vào lớp/đón về, xem hồ sơ trẻ) đủ nhanh để không làm gián đoạn hoạt động của lớp học và bộ phận tiếp đón. Điểm danh và đón trả trẻ diễn ra vào giờ đưa/đón, là những thời điểm gấp gáp. | Trung bình |
| NFR-PERF-02 | Thao tác báo cáo và xuất file (báo cáo doanh thu, xuất Excel/PDF) được phép lâu hơn thao tác tương tác, nhưng không được chặn việc sử dụng đồng thời của người dùng khác. | Thấp |

---

## 2. Bảo mật

Mục này đi theo thứ tự: **tài sản cần bảo vệ (§2.2) → ranh giới tin cậy (§2.3) → yêu cầu bảo mật chi tiết (§2.4) → rủi ro và biện pháp kiểm soát (§2.5)**.

### 2.1 Yêu cầu bảo mật tổng quát

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-01 | Quyền truy cập chức năng và dữ liệu phải bị giới hạn theo vai trò của người dùng, khớp với 5 vai trò đã định nghĩa. *(Chi tiết hóa ở NFR-SEC-10..13.)* | Cao |
| NFR-SEC-02 | Mọi dữ liệu đầu vào phải được validate ở backend, bất kể frontend đã kiểm tra hay chưa. *(Chi tiết hóa ở NFR-SEC-14..17.)* | Cao |
| NFR-SEC-03 | Exception nội bộ và stack trace tuyệt đối không được lộ trực tiếp ra người dùng cuối; lỗi phải được xử lý nhất quán. | Cao |
| NFR-SEC-04 | Log tuyệt đối không được chứa mật khẩu, token, secret, API key, số CCCD hay số điện thoại người đón, hay dữ liệu nhạy cảm không cần thiết khác. | Cao |
| NFR-SEC-05 | Dữ liệu thuộc các nhóm chức năng nhạy cảm (xác thực, hồ sơ sức khỏe, thanh toán, thông tin cá nhân của trẻ) phải được bảo vệ khỏi truy cập trái phép. *(Chi tiết hóa ở NFR-SEC-11..13, 18, 19.)* | Cao |
| NFR-SEC-06 | Sau khi triển khai xong phương án xác thực, phải qua một lượt review bảo mật mới được coi là hoàn tất. Lượt review dùng §2.4 làm checklist, trong đó có kiểm tra "mọi endpoint đều khai báo vai trò được phép" (D43). | Cao |

### 2.2 Tài sản cần bảo vệ và mức ưu tiên

Mức C (Confidentiality — ai được xem), I (Integrity — ai được sửa), A (Availability — dùng được khi cần) là đánh giá định tính để ưu tiên, không phải phân loại dữ liệu theo pháp luật.

| Mã | Tài sản | Dữ liệu cụ thể | C | I | A | Vì sao quan trọng |
|---|---|---|---|---|---|---|
| ASSET-01 | Tài khoản & thông tin xác thực | `users.login_identifier`, `users.credential_reference`, JWT, mật khẩu, OTP, khóa HMAC và thông tin xác thực SMTP | Cao | Cao | TB | Chiếm được tài khoản là có toàn bộ quyền của vai trò đó. |
| ASSET-02 | Dữ liệu quyết định phân quyền | `users.role_id`, `users.is_active`, `child_guardians`, `classes.homeroom_teacher_id`, `class_teachers`, `children.class_id` | TB | **Cao** | Cao | Sửa trái phép là leo thang quyền hoặc mở rộng phạm vi dữ liệu. |
| ASSET-03 | Hồ sơ trẻ | `children` (họ tên, ngày sinh, ngày nhập học) | Cao | Cao | TB | Thông tin cá nhân của trẻ em. |
| ASSET-04 | Điểm danh & đón trả | `attendances`, `pickups`, `registered_pickup_persons` (số điện thoại, số CCCD, ảnh khuôn mặt người đón) | **Cao** | **Cao** | **Cao** | Quyết định ai được đưa trẻ ra khỏi trường; dùng gấp giờ đưa/đón. Số CCCD và ảnh khuôn mặt là dữ liệu định danh của người ngoài nhà trường. |
| ASSET-05 | Sức khỏe & sự cố | `children.health_notes`, `quick_health_statuses`, `growth_measurements`, `incidents` | **Cao** | Cao | TB | Dữ liệu sức khỏe trẻ em. Lưu ý dị ứng, bệnh nền bị sửa sai hoặc xóa mất thì giáo viên chăm sóc trẻ dựa trên thông tin sai. |
| ASSET-06 | Ảnh trẻ | `incident_photos`, `activity_photos`, file trong Supabase Storage | **Cao** | TB | Thấp | Hình ảnh trẻ em lộ ra ngoài không thu hồi được. |
| ASSET-07 | Học phí, hóa đơn, thanh toán, giao dịch ngân hàng | `tuition_fees`, `invoices`, `payments`, `bank_transactions` | TB | **Cao** | TB | Dữ liệu tài chính; sai trạng thái là sai doanh thu. Giao dịch giả qua webhook là đường gạch nợ không cần đăng nhập. |
| ASSET-08 | Thông báo | `notifications` | TB | TB | Thấp | Nội dung nhắc tới sự cố, sức khỏe hoặc hóa đơn của trẻ cụ thể. |
| ASSET-09 | Secret | `Jwt:Key`, connection string, Supabase service key | **Cao** | Cao | — | Lộ `Jwt:Key` là tự ký được token của bất kỳ vai trò nào. |
| ASSET-10 | Số liệu tổng hợp | Dashboard, báo cáo doanh thu | TB | Cao | Thấp | Căn cứ ra quyết định của Ban giám hiệu. |
| ASSET-11 | Hồ sơ giáo viên & thực đơn | `teachers`, `weekly_menus`, `menu_entries` | Thấp | TB | Thấp | Ít nhạy cảm; vẫn chỉ đúng vai trò mới được sửa. |

### 2.3 Ranh giới tin cậy

```text
[Browser: Next.js] ──TB-1 (KHÔNG tin cậy)──► [ASP.NET Core API] ──TB-2──► [PostgreSQL / Supabase]
                                                     ▲     │
[Ngân hàng] ──TB-4 (chỉ tin khi chữ ký đúng)─────────┘     └──────TB-3──────► [Supabase Storage]
```

| Ranh giới | Bên kia ranh giới được tin tới đâu | Hệ quả thiết kế |
|---|---|---|
| TB-1 Browser → API | **Không tin.** Body, query, id trên route, header, `Content-Type`, tên file đều sửa được bằng DevTools hoặc Postman. | API là nơi **duy nhất** enforce authentication, authorization, kiểm tra phạm vi và validation. Ẩn nút ở frontend chỉ là trải nghiệm, không phải kiểm soát truy cập. |
| TB-2 API → Database | Database chỉ nhận dữ liệu đã qua kiểm tra ở API. Frontend không có đường vào database. | Ràng buộc database (FK, UNIQUE, CHECK, RESTRICT) là lớp phòng thủ **bổ sung**, không thay thế kiểm tra ở API. |
| TB-3 API → Storage | Chỉ backend giữ service key. | Bucket private; frontend không gọi SDK Storage. Mỗi lượt xem ảnh đi qua API: backend kiểm tra phạm vi rồi cấp URL ký hạn 60 phút. |
| TB-4 Ngân hàng → API (webhook) | Tin nội dung giao dịch **chỉ khi** chữ ký HMAC đúng với khóa chung; ai cũng gọi được endpoint. | Không JWT; sai chữ ký → 401, không lưu gì; chỉ nhận giao dịch vào tài khoản của trường; mỗi mã giao dịch xử lý một lần; giới hạn tần suất riêng (D21 mục 2, D54). Trong đồ án, bên gửi là Ngân hàng giả lập chạy trong chính backend (D57). |

### 2.4 Yêu cầu bảo mật chi tiết

Yêu cầu viết theo dạng **Ai — được hoặc không được — làm gì — trên tài nguyên nào — trong điều kiện nào**, để mỗi yêu cầu đều kiểm chứng được bằng một tiêu chí nghiệm thu.

#### SEC-1 — Authentication (xác định người dùng là ai)

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-07 | Mọi chức năng riêng theo vai trò chỉ được thực hiện bởi người dùng đã xác thực bằng JWT hợp lệ (chữ ký HS256 đúng khóa, `iss`/`aud` đúng, chưa hết hạn). Thiếu token, token sai hoặc hết hạn → 401. | Cao |
| NFR-SEC-08 | Ở mỗi request, backend đọc lại `is_active`, `role_id` và `token_version` hiện tại của người gọi từ database **trong cùng một truy vấn**. Tài khoản bị vô hiệu hóa, bị đổi vai trò, hoặc mang token có `tv` khác `token_version` trong database → 401 ngay từ request kế tiếp, dù token cũ chưa hết hạn. | Cao |
| NFR-SEC-09 | Mật khẩu chỉ lưu dạng hash, không bao giờ lưu, log hay trả về dạng thô. Đăng nhập sai → 401 với **một** thông báo chung, không cho biết sai email hay sai mật khẩu. Chống dò mật khẩu bằng giới hạn tần suất: tối đa 5 lần thử mỗi phút trên mỗi **IP**. OTP theo D20, D54. Không lưu mã thô, không trả qua API, không ghi OTP hay bí mật SMTP vào log. Khôi phục phản hồi chung với thời gian tương đương. | Cao |
| NFR-SEC-25 | Người dùng phải kết thúc được phiên của mình: `POST /api/auth/logout` tăng `users.token_version`, làm **mọi** token đang phát hành của người đó mất hiệu lực ngay ở request kế tiếp. Đổi mật khẩu, email đã xác minh, khôi phục mật khẩu và ba thao tác quản trị cũng tăng `token_version`: Admin đặt lại mật khẩu, Admin đổi vai trò, Admin vô hiệu hóa tài khoản. Không lưu token trong database. | Cao |

#### SEC-2 — Authorization (người đã xác thực được làm gì)

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-10 | Backend kiểm tra vai trò ở mọi request cần phiên theo ma trận `user-roles.md` §7, bất kể request đến từ giao diện, Postman hay Swagger. Vai trò không được cấp → 403. Mọi endpoint dùng JWT phải khai báo tường minh vai trò được phép; **không** endpoint nào chỉ yêu cầu "đã đăng nhập". Frontend ẩn chức năng không được coi là kiểm soát truy cập. | Cao |

#### SEC-3 — Kiểm soát truy cập theo tài nguyên và phạm vi

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-11 | **Phụ huynh** chỉ được xem lịch sử điểm danh, xem lưu ý sức khỏe, bản ghi sức khỏe nhanh và số đo tăng trưởng, xem sự cố và ảnh sự cố, xem ảnh hoạt động, xem hóa đơn và thông tin chuyển khoản, quản lý người đón — **của trẻ có liên kết với mình trong `child_guardians`**; chỉ xem thông báo có người nhận là chính mình. Ngoài phạm vi → 404. Thực đơn tuần là ngoại lệ duy nhất, xem được không qua phạm vi này. | Cao |
| NFR-SEC-12 | **Giáo viên** chỉ được ghi điểm danh và xem lịch sử điểm danh, ghi đón về và xem thông tin người đón, ghi sức khỏe nhanh, xem lưu ý sức khỏe, ghi sự cố và đính ảnh sự cố, chia sẻ ảnh hoạt động — **cho trẻ và lớp mà mình phụ trách**: giáo viên chủ nhiệm (`classes.homeroom_teacher_id`) hoặc giáo viên phụ (`class_teachers`). Phạm vi tính từ database, không từ `classId` client gửi. Ngoài phạm vi → 404. | Cao |
| NFR-SEC-13 | Không vai trò nào xem chéo dữ liệu ngoài ma trận: **Admin** chỉ nhận số liệu tổng hợp (ngoài họ tên, ngày sinh và lớp hiện tại của trẻ khi xếp lớp (FR-CLASS-01), và phản ánh của phụ huynh (FR-COMPLAINT-02)), không nhận bản ghi chi tiết trẻ/điểm danh/sức khỏe/học phí; **Kế toán** không truy cập điểm danh, sức khỏe, sự cố, kể cả lưu ý sức khỏe trong hồ sơ trẻ (API hồ sơ trẻ không trả `health_notes`); **Y tế** không truy cập điểm danh, phân lớp; **Admin, Kế toán, Y tế** không truy cập số điện thoại, số CCCD, ảnh khuôn mặt của người đón; **Giáo viên, Kế toán, Y tế** không truy cập phản ánh của phụ huynh. → 403. | Cao |

#### SEC-4 — Validate dữ liệu đầu vào

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-14 | Backend coi mọi dữ liệu client gửi là không tin cậy và tự validate: trường bắt buộc; giá trị liệt kê (trạng thái điểm danh, `mood`, vai trò); tài khoản có họ tên ≤ 100 ký tự, email ≤ 254 ký tự, mật khẩu 8–128 ký tự; ít nhất một trong chiều cao/cân nặng; lưu ý sức khỏe, ghi chú sức khỏe nhanh và mô tả sự cố tối đa 1000 ký tự; thời điểm xảy ra sự cố ghi rõ múi giờ và không ở tương lai; người đón có đủ họ tên, mối liên hệ, số điện thoại 10 chữ số, số CCCD 12 chữ số, đúng 1 ảnh khuôn mặt và xác nhận đồng ý cung cấp thông tin; trẻ xếp lớp đúng khoảng tuổi; ảnh upload ≤ 5 ảnh mỗi lần, ≤ 5 MB mỗi ảnh, chỉ JPEG/PNG, kiểm tra **trước** khi tới Storage. Sai → 400, chỉ báo tên trường sai. Truy vấn database qua EF Core có tham số hóa, không ghép chuỗi SQL từ input. | Cao |
| NFR-SEC-26 | Database là **lớp phòng thủ cuối**, độc lập với validator: CHECK cho `attendances.status`, `quick_health_statuses.mood`, `pickups.pickup_method`, `registered_pickup_persons.priority`, miền giá trị của `temperature_celsius`, `height_cm`, `weight_kg`, trạng thái giao dịch ngân hàng, và việc mỗi thanh toán có người ghi nhận hoặc giao dịch ngân hàng làm bằng chứng; `ON DELETE RESTRICT` khai báo tường minh cho **mọi** khóa ngoại bắt buộc. Lớp này không thay thế FluentValidation — validator vẫn là nơi sinh thông báo lỗi tiếng Việt theo `ApiResponse<T>`. | Trung bình |

#### SEC-5 — Toàn vẹn dữ liệu (không tin giá trị client tự quyết)

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-15 | Server **không nhận từ client** các giá trị hệ thống phải tự xác định: danh tính và vai trò người gọi; người ghi nhận và người tải lên; ngày và giờ điểm danh; trạng thái và mã thanh toán của hóa đơn; số tiền, thời điểm và người ghi nhận thanh toán; người và thời điểm đối soát giao dịch ngân hàng; người nhận và nội dung thông báo; họ tên người đón lưu trong bản ghi đón khi người đến đón khớp người đã đăng ký; thời điểm và người xác nhận đồng ý cung cấp thông tin người đón. Request gửi kèm thì giá trị đó bị bỏ qua. | Cao |
| NFR-SEC-16 | Trạng thái chỉ chuyển theo đường hợp lệ và thao tác lặp không tạo dữ liệu trùng: hóa đơn chỉ `unpaid → paid` qua ba đường của D21 (Kế toán ghi nhận, giao dịch ngân hàng tự khớp, Kế toán gán giao dịch); ghi nhận hay gán cho hóa đơn đã `paid` → 409; hai đường đồng thời cho cùng hóa đơn chỉ tạo **một** bản ghi thanh toán; mỗi giao dịch ngân hàng được xử lý một lần dù gửi lại; hóa đơn đã `paid` không sửa được (409); mỗi trẻ một bản điểm danh mỗi ngày; mỗi bản điểm danh một lần đón về; mỗi trẻ một người đón chính và tối đa một người dự phòng, người đón chính không xóa được. | Cao |
| NFR-SEC-17 | Tham chiếu chéo phải nhất quán và được kiểm tra ở backend: người đón — hoặc người xác nhận qua điện thoại — chọn khi ghi đón về phải là người đã đăng ký **của đúng trẻ đó**. Người đến đón không khớp người đã đăng ký thì chỉ ghi nhận được khi người đón chính hoặc dự phòng xác nhận qua điện thoại; không ai xác nhận thì không tạo bản ghi. Trẻ chưa có người đón chính → 409. | Cao |

#### SEC-6 — Bảo vệ dữ liệu nhạy cảm

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-18 | API chỉ trả DTO gồm các trường cần cho chức năng; **không bao giờ** trả `credential_reference`, mật khẩu, `token_version` hay chi tiết exception; JWT chỉ chứa `sub`, `role`, `tv`, `iss`, `aud`, `iat`, `jti`, `exp`; dashboard không chứa dữ liệu mức từng trẻ. | Cao |
| NFR-SEC-19 | Ảnh (ảnh sự cố, ảnh hoạt động, ảnh khuôn mặt người đón) chỉ xem được bởi người dùng trong phạm vi được phép. Bucket Storage đặt **private**; frontend không gọi SDK Storage. Muốn xem một ảnh thì gọi API, backend kiểm tra vai trò và phạm vi rồi mới cấp **URL ký hạn 60 phút**. Database chỉ lưu khóa đối tượng, không lưu URL. Biết hay đoán đường dẫn file **không** mở được ảnh. | Cao |
| NFR-SEC-27 | Toàn bộ lưu lượng giữa trình duyệt và API, và giữa API với database/Storage, phải đi qua kênh mã hóa: API bật `UseHttpsRedirection`; connection string tới Supabase giữ SSL, không tắt. | Cao |

#### SEC-7 — Secret

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-20 | Không hardcode connection string, `Jwt:Key`, Supabase service key hay secret nào trong source code, file cấu hình được commit, bundle frontend hoặc log; secret được nạp từ user-secrets ở môi trường phát triển hoặc từ biến môi trường. Secret đã lộ phải được đổi. | Cao |

#### SEC-8 — Xử lý lỗi an toàn

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-21 | Khi bất kỳ bước xác thực, phân quyền hay kiểm tra phạm vi gặp lỗi hoặc không xác định được kết quả, hệ thống **từ chối**, không thực thi thao tác, trả lỗi theo `ApiResponse<T>` không kèm chi tiết nội bộ, và ghi log lỗi không chứa dữ liệu nhạy cảm. Ví dụ: tài khoản giáo viên chưa được gán lớp thì không thấy trẻ nào. | Cao |

#### SEC-9 — Thu hẹp bề mặt tấn công

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-22 | Chỉ phơi bày endpoint phục vụ yêu cầu chức năng đã duyệt. Swagger UI chỉ bật ở Development; không có endpoint debug/test/seed/internal ở môi trường khác; CORS chỉ cho origin của frontend; không có endpoint xóa ngoài ngoại lệ ở D40; không có đăng ký công khai, chỉ cho kích hoạt và khôi phục theo D20; frontend không truy cập database hay Storage trực tiếp; bucket Storage private. | Trung bình |
| NFR-SEC-28 | Mọi response của API mang hai header: `X-Content-Type-Options: nosniff` và `X-Frame-Options: DENY`. | Trung bình |

#### SEC-10 — Tính sẵn sàng

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-23 | Giới hạn tần suất áp cho endpoint đăng nhập: 5 lần/phút trên mỗi IP; webhook ngân hàng: 60 lần/phút trên mỗi IP. Gửi và xác nhận OTP giới hạn theo D54. Kèm giới hạn số lượng và dung lượng ảnh mỗi lần upload; thao tác lặp nghiệp vụ (điểm danh, đón về, thanh toán) không tạo dữ liệu trùng. Response 429 theo khuôn `ApiResponse<T>`. Hệ thống không chống DDoS ở tầng hạ tầng. | Trung bình |

#### SEC-11 — Khả năng truy vết

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SEC-24 | Bản ghi điểm danh, đón về, sức khỏe nhanh, số đo tăng trưởng, sự cố, ảnh hoạt động và thanh toán phải lưu người ghi nhận lấy từ phiên đăng nhập (thanh toán tự động đối soát thay người ghi nhận bằng giao dịch ngân hàng đã lưu); vô hiệu hóa tài khoản không làm mất bản ghi hay thông tin người ghi nhận. Chín sự kiện về tài khoản, liên kết phụ huynh–trẻ và tài chính được ghi vào bảng `security_events`: `login_succeeded`, `login_failed`, `logout`, `role_changed`, `account_activation_changed`, `password_reset_by_admin`, `self_service_completed`, `invoice_marked_paid`, `guardian_link_changed`. Bảng này **chỉ ghi**, không sửa, không xóa, không có endpoint đọc. Hệ thống **không** có audit log tổng quát: việc tạo và sửa biểu phí, thực đơn, hồ sơ trẻ, hồ sơ giáo viên không được ghi vết. | Cao |

### 2.5 Rủi ro đã tính tới và biện pháp kiểm soát

| Rủi ro | Hậu quả nếu không kiểm soát | Biện pháp |
|---|---|---|
| Dò mật khẩu bằng cách thử liên tục | Chiếm tài khoản | Hash mật khẩu; rate limit 5 lần/phút/IP; thông báo lỗi chung (NFR-SEC-09) |
| Chiếm tài khoản qua lời mời, đổi email hoặc dùng lại mã | Đọc dữ liệu trẻ dưới danh nghĩa phụ huynh | Xác minh hai hộp thư khi đổi email, khóa quyền đặt mật khẩu thay, tiêu thụ OTP nguyên tử và giới hạn thử (D20, D54) |
| Token bị đánh cắp (XSS đọc `localStorage`, máy dùng chung) | Mạo danh người dùng tới khi token hết hạn | Hạn 10 giờ; đăng xuất và ba thao tác quản trị làm token cũ mất hiệu lực ngay; HTTPS; header bảo mật và CSP (NFR-SEC-08, 25, 27, 28) |
| Đăng xuất trên máy dùng chung nhưng token vẫn dùng được | Người dùng sau chiếm phiên của người trước | `POST /api/auth/logout` tăng `token_version` (NFR-SEC-25) |
| Sửa claim `role` hoặc `sub` trong JWT | Leo quyền lên Admin | Verify chữ ký, chỉ chấp nhận HS256, kiểm `iss`/`aud`; vai trò đọc lại từ database mỗi request (NFR-SEC-07, 08) |
| Gọi thẳng API của vai trò khác bằng Postman, bỏ qua giao diện | Thực hiện chức năng không được phép | Role check ở backend mọi request, deny by default (NFR-SEC-10) |
| Phụ huynh đổi id trẻ, hóa đơn hoặc ảnh trên URL | Lộ dữ liệu của trẻ khác | Phạm vi qua `child_guardians`, trả 404 (NFR-SEC-11) |
| Giáo viên ghi dữ liệu cho trẻ lớp khác | Bản ghi sai, thao tác ngoài trách nhiệm | Phạm vi theo lớp mình phụ trách, trả 404 (NFR-SEC-12) |
| Sửa body request: gửi `status: "paid"`, `amount`, hoặc mã người ghi nhận của đồng nghiệp | Tự đánh dấu đã trả tiền; ghi nhận thay người khác | Server tự quyết các giá trị này (NFR-SEC-15) |
| Chọn người đón đã đăng ký của **trẻ khác** để hợp thức hóa người đang đón | Giao trẻ cho người không được phụ huynh của trẻ đó ủy quyền | Kiểm tra người đón và người xác nhận thuộc đúng trẻ; không khớp thì chặn (NFR-SEC-17) |
| Bấm thanh toán nhiều lần hoặc gửi hai request đồng thời | Hai bản ghi thanh toán, doanh thu sai | 409 cho hóa đơn đã `paid`; cập nhật có điều kiện trong cùng transaction (NFR-SEC-16) |
| Gửi giao dịch ngân hàng giả hoặc sửa số tiền trong webhook | Hóa đơn bị gạch nợ khi không có tiền | Chữ ký HMAC trên nguyên body, so bằng thời gian hằng; sai → 401, không lưu gì (D21 mục 2) |
| Phát lại một webhook hợp lệ | Một khoản tiền gạch nợ hai lần | UNIQUE mã giao dịch; gửi lại trả 200 và không xử lý lại (D21 mục 2) |
| Gửi input bất thường: trạng thái hoặc `mood` ngoài danh sách, file không phải ảnh, file quá lớn | Dữ liệu rác, file không mong muốn, đầy Storage | FluentValidation, giới hạn upload, CHECK ở database (NFR-SEC-14, 26) |
| API trả thừa dữ liệu (password hash, cả entity, chi tiết lỗi model) | Lộ thông tin nhạy cảm và cấu trúc nội bộ | DTO tối thiểu, khuôn `ApiResponse<T>` (NFR-SEC-03, 18) |
| Mở ảnh trẻ trực tiếp bằng đường dẫn Storage | Lộ ảnh trẻ em ra ngoài | Bucket private; backend kiểm phạm vi rồi cấp URL ký hạn 60 phút (NFR-SEC-19) |
| Secret bị commit lên repository hoặc gửi kèm source | Ký token giả mọi vai trò; truy cập thẳng database và Storage | user-secrets hoặc biến môi trường; đổi secret khi lộ (NFR-SEC-20) |
| Stack trace hoặc SQL lộ trong response lỗi; lỗi khi kiểm tra quyền dẫn tới cho qua | Lộ cấu trúc nội bộ; truy cập trái phép | Xử lý lỗi tập trung, `ApiResponse<T>`, fail closed (NFR-SEC-03, 21) |
| Spam request đăng nhập | Dò mật khẩu, quá tải endpoint đăng nhập | Rate limit cho endpoint đăng nhập; giới hạn số lượng và dung lượng ảnh mỗi lần upload (NFR-SEC-23) |
| Người ghi nhận chối đã ghi điểm danh, đón về hoặc sự cố | Không xác định được trách nhiệm | Người ghi nhận lấy từ phiên, khóa ngoại RESTRICT, không xóa cứng (NFR-SEC-24) |
| Nhân viên đã nghỉ hoặc bị đổi vai trò dùng lại token cũ | Tiếp tục truy cập dữ liệu | Kiểm tra `is_active`, `role_id`, `token_version` mỗi request (NFR-SEC-08) |
| Swagger hoặc endpoint debug mở ngoài Development | Lộ bản đồ API và chức năng nội bộ | NFR-SEC-22 |
| Trang web khác gọi API từ trình duyệt của người dùng | Thực hiện thao tác thay người dùng | CORS chỉ cho origin của frontend; token Bearer không tự gửi kèm như cookie |
| SQL injection qua tham số lọc hoặc tìm kiếm | Đọc hoặc sửa database trái phép | EF Core truy vấn có tham số, không ghép chuỗi SQL (NFR-SEC-14) |
| Một lệnh xóa ngoài ý muốn kéo theo toàn bộ lịch sử của trẻ | Mất bằng chứng điểm danh, sức khỏe, sự cố, hóa đơn | `ON DELETE RESTRICT` tường minh cho mọi khóa ngoại bắt buộc (NFR-SEC-26) |

### 2.6 Giới hạn đã biết của hệ thống

Sáu điểm sau là giới hạn có chủ đích, cần biết khi vận hành:

- Token nằm trong `localStorage` nên một lỗ hổng XSS ở frontend vẫn đọc được token trong khoảng thời gian token chưa bị thu hồi.
- URL ký của ảnh còn dùng được trong 60 phút kể cả khi phạm vi vừa thay đổi (ví dụ trẻ chuyển lớp).
- Hệ thống không truy vết được ai tạo hay sửa biểu phí, thực đơn, hồ sơ trẻ (kể cả lưu ý sức khỏe) và hồ sơ giáo viên.
- Hệ thống không phải kênh xử lý khẩn cấp. Thông báo chỉ hiện trong ứng dụng và không có trạng thái đã đọc, nên không bảo đảm phụ huynh hay Y tế biết kịp; khi trẻ bị dị ứng cấp, ngộ độc hay tai nạn, nhà trường sơ cứu, gọi cấp cứu và gọi điện cho phụ huynh theo quy trình riêng (D39 mục 15).
- Xác minh người đón dựa vào mắt giáo viên (so khuôn mặt, số CCCD) và cuộc gọi mà hệ thống không kiểm được. Nếu tài khoản phụ huynh bị chiếm, người chiếm có thể đăng ký chính mình làm người đón; hệ thống không báo cho phụ huynh khi người đón bị thay.
- Ghi nhận tiền mặt dựa vào xác nhận của Kế toán; chuyển khoản dựa vào webhook có chữ ký. Ai giữ được `BankWebhook:SecretKey` thì tạo được giao dịch giả, nên khóa là secret ngang `Jwt:Key`. Trong đồ án, Ngân hàng giả lập cho phụ huynh tự tạo "tiền vào" (D57). Một ghi nhận hay đối soát nhầm không sửa, không xóa được trong hệ thống.

---

## 3. Tính sẵn sàng & Độ tin cậy

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-AVAIL-01 | Hệ thống phải dùng được vào mọi lúc nhân viên, giáo viên và phụ huynh cần cho hoạt động hằng ngày: điểm danh, đón trả trẻ, sức khỏe, học phí, liên lạc. | Trung bình |
| NFR-AVAIL-02 | Hành vi điểm danh và xác minh người đón phải nhất quán và có thể dự đoán được, vì liên quan tới việc xác nhận ai được đưa trẻ ra khỏi trường. | Cao |

---

## 4. Khả năng sử dụng

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-USE-01 | Giao diện phải responsive trên các kích thước thiết bị phổ biến, vì giáo viên và phụ huynh dùng trên nhiều loại thiết bị khác nhau. | Cao |
| NFR-USE-02 | Hệ thống phải hiển thị nhất quán các trạng thái đang tải, lỗi, và không có dữ liệu. | Trung bình |
| NFR-USE-03 | Khả năng tiếp cận (accessibility) phải được xử lý ở mức phù hợp với người dùng của hệ thống. | Trung bình |
| NFR-USE-04 | Những luồng gấp về thời gian mà giáo viên dùng (ghi nhận sức khỏe nhanh, điểm danh vào lớp và đón về) phải đủ đơn giản để thao tác nhanh hằng ngày. | Cao |

---

## 5. Khả năng bảo trì

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-MAINT-01 | Code phải giữ đơn giản, dễ đọc; tránh abstraction không cần thiết. | Cao |
| NFR-MAINT-02 | Logic phân quyền phải được định nghĩa ở một chỗ nhất quán, không lặp lại hay hard-code rải rác trong codebase. Mỗi kiểu lọc phạm vi — theo phụ huynh, theo lớp giáo viên — viết một lần và dùng lại. | Cao |
| NFR-MAINT-03 | Mỗi tính năng đáng kể phải được kiểm chứng bằng build và test trước khi coi là hoàn tất. | Trung bình |

---

## 6. Khả năng mở rộng

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-SCALE-01 | Hệ thống phải đáp ứng quy mô của một nhà trẻ đơn lẻ với 5 nhóm vai trò, không cần tới kiến trúc phân tán. | Trung bình |

---

## 7. Tính tương thích

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-COMPAT-01 | Frontend phải chạy được trên các trình duyệt web phổ biến và dùng được trên cả màn hình desktop lẫn di động. | Cao |

---

## 8. Ghi log

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-LOG-01 | Backend phải ghi log các sự kiện ứng dụng liên quan bằng Serilog, trong đó có lỗi phát sinh khi kiểm tra xác thực hoặc phân quyền. | Cao |
| NFR-LOG-02 | Log phải loại trừ mật khẩu, token, secret, API key và mọi thông tin nhạy cảm không cần thiết khác. | Cao |

---

## 9. Toàn vẹn dữ liệu

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-DATA-01 | Thiết kế database phải định nghĩa đầy đủ khóa chính, khóa ngoại, ràng buộc, và trường bắt buộc hoặc cho phép rỗng, có đối chiếu với quy tắc nghiệp vụ. | Cao |
| NFR-DATA-02 | Lỗi phải được xử lý nhất quán để dữ liệu sai hoặc mâu thuẫn không bị hệ thống âm thầm chấp nhận. | Cao |

---

## 10. Sao lưu & Phục hồi

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-BACKUP-02 | Dữ liệu của hệ thống phải khôi phục được khi xảy ra mất mát hoặc hỏng hóc ngoài ý muốn. | Trung bình |

---

## 11. Chất lượng API

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-API-01 | Backend chỉ được phơi bày chức năng qua RESTful API; frontend tuyệt đối không truy cập database trực tiếp. | Cao |
| NFR-API-02 | Endpoint API phải đặt tên rõ ràng, nhất quán, và dùng đúng HTTP method. | Cao |
| NFR-API-03 | Khuôn response và khuôn lỗi của API phải nhất quán giữa các endpoint, dùng đúng HTTP status code. Mọi response — kể cả 401, 403, 404, 405, 415, 429 và 500 — theo đúng một khuôn `ApiResponse<T>` (D38). | Cao |
| NFR-API-04 | API phải có tài liệu qua Swagger/OpenAPI. Swagger UI chỉ bật ở Development. | Trung bình |

Quy ước route và status code chi tiết ở `docs/api/api-conventions.md`.

---

## 12. Triển khai & Môi trường

| Mã | Yêu cầu | Ưu tiên |
|---|---|---|
| NFR-DEPLOY-02 | Cấu hình nhạy cảm (connection string, thông tin đăng nhập, secret) tuyệt đối không được commit vào source control. *(Chi tiết hóa ở NFR-SEC-20.)* | Cao |
| NFR-DEPLOY-03 | Mọi thay đổi schema database phải qua migration có review; không được áp dụng migration khi chưa review. | Cao |

---

## 13. Hạng mục mô tả định tính

Tám hạng mục dưới đây được mô tả định tính, không đặt con số mục tiêu (D41). Yêu cầu định tính tương ứng vẫn có hiệu lực và vẫn kiểm chứng được qua `acceptance-criteria.md`.

| # | Hạng mục | Yêu cầu định tính tương ứng |
|:---- |:---- |:---- |
| 1 | Mục tiêu thời gian phản hồi và thông lượng bằng số | NFR-PERF-01, NFR-PERF-02 |
| 2 | Mã hóa dữ liệu lưu trữ, quản lý vòng đời chứng chỉ, TLS pinning | NFR-SEC-27 |
| 3 | Cam kết uptime / SLA | NFR-AVAIL-01, NFR-AVAIL-02, NFR-SEC-23 |
| 4 | Mức tuân thủ accessibility cụ thể | NFR-USE-03 |
| 5 | Số lượng trẻ, lớp, nhân sự và người dùng đồng thời | NFR-SCALE-01 |
| 6 | Danh sách trình duyệt và thiết bị hỗ trợ | NFR-COMPAT-01 |
| 7 | Công cụ giám sát, thời gian lưu log, quy trình xem lại log | NFR-LOG-01, NFR-LOG-02 |
| 8 | Lịch sao lưu, thời gian lưu giữ, quy trình phục hồi | NFR-BACKUP-02 |
| 9 | Nền tảng hosting, pipeline CI/CD, chiến lược môi trường | NFR-DEPLOY-02, NFR-DEPLOY-03, NFR-SEC-20, NFR-SEC-22 |

Bảo mật **đường truyền** không nằm trong danh sách này: HTTPS và SSL tới Supabase là kiểm soát bắt buộc (NFR-SEC-27).

Bỏ con số không có nghĩa là bỏ yêu cầu. Toàn bộ yêu cầu ở §1–§12 vẫn giữ nguyên hiệu lực. Khi hệ thống được triển khai thật, chín hạng mục trên phải được định lượng lại trước khi đưa vào vận hành.

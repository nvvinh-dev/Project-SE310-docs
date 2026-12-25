# DECISIONS — Hệ thống Quản lý Nhà trẻ

Các quyết định hiện hành của hệ thống: phạm vi, công nghệ, kiến trúc, dữ liệu và
bảo mật. Đây là nguồn tra cứu khi triển khai — mã `Dxx` được các tài liệu khác dẫn
chiếu tới.

---

# 1. Phạm vi hệ thống

## D1 — Loại hệ thống

**Decision:** Hệ thống quản lý nhà trẻ chạy trên nền tảng web.

**Reason:** Nhiều nhóm người dùng khác nhau cùng truy cập từ trình duyệt, phù hợp
kiến trúc Client — API — Database.

---

## D2 — Nhóm tuổi phục vụ

**Decision:** Hệ thống phục vụ nhà trẻ dành cho trẻ từ 3 đến 6 tuổi.

---

## D35 — Mức độ phức tạp của giải pháp

**Decision:** Ưu tiên giải pháp đơn giản, dễ đọc. Không tạo lớp trừu tượng khi
chưa có nhu cầu thực tế; không thêm công nghệ, package hay chức năng ngoài phạm vi
đã mô tả trong tài liệu.

---

## D39 — Phạm vi chi tiết các module

### 1. Dữ liệu sức khỏe nhanh (FR-HEALTH-01)

Bảng `quick_health_statuses` ghi đúng 3 trường:

| Trường | Bắt buộc | Mô tả |
| :---- | :---- | :---- |
| `mood` | Có | 4 giá trị cố định: `Happy` / `Normal` / `Tired` / `Fussy` (hiển thị: Vui vẻ / Bình thường / Mệt / Quấy khóc) |
| `temperature_celsius` | Không | Đơn vị °C, `numeric(4,1)` |
| `notes` | Có | Văn bản tự do, tối đa 1000 ký tự |

Giá trị `mood` lưu bằng chuỗi tiếng Anh, khai báo hằng số C# trong
`NhaTre.Domain.Constants.HealthMoods` — cùng nguyên tắc với `Roles` (D20), để dữ
liệu không phụ thuộc ngôn ngữ hiển thị.

Giáo viên ghi được cho nhiều trẻ của lớp trong một lần gửi (mục 21); mỗi trẻ vẫn là một bản
ghi riêng, đủ ba trường như trên, và sinh một thông báo riêng cho phụ huynh.

### 2. Hồ sơ trẻ (FR-STU-01)

Bảng `children` có đúng 5 trường, mỗi trường do một vai trò ghi:

| Trường | Vai trò ghi |
| :---- | :---- |
| `full_name`, `date_of_birth`, `enrollment_date` | Kế toán (FR-STU-01) |
| `class_id` | Admin (FR-CLASS-01) |
| `health_notes` | Y tế (FR-HEALTH-06, mục 14) |

Không có giấy tờ đính kèm, không có cột trạng thái học sinh. Trẻ nghỉ học thì được
gỡ khỏi lớp (`class_id = null`).

### 3. Khối và lớp học (FR-CLASS-01 … FR-CLASS-04)

Trường có đúng 3 khối cố định, khớp nhóm tuổi 3–6 của D2. Khối được tạo sẵn bằng migration với id
cố định; không có chức năng tạo, sửa hay bỏ khối.

| `id` | Khối | Độ tuổi | `min_age_months` | `max_age_months` |
| ----: | :---- | :---- | ----: | ----: |
| 1 | Mầm | 3–4 tuổi | 36 | 48 |
| 2 | Chồi | 4–5 tuổi | 48 | 60 |
| 3 | Lá | 5–6 tuổi | 60 | 72 |

Mỗi khối có nhiều lớp do Admin tạo (FR-CLASS-03). Lớp luôn thuộc đúng một khối
(`classes.grade_level_id`); khoảng tuổi của lớp là khoảng tuổi của khối. Ba lớp có sẵn mang tên
Mầm 1, Chồi 1, Lá 1 và thuộc ba khối tương ứng.

Khoảng tuổi tính **nửa mở**: trẻ thuộc khối khi `min_age_months ≤ tuổi < max_age_months`. Tuổi là
số tháng tròn tính từ ngày sinh đã lưu tới hôm nay theo giờ `Asia/Ho_Chi_Minh`; ví dụ trẻ sinh
ngày 15/03/2022 tròn 47 tháng vào ngày 14/03/2026 và tròn 48 tháng từ ngày 15/03/2026. Nhờ vậy
mỗi mốc chỉ thuộc một khối: trẻ đúng 48 tháng vào khối Chồi, đúng 60 tháng vào khối Lá. Trẻ dưới
36 tháng hoặc từ 72 tháng trở lên không xếp được vào lớp nào. Trẻ được xếp vào bất kỳ lớp nào
đang hoạt động của khối khớp tuổi.

**Quản lý lớp (FR-CLASS-03).** Chỉ Admin tạo, sửa và lưu trữ lớp:

- **Tạo lớp:** chọn khối và nhập tên. Tên bỏ khoảng trắng hai đầu, không trống, tối đa 100 ký tự,
  và không trùng tên lớp nào khác kể cả lớp đã lưu trữ, so không phân biệt hoa thường ("chồi 1"
  trùng "Chồi 1"); trùng → 409. Backend kiểm trước khi ghi; `classes.name` UNIQUE chặn thêm trùng y
  hệt.
- **Sửa lớp:** đổi tên theo cùng quy tắc. Chỉ đổi khối khi lớp chưa có trẻ; lớp còn trẻ → 409.
- **Lưu trữ lớp:** không có xóa cứng. Lưu trữ đặt `classes.archived_at_utc`, một chiều, không có
  API mở lại. Lớp còn trẻ → 409, Admin phải chuyển hoặc gỡ hết trẻ trước. Lưu trữ gỡ giáo viên
  chủ nhiệm và toàn bộ giáo viên phụ của lớp trong cùng transaction.
- **Sau khi lưu trữ:** lớp không còn ở danh sách xếp lớp, phân công giáo viên và dashboard; mọi
  thao tác trên lớp đó (sửa, lưu trữ lần nữa, xếp trẻ, gán giáo viên) → 409. `TeacherScope` bỏ qua
  lớp đã lưu trữ. Ảnh hoạt động của lớp được giữ nguyên cả bản ghi lẫn file trên Storage
  (`activity_photos.class_id` là `Restrict`, D37).

**Sĩ số (FR-CLASS-04).** Admin đặt riêng cho từng lớp `min_capacity` và `max_capacity`; để trống
là không giới hạn. Khi đặt cả hai thì `1 ≤ min_capacity ≤ max_capacity` (D51).

- **Tối đa chặn cứng.** Xếp trẻ vào lớp đã đủ `max_capacity` → 409; trẻ đang ở chính lớp đó không
  tính thêm. Khi xếp trẻ, backend khóa dòng lớp đích bằng `SELECT ... FOR UPDATE` trong transaction
  rồi mới đếm, để hai Admin xếp cùng lúc vào chỗ trống cuối cùng chỉ một yêu cầu thành công.
- **Không hạ tối đa dưới số trẻ đang có.** Đặt `max_capacity` nhỏ hơn số trẻ hiện tại → 409, sĩ
  số cũ giữ nguyên.
- **Tối thiểu chỉ cảnh báo.** Lớp có ít trẻ hơn `min_capacity` hiện cảnh báo trên thẻ lớp; xếp,
  chuyển hay gỡ trẻ vẫn được, vì lớp mới tạo luôn bắt đầu từ 0 trẻ.

**Reason:** Số lớp của một khối phụ thuộc số trẻ nhập học từng năm, nên nhà trường cần mở thêm lớp
mà không đổi cấu trúc độ tuổi. Giữ khoảng tuổi ở khối thì các lớp cùng khối không thể lệch tuổi
nhau. Lưu trữ thay cho xóa vì ảnh hoạt động vẫn gắn với lớp, và khóa ngoại `Restrict` không cho
xóa lớp còn bản ghi tham chiếu.

Mỗi lớp có tối đa một giáo viên chủ nhiệm (`classes.homeroom_teacher_id`) và có thể có thêm
giáo viên phụ (bảng `class_teachers`). Giáo viên phụ có quyền như giáo viên chủ nhiệm với trẻ
lớp đó (D40 mục 2); giáo viên chủ nhiệm là người chịu trách nhiệm chính của lớp. Một giáo viên
không vừa là giáo viên chủ nhiệm vừa là giáo viên phụ của cùng một lớp, và được phụ trách nhiều
lớp. Admin thay **toàn bộ** danh sách giáo viên phụ của một lớp qua
`PUT /api/classes/{id}/assistant-teachers`; danh sách rỗng là gỡ hết, nên không cần endpoint
`DELETE`. Phân công không có thời hạn: giáo viên lớp khác đến trông thay thì Admin thêm vào,
xong việc thì gỡ ra.

**Reason:** Một lớp mầm non thường có ít nhất hai giáo viên cùng trông. Nếu chỉ giáo viên chủ
nhiệm thao tác được, ngày giáo viên chủ nhiệm vắng không ai điểm danh, giao trẻ hay ghi sự cố
trên hệ thống. Mỗi bản ghi vẫn lưu đúng giáo viên đã ghi (`recorded_by_teacher_id`), nên lớp
có nhiều giáo viên vẫn truy được ai làm gì.

### 4. Biểu phí học (FR-TUITION-01)

Một mức phí chung cho toàn trường, không phân theo lớp, nhóm tuổi hay dịch vụ.
`tuition_fees` là danh mục phẳng (`description`, `amount`).

Khi tạo hóa đơn, số tiền và mô tả lấy mặc định từ biểu phí rồi **chép vào hóa đơn**
(`invoices.amount`, `invoices.description`). Kế toán ghi kỳ thu vào mô tả, ví dụ "Học
phí tháng 10/2026", và sửa được số tiền, mô tả khi hóa đơn còn `unpaid` (BR-TUITION-12).
Sửa biểu phí sau đó không làm đổi hóa đơn đã lập. Hóa đơn không có cột kỳ riêng. Mỗi hóa
đơn có mã thanh toán do server sinh, dùng làm nội dung chuyển khoản (D21 mục 1).

**Reason:** Hóa đơn đã thanh toán phải giữ đúng nội dung phụ huynh đã nộp tiền theo.
Đọc mô tả qua `tuition_fee_id` thì mọi hóa đơn trùng một mô tả (chỉ có một mức phí),
và sửa biểu phí sẽ đổi luôn hóa đơn đã `paid`. Kỳ thu không tham gia tính toán nào:
doanh thu tính theo thời điểm thanh toán (mục 12).

### 5. Giới hạn ảnh upload (FR-INCIDENT-02, FR-MEDIA-01, FR-PICKUP-03)

Tối đa 5 ảnh mỗi lần upload, mỗi ảnh ≤ 5 MB, chỉ chấp nhận `image/jpeg` và
`image/png`. Ảnh khuôn mặt người đón là ngoại lệ về số lượng: **đúng 1 ảnh** cho
mỗi người đón, cùng giới hạn dung lượng và định dạng. Validate ở tầng Api **trước
khi** file tới `IFileStorageService`.

### 6. Sự kiện tạo thông báo (FR-NOTI-01, FR-NOTI-02, FR-NOTI-04)

Đúng 8 sự kiện:

1. Có hóa đơn mới cho con, hoặc hóa đơn `unpaid` của con được sửa (FR-TUITION-02) →
   gửi phụ huynh. Sửa số tiền hoặc mô tả thì báo phụ huynh của trẻ nội dung mới. Sửa
   hóa đơn sang trẻ khác thì báo phụ huynh trẻ cũ rằng hóa đơn đã được điều chỉnh sang
   bé khác và không cần thanh toán (không ghi tên trẻ mới), rồi báo phụ huynh trẻ mới
   như một hóa đơn mới. Yêu cầu sửa không đổi gì thì không gửi.
2. Có bản ghi sự cố (FR-INCIDENT-01) hoặc bản ghi sức khỏe nhanh (FR-HEALTH-01) mới
   của con → gửi phụ huynh. Riêng **sự cố** gửi thêm cho mọi tài khoản Y tế đang hoạt
   động (`is_active = true`). Số đo chiều cao, cân nặng (FR-HEALTH-02, FR-HEALTH-03)
   không sinh thông báo.
3. Kế toán / Văn phòng phát thông báo nghỉ học (FR-NOTI-03) → gửi mọi tài khoản
   Phụ huynh đang hoạt động.
4. Có ảnh hoạt động mới của lớp con → gửi phụ huynh trong lớp.
5. Phụ huynh gửi phản ánh mới (FR-COMPLAINT-01) → gửi mọi tài khoản Admin đang hoạt động.
   Nội dung ghi họ tên phụ huynh và họ tên trẻ, không chép nội dung phản ánh.
6. Ban giám hiệu xử lý xong một phản ánh (FR-COMPLAINT-02) → gửi phụ huynh đã gửi phản
   ánh đó.
7. Kế toán tạo hoặc sửa thực đơn tuần mà có ngày trùng thành phần gây dị ứng của trẻ (FR-MENU-03, mục 19)
   → gửi phụ huynh của từng trẻ bị trùng và mọi tài khoản Y tế đang hoạt động. Nội dung ghi họ
   tên trẻ, ngày và tên thành phần gây dị ứng trùng. Sửa thực đơn mà tập (trẻ, ngày, thành phần gây dị ứng) bị trùng
   không đổi thì không gửi lại.
8. Trẻ bị điểm danh vắng không phép (FR-ATT-01) → gửi phụ huynh của trẻ. Giáo viên ghi kết quả
   liên hệ "không liên lạc được" (FR-ATT-04, mục 20) → gửi mọi tài khoản Admin đang hoạt động,
   nội dung ghi họ tên trẻ và lớp.

Chỉ Phụ huynh, Y tế và Admin nhận thông báo; Admin chỉ nhận thông báo phản ánh mới và thông
báo không liên lạc được với người đón của trẻ vắng không phép. Thông báo sự cố gửi phụ huynh và Y tế cùng
một nội dung: họ tên trẻ, thời điểm xảy ra theo giờ Việt Nam và mô tả, không ghi lớp
(D40 mục 3).

Mọi thông báo được ghi qua một service dùng chung, `INotificationService`. Chức năng
phát sinh sự kiện tự soạn nội dung, lưu xong bản ghi của mình rồi gọi service với một
trong sáu nhóm người nhận (thông báo trùng dị ứng gửi cùng lúc cho phụ huynh của từng trẻ bị trùng và mọi Y tế): phụ huynh của một trẻ, phụ huynh của một lớp, mọi tài khoản
Y tế đang hoạt động, mọi tài khoản Phụ huynh đang hoạt động, mọi tài khoản Admin đang hoạt
động, và đúng một tài khoản (phụ huynh đã gửi phản ánh). Chỉ service này ghi bảng
`notifications`; không có API cho client tạo thông báo (BR-NOTIFICATION-02).

**Reason:** Y tế là người xử lý chuyên môn khi trẻ gặp sự cố nên cần biết ngay, không
đợi tới lúc tự mở lịch sử. Bản ghi sức khỏe nhanh phát sinh hằng ngày ở mọi lớp;
gửi cả loại này cho Y tế sẽ làm thông báo sự cố bị lẫn giữa rất nhiều thông báo
thường. Thông báo hóa đơn đã gửi thì không thu hồi được và phụ huynh nộp tiền theo
nội dung đó, nên hóa đơn được sửa phải báo lại; nếu không, phụ huynh nộp theo số tiền
cũ trong khi Kế toán chỉ ghi nhận thu đủ số tiền hóa đơn (BR-TUITION-13). Phản ánh có thể
là việc nghiêm trọng như giáo viên làm hại trẻ, nên Ban giám hiệu cần biết ngay. Chín chức
năng ở bảy module cùng tạo thông báo; gom việc chọn người nhận vào
một service để quy tắc người nhận (BR-NOTIFICATION-01) chỉ hiện thực ở một chỗ.

### 7. Vòng đời tài khoản (FR-USER-01, FR-USER-02)

Tài khoản chỉ được vô hiệu hóa (`users.is_active = false`), không xóa cứng bản ghi
`users`. Xóa tài khoản sẽ kéo theo mất lịch sử điểm danh, sức khỏe và sự cố mà
người đó đã ghi nhận (D37).

Admin mở lại được tài khoản đã bị vô hiệu hóa (`is_active = true`). Mở lại không
tăng `token_version`: thao tác vô hiệu hóa đã tăng cột này (D48), nên token cũ vẫn
hết hiệu lực và người dùng phải đăng nhập lại. Vô hiệu hóa tài khoản đã bị vô hiệu
hóa, hoặc mở lại tài khoản đang hoạt động → 409, không ghi `security_events` (D50).

Admin sửa họ tên. Chỉ tài khoản do Admin quản lý mật khẩu mới cho sửa trực tiếp email và đặt lại mật khẩu (D20). Đổi vai trò qua FR-USER-02. Mở lại không thay cho kích hoạt.

Giữ cờ khóa khi đổi vai trò. Chuyển sang Phụ huynh lần đầu cần kích hoạt theo D20, nếu bị khóa thì chỉ gửi lời mời sau khi mở lại.
Tài khoản chờ kích hoạt không được đổi vai trò. Đổi sang đúng vai trò tài khoản đang có → 409, không tăng `token_version`,
không ghi `security_events`. Dữ liệu gắn với vai trò cũ (hồ sơ `teachers`, lớp chủ
nhiệm, liên kết phụ huynh–trẻ) không chặn việc đổi vai trò và được giữ nguyên, nhưng
không cho thêm quyền nào: mọi chức năng xét vai trò trước rồi mới xét phạm vi, và
thông báo qua liên kết phụ huynh–trẻ chỉ gửi tới tài khoản đang có vai trò Phụ huynh
(mục 6).

Admin **không** vô hiệu hóa và **không** đổi vai trò của chính tài khoản mình
(FR-USER-01, FR-USER-02) → 409. Mọi thao tác vô hiệu hóa hay đổi vai trò làm hệ thống
không còn tài khoản Admin nào đang hoạt động cũng bị từ chối (409); backend đếm lại
số Admin đang hoạt động trong cùng transaction với thao tác, nên hai Admin thao tác
lên nhau cùng lúc không làm mất Admin cuối cùng.

**Reason:** Chỉ Admin cứu được một tài khoản Admin bị khóa. Mất Admin cuối cùng thì
không còn đường nào trong hệ thống để mở lại, phải sửa thẳng database.

### 8. Xuất file báo cáo (FR-TUITION-04)

Chỉ báo cáo doanh thu (FR-TUITION-03) hỗ trợ xuất Excel/PDF. Không xuất hóa đơn,
không xuất danh sách trẻ.

### 9. Lịch sử sức khỏe Y tế xem lại (FR-HEALTH-04)

Lịch sử gộp cả 3 nguồn theo thứ tự thời gian giảm dần: `incidents`,
`growth_measurements` và `quick_health_statuses`.

Y tế xem được ảnh sự cố. Mỗi sự cố trong lịch sử kèm `photoCount` (số ảnh đã đính),
không kèm URL ảnh. Muốn xem ảnh thì Y tế mở sự cố đó qua `GET /api/incidents/{id}`:
Y tế mở được sự cố của mọi trẻ trong trường, response kèm từng ảnh với URL ký hạn 60
phút (D53). Giáo viên gọi cùng route vẫn chỉ trong lớp mình phụ trách (D40 mục 2).
Y tế không đính ảnh (FR-INCIDENT-02 chỉ của Giáo viên).

**Reason:** Bản ghi sức khỏe nhanh của giáo viên thường là dấu hiệu sớm nhất (trẻ
mệt hôm trước, hôm sau có sự cố). Loại nó khỏi lịch sử làm Y tế mất đúng phần dữ
liệu hữu ích nhất. Ảnh cho Y tế thấy vết thương, vết phát ban mà mô tả bằng chữ không
tả hết. Lịch sử không phân trang, nên URL ký chỉ được cấp khi Y tế mở một sự cố, không
cấp cho mọi ảnh của trẻ mỗi lần xem lịch sử.

### 10. Phạm vi phụ huynh xem dữ liệu (FR-ATT-02, FR-MEDIA-02, FR-TUITION-05, FR-TUITION-07, FR-HEALTH-05, FR-INCIDENT-03)

Giới hạn **chỉ con mình** cho các luồng điểm danh, ảnh hoạt động, hóa đơn, sức khỏe và sự
cố, lọc qua bảng `child_guardians`. Truy cập dữ liệu trẻ khác trả về **404**, không
phải 403: trả 403 là gián tiếp xác nhận bản ghi có tồn tại.

FR-HEALTH-05 dùng route riêng `GET /api/children/{childId}/health`, chỉ Phụ huynh:
lấy `health_notes` và hai danh sách `quickHealthStatuses`, `growthMeasurements` trong một
lần gọi; không gộp sự cố (FR-INCIDENT-03). Cả ba truy vấn lọc liên kết theo claim `sub`,
không phụ thuộc lớp. Trẻ không tồn tại và trẻ không liên kết cùng trả 404 với message
"Không tìm thấy trẻ."; con mình chưa có bản ghi thì trả hai danh sách rỗng.

FR-INCIDENT-03 dùng hai route riêng, chỉ Phụ huynh: `GET /api/children/{childId}/incidents`
(danh sách) và `GET /api/children/{childId}/incidents/{incidentId}` (một sự cố). Cả hai truy
vấn lọc liên kết theo claim `sub`, không phụ thuộc lớp. Danh sách: trẻ không tồn tại và trẻ
không liên kết cùng trả 404 "Không tìm thấy trẻ."; con mình chưa có sự cố thì trả danh sách
rỗng. Một sự cố: sự cố không tồn tại, sự cố của trẻ khác và trẻ không liên kết cùng trả 404
"Không tìm thấy sự cố.". Như Y tế ở mục 9, danh sách chỉ kèm số ảnh; URL ký hạn 60 phút cấp
khi phụ huynh mở một sự cố (D53).

**Reason:** Phụ huynh cần đủ ba loại dữ liệu trên cùng màn hình, trong khi route số đo của
Y tế có phạm vi toàn trường. Route riêng giữ nguyên quyền Y tế và tránh rẽ nhánh phạm vi
theo vai trò trong cùng endpoint. Hai danh sách tách biệt để frontend dùng số đo cho bảng/
biểu đồ và sức khỏe nhanh cho danh sách; mỗi danh sách mới nhất trước, trùng thời điểm thì
theo id tăng dần, không phân trang. Hợp đồng JSON ở [API sức khỏe phụ huynh](api/parent-health.md).

FR-MEDIA-02 dùng route `GET /api/children/{childId}/activity-photos?page=&pageSize=`, chỉ Phụ
huynh: phụ huynh chọn con, không chọn lớp, và nhận ảnh của lớp mà con đó **đang** thuộc. Truy vấn
lọc liên kết theo claim `sub` và so `children.class_id` với lớp của ảnh. Trẻ không tồn tại, trẻ
không liên kết và id lớp gửi vào chỗ id trẻ cùng trả 404 "Không tìm thấy trẻ."; con chưa xếp lớp
hoặc lớp chưa có ảnh thì trả trang rỗng. Con chuyển lớp thì thấy mọi ảnh của lớp mới, kể cả ảnh
chia sẻ trước khi con vào lớp, và không còn thấy ảnh lớp cũ. Danh sách phân trang theo khuôn chung
(api-conventions §2.1, mặc định 20, tối đa 100), mới nhất trước, trùng thời điểm tải lên thì theo
id tăng dần; chỉ ảnh của trang đang xem được ký URL hạn 60 phút (D53). Tham số trang sai trả 400
trước khi xét trẻ.

**Reason:** Phụ huynh đã có `childId` từ danh sách con của mình, nên route theo con giống các
API phụ huynh khác và phụ huynh không thể chỉ định lớp nào ngoài lớp của con. Ảnh hoạt động tích
lũy suốt năm học và mỗi ảnh trong trang cần một lần xin URL ký từ Storage, nên danh sách này có
phân trang dù các danh sách phụ huynh khác trả toàn bộ.

### 11. Người đến đón không khớp người đã đăng ký (FR-PICKUP-02)

Giáo viên **tự gọi điện** bằng điện thoại của mình để xác minh; hệ thống không có chức
năng gọi, chỉ hiển thị số điện thoại. Thứ tự ưu tiên (D24):

1. Gọi người đón chính.
2. Người đón chính không nghe máy thì gọi người dự phòng (nếu có).
3. Một trong hai người xác nhận người đang đứng đón được phép đón trẻ → giáo viên
   giao trẻ và ghi nhận với `pickup_method = 'PhoneConfirmed'`, nhập họ tên người
   đến đón, chọn người đã xác nhận.
4. Không ai xác nhận (không nghe máy, từ chối, hoặc trẻ không có người dự phòng mà
   người chính không nghe máy) → **không giao trẻ, không tạo bản ghi đón về**.
   Nhà trường tiếp tục liên hệ theo quy trình riêng, bên ngoài hệ thống.

Hệ thống không kiểm được cuộc gọi; thứ tự ưu tiên được bảo đảm bằng cách giao diện
luôn hiện người đón chính trước. Người xác nhận phải là người đón đã đăng ký của
đúng trẻ đó (D44 mục 3).

Trẻ chưa có người đón chính thì không có ai để đối chiếu hay gọi xác minh: hệ thống
từ chối ghi nhận đón về (409).

**Reason:** Đây là chức năng liên quan trực tiếp tới an toàn trẻ. Cho phép ghi nhận
tự do rồi chỉ đánh dấu bất thường thì hệ thống không ngăn được gì. Người được gọi
xác minh là người phụ huynh đã chọn và đã khai đủ danh tính, nên lời xác nhận của
họ có trọng lượng hơn lời tự giới thiệu của người đến đón.

### 12. Thống kê dashboard (FR-DASH-02/03/04)

Khoảng thời gian là **tháng hiện tại**, không có bộ lọc khoảng ngày tùy chọn. Riêng số lượng trẻ
là số tại lúc xem: không có lịch sử phân lớp để tính theo tháng.

| Thống kê | Nội dung |
| :---- | :---- |
| Số lượng trẻ | Tổng toàn trường + tách theo 3 khối |
| Điểm danh | Tỷ lệ có mặt trong tháng, tách theo 3 khối |
| Doanh thu | Tổng thu trong tháng + số hóa đơn còn `unpaid` (mọi hóa đơn, không lọc theo tháng) |

Trẻ và bản ghi điểm danh được tính vào khối của lớp **hiện tại** của trẻ; số toàn trường là tổng
ba khối. Gộp theo khối thì số liệu không đổi khi trẻ chuyển lớp trong cùng khối. Lớp đã lưu trữ
không còn trẻ nên không xuất hiện trong thống kê.

Khi tính thống kê điểm danh phải lọc `status = 'Present'` trước — xem ghi chú về
`check_in_time` ở D23.

Tỷ lệ có mặt là số bản ghi `Present` chia tổng số bản ghi điểm danh có `attendance_date` trong
tháng; ngày không điểm danh không có bản ghi nên không tính là vắng, tháng chưa có bản ghi thì tỷ lệ
để trống (`null`), không phải 0. Lớp của một bản ghi lấy theo `children.class_id` **lúc xem**:
`attendances` không lưu lớp lúc điểm danh, nên trẻ chuyển lớp giữa tháng được tính toàn bộ cho lớp
mới, trẻ đã gỡ khỏi lớp (mục 2) không được tính. Tỷ lệ toàn trường cộng từ 3 lớp, cùng cách với số
lượng trẻ. Muốn tính theo lớp lúc điểm danh thì phải thêm cột lớp vào `attendances`.

### 13. Hai phạm vi hẹp kèm theo

- **FR-USER-02:** "Quản lý quyền" là đổi vai trò của một user trong 5 vai trò cố
  định; không tạo hay sửa quyền chi tiết.
- **FR-MENU:** Kế toán là vai trò duy nhất tạo và sửa thực đơn tuần, và xem được thực
  đơn của mọi tuần. Phụ huynh xem được thực đơn tuần của nhà trường ở dạng chỉ đọc.
  - Mỗi tuần có tối đa một thực đơn, tìm theo `week_start_date` là **thứ Hai** của tuần.
    Nhà trường chỉ tổ chức bữa ăn từ thứ Hai đến thứ Sáu, nên thực đơn có 1–5 ngày, chỉ gồm
    những ngày có thực đơn; `day_of_week` theo ISO 8601 (1 = thứ Hai … 5 = thứ Sáu), ngày 6, 7
    hay quá 5 ngày → 400. Mô tả mỗi ngày không trống, tối đa 1000 ký tự sau khi cắt khoảng
    trắng hai đầu.
  - Mỗi ngày có thêm danh sách thành phần gây dị ứng của món (`allergenCodes`, mục 19); không gửi hay gửi
    rỗng là ngày đó không có thành phần gây dị ứng nào trong danh mục.
  - Tạo cho tuần đã có thực đơn → 409. **Sửa** là gửi lại đủ các ngày của tuần: ngày đã có
    thì sửa mô tả và thành phần gây dị ứng, ngày mới thì thêm, ngày không gửi bị gỡ khỏi thực đơn. Không đổi được tuần
    của một thực đơn. Hai Kế toán sửa cùng lúc thì lần sau ghi đè lần trước.
  - Tuần chưa có thực đơn → 404, không tạo bản ghi rỗng. Tạo và sửa thực đơn chỉ sinh thông báo
    trùng dị ứng (mục 6, sự kiện 7), không ghi `security_events`.

### 14. Lưu ý sức khỏe của trẻ (FR-HEALTH-06, FR-HEALTH-07)

Cột `children.health_notes` ghi dị ứng (thức ăn, thuốc), bệnh nền và những điều cần
chú ý khi chăm sóc trẻ.

- Văn bản tự do, cho phép rỗng, tối đa 1000 ký tự. Hệ thống không đối chiếu văn bản này với
  thực đơn; dị ứng thức ăn nằm trong danh mục thì Y tế chọn thêm ở danh sách thành phần gây dị ứng của trẻ
  (mục 19), phần này mới được đối chiếu. Lưu ý vẫn ghi dị ứng thuốc, bệnh nền và dị ứng ngoài
  danh mục.
- Backend bỏ khoảng trắng hai đầu rồi mới đo độ dài và lưu; còn rỗng thì lưu `null`.
  API đọc lưu ý trả `null` khi trẻ không có lưu ý. Độ dài đếm theo đơn vị UTF-16, như
  `string.Length` của .NET và `.length` của JavaScript (ký tự ngoài BMP như emoji tính 2).
- **Chỉ Y tế ghi và sửa**, theo thông tin phụ huynh cung cấp khi nhập học hoặc khi
  tình trạng của trẻ thay đổi. Trẻ không còn lưu ý thì Y tế xóa trắng nội dung.
- API ghi là `PUT /api/children/{childId}/health-notes`, ghi đè toàn bộ lưu ý. Body chỉ
  có `healthNotes` và trường này phải có mặt: thiếu hoặc gõ sai tên trường → 400, để
  client gửi thiếu không xóa mất lưu ý đang có. `null`, chuỗi rỗng hay chỉ khoảng trắng
  là xóa trắng. Phản hồi là trẻ đã sửa, cùng dạng danh sách Y tế chọn trẻ (D45).
- Người xem:

  | Vai trò | Phạm vi |
  | :---- | :---- |
  | Y tế | Mọi trẻ trong trường |
  | Giáo viên | Trẻ lớp mình, hiện ngay trong danh sách trẻ của lớp |
  | Phụ huynh | Con mình |

- Kế toán và Admin không nhận trường này, kể cả ở API hồ sơ trẻ của Kế toán (D45).

**Reason:** Với dị ứng và bệnh nền, biết trước quan trọng hơn ghi lại sau. Giáo viên
là người trực tiếp cho trẻ ăn và chăm sóc hằng ngày nên phải thấy lưu ý ngay trong
danh sách lớp. Y tế ghi thay cho Kế toán vì đây là dữ liệu y tế, còn Kế toán không
xem dữ liệu sức khỏe (D40 mục 3).

### 15. Ranh giới với xử lý khẩn cấp

Hệ thống **ghi nhận và thông báo**, không phải kênh xử lý khẩn cấp.

- Khi trẻ bị dị ứng cấp, ngộ độc hay tai nạn, việc sơ cứu, gọi cấp cứu và gọi điện
  cho phụ huynh làm theo quy trình của nhà trường, bên ngoài hệ thống. Giáo viên
  ghi sự cố (FR-INCIDENT-01) sau khi đã xử lý.
- Thông báo chỉ hiện trong ứng dụng và không có trạng thái đã đọc (D25), nên không
  được dùng để xác nhận rằng phụ huynh hay Y tế đã biết chuyện.
- Một sự việc ảnh hưởng nhiều trẻ, ví dụ ngộ độc thực phẩm, được ghi thành **một sự
  cố cho mỗi trẻ**. Hệ thống không có sự cố tập thể.


### 16. Liên kết phụ huynh–trẻ (FR-STU-02)

**Kế toán / Văn phòng** tạo và gỡ liên kết giữa tài khoản Phụ huynh và hồ sơ trẻ
(`child_guardians`), ngay trong màn hình hồ sơ nhập học.

- Tài khoản Phụ huynh do Admin mời và chủ tài khoản kích hoạt trước (FR-USER-01). Kế toán chỉ chọn tài khoản có
  sẵn, không tạo hay sửa tài khoản.
- Khi chọn, Kế toán chỉ nhận id, họ tên và email của các tài khoản vai trò Phụ huynh
  đang hoạt động (D45). Id là mã Kế toán gửi lại khi liên kết hoặc gỡ liên kết.
- Tài khoản không tồn tại, không phải vai trò Phụ huynh hoặc chưa kích hoạt hoặc đang bị vô hiệu hóa → 400,
  cùng một message: tách riêng thì Kế toán dò được vai trò và trạng thái của tài khoản
  khác qua API liên kết. Liên kết đã có → 409 (khóa chính tổ hợp).
- Một trẻ có thể liên kết với nhiều phụ huynh; một phụ huynh có thể liên kết với
  nhiều trẻ.
- Kế toán xem được các phụ huynh đã liên kết với một trẻ, kể cả tài khoản đã bị vô
  hiệu hóa hoặc đã đổi vai trò, để gỡ được liên kết sai; danh sách không kèm vai trò
  hay trạng thái tài khoản (D45). Gỡ liên kết không xét vai trò hay trạng thái tài khoản.
- **Gỡ liên kết** xóa dòng `child_guardians` (ngoại lệ Xóa ở D40 mục 1). Phạm vi
  phụ huynh tính lại ở mỗi request, nên phụ huynh mất quyền xem trẻ đó ngay từ request
  kế tiếp.

**Reason:** Liên kết được tạo đúng lúc làm hồ sơ nhập học, khi phụ huynh có mặt tại
văn phòng và giấy tờ của trẻ đang trên tay Kế toán. Liên kết là dữ liệu quyết định
phân quyền (ASSET-02): gán nhầm là lộ toàn bộ dữ liệu của trẻ cho người khác, nên
giao diện phải hiện họ tên và email của tài khoản để Kế toán đối chiếu trước khi
lưu, và mỗi lần tạo hay gỡ liên kết đều được ghi vào `security_events` loại
`guardian_link_changed` (D50).


### 17. Dữ liệu sự cố (FR-INCIDENT-01)

Bảng `incidents` ghi 2 trường do giáo viên nhập; trẻ là khóa tra cứu, người ghi nhận
lấy từ phiên (D44 mục 2):

| Trường | Bắt buộc | Mô tả |
| :---- | :---- | :---- |
| `occurred_at` | Có | Thời điểm xảy ra. Phải ghi rõ múi giờ (`...Z` hoặc `...+07:00`), không được sau thời điểm hiện tại (cho phép đồng hồ máy lệch 5 phút), không giới hạn phía quá khứ |
| `description` | Có | Văn bản tự do, tối đa 1000 ký tự; bỏ khoảng trắng hai đầu rồi mới đo độ dài và lưu |

Sự cố đã tạo không sửa mô tả, không xóa.

**Reason:** Sự cố được ghi sau khi đã xử lý (mục 15), nên thời điểm xảy ra khác giờ
ghi và phải do giáo viên nhập, không lấy giờ server như `quick_health_statuses.recorded_at`.
Chuỗi thời gian không có múi giờ không biết là giờ Việt Nam hay UTC, nên bị từ chối
thay vì đoán. Không chặn phía quá khứ để giáo viên ghi bù được sự cố của những ngày
trước. Giới hạn mô tả bằng ghi chú sức khỏe nhanh (mục 1) để chặn chuỗi quá dài từ
client (D44 mục 1).

### 18. Phản ánh của phụ huynh (FR-COMPLAINT-01, FR-COMPLAINT-02)

Phụ huynh gửi phản ánh về con mình tới Ban giám hiệu (vai trò Admin), cho những việc phụ huynh
không muốn hoặc không thể báo qua giáo viên, kể cả việc do chính giáo viên gây ra. Hệ thống chỉ
ghi nhận, chuyển tới Ban giám hiệu và báo kết quả; việc xử lý thật (gặp phụ huynh, làm rõ với
giáo viên, kỷ luật) làm ngoài hệ thống theo quy trình của nhà trường.

- **Gửi:** chỉ Phụ huynh, cho trẻ có liên kết với mình (mục 10). Nội dung bắt buộc, tối đa 2000
  ký tự sau khi bỏ khoảng trắng hai đầu, chỉ là chữ. Gửi xong không sửa, không xóa. Không có
  trường chọn giáo viên bị phản ánh: phụ huynh tự mô tả trong nội dung.
- **Xem:** phụ huynh của trẻ xem mọi phản ánh của trẻ đó, kể cả do phụ huynh khác của trẻ gửi,
  kèm trạng thái và kết quả, không kèm người xử lý. Admin xem mọi phản ánh, có phân trang và lọc
  theo trạng thái. Giáo viên, Kế toán, Y tế không xem phản ánh nào, kể cả phản ánh nói về chính
  mình (→ 403).
- **Trạng thái** (`complaints.status`, hằng số `ComplaintStatuses`): `New` → `InProgress` →
  `Resolved`, hoặc thẳng `New` → `Resolved`. Phản ánh mới luôn `New` do server đặt. Chuyển sang
  `Resolved` phải kèm kết quả (`resolution`, tối đa 2000 ký tự). Đã `Resolved` thì không đổi được
  nữa (→ 409). Người xử lý (`handled_by_user_id`) và thời điểm xử lý xong (`resolved_at`) do server
  đặt.
- **API:** phụ huynh gọi `POST`/`GET /api/children/{childId}/complaints`; Admin gọi
  `GET /api/complaints?status=&page=&pageSize=` và `PUT /api/complaints/{id}/handling` gửi
  `{ status, resolution }`. Không có endpoint `DELETE`.
- **Thông báo:** phản ánh mới báo mọi tài khoản Admin đang hoạt động; xử lý xong báo phụ huynh đã
  gửi (mục 6).

**Reason:** Sự cố chỉ giáo viên của lớp ghi được (FR-INCIDENT-01), nên việc do chính giáo viên
gây ra có thể không bao giờ được ghi. Phụ huynh cần một kênh không đi qua giáo viên, tới đúng
người có thẩm quyền với giáo viên là Ban giám hiệu. Giáo viên không xem được phản ánh để phụ
huynh không e ngại khi gửi. Trạng thái và kết quả trên hệ thống cho phụ huynh biết phản ánh đã
được xử lý, và cho nhà trường bằng chứng đã xử lý.

### 19. Thành phần gây dị ứng và cảnh báo dị ứng (FR-HEALTH-08, FR-HEALTH-09, FR-MENU-03)

**Danh mục.** Bảng `allergens` gồm 10 thành phần phổ biến tạo sẵn bằng migration với id cố định 1–10
(bảng dưới), cộng các mục "Khác" do Y tế hoặc Kế toán thêm. Mã của 10 mục cố định là hằng số tiếng Anh
trong `NhaTre.Domain.Constants.Allergens`; mục "Khác" có id từ 11 trở đi và mã `Other` + id (ví dụ
`Other11`). Tên tiếng Việt lưu trong bảng. Danh mục đọc qua `GET /api/allergens` (`[{ code, name }]`,
10 mục cố định theo thứ tự dưới đây rồi các mục "Khác" theo thứ tự thêm), mở cho Y tế, Kế toán, Giáo
viên và Phụ huynh vì không chứa dữ liệu của trẻ nào; Admin không có màn hình dùng tới nên nhận 403.

**Thêm mục "Khác".** Khi món ăn hay dị ứng của trẻ có thành phần ngoài danh mục, Y tế hoặc Kế toán thêm
bằng `POST /api/allergens` gửi `{ name }` → 201 `{ code, name }`. Tên không trống, tối đa 100 ký tự;
server cắt khoảng trắng hai đầu, gộp khoảng trắng liền nhau và chuẩn hóa Unicode trước khi lưu. Tên
trùng một mục đã có, không phân biệt hoa thường → 409, `data` là mục đã có để màn hình chọn luôn mục
đó. Mục đã thêm dùng chung cho mọi thực đơn và mọi trẻ; không có API sửa hay xóa mục, kể cả mục "Khác".
Vai trò khác → 403.

| `code` | Hiển thị |
| :---- | :---- |
| `Milk` | Sữa bò và sản phẩm từ sữa |
| `Egg` | Trứng |
| `Peanut` | Đậu phộng |
| `TreeNut` | Hạt cây (điều, óc chó, hạnh nhân...) |
| `Soy` | Đậu nành |
| `Wheat` | Lúa mì, gluten |
| `Fish` | Cá |
| `Crustacean` | Giáp xác (tôm, cua) |
| `Mollusc` | Nhuyễn thể (mực, nghêu, sò) |
| `Sesame` | Mè |

**Thành phần gây dị ứng của trẻ (FR-HEALTH-08).** Chỉ Y tế ghi, theo thông tin phụ huynh cung cấp, bằng
`PUT /api/children/{childId}/allergens` gửi **toàn bộ** danh sách `{ allergenCodes }`; rỗng là bỏ
hết. Mã ngoài danh mục (kể cả mã `Other` + id chưa có), trùng mã hay quá 30 mã → 400. Người xem như lưu ý sức khỏe (mục 14): Y tế mọi trẻ,
Giáo viên trẻ lớp mình, Phụ huynh con mình (`GET /api/children/{childId}/allergens`). Kế toán và
Admin không nhận.

**Thành phần gây dị ứng của thực đơn (FR-MENU-03).** Kế toán gắn cho từng ngày khi tạo hoặc sửa thực đơn tuần
(mục 13); mã ngoài danh mục, trùng mã trong một ngày hay quá 30 mã một ngày → 400. Mỗi ngày thực đơn lưu thời điểm sửa sau cùng (`menu_entries.updated_at`), đổi khi mô tả
hoặc thành phần gây dị ứng của ngày đó đổi.

**Cảnh báo.** Trẻ có cảnh báo ở ngày D khi tập thành phần gây dị ứng của trẻ giao với tập thành phần gây dị ứng của ngày D
trong thực đơn tuần chứa D. Cảnh báo tính lúc đọc, không lưu thành bảng.

| Người xem | Nội dung | API |
| :---- | :---- | :---- |
| Giáo viên | Trẻ lớp mình có cảnh báo hôm nay, thành phần gây dị ứng trùng, trạng thái xác nhận | `GET /api/homeroom-allergy-warnings` |
| Y tế | Mọi trẻ có cảnh báo trong một tuần, theo ngày | `GET /api/allergy-warnings?weekStartDate=` |
| Phụ huynh | Ngày nào trong tuần trùng thành phần gây dị ứng của con | `GET /api/weekly-menus?weekStartDate=&childId=` |

**Xác nhận của giáo viên (FR-HEALTH-09).** Trước bữa ăn, GVCN hoặc giáo viên phụ xác nhận từng
trẻ bị cảnh báo bằng `POST /api/allergy-acknowledgements` gửi `{ childId }`. Server đặt ngày là
hôm nay theo giờ Việt Nam, người xác nhận là hồ sơ `teachers` của `sub` (D44 mục 2), và chép tập
thành phần gây dị ứng đang trùng vào bản ghi. Mỗi lần xác nhận là một dòng `allergy_acknowledgements`, không
sửa, không xóa. Trẻ ngoài lớp mình → 404; trẻ không có cảnh báo hôm nay → 409.

Cảnh báo được coi là **đã xác nhận** khi lần xác nhận gần nhất của hôm nay tạo sau
`menu_entries.updated_at` của ngày đó và gồm đủ các thành phần gây dị ứng đang trùng. Kế toán sửa thực đơn của
hôm nay sau lần xác nhận, hoặc Y tế thêm cho trẻ một thành phần gây dị ứng có trong món hôm nay, thì cảnh báo
về chưa xác nhận và giáo viên phải xác nhận lại; trẻ bớt thành phần gây dị ứng thì vẫn là đã xác nhận. Điều
kiện thứ hai cần vì Y tế đổi thành phần gây dị ứng của trẻ không làm đổi `updated_at` của thực đơn và không sinh
thông báo. Màn hình lớp hiện đỏ trẻ chưa xác nhận.

**Phân định trách nhiệm.** Y tế chịu trách nhiệm nhập đúng thành phần gây dị ứng theo thông tin phụ huynh, và
phụ huynh xem được danh sách để kiểm lại. Kế toán chịu trách nhiệm gắn đúng thành phần gây dị ứng cho món.
Giáo viên chịu trách nhiệm xác nhận trước bữa ăn. Hệ thống lưu bằng chứng ai đã thấy cảnh báo và
lúc nào; việc trông trẻ khi ăn và xử lý khi trẻ bị dị ứng vẫn theo mục 15.

**Reason:** Lưu ý văn bản tự do không đối chiếu được với thực đơn, nên trước đây việc phát hiện
món trùng dị ứng hoàn toàn dựa vào trí nhớ của giáo viên. Danh mục chung cho phép so khớp chính
xác giữa trẻ và món; thành phần ngoài 10 mục phổ biến được thêm vào chính danh mục đó thay vì ghi
thành văn bản tự do, nên cũng được so khớp như các mục cố định. Xác nhận theo từng trẻ, từng ngày tạo bằng chứng giáo viên đã thấy cảnh báo
trước bữa ăn; khi có sự cố, nhà trường biết khâu nào đã làm và khâu nào chưa.

### 20. Theo dõi vắng không phép (FR-ATT-04)

Trẻ vắng không phép phải được nhà trường liên hệ trong ngày, không để kéo dài.

- **Báo phụ huynh:** lưu bản điểm danh `AbsentUnexcused` xong thì gửi thông báo cho phụ huynh của
  trẻ (mục 6, sự kiện 8).
- **Giáo viên liên hệ:** GVCN hoặc giáo viên phụ của lớp xem danh sách trẻ vắng không phép hôm nay
  (`GET /api/absence-follow-ups/today`), kèm họ tên, mối liên hệ, số điện thoại của người đón chính
  và dự phòng (D24) và các lần liên hệ đã ghi. Giáo viên tự gọi bằng điện thoại của mình, người
  đón chính trước, rồi ghi kết quả bằng `POST /api/attendances/{id}/follow-ups` gửi
  `{ outcome, note }`.
- **Kết quả** (`absence_follow_ups.outcome`, hằng số `AbsenceFollowUpOutcomes`): `Reached` (đã
  liên lạc được, `note` bắt buộc, tối đa 500 ký tự, ví dụ lý do vắng) hoặc `Unreachable` (không
  liên lạc được, `note` tùy chọn). Gọi nhiều lần thì ghi nhiều dòng; kết quả của trẻ là dòng sau
  cùng. Dòng đã ghi không sửa, không xóa. Người ghi và thời điểm do server đặt.
- **Điều kiện ghi:** chỉ cho bản điểm danh của hôm nay có trạng thái `AbsentUnexcused`; khác → 409.
  Bản điểm danh ngoài lớp mình → 404. Trạng thái điểm danh không đổi sau khi tạo (BR-ATTENDANCE-04);
  lý do phụ huynh giải thích ghi vào `note`.
- **Báo Admin:** ghi `Unreachable` thì gửi mọi Admin đang hoạt động (mục 6, sự kiện 8). Admin xem
  danh sách cần xử lý của hôm nay (`GET /api/absence-escalations/today`): trẻ vắng không phép có
  kết quả sau cùng là `Unreachable`, và từ 10:00 giờ Việt Nam thêm trẻ vắng không phép chưa có
  lần liên hệ nào. Mỗi dòng chỉ có họ tên trẻ, lớp, các lần liên hệ (kết quả, ghi chú, họ tên
  giáo viên, thời điểm). Admin chỉ xem, việc xử lý tiếp làm ngoài hệ thống theo mục 15.

**Reason:** Trẻ không đến lớp mà không báo có thể đang gặp chuyện; người biết sớm nhất là giáo
viên lúc điểm danh. Giáo viên gọi người đón vì đó là người lớn phụ huynh đã đăng ký và đã khai đủ
liên lạc (D24). Ghi kết quả từng lần gọi cho nhà trường bằng chứng đã liên hệ, và đưa trường hợp
không liên lạc được lên Ban giám hiệu ngay trong ngày.

### 21. Thao tác hàng loạt (FR-TUITION-10, FR-ATT-01, FR-HEALTH-01, FR-CLASS-01)

Những thao tác lặp lại cho cả lớp hay cả trường có route hàng loạt bên cạnh route từng bản ghi.
Mọi quy tắc của từng bản ghi giữ nguyên; route hàng loạt chỉ gom nhiều bản ghi vào một lần gửi.

| Thao tác | Route | Phạm vi | Khi một phần không hợp lệ |
| :---- | :---- | :---- | :---- |
| Lập hóa đơn (FR-TUITION-10) | `POST /api/invoices/bulk/preview`, `POST /api/invoices/bulk` | Kế toán chọn biểu phí, mô tả kỳ thu, số tiền (mặc định từ biểu phí) và phạm vi: một lớp, một khối hoặc toàn trường. Chỉ trẻ đang ở lớp chưa lưu trữ. | Trẻ đã có hóa đơn cùng mô tả (so sau khi bỏ khoảng trắng hai đầu) thì bỏ qua. Lập trong một transaction; trả số đã lập và danh sách trẻ bị bỏ qua. Phạm vi không có trẻ nào để lập → 409. |
| Điểm danh cả lớp (FR-ATT-01) | `POST /api/attendances/batch` | Giáo viên gửi `{ items: [{ childId, status }] }`, tối đa 50 trẻ. | Trẻ ngoài lớp mình → 404 cho cả lô, không ghi gì. Trẻ đã điểm danh hôm nay thì bỏ qua; trả kết quả từng trẻ. |
| Sức khỏe nhanh nhiều trẻ (FR-HEALTH-01) | `POST /api/quick-health-statuses/batch` | Giáo viên gửi `{ items: [{ childId, mood, temperatureCelsius, notes }] }`, tối đa 50 trẻ. | Một dòng sai hình dạng → 400 cho cả lô. Trẻ ngoài lớp mình → 404 cho cả lô. Hợp lệ thì lưu mọi dòng. |
| Xếp nhiều trẻ vào một lớp (FR-CLASS-01) | `PUT /api/class-placements/batch` | Admin gửi `{ classId, childIds }`, tối đa 50 trẻ. | Tất cả hoặc không: một trẻ sai tuổi → 400, lớp đã lưu trữ hoặc không đủ chỗ cho cả lô → 409; không trẻ nào được xếp. Khóa dòng lớp đích như mục 3. |

Mỗi bản ghi tạo trong lô sinh đúng thông báo như khi tạo riêng (mục 6): mỗi hóa đơn, mỗi bản
sức khỏe nhanh, mỗi bản vắng không phép một thông báo. Thông báo gửi sau khi commit. Như lập từng hóa đơn, lập
hóa đơn hàng loạt không ghi `security_events` (D50).

**Reason:** Lập học phí hằng tháng, điểm danh và ghi sức khỏe hằng ngày, xếp lớp đầu năm đều lặp
lại cho hàng chục trẻ; làm từng trẻ tốn thời gian và dễ sót trẻ. Bỏ qua trẻ đã có hóa đơn cùng mô
tả để bấm lại không lập trùng. Xếp lớp dùng tất cả hoặc không vì sĩ số và độ tuổi là ràng buộc
của cả lô.

---

## D41 — Hạng mục phi chức năng không định lượng

**Decision:** Tám hạng mục sau được mô tả định tính, không đặt con số mục tiêu:

1. Thời gian phản hồi và thông lượng.
2. Mã hóa dữ liệu lưu trữ, quản lý vòng đời chứng chỉ, TLS pinning. *(Bảo mật
   đường truyền dùng HTTPS — xem D56.)*
3. Cam kết uptime/SLA.
4. Mức tuân thủ accessibility cụ thể.
5. Số lượng trẻ, lớp, nhân sự và người dùng đồng thời dự kiến.
6. Danh sách trình duyệt và thiết bị hỗ trợ.
7. Công cụ giám sát, thời gian lưu log, quy trình xem lại log.
8. Lịch sao lưu, thời gian lưu giữ, quy trình phục hồi.

**Reason:** Các yêu cầu phi chức năng định tính tương ứng (NFR-PERF, NFR-SEC,
NFR-USE…) vẫn có hiệu lực và vẫn kiểm chứng được qua AC-NFR-01..05. Một con số
không có cách đo hay không có hạ tầng kiểm chứng thì không ràng buộc được ai.

---

# 2. Vai trò người dùng

## D3 — Năm vai trò

**Decision:** Hệ thống có đúng 5 vai trò, không thêm:

1. Admin / Ban giám hiệu
2. Giáo viên
3. Kế toán / Văn phòng
4. Y tế
5. Phụ huynh

---

# 3. Kiến trúc

## D26 — Kiến trúc hệ thống

**Decision:** Ba tầng tách biệt:

```text
┌──────────────────────┐
│      Frontend        │
│  React / Next.js     │
│  TypeScript          │
└──────────┬───────────┘
           │ HTTP / REST API
           ↓
┌──────────────────────┐
│       Backend        │
│ ASP.NET Core Web API │
└──────────┬───────────┘
           │ EF Core
           ↓
┌──────────────────────┐
│      Database        │
│ PostgreSQL / Supabase│
└──────────────────────┘
```

---

## D17 — Frontend chỉ giao tiếp qua API

**Decision:** Frontend giao tiếp với backend qua API. Frontend không được truy cập
trực tiếp database, không query thẳng PostgreSQL, không gọi SDK của Supabase
Storage, và không có đường nào đi vòng qua backend để lấy dữ liệu.

**Ngoại lệ duy nhất:** trình duyệt tải ảnh mã QR từ `img.vietqr.io` theo `qrImageUrl` do
backend trả về (D21 mục 1). Frontend không tự dựng URL đó và không gửi dữ liệu nào khác
tới dịch vụ ngoài.

---

# 4. Công nghệ Backend

## D4 — Framework

**Decision:** ASP.NET Core Web API.

---

## D5 — ORM

**Decision:** Entity Framework Core.

---

## D6 — Hash mật khẩu

**Decision:** Không dùng ASP.NET Identity đầy đủ (không `UserManager`, không
`RoleManager`, không cookie authentication). Chỉ dùng `PasswordHasher<T>` của
`Microsoft.Extensions.Identity.Core` để hash mật khẩu, với
`CompatibilityMode = IdentityV3` khai báo tường minh.

**Reason:** Backend tự phát hành và verify JWT (D20). Dùng nguyên bộ ASP.NET
Identity kèm cookie sẽ kéo theo ràng buộc CORS/SameSite không cần thiết cho kiến
trúc frontend và backend tách domain.

---

## D7 — Validation

**Decision:** FluentValidation cho toàn bộ validation ở backend.

---

## D8 — Logging

**Decision:** Serilog.

---

## D9 — Tài liệu API

**Decision:** Swagger / OpenAPI (Swashbuckle.AspNetCore), Swagger UI tại
`/swagger`, **chỉ bật ở môi trường Development**.

Swagger UI có nút **Authorize**: dán JWT vào đó thì mọi request "Try it out" đều
tự đính token.

**Ghi chú kỹ thuật:** Dự án dùng `net10.0`, đi kèm `Microsoft.OpenApi` bản 2.x đã
đổi cấu trúc namespace so với các hướng dẫn phổ biến trên mạng — bỏ hẳn namespace
con `.Models` (`Microsoft.OpenApi.Models.OpenApiInfo` → `Microsoft.OpenApi.OpenApiInfo`).
Khi cấu hình `AddSecurityRequirement`, cần đúng ba điểm sau:

1. Dùng `OpenApiSecuritySchemeReference` thay cho
   `OpenApiSecurityScheme { Reference = ... }` của bản 1.x.
2. Giá trị trong `OpenApiSecurityRequirement` phải là `List<string>`, không phải
   `string[]` — `Array.Empty<string>()` không biên dịch được.
3. Overload nhận **lambda** `Func<OpenApiDocument, OpenApiSecurityRequirement>` chứ
   không nhận thẳng object. Phải truyền tham số `document` vào
   `OpenApiSecuritySchemeReference("Bearer", document)`; thiếu nó thì
   `swagger.json` serialize ra `"security": [ { } ]` rỗng và Swagger UI không đính
   token — biên dịch được nhưng chạy sai.

---

# 5. Công nghệ Frontend

## D10 — Framework

**Decision:** React / Next.js với TypeScript.

---

## D11 — Styling

**Decision:** Tailwind CSS.

Cả app dùng một font, Be Vietnam Pro, nạp bằng `next/font/google` (tải về lúc build).
Icon là SVG viết thẳng trong code. Không nạp font, icon hay thư viện giao diện nào từ
CDN lúc chạy (D35).

**Ngoại lệ duy nhất:** ảnh mã QR chuyển khoản tải lúc chạy từ `img.vietqr.io`, theo URL
backend trả về (D21 mục 1). Đây là ảnh dữ liệu, không phải font, icon hay thư viện.

---

## D12 — Quản lý form

**Decision:** React Hook Form cho mọi form.

---

## D13 — Server state

**Decision:** TanStack Query cho việc đọc và ghi dữ liệu từ API.

---

## D14 — HTTP client

**Decision:** Axios, qua một instance dùng chung (`apiClient`). Không tự tạo
`axios.create()` rời rạc ở từng màn hình.

---

# 6. Xác thực

## D20 — Chiến lược xác thực

**Decision:** Backend là nơi duy nhất phát hành và verify JWT (Bearer token).
Frontend gọi thẳng backend qua Axios, không qua BFF proxy, không dùng NextAuth.

**Reason:** Dự án không có bài toán nhiều nhà cung cấp OAuth. `AuthProvider` tự
viết bằng React Context đơn giản hơn và không phụ thuộc vòng đời phát hành của
thư viện ngoài.

### Danh tính và mật khẩu

- `login_identifier` là email, chuẩn hóa chữ thường ở tầng Application (trước khi
  lưu và trước khi so sánh lúc login). Không dùng `citext`.
- Email tối đa 254 ký tự (độ dài tối đa của một địa chỉ email), kiểm cả khi tạo,
  sửa tài khoản lẫn khi đăng nhập. Họ tên bắt buộc, tối đa 100 ký tự. Cả hai được
  trim trước khi đo và trước khi lưu.
- Mật khẩu dài 8–128 ký tự khi thiết lập, đổi và khôi phục.
  Mật khẩu không được trim: khoảng trắng là một phần của mật khẩu. Đăng nhập không
  kiểm độ dài, chỉ so với hash đã lưu.
- `credential_reference` là password hash bằng `PasswordHasher<T>` (D6).
- `IPasswordHasher` và `ITokenService` là interface định nghĩa ở Application layer,
  implement ở Infrastructure layer.
- Không đăng ký công khai. Nhân sự do Admin quản lý mật khẩu nhận mật khẩu ban đầu do Admin đặt, không bắt buộc đổi lần đầu. Admin có thể đặt lại cho nhóm này. Mọi mật khẩu được hash ngay.
- Với Phụ huynh, Admin chỉ nhập họ tên, email và vai trò. Hệ thống lưu tài khoản chờ kích hoạt và gửi lời mời kèm OTP qua Gmail SMTP. Admin chỉ được gửi lại tới địa chỉ đã lưu, không xem mã, đặt mật khẩu hay tự sửa địa chỉ. Kiểm tra cả trên API, kể cả khi gửi thêm trường ngoài form.
- Chủ tài khoản nhập email, OTP và mật khẩu mới. Chỉ sau khi xác minh thành công mới lưu hash, đánh dấu email đã xác minh và cho đăng nhập. Kế toán / Văn phòng chỉ liên kết trẻ sau bước này. Không tự tạo liên kết hay tự cấp JWT.
- Quên mật khẩu: chỉ gửi OTP khôi phục cho tài khoản tự quản đang hoạt động, tới email đã xác minh. Đổi mật khẩu khi đăng nhập phải kiểm tra mật khẩu hiện tại. Đổi email cần phiên hợp lệ, mật khẩu hiện tại và OTP riêng ở cả hộp thư cũ và mới. Giữ nguyên địa chỉ cũ đến khi kiểm đủ, kiểm lại tính duy nhất lúc ghi. Không có đường bỏ qua xác minh qua Admin.
- Chế độ tự quản gắn với tài khoản, giữ nguyên khi đổi vai trò. Chuyển nhân sự sang Phụ huynh lần đầu phải hủy mật khẩu do Admin đặt, thu hồi phiên và mời kích hoạt. Không đổi vai trò khi chờ kích hoạt. Vô hiệu hóa chặn cả xác minh, mở lại trả về đúng trạng thái trước khi khóa. Tài khoản Phụ huynh có sẵn cũng phải xác minh và tự đặt mật khẩu trước khi tiếp tục sử dụng, giữ liên kết và dữ liệu.
- OTP gồm 6 chữ số sinh ngẫu nhiên an toàn, hiệu lực 10 phút, một lần, gắn với tài khoản, mục đích và địa chỉ nhận. Lưu mã kiểm tra HMAC với khóa riêng ngoài DB. Gửi lại thay mã cũ, tối đa 5 lần thử mỗi mã (D54). Tiêu thụ mã và cập nhật tài khoản trong cùng giao dịch, chỉ một yêu cầu đồng thời thành công. Hủy mã khi tài khoản bị khóa, đổi vai trò, mật khẩu hoặc email. Không ghi mã, mật khẩu hay khóa vào log, DTO hoặc sự kiện.

### Cấu hình JWT

- Thuật toán HS256, khóa ký ≥ 32 byte, lưu trong biến môi trường / user-secrets.
- Claims: `sub` (user_id), `role`, `tv` (token version — D48), `iss`, `aud`, `iat`,
  `jti`, `exp`. **Không** đưa `full_name` vào token: JWT chỉ được ký, không mã hóa,
  payload đọc được bởi bất kỳ ai cầm token.
- Role claim dùng hằng số C# (`Roles.Teacher`, `Roles.Parent`, …) ánh xạ từ
  `role_id`, không dùng thẳng `roles.name` tiếng Việt.
- `TokenValidationParameters` khai báo tường minh: `RoleClaimType = "role"`,
  `NameClaimType = "sub"`, `ValidateIssuer`/`ValidateAudience = true`,
  `ValidAlgorithms` giới hạn `{ HS256 }`, `ClockSkew` rút xuống 1 phút.
- **`options.MapInboundClaims = false` là bắt buộc** trong `AddJwtBearer`, đặt
  trước `TokenValidationParameters`. Thiếu nó, .NET tự đổi tên claim `sub`/`role`
  thành URI dài theo cơ chế cũ (`ClaimTypes.NameIdentifier`…), khiến mọi
  `User.FindFirst("sub")` và middleware kiểm tra claim thất bại âm thầm với lỗi 401
  khó chẩn đoán. Ai thêm claim mới vào JWT cần nhớ quy tắc này.
- Thời hạn token: **10 giờ**, khớp giờ hoạt động của nhà trẻ (7h–17h). Nhân sự
  đăng nhập lại mỗi đầu ca.

### Kiểm tra trạng thái ở mỗi request

Middleware query nhẹ theo khóa chính
(`SELECT is_active, role_id, token_version FROM users WHERE id = @sub`) trên **mỗi**
request. Dữ liệu đóng băng trong token không được tin: tài khoản bị vô hiệu hóa,
bị đổi vai trò, hoặc mang `tv` lệch với `token_version` trong DB đều bị từ chối
ngay ở request kế tiếp.

### Lưu token ở Frontend

- React Context (in-memory) là nguồn chính; đồng thời lưu một bản vào `localStorage`
  để khôi phục phiên khi tải lại trang.
- Axios response interceptor: gặp 401 → xóa token khỏi Context và `localStorage` →
  chuyển về trang đăng nhập.
- Hệ thống **không** có refresh token và **không** lưu token nào trong database.

### CORS

`AddCors` khai báo origin cụ thể của frontend, đọc từ cấu hình
`Cors:AllowedOrigins`. Không dùng `AllowAnyOrigin`. Cho phép header
`Authorization`, xử lý preflight `OPTIONS`. Không bật `AllowCredentials` — hệ thống
không dùng cookie.

---

## D48 — Thu hồi token và đăng xuất

**Decision:** Cột `users.token_version` (`integer NOT NULL DEFAULT 0`) là cơ chế
thu hồi token ở mức tài khoản.

- `TokenService` đưa giá trị hiện tại vào claim `tv` khi phát hành token.
- Middleware so `tv` trong token với `token_version` trong DB — đọc chung câu truy
  vấn đã có ở D20, không phát sinh truy vấn mới. Lệch nhau → **401**, thông báo
  "Phiên đăng nhập đã kết thúc, vui lòng đăng nhập lại."

Các nhóm hành động làm tăng `token_version`:

| Hành động | Vì sao |
| :---- | :---- |
| Người dùng gọi `POST /api/auth/logout` | Đăng xuất trên máy dùng chung phải thật sự chấm dứt phiên |
| Đặt lại hoặc đổi mật khẩu, đổi email đã xác minh | Chấm dứt toàn bộ phiên gắn với thông tin xác thực cũ |
| Admin đổi vai trò của một user | Buộc phát token mới mang đúng vai trò |
| Admin vô hiệu hóa tài khoản | Lớp phòng thủ thứ hai bên cạnh kiểm tra `is_active` |

Tăng `token_version` làm mất hiệu lực **mọi** token của user đó trên mọi thiết bị.
Hệ thống không thu hồi theo từng phiên riêng lẻ.

`POST /api/auth/logout` là endpoint duy nhất phục vụ việc này; người dùng chỉ kết
thúc được phiên của chính mình.

Frontend chỉ gọi endpoint này khi người dùng bấm Đăng xuất. Token hết hạn thì frontend
chỉ xóa phiên ở máy: token đó đã tự mất hiệu lực, còn gọi endpoint sẽ đăng xuất mọi
thiết bị khác của người đó và ghi sự kiện `logout` (D50) mà người dùng không thực hiện.

---


# 7. API

## D18 — Kiểu API

**Decision:** RESTful API. Quy ước route và status code chi tiết ở
`docs/api/api-conventions.md`.

---

## D38 — Khuôn response

**Decision:** Mọi response đi ra khỏi backend — thành công, lỗi validate, lỗi
nghiệp vụ, 401, 403, 404, 405, 415, 429 và 500 — đều dùng đúng một khuôn
`ApiResponse<T>`:

```json
{ "success": bool, "data": T|null, "message": string|null, "errors": string[]|null }
```

**Reason:** Frontend chỉ cần một hàm đọc lỗi dùng chung, không phải đoán kiểu
response trước khi đọc được thông báo lỗi.

Khuôn này được áp dụng tại:

| Nơi | Trường hợp | Cơ chế |
| :---- | :---- | :---- |
| Controller | 200, 400 validate, 401 sai mật khẩu | gọi `ApiResponse<T>` tường minh |
| `GlobalExceptionHandler` | 500 lỗi ngoài dự đoán | `IExceptionHandler` |
| `ActiveUserMiddleware` | 401 do `is_active` / `role_id` / `token_version` / token hỏng | `WriteUnauthorized` |
| `JwtBearerEvents.OnChallenge` | 401 thiếu token / token sai / token hết hạn | `Program.cs` |
| `JwtBearerEvents.OnForbidden` | 403 sai vai trò | `Program.cs` |
| `ApiBehaviorOptions.InvalidModelStateResponseFactory` | 400 do JSON sai kiểu / thiếu field | `Program.cs` |
| `UseStatusCodePages` + `SuppressMapClientErrors` | 404 sai route, 405 sai method, 415 sai Content-Type | `Program.cs` |
| `RateLimiter.OnRejected` | 429 vượt giới hạn tần suất | `Program.cs` |

**Ràng buộc kèm theo:** `InvalidModelStateResponseFactory` **không** được trả thẳng
`ModelState.ErrorMessage` ra client — .NET nhét cả tên class DTO và vị trí byte vào
chuỗi đó, làm lộ cấu trúc nội bộ (NFR-SEC-03). Chỉ trả tên trường bị sai.

**Khi viết Controller mới:** cứ `return Ok(ApiResponse<T>.Ok(data))` /
`BadRequest(ApiResponse<T>.Fail(...))`. Toàn bộ phần 401/403/404/405/415/429/500 đã
được xử lý tập trung ở `Program.cs` — không viết lại trong Controller.

---

# 8. Database

## D15 — Hệ quản trị

**Decision:** PostgreSQL.

---

## D16 — Nơi lưu trữ

**Decision:** Supabase PostgreSQL. Connection string là secret, nạp từ user-secrets
hoặc biến môi trường.

Mọi thay đổi schema đi qua migration EF Core và phải được duyệt trước khi chạy trên
database dùng chung.

---

## D37 — Hành vi xóa của khóa ngoại

**Decision:** Mọi khóa ngoại **NOT NULL** khai báo tường minh
`OnDelete(DeleteBehavior.Restrict)`.

Danh sách áp dụng: các khóa ngoại "người ghi nhận" (`RecordedByTeacher`,
`RecordedByUser`, `UploadedByTeacher`), `users.role_id`,
`attendances.child_id`, `pickups.attendance_id`,
`invoices.child_id`, `payments.invoice_id`, `incident_photos.incident_id`,
`incidents.child_id`, `child_guardians.*`, `registered_pickup_persons.child_id`,
`registered_pickup_persons.consent_confirmed_by_user_id`,
`menu_entries.weekly_menu_id`, `notifications.recipient_user_id`,
`teachers.user_id`, `quick_health_statuses.child_id`,
`growth_measurements.child_id`, `activity_photos.class_id`,
`security_events.actor_user_id`, `security_events.target_user_id`,
`classes.grade_level_id`, `child_allergens.*`, `menu_entry_allergens.*`,
`allergy_acknowledgements.child_id`, `allergy_acknowledgements.acknowledged_by_teacher_id`,
`absence_follow_ups.attendance_id`, `absence_follow_ups.recorded_by_teacher_id`.

Khóa ngoại cho phép rỗng của thanh toán cũng dùng `Restrict`: `payments.recorded_by_user_id`
(rỗng khi tự động đối soát — D21), `payments.bank_transaction_id`,
`bank_transactions.invoice_id`, `bank_transactions.resolved_by_user_id`.

Khóa ngoại cho phép rỗng của thanh toán cũng dùng `Restrict`: `payments.recorded_by_user_id`
(rỗng khi tự động đối soát — D21), `payments.bank_transaction_id`,
`bank_transactions.invoice_id`, `bank_transactions.resolved_by_user_id`.

**Ngoại lệ:** `classes.homeroom_teacher_id` cho phép rỗng và dùng `SetNull` — xóa
hồ sơ giáo viên không được kéo xóa lớp.

**Reason:** Quy ước mặc định của EF Core cho khóa ngoại bắt buộc là CASCADE, nghĩa
là một lệnh xóa một dòng `children` sẽ kéo theo toàn bộ điểm danh, sức khỏe, sự cố
và hóa đơn của trẻ đó. Dữ liệu nhà trẻ là bằng chứng nghiệp vụ không được phép mất.
Tài khoản dùng `is_active = false` thay vì xóa cứng (D39 mục 7); `Restrict` bảo đảm
đúng hành vi này ở tầng database.

---

## D51 — Ràng buộc CHECK ở database

**Decision:** Database chặn thêm một lớp cho các giá trị liệt kê và miền số đo:

| Bảng | CHECK |
| :---- | :---- |
| `attendances` | `status IN ('Present','AbsentExcused','AbsentUnexcused')` |
| `quick_health_statuses` | `mood IN ('Happy','Normal','Tired','Fussy')` |
| `quick_health_statuses` | `temperature_celsius IS NULL OR temperature_celsius BETWEEN 30 AND 45` |
| `growth_measurements` | `height_cm IS NULL OR (height_cm > 0 AND height_cm <= 200)` |
| `growth_measurements` | `weight_kg IS NULL OR (weight_kg > 0 AND weight_kg <= 100)` |
| `growth_measurements` | ít nhất một trong `height_cm` / `weight_kg` khác rỗng |
| `invoices` | `status IN ('unpaid','paid')` |
| `invoices` | `payment_code ~ '^HP[A-HJ-NP-Z2-9]{8}$'` (D21 mục 1) |
| `tuition_fees`, `invoices`, `payments`, `bank_transactions` | `amount > 0` |
| `classes` | `min_age_months <= max_age_months` |
| `classes` | `min_capacity IS NULL OR min_capacity >= 1` |
| `classes` | `max_capacity IS NULL OR max_capacity >= 1` |
| `classes` | `min_capacity IS NULL OR max_capacity IS NULL OR min_capacity <= max_capacity` |
| `grade_levels` | `min_age_months < max_age_months` |
| `absence_follow_ups` | `outcome IN ('Reached','Unreachable')` |
| `absence_follow_ups` | `outcome <> 'Reached' OR note IS NOT NULL` |
| `security_events` | `event_type` trong danh sách 9 giá trị của D50 |
| `pickups` | `pickup_method IN ('Primary','Backup','PhoneConfirmed')` |
| `pickups` | `confirmed_by_name` khác rỗng khi và chỉ khi `pickup_method = 'PhoneConfirmed'` |
| `registered_pickup_persons` | `priority IN (1, 2)` |
| `payments` | `payment_method IN ('Cash','BankTransfer')` |
| `payments` | `recorded_by_user_id IS NOT NULL OR bank_transaction_id IS NOT NULL` (D21) |
| `payments` | `bank_transaction_id IS NULL OR payment_method = 'BankTransfer'` |
| `bank_transactions` | `status IN ('Matched','Unmatched','Dismissed')` |
| `bank_transactions` | `unmatched_reason IS NULL OR unmatched_reason IN ('NoInvoiceCode','AmbiguousInvoiceCode','AmountMismatch','InvoiceAlreadyPaid')` |
| `bank_transactions` | `status <> 'Unmatched' OR unmatched_reason IS NOT NULL` |
| `bank_transactions` | `(status = 'Matched') = (invoice_id IS NOT NULL)` |
| `bank_transactions` | `status <> 'Dismissed' OR (resolution_note IS NOT NULL AND resolved_by_user_id IS NOT NULL)` |
| `complaints` | `status IN ('New','InProgress','Resolved')` |
| `complaints` | `resolution` khác rỗng khi `status = 'Resolved'` |

FluentValidation ở tầng Application vẫn là **nơi kiểm tra chính** — chỉ validator
mới trả được thông báo lỗi tiếng Việt theo `ApiResponse<T>`. CHECK là lớp cuối, bắt
những đường ghi dữ liệu không đi qua validator (seed, script sửa dữ liệu, migration).

Danh sách giá trị hợp lệ định nghĩa một chỗ trong code (`HealthMoods`,
`AttendanceStatuses`, `PickupMethods`, `PaymentMethods`, `BankTransactionStatuses`,
`UnmatchedReasons`, `ComplaintStatuses`, `AbsenceFollowUpOutcomes`, `Allergens`). Thêm một giá trị
mới phải kèm migration.

Miền giá trị số đo là **giới hạn an toàn** chống dữ liệu nhập nhầm, không phải
ngưỡng y tế — hệ thống không cảnh báo theo chuẩn tăng trưởng.

---

# 9. Lưu trữ tệp

## D22 — Lưu ảnh

**Decision:** Supabase Storage lưu ảnh sự cố (`incident_photos`), ảnh hoạt động
(`activity_photos`) và ảnh khuôn mặt người đón (`registered_pickup_persons`).

- Cả ba loại ảnh nằm chung **một bucket tên `photos`**, đặt private (D53). Bucket
  tự chặn file lớn hơn 5 MB và file không phải `image/jpeg` hoặc `image/png`, khớp
  giới hạn upload ở D39 mục 5 — đây là lớp chặn thứ hai, backend vẫn kiểm tra
  trước khi đẩy file lên. Bucket không có policy truy cập nào: chỉ backend, bằng
  service key, đọc và ghi được.
- Mỗi loại ảnh nằm trong một thư mục riêng của bucket:

  | Thư mục | Ảnh của | Cột lưu khóa |
  | :---- | :---- | :---- |
  | `incidents/` | Sự cố | `incident_photos.file_reference` |
  | `activities/` | Hoạt động | `activity_photos.file_reference` |
  | `pickup-faces/` | Khuôn mặt người đón | `registered_pickup_persons.face_photo_reference` |

  Cột lưu khóa đầy đủ, gồm cả thư mục, ví dụ `incidents/<khóa do backend sinh>.jpg`.
  Phần tên do backend tự sinh, không dùng tên file client gửi lên (D44 mục 2); phần
  mở rộng theo loại ảnh thật (`.jpg` hoặc `.png`).
- Chỉ hỗ trợ **ảnh**, không hỗ trợ video.
- Cột `file_reference` lưu **khóa của file trong bucket**, không lưu URL.
- Mọi thao tác đi qua interface `IFileStorageService` ở Application layer,
  implement một lần duy nhất ở Infrastructure. Controller và Service không gọi
  thẳng SDK của Supabase.
- Service key của Supabase Storage là secret: lưu trong user-secrets, không
  hard-code, không commit. Frontend không bao giờ nhận service key.
- Kiểm tra định dạng và dung lượng file ở tầng API trước khi đẩy xuống storage
  (D39 mục 5).
- Không lưu file media trong source code repository.

---

## D53 — Bucket private và URL ký

**Decision:** Bucket Supabase Storage đặt **private**. Mọi lượt xem ảnh đi qua
backend.

```text
Frontend  ──GET /api/<module>/photos/{id}/url──►  API
                                                   │ 1. Authenticate (401)
                                                   │ 2. Role check (403)
                                                   │ 3. Nạp bản ghi ảnh, kiểm tra phạm vi (404)
                                                   │ 4. Tạo signed URL hạn 60 phút
                                                   ▼
                                             { "url": "https://…?token=…" }
Frontend  ──GET signed URL──►  Supabase Storage (không qua API)
```

- Ảnh hoạt động: phạm vi theo `activity_photos.class_id` — giáo viên phụ trách lớp
  đó (D40 mục 2), hoặc phụ huynh có con trong lớp đó.
- Ảnh sự cố: phạm vi theo `incidents.child_id` — giáo viên phụ trách lớp của trẻ đó,
  phụ huynh của trẻ đó (FR-INCIDENT-03), hoặc Y tế (mọi trẻ trong trường, D39 mục 9).
  URL ký trả ngay trong response của một sự cố, không có endpoint xin URL riêng cho
  từng ảnh; URL hết hạn thì gọi lại API của sự cố đó.
- Ảnh khuôn mặt người đón: phạm vi theo `registered_pickup_persons.child_id` — phụ
  huynh của trẻ đó, hoặc giáo viên phụ trách lớp của trẻ đó. Mỗi trẻ có tối đa 2 ảnh,
  nên URL ký trả ngay trong danh sách người đón của trẻ (FR-PICKUP-02), không có
  endpoint xin URL riêng cho từng ảnh; URL hết hạn thì gọi lại API danh sách đó. Vẫn
  đúng thứ tự của sơ đồ: kiểm phạm vi (bước 3) xong mới ký (bước 4), trẻ ngoài phạm vi
  không có lời gọi nào tới Storage.
- URL ký hết hạn thì frontend xin URL mới. Không cache URL ký vào database hay
  `localStorage`.

**Reason:** Bucket public nghĩa là ai có đường dẫn đều mở được ảnh trẻ em, bỏ qua
toàn bộ tầng phân quyền ở API. Ảnh trẻ là dữ liệu nhạy cảm nhất của hệ thống.

**Giới hạn đã biết:** URL ký đã cấp còn dùng được trong 60 phút kể cả khi phạm vi
vừa thay đổi (trẻ chuyển lớp).

---

# 10. Thanh toán

## D21 — Luồng thanh toán

**Decision:** Hệ thống không giữ tiền và không tích hợp cổng thanh toán thẻ hay ví điện
tử. Phụ huynh nộp học phí cho nhà trường bằng tiền mặt, hoặc chuyển khoản vào tài khoản
ngân hàng của trường theo **mã thanh toán** của hóa đơn. Hóa đơn chuyển sang `paid` qua
đúng **ba đường**; đường nào cũng tạo một bản ghi `payments` rồi chuyển `invoices.status`
sang `paid`:

| Đường | Ai xác nhận | `payment_method` | `external_reference` | `recorded_by_user_id` | `bank_transaction_id` |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1. Kế toán ghi nhận (FR-TUITION-06) | Kế toán | `Cash` hoặc `BankTransfer` | rỗng với `Cash`; mã giao dịch Kế toán nhập với `BankTransfer` | `sub` của Kế toán | rỗng |
| 2. Tự động đối soát (FR-TUITION-08) | Ngân hàng, qua webhook có chữ ký | `BankTransfer` | mã giao dịch ngân hàng | **rỗng** | giao dịch đã khớp |
| 3. Kế toán gán giao dịch chưa khớp (FR-TUITION-09) | Kế toán | `BankTransfer` | mã giao dịch ngân hàng | `sub` của Kế toán | giao dịch được gán |

Phụ huynh không có nút "đã thanh toán". Không khoản thu nào thiếu bằng chứng: hoặc có một
Kế toán chịu trách nhiệm (`recorded_by_user_id`), hoặc có một giao dịch ngân hàng đã lưu
(`bank_transaction_id`); database chặn trường hợp thiếu cả hai (D51).

### 1. Chuyển khoản theo mã thanh toán (FR-TUITION-07)

- Mỗi hóa đơn có `payment_code` do server sinh lúc tạo: `HP` + 8 ký tự lấy từ bảng 32 ký
  tự gồm `A–Z` trừ `I`, `O` và `2–9` (không có `0`, `1`, `I`, `O` để khỏi đọc nhầm). Mã
  duy nhất, không đổi khi sửa hóa đơn, không nhận từ client.
- Nội dung chuyển khoản là đúng `payment_code`, không dấu cách, vì nhiều ngân hàng bỏ dấu
  và ký tự đặc biệt trong nội dung.
- Phụ huynh xem thông tin chuyển khoản của hóa đơn `unpaid` thuộc con mình: tên ngân
  hàng, số tài khoản, chủ tài khoản, số tiền, nội dung và ảnh mã QR. Route
  `GET /api/children/{childId}/invoices/{invoiceId}/payment-instruction`, chỉ Phụ huynh;
  phạm vi như D39 mục 10; hóa đơn đã `paid` → 409.
- Tài khoản nhận đọc từ cấu hình `PaymentAccount` (`BankBin`, `BankName`,
  `AccountNumber`, `AccountName`). Đây không phải secret, nằm trong `appsettings.json`.
  Trong đồ án là tài khoản giả (D57).
- Ảnh QR theo chuẩn VietQR, lấy từ dịch vụ ảnh `img.vietqr.io`. Backend dựng URL ảnh
  (`qrImageUrl`), frontend chỉ hiển thị; đây là ngoại lệ của D11 và D17. URL chỉ chứa mã
  ngân hàng, số tài khoản và tên chủ tài khoản của trường, số tiền và mã thanh toán;
  không chứa tên trẻ hay dữ liệu phụ huynh. Ảnh không tải được thì giao diện vẫn hiện
  đủ thông tin dạng chữ.

### 2. Webhook giao dịch ngân hàng (FR-TUITION-08)

`POST /api/bank-webhooks/transactions` không dùng JWT. Ngân hàng (hoặc dịch vụ theo dõi
tài khoản) xác thực bằng header `X-Signature`: HMAC-SHA256, dạng hex, của nguyên body,
khóa là `BankWebhook:SecretKey` (≥ 32 byte, user-secrets — D46). Body gồm
`transactionId` (≤ 100 ký tự), `accountNumber`, `amount`, `content` (≤ 500 ký tự),
`transactionAtUtc`.

Thứ tự xử lý:

1. Thiếu hoặc sai chữ ký → 401, không lưu gì, ghi cảnh báo bằng Serilog. So chữ ký bằng
   `CryptographicOperations.FixedTimeEquals`.
2. Body sai (thiếu trường, `amount ≤ 0`, chuỗi quá dài, `transactionAtUtc` muộn hơn giờ
   server quá 5 phút) → 400.
3. `accountNumber` khác tài khoản của trường → 400, không lưu.
4. `transactionId` đã có → 200, không xử lý lại: ngân hàng có thể gửi lại một giao dịch
   nhiều lần. UNIQUE trên `bank_transactions.transaction_id` chặn cả hai lần gửi đến cùng
   lúc; lần thua nhận 200 như lần gửi lại.
5. Lưu `bank_transactions` rồi đối soát, trong **cùng một transaction**:
   - Chuẩn hóa `content` (chữ hoa; bỏ khoảng trắng, dấu chấm, gạch ngang) rồi tìm các
     chuỗi `HP` + 8 ký tự của bảng mã. Không mã nào trùng `payment_code` của một hóa đơn
     → `Unmatched` với lý do `NoInvoiceCode`; trùng từ hai hóa đơn trở lên →
     `AmbiguousInvoiceCode`.
   - Trùng đúng một hóa đơn: `UPDATE invoices SET status = 'paid' WHERE id = … AND
     status = 'unpaid' AND amount = <số tiền giao dịch> RETURNING amount`. Có dòng → tạo
     `payments` theo đường 2, giao dịch `Matched`. Không dòng nào → đọc lại hóa đơn để ghi
     lý do: đã `paid` → `InvoiceAlreadyPaid`, số tiền khác → `AmountMismatch`.
   - Chuyển thiếu hay chuyển thừa không gạch nợ một phần: thu đủ như đường 1.
6. Có `payments` thì commit xong mới ghi `invoice_marked_paid` (D50).

Response 200 theo `ApiResponse<T>` chỉ báo đã nhận; không trả hóa đơn hay kết quả đối
soát (D45). Endpoint có giới hạn tần suất riêng (D54).

`payments.paid_at` của đường 2 và 3 là `transaction_at` của ngân hàng, tức lúc tiền vào
tài khoản, không phải lúc đối soát; doanh thu theo tháng (D39 mục 12) tính theo thời
điểm này.

### 3. Đối soát thủ công (FR-TUITION-09)

Kế toán xem giao dịch ngân hàng, lọc theo trạng thái. Với giao dịch `Unmatched`, Kế toán:

- **Gán vào một hóa đơn:** hóa đơn phải `unpaid` và có số tiền bằng số tiền giao dịch;
  khác → 409. Cập nhật có điều kiện giao dịch (`WHERE status = 'Unmatched'`) và hóa đơn
  (`WHERE status = 'unpaid' AND amount = …`), rồi tạo `payments` theo đường 3, trong cùng
  một transaction; không cập nhật được dòng nào → 409.
- **Đánh dấu đã xử lý ngoài hệ thống** (`Dismissed`), kèm ghi chú bắt buộc ≤ 500 ký tự:
  chuyển nhầm, chuyển thừa hay thiếu đã hoàn lại, không phải học phí. Hệ thống không
  hoàn tiền.

Cả hai lưu `resolved_by_user_id` (`sub`) và `resolved_at` (giờ server) và không hoàn tác
được. Giao dịch `Matched` hay `Dismissed` không đổi trạng thái nữa (→ 409).

### 4. Quy tắc chung

- Chỉ hóa đơn `unpaid`; hóa đơn không tồn tại → 404. Thu **đủ** số tiền hóa đơn, không
  thu một phần: `payments.amount` lấy bằng `RETURNING amount` của chính câu chuyển `paid`
  (D44 mục 4), không nhận từ client.
- Đường 1: `payments.paid_at` là giờ server, `recorded_by_user_id` là `sub` của Kế toán.
- Cả ba đường dùng cập nhật có điều kiện `WHERE status = 'unpaid'` và tạo `payments` trong
  cùng một transaction, nên hai đường chạy cùng lúc cho một hóa đơn chỉ một đường thành
  công. Kế toán ghi nhận tiền mặt rồi chuyển khoản của cùng hóa đơn mới tới thì giao
  dịch thành `Unmatched`/`InvoiceAlreadyPaid`, Kế toán xử lý ở FR-TUITION-09.
- Ghi `security_events` loại `invoice_marked_paid` cho cả ba đường (D50).
- Không hoàn tác: ghi nhận nhầm không sửa, không xóa được trong hệ thống. Giao diện của
  Kế toán phải có bước xác nhận lại trước khi ghi nhận (đường 1) và trước khi gán hay
  đánh dấu giao dịch (đường 3).
- Đường 1 giữ cho tiền mặt và cho chuyển khoản không đi qua tài khoản được theo dõi. Giao
  diện nhắc Kế toán xem danh sách giao dịch chưa khớp trước khi ghi nhận chuyển khoản tay.

Hằng số `PaymentMethods` (`Cash`, `BankTransfer`), `BankTransactionStatuses` (`Matched`,
`Unmatched`, `Dismissed`) và `UnmatchedReasons` (`NoInvoiceCode`, `AmbiguousInvoiceCode`,
`AmountMismatch`, `InvoiceAlreadyPaid`) khai báo ở `NhaTre.Domain.Constants`; database
chặn thêm bằng CHECK (D51).

**Reason:** Trường học ở Việt Nam thu học phí chủ yếu bằng chuyển khoản ghi mã trong nội
dung, rồi đối soát với sao kê; các dịch vụ theo dõi tài khoản gửi webhook có chữ ký để tự
gạch nợ. Cách này không cần giữ tiền hay số thẻ, và nguồn xác nhận là ngân hàng chứ không
phải lời khai của phụ huynh. `recorded_by_user_id` của đường 2 để rỗng thay vì tạo một tài
khoản "Hệ thống": tài khoản đó hoặc đăng nhập được, hoặc phải là ngoại lệ ở mọi chỗ xử lý
`users` và vai trò; trong khi bằng chứng thật của khoản thu tự động là giao dịch ngân hàng,
đã nối bằng `bank_transaction_id`.

---

## D57 — Ngân hàng giả lập

**Decision:** Đồ án không nối với ngân hàng thật. Module "Ngân hàng giả lập" đóng vai app
ngân hàng của phụ huynh kiêm dịch vụ theo dõi tài khoản của trường:

- Màn hình `/parent/mock-bank` (SCR-PAR-10), chỉ Phụ huynh, mở từ thông tin chuyển khoản ở
  SCR-PAR-06 với số tiền và nội dung điền sẵn. Phụ huynh sửa được số tiền và nội dung (để
  thử chuyển sai), không đổi được tài khoản nhận: luôn là tài khoản của trường
  (`PaymentAccount`).
- `POST /api/mock-bank/transfers` với `{ amount, content }`, chỉ Phụ huynh. Server sinh
  `transactionId` (`MOCK` + thời điểm + chuỗi ngẫu nhiên), lấy `transactionAtUtc` là giờ
  server, ký body bằng cùng `BankWebhook:SecretKey` rồi gửi HTTP POST tới
  `MockBank:WebhookUrl`, chính là webhook ở D21 mục 2. Trả biên lai `{ transactionId,
  amount, content, transactionAtUtc }`, không trả kết quả đối soát vì ngân hàng không
  biết hóa đơn. Webhook không trả 2xx → 502, coi như giao dịch chưa xảy ra.
- Module không có bảng riêng và không đọc `invoices`; nó chỉ đi vào hệ thống qua webhook,
  như ngân hàng thật. Thay bằng ngân hàng thật thì bỏ module này, webhook giữ nguyên.
- Chỉ đăng ký khi môi trường là Development **và** `MockBank:Enabled = true`; ngoài ra
  endpoint không tồn tại (404) — D46 mục 2. Frontend chỉ hiện lối vào khi
  `NEXT_PUBLIC_MOCK_BANK_ENABLED=true`.
- Mọi màn hình liên quan hiện nhãn "Môi trường giả lập — không có giao dịch tiền thật".
  Mã QR là VietQR thật nên app ngân hàng thật đọc được: số tài khoản trong cấu hình phải
  là số giả, không phải tài khoản có thật của ai, và nhãn nhắc không quét bằng app ngân
  hàng thật.

**Giới hạn đã biết:** phụ huynh dùng ngân hàng giả lập là tự tạo được "tiền vào" mà không
có tiền thật; đó là bản chất của giả lập, nên module bị khóa ngoài Development. Ranh giới
tin cậy thật của hệ thống là chữ ký webhook.

**Reason:** Demo được cả luồng chuyển khoản → webhook → tự gạch nợ và các ca lệch (sai nội
dung, sai số tiền, trả trùng, webhook gửi lại) mà không cần tài khoản ngân hàng hay dịch vụ
trả phí, và không có nút "chọn kết quả" vốn không tồn tại ở hệ thống thật.

---

# 11. Thông báo

## D25 — Cơ chế thông báo

**Decision:** Thông báo nghiệp vụ chỉ hiển thị trong ứng dụng, không gửi SMS hay push. Email mời và OTP thuộc xác thực (D20), không tạo bản ghi thông báo.

- Backend ghi một bản ghi vào `notifications` với `recipient_user_id` là người
  nhận; frontend gọi API lấy danh sách theo người đang đăng nhập, sắp xếp
  `created_at` giảm dần.
- **Không có cột đánh dấu đã đọc.** Hệ quả: không hiển thị được số thông báo chưa
  đọc; thông báo cũ và mới trông như nhau.
- Nội dung `message` là câu tiếng Việt hoàn chỉnh do backend sinh sẵn. Frontend chỉ
  hiển thị, không ghép chuỗi. Riêng thông báo nghỉ học, backend ghép tiền tố cố định
  "Nhà trường thông báo nghỉ học: " với nội dung Kế toán nhập (FR-NOTI-03); frontend
  hiển thị dạng văn bản thuần, không diễn giải HTML.

---

# 12. Bảo mật và Phân quyền

## D40 — Phạm vi phân quyền

### 1. "Quản lý" là Tạo + Sửa + Xem

"Quản lý" trong FR-STU-01, FR-TUITION-01/02, FR-MENU-01, FR-PICKUP-03 nghĩa là
**Tạo + Sửa + Xem**, **không bao gồm Xóa**.

**Reason:** Dữ liệu nhà trẻ là bằng chứng nghiệp vụ — xóa một trẻ là mất luôn lịch
sử điểm danh, sức khỏe và hóa đơn của trẻ đó (D37, D39 mục 7).

**Ngoại lệ:** **người đón dự phòng** (`registered_pickup_persons` có `priority = 2`)
xóa được — phụ huynh phải bỏ được người dự phòng khi không còn cần. Người đón chính
không xóa được, chỉ thay thông tin, để trẻ luôn có một người đón. Xóa hay thay
người đón không làm mất lịch sử đón vì bản ghi đón lưu họ tên tại thời điểm đón
(D24).

**Ngoại lệ thứ hai:** Kế toán gỡ được **liên kết phụ huynh–trẻ** (`child_guardians`)
khi liên kết đó sai hoặc không còn đúng (D39 mục 16). Dòng liên kết không phải bằng
chứng nghiệp vụ; mọi bản ghi của trẻ vẫn nguyên sau khi gỡ.

**Ngoại lệ thứ ba:** Admin gỡ được **giáo viên phụ** khỏi lớp (`class_teachers`, D39 mục 3),
bằng cách gửi lại danh sách không còn giáo viên đó. Dòng phân công không phải bằng chứng nghiệp
vụ; bản ghi giáo viên đã tạo vẫn giữ người ghi nhận.

**Lớp học** (FR-CLASS-03): "quản lý lớp" là **Tạo + Sửa + Xem + Lưu trữ**, không có xóa. Lớp đã
lưu trữ vẫn còn trong bảng `classes` để ảnh hoạt động giữ khóa ngoại tới lớp; lưu trữ gỡ giáo
viên chủ nhiệm và xóa các dòng `class_teachers` của lớp như ngoại lệ thứ ba (D39 mục 3).

**Thực đơn tuần** (FR-MENU-01): gỡ một ngày khỏi thực đơn bằng cách gửi lại danh sách
không còn ngày đó là **sửa**, không phải xóa. Thực đơn tuần vẫn còn, và thực đơn không được
để trống hoàn toàn nên không có cách xóa trắng. Thực đơn tạo nhầm tuần thì chỉ sửa lại nội
dung, không chuyển sang tuần khác được.

**Hồ sơ giáo viên** (FR-TEACHER-01) chỉ có **Tạo + Xem**, không sửa, không xóa. Bảng
`teachers` không có trường nào để sửa: họ tên và email thuộc tài khoản, chỉ Admin sửa
(FR-USER-01). Gắn hồ sơ sang tài khoản khác thì lớp chủ nhiệm, lớp làm giáo viên phụ và mọi bản ghi điểm danh,
đón về, sức khỏe, sự cố, ảnh hoạt động của giáo viên cũ chuyển sang người mới.

### 2. Giáo viên bị giới hạn theo lớp

Mọi thao tác của giáo viên — điểm danh vào lớp, xem lịch sử điểm danh, đón trả trẻ,
sức khỏe nhanh, xem lưu ý sức khỏe, ghi sự cố, chia sẻ ảnh hoạt động — chỉ áp dụng
cho **trẻ thuộc lớp mình phụ trách**. Thao tác với trẻ lớp khác trả về **404**.

Lớp mình phụ trách là lớp mà giáo viên là giáo viên chủ nhiệm (`classes.homeroom_teacher_id`)
hoặc giáo viên phụ (`class_teachers`), với quyền như nhau (D39 mục 3). Bị gỡ khỏi lớp thì giáo
viên mất quyền với trẻ lớp đó ngay ở request kế tiếp. Lớp đã lưu trữ không thuộc phạm vi của giáo
viên nào.

### 3. Không xem chéo vai trò

- **Admin** chỉ xem dashboard tổng hợp (FR-DASH), không truy cập từng bản ghi
  trẻ/điểm danh/sức khỏe/học phí, không xem module Theo dõi Sức khỏe. Ba ngoại
  lệ: họ tên, ngày sinh và lớp hiện tại của trẻ khi xếp lớp (FR-CLASS-01); phản ánh của phụ
  huynh khi xử lý phản ánh (FR-COMPLAINT-02, D39 mục 18); họ tên, lớp và các lần liên hệ của trẻ
  vắng không phép trong danh sách cần xử lý của hôm nay (FR-ATT-04, D39 mục 20).
- **Kế toán** không xem bản ghi điểm danh hay sức khỏe, kể cả lưu ý sức khỏe nằm
  trong hồ sơ trẻ.
- **Y tế** xem sức khỏe, sự cố và ảnh sự cố của mọi trẻ trong trường (D39 mục 9),
  nhưng không xem dữ liệu điểm danh hay phân lớp.
- **Phụ huynh** xem được điểm danh, sức khỏe nhanh, số đo tăng trưởng, lưu ý sức
  khỏe, sự cố và ảnh sự cố — nhưng chỉ của trẻ có liên kết với mình.
- **Giáo viên** chỉ xem được lưu ý sức khỏe của trẻ lớp mình; không xem lịch sử
  sức khỏe gộp (FR-HEALTH-04) hay phản ánh của phụ huynh (D39 mục 18).

**Reason:** Dữ liệu sức khỏe trẻ em giữ hẹp nhất có thể, trừ với người giám hộ của
chính trẻ đó.

### 4. Không ràng buộc lịch đo và hạn thanh toán

- **Lịch đo chiều cao/cân nặng:** không có lịch cố định, không nhắc hạn. Y tế đo
  lúc nào thì ghi lúc đó: thời điểm đo là giờ server lúc ghi, không nhập bù số đo
  của ngày trước (D44 mục 2).
- **Hóa đơn:** không có hạn thanh toán, không có chính sách hoàn tiền; chuyển khoản
  thừa, thiếu hay nhầm được xử lý ngoài hệ thống (D21 mục 3).
  `invoices.status` chỉ có hai giá trị `unpaid` / `paid`.

---

## D43 — Mô hình phân quyền

**Decision:** Phân quyền theo vai trò (5 vai trò cố định) cộng kiểm tra phạm vi tài
nguyên ở tầng Service. Không có bảng permission, không có permission engine.

### 1. Thứ tự kiểm tra cố định cho request cần phiên

```text
Authenticate (401)
   → Role check (403)
   → Validate input (400)
   → Nạp tài nguyên từ DB + kiểm tra phạm vi (404)
   → Kiểm tra trạng thái nghiệp vụ (409)
   → Thực thi
   → Trả DTO tối thiểu (D45)
```

Validator chỉ kiểm hình dạng dữ liệu, không đọc DB, nên Controller gọi nó trước khi
gọi Service (khung Controller ở `api-conventions.md`). Kết quả 400 không phụ thuộc
bản ghi có tồn tại hay thuộc phạm vi hay không, nên không lộ gì: dữ liệu sai gửi cho
trẻ ngoài phạm vi nhận 400, dữ liệu đúng nhận 404.

Phạm vi luôn tính từ **dữ liệu trong DB theo `sub`**, không từ tham số client gửi:
client gửi `classId` của lớp khác thì vẫn bị so với lớp thật của giáo viên.

### 2. Phạm vi tài nguyên theo vai trò

| Vai trò | Phạm vi |
| :---- | :---- |
| Phụ huynh | Trẻ có dòng `child_guardians` với `guardian_user_id = sub`; ảnh hoạt động theo `class_id` của các trẻ đó; phản ánh của các trẻ đó; thông báo có `recipient_user_id = sub` |
| Giáo viên | Trẻ có `children.class_id` thuộc lớp mà hồ sơ `teachers` của `sub` là giáo viên chủ nhiệm (`classes.homeroom_teacher_id`) hoặc giáo viên phụ (`class_teachers`) |
| Y tế | Dữ liệu sức khỏe và sự cố toàn trường, gồm lưu ý sức khỏe của trẻ; thông báo có `recipient_user_id = sub`; không thấy điểm danh hay phân lớp |
| Kế toán | Dữ liệu thuộc module của mình, gồm liên kết phụ huynh–trẻ và id, họ tên, email của tài khoản Phụ huynh (D39 mục 16); không thấy điểm danh hay sức khỏe, kể cả `children.health_notes` |
| Admin | Người dùng, lớp, dashboard tổng hợp, mọi phản ánh của phụ huynh (D39 mục 18); khi xếp lớp chỉ nhận họ tên, ngày sinh, lớp hiện tại của trẻ; thông báo có `recipient_user_id = sub`; không truy cập bản ghi chi tiết khác |

### 3. Complete Mediation

Backend kiểm tra lại vai trò và phạm vi ở **mọi** request, bất kể nguồn gọi (giao
diện web, Postman, Swagger). Việc frontend ẩn một chức năng không phải là kiểm soát
truy cập.

### 4. Deny by default

Mọi endpoint dùng JWT phải yêu cầu xác thực **và** khai báo tường minh vai trò
được phép. Endpoint chỉ kiểm tra "đã đăng nhập" mà không khai báo vai trò là lỗi
bảo mật. Chức năng không được cấp cho vai trò nào thì không vai trò nào làm được.

### 5. Secure by default

`users.role_id` là NOT NULL và không có giá trị mặc định. Admin phải chọn tường
minh 1 trong 5 vai trò khi tạo tài khoản; request thiếu hoặc sai vai trò bị từ
chối, không gán tạm.

### 6. Mã lỗi

Sai vai trò → **403**. Đúng vai trò nhưng tài nguyên ngoài phạm vi hoặc không tồn
tại → **404**, không xác nhận bản ghi có tồn tại.

### 7. Một chỗ định nghĩa

Mỗi kiểu lọc phạm vi (theo phụ huynh, theo lớp giáo viên) viết một lần và dùng lại
ở mọi Service.

---

## D44 — Dữ liệu từ client không đáng tin

### 1. Validate ở backend

Mọi input được validate ở backend bằng FluentValidation (D7), kể cả khi frontend đã
validate.

### 2. Giá trị do server quyết định — client không được gửi

DTO nhận vào **không có** các trường dưới đây; request gửi kèm thì giá trị đó bị bỏ
qua.

| Giá trị | Server lấy từ |
| :---- | :---- |
| Danh tính và vai trò người gọi | `sub` trong JWT đã verify + bảng `users` |
| Chế độ tự quản, email đích khi gửi lại, trạng thái xác minh, hạn và lượt thử OTP | Tài khoản và thử thách lưu tại server (D20). Email mới chỉ là đề nghị cho đến khi xác minh đủ hai mã |
| `recorded_by_teacher_id`, `uploaded_by_teacher_id` | hồ sơ `teachers` của `sub` |
| `growth_measurements.recorded_by_user_id` | `sub` |
| `quick_health_statuses.recorded_at`, `growth_measurements.measured_at` | giờ server |
| Danh sách "con mình" | `child_guardians` theo `sub` |
| `invoices.status` khi tạo | luôn `unpaid` |
| `invoices.payment_code` | server sinh lúc tạo hóa đơn, không đổi (D21 mục 1) |
| `invoices.status` → `paid` | chỉ qua ba đường của D21 |
| `payments.amount` | `invoices.amount` |
| `payments.paid_at` | giờ server (đường 1); `transaction_at` của giao dịch ngân hàng đã xác thực chữ ký (đường 2, 3) |
| `payments.recorded_by_user_id` | `sub` (đường 1, 3); rỗng (đường 2) |
| `bank_transactions.*` | body webhook đã xác thực chữ ký (D21 mục 2); `received_at`, `status`, `unmatched_reason`, `invoice_id` do server đặt; `resolved_by_user_id`, `resolved_at` là `sub` và giờ server |
| `attendances.attendance_date`, `check_in_time` | ngày hiện tại theo giờ Việt Nam và giờ server (D23) |
| `notifications.recipient_user_id`, `message` | backend sinh theo 8 sự kiện của D39 mục 6; riêng thông báo nghỉ học, backend ghép tiền tố cố định với nội dung Kế toán nhập |
| `complaints.status`, `submitted_by_user_id`, `handled_by_user_id`, `created_at`, `resolved_at` | server đặt: phản ánh mới luôn `New`; người gửi và người xử lý lấy từ `sub`; thời điểm là giờ server (D39 mục 18) |
| `file_reference`, `face_photo_reference` | backend tự sinh, không dùng tên file client gửi |
| `pickups.picker_full_name` khi `Primary`/`Backup`, `pickups.confirmed_by_name` | chép từ người đón đã đăng ký của trẻ (D24) |
| `registered_pickup_persons.consent_confirmed_at`, `consent_confirmed_by_user_id` | giờ server và `sub` (D24) |
| `security_events.occurred_at`, `actor_user_id` | giờ server và `sub` |

### 3. Id client gửi chỉ là khóa tra cứu

Mọi id (`childId`, `invoiceId`, `pickupPersonId`, `classId`…) phải được nạp từ DB
và kiểm tra phạm vi trước khi dùng. Tham chiếu chéo phải nhất quán:
`pickupPersonId` khi ghi nhận đón về — người đến đón, hoặc người xác nhận qua điện
thoại — phải là người đón đã đăng ký **của đúng trẻ** trong bản điểm danh; trẻ được
xếp lớp phải khớp khoảng tuổi.

### 4. Chuyển trạng thái chỉ theo đường hợp lệ

- Hóa đơn: `unpaid → paid` chỉ qua ba đường của D21; không có chiều ngược lại; ghi
  nhận thanh toán hay gán giao dịch cho hóa đơn đã `paid` → **409**. Đường 2 và 3 thêm
  điều kiện `amount = <số tiền giao dịch>` vào câu cập nhật.
- Giao dịch ngân hàng: chỉ `Unmatched → Matched` hoặc `Unmatched → Dismissed`, bằng câu
  UPDATE có điều kiện `WHERE status = 'Unmatched'`; không cập nhật được dòng nào → 409.
- Hóa đơn đã `paid` bị **khóa**: mọi yêu cầu sửa (số tiền, mô tả, trẻ) → **409**. Chỉ
  hóa đơn `unpaid` mới sửa được. Sửa hóa đơn lưu bằng một câu UPDATE có điều kiện
  `WHERE id = … AND status = 'unpaid'`, không đọc hóa đơn, sửa rồi `SaveChanges`;
  không cập nhật được dòng nào → 409. Hóa đơn có thể được ghi nhận thanh toán giữa lúc
  đọc và lúc lưu, và câu UPDATE không điều kiện sẽ ghi đè số tiền của hóa đơn đã `paid`.
- Cập nhật `invoices.status` dùng điều kiện `WHERE status = 'unpaid'` và tạo bản
  ghi `payments` trong **cùng một transaction**; không cập nhật được dòng nào → 409.
  Hai request đồng thời không tạo ra hai bản ghi thanh toán.
- Số tiền ghi vào `payments` lấy từ chính câu chuyển `paid` (`RETURNING amount`),
  không lấy từ lần đọc hóa đơn trước đó: hóa đơn `unpaid` có thể được sửa số tiền giữa
  lúc đọc và lúc chuyển `paid`. Cùng với điều kiện của luồng sửa, cách này bảo đảm
  `payments.amount` luôn bằng `invoices.amount` của hóa đơn đã `paid` (BR-TUITION-12).
- Điểm danh: 1 bản ghi/trẻ/ngày (UNIQUE). Đón về: 1 lần/bản điểm danh (UNIQUE).
  Gửi lặp bị từ chối, không ghi đè.
- Người đón đã đăng ký: người đón chính không xóa được; người dự phòng chỉ thêm được
  khi đã có người đón chính, và xóa được (D24, D40 mục 1).

### 5. Upload file

Kiểm tra số lượng, dung lượng và định dạng ở API trước khi tới Storage (D39 mục 5).
Định dạng xét theo `Content-Type` và phần mở rộng của tên file; hệ thống không đọc
chữ ký nội dung file.

---

## D45 — Chỉ trả về dữ liệu tối thiểu

1. API trả **DTO** thiết kế riêng cho từng chức năng; không serialize thẳng entity
   EF Core.
2. **Không bao giờ trả ra:** `users.credential_reference`, mật khẩu thô,
   `token_version`, chi tiết exception, stack trace, tên class DTO.
3. Mỗi chức năng chỉ nhận trường nó cần:

   | Chức năng | Chỉ cần |
   | :---- | :---- |
   | Giáo viên đối chiếu người đón (FR-PICKUP-02) | Id, `priority`, họ tên, mối liên hệ, số điện thoại, số CCCD và ảnh khuôn mặt (URL ký) của người đón chính và dự phòng **của trẻ đó**. Id là mã giao diện gửi lại khi ghi nhận đón về (`pickupPersonId`); `priority` (1 chính, 2 dự phòng) để giao diện gửi đúng `pickupMethod` |
   | Lịch sử đón về | `pickup_method`, `picker_full_name`, `confirmed_by_name`, thời điểm đón; không kèm số CCCD hay số điện thoại |
   | Dashboard Admin (FR-DASH) | Số liệu tổng hợp; không danh sách hay tên trẻ |
   | Admin xếp lớp (FR-CLASS-01) | Họ tên, ngày sinh, lớp hiện tại của trẻ; không kèm điểm danh, sức khỏe, học phí |
   | Admin quản lý tài khoản | Id, họ tên, email, vai trò, trạng thái khóa, chế độ tự quản và trạng thái chờ kích hoạt. Không kèm dữ liệu OTP. |
   | Admin quản lý lớp và phân công giáo viên (FR-CLASS-01 … FR-CLASS-04) | Mỗi lớp đang hoạt động: id, tên, khối (id, tên), khoảng tuổi của khối, `minCapacity`, `maxCapacity`, số trẻ hiện có, giáo viên chủ nhiệm và danh sách giáo viên phụ (id tài khoản, họ tên); không kèm danh sách hay dữ liệu từng trẻ |
   | Giáo viên xem cảnh báo dị ứng (FR-HEALTH-09) | Mỗi trẻ có cảnh báo hôm nay: id, họ tên, mã thành phần gây dị ứng trùng, mô tả thực đơn của ngày, đã xác nhận hay chưa, họ tên người xác nhận gần nhất và thời điểm; không kèm dữ liệu sức khỏe khác |
   | Y tế xem cảnh báo dị ứng của tuần (FR-HEALTH-09) | Theo ngày: id, họ tên trẻ, mã thành phần gây dị ứng trùng, đã xác nhận hay chưa; không kèm lớp hay điểm danh (D40 mục 3) |
   | Giáo viên theo dõi vắng không phép (FR-ATT-04) | Mỗi trẻ: id bản điểm danh, họ tên trẻ, họ tên, mối liên hệ, số điện thoại của người đón chính và dự phòng, các lần liên hệ (kết quả, ghi chú, họ tên giáo viên, thời điểm); không kèm số CCCD hay ảnh khuôn mặt |
   | Admin xem vắng không phép cần xử lý (FR-ATT-04) | Họ tên trẻ, tên lớp, các lần liên hệ; không kèm id trẻ, người đón hay dữ liệu khác của trẻ |
   | Kế toán lập hóa đơn hàng loạt (FR-TUITION-10) | Số trẻ sẽ lập hoặc đã lập; danh sách bị bỏ qua chỉ có id, họ tên trẻ và lý do |
   | Thông báo (FR-NOTI-01, FR-NOTI-02, FR-NOTI-04) | `id`, `message`, `created_at` của chính người gọi |
   | Kế toán phát thông báo nghỉ học (FR-NOTI-03) | Chỉ số phụ huynh đã nhận (`recipientCount`); không kèm danh sách người nhận hay các thông báo vừa tạo |
   | Y tế chọn trẻ (FR-HEALTH-04, FR-HEALTH-06) | Id, họ tên, ngày sinh và `health_notes` của trẻ toàn trường; không kèm phân lớp, điểm danh hay ngày nhập học. Đây là danh sách mà các màn hình Y tế dùng để chọn trẻ, nên phải có id để gửi `childId`; ngày sinh để phân biệt trẻ trùng tên |
   | Số đo tăng trưởng (FR-HEALTH-02, FR-HEALTH-03) | `id`, `child_id`, `measured_at`, `height_cm`, `weight_kg`; không kèm họ tên trẻ, lớp hay người ghi nhận, vì Y tế đã chọn trẻ trước khi ghi hay xem số đo |
   | Y tế mở một sự cố để xem ảnh (FR-HEALTH-04) | `id`, `child_id`, họ tên trẻ, `occurred_at`, `description` và từng ảnh (id, URL ký hạn 60 phút); không kèm lớp, người ghi nhận hay khóa file trên Storage. Trong lịch sử gộp, sự cố chỉ kèm số ảnh, không kèm URL |
   | Giáo viên xem lưu ý sức khỏe (FR-HEALTH-07) | Id, họ tên và `health_notes` của trẻ lớp mình. Đây cũng là danh sách trẻ của lớp mà màn hình giáo viên dùng để chọn trẻ (ví dụ điểm danh), nên phải có id để gửi `childId` |
   | Giáo viên chọn lớp mình phụ trách | Id và tên của các lớp giáo viên là chủ nhiệm hoặc giáo viên phụ; không kèm khoảng tuổi, giáo viên hay trẻ. Đây là danh sách mà màn hình chia sẻ ảnh hoạt động dùng để chọn lớp, nên phải có id để gửi `classId` |
   | Giáo viên chia sẻ ảnh hoạt động (FR-MEDIA-01) | Từng ảnh vừa chia sẻ: id, `uploaded_at` và URL ký hạn 60 phút, theo thứ tự gửi lên; không kèm lớp, người tải lên hay khóa file trên Storage, vì giáo viên đã chọn lớp trên đường dẫn |
   | Hồ sơ trẻ phía Kế toán (FR-STU-01) | Họ tên, ngày sinh, ngày nhập học; không kèm `health_notes` |
   | Kế toán chọn tài khoản phụ huynh để liên kết (FR-STU-02) | Id, họ tên, email của tài khoản vai trò Phụ huynh đã kích hoạt và đang hoạt động; không kèm vai trò hay trạng thái tài khoản. Id là mã Kế toán gửi lại khi liên kết hoặc gỡ liên kết |
   | Kế toán xem phụ huynh đã liên kết với trẻ (FR-STU-02) | Id, họ tên, email của các tài khoản có liên kết với trẻ đó, kể cả tài khoản đã bị vô hiệu hóa hoặc đã đổi vai trò; không kèm vai trò hay trạng thái tài khoản |
   | Kế toán chọn tài khoản giáo viên để lập hồ sơ (FR-TEACHER-01) | Id, họ tên, email của tài khoản vai trò Giáo viên đang hoạt động chưa có hồ sơ; không kèm vai trò hay trạng thái tài khoản. Id là mã Kế toán gửi lại khi lập hồ sơ |
   | Kế toán xem hồ sơ giáo viên (FR-TEACHER-01) | Id hồ sơ, id tài khoản, họ tên, email và thời điểm lập hồ sơ, kể cả hồ sơ của tài khoản đã bị vô hiệu hóa hoặc đã đổi vai trò; không kèm vai trò hay trạng thái tài khoản |
   | Phụ huynh chọn con (danh sách con của mình) | Id và họ tên của các trẻ có liên kết với chính mình; không kèm ngày sinh, lớp, `health_notes`. Đây là danh sách mà các màn hình phụ huynh dùng để chọn trẻ, nên phải có id để gửi `childId` |
   | Phụ huynh xem hóa đơn (FR-TUITION-05) | `id`, `amount`, `description` (ghi kỳ thu — D39 mục 4), `status`, `issued_at` của hóa đơn thuộc con mình; không kèm id, họ tên trẻ hay biểu phí, vì phụ huynh đã chọn trẻ trước khi xem. Id là mã giao diện gửi lại khi xem một hóa đơn |
   | Phụ huynh xem thông tin chuyển khoản (FR-TUITION-07) | `bankName`, `accountNumber`, `accountName`, `amount`, `transferContent` (mã thanh toán), `qrImageUrl` của một hóa đơn `unpaid` thuộc con mình; không kèm id hay họ tên trẻ, không kèm thanh toán hay giao dịch ngân hàng nào |
   | Webhook ngân hàng (FR-TUITION-08) | Chỉ báo đã nhận; không trả hóa đơn, trạng thái đối soát hay lý do không khớp |
   | Ngân hàng giả lập (D57) | Biên lai: `transactionId`, `amount`, `content`, `transactionAtUtc`; không trả kết quả đối soát |
   | Kế toán đối soát giao dịch (FR-TUITION-09) | Mỗi giao dịch: `id`, `transactionId`, `amount`, `content`, `transactionAtUtc`, `status`, `unmatchedReason`, `resolutionNote`, `resolvedAtUtc`; với giao dịch đã khớp thêm id, mã thanh toán, mô tả và họ tên trẻ của hóa đơn. Không kèm số tài khoản nhận (luôn là của trường) hay thông tin phụ huynh |
   | Phụ huynh xem sức khỏe của con (FR-HEALTH-05) | JSON gồm `healthNotes`; `quickHealthStatuses` với `id`, `recordedAtUtc`, `mood`, `temperatureCelsius`, `notes`; `growthMeasurements` với `id`, `measuredAtUtc`, `heightCm`, `weightKg`. Không kèm id/họ tên trẻ, lớp, người ghi nhận, `type` hay sự cố. `healthNotes` rỗng/whitespace → `null`; nhiệt độ hoặc từng số đo có thể `null`. Chi tiết và ví dụ: [API sức khỏe phụ huynh](api/parent-health.md) |
   | Phụ huynh xem sự cố của con (FR-INCIDENT-03) | Danh sách: `id`, `occurred_at`, `description` và số ảnh của sự cố thuộc con mình, không kèm URL. Một sự cố: `id`, `occurred_at`, `description` và từng ảnh (id, URL ký hạn 60 phút). Không kèm id, họ tên trẻ, lớp, người ghi nhận hay khóa file trên Storage, vì phụ huynh đã chọn trẻ trước khi xem |
   | Phụ huynh xem ảnh hoạt động (FR-MEDIA-02) | Một trang ảnh của lớp con đang thuộc: từng ảnh id, `uploaded_at` và URL ký hạn 60 phút, kèm `page`, `pageSize`, `totalCount`; không kèm lớp, người tải lên, id hay họ tên trẻ, hay khóa file trên Storage, vì phụ huynh đã chọn trẻ trước khi xem |
   | Phụ huynh xem phản ánh của con (FR-COMPLAINT-01) | `id`, `content`, `status`, `resolution`, `createdAtUtc`, `resolvedAtUtc`; không kèm người gửi, người xử lý, họ tên trẻ hay lớp |
   | Admin xử lý phản ánh (FR-COMPLAINT-02) | `id`, id và họ tên trẻ, lớp hiện tại của trẻ, họ tên phụ huynh gửi, `content`, `status`, `resolution`, `createdAtUtc`, `resolvedAtUtc`; không kèm điểm danh, sức khỏe, sự cố hay học phí của trẻ |
   | Danh sách người dùng (FR-USER-01) | Họ tên, email, vai trò, `is_active` |

4. Ngoài phạm vi → **404**, không lộ việc bản ghi tồn tại.
5. Log không chứa mật khẩu, token, secret hay dữ liệu nhạy cảm không cần thiết,
   kể cả số CCCD và số điện thoại của người đón.

---

## D46 — Secret, bề mặt tấn công và Fail Securely

### 1. Secret

- Connection string, `Jwt:Key` (≥ 32 byte), Supabase service key và
  `BankWebhook:SecretKey` (≥ 32 byte, D21 mục 2) **không** nằm
  trong source code, file `appsettings*.json` được commit, bundle frontend hay log.
  Môi trường phát triển dùng user-secrets; môi trường khác dùng biến môi trường.
  **Code chứa cách đọc secret, không chứa bản thân secret.**
- Frontend không bao giờ nhận service key.
- Secret đã lộ coi như đã mất: phải **đổi** secret, không chỉ xóa commit. Đổi
  `Jwt:Key` làm mọi token hiện có mất hiệu lực.

### 2. Thu hẹp bề mặt tấn công

- Swagger UI chỉ bật ở Development (D9).
- CORS chỉ cho origin cụ thể của frontend (D20).
- Không đăng ký công khai. Kích hoạt và khôi phục tài khoản tự quản theo D20.
- Không có endpoint xóa ngoài ngoại lệ ở D40 mục 1.
- Không phơi bày endpoint debug/test/seed/internal ở môi trường khác Development;
  chỉ tồn tại endpoint phục vụ FR đã duyệt. Ngân hàng giả lập (D57) chỉ đăng ký ở
  Development khi bật cờ.
- Đăng nhập, kích hoạt và khôi phục theo D20 không cần JWT. Webhook ngân hàng xác thực
  bằng chữ ký HMAC và có giới hạn tần suất riêng (D21 mục 2, D54).
- Bucket Storage private (D53).

### 3. Fail Securely

Mọi lỗi hoặc tình huống không xác định trong xác thực, phân quyền và kiểm tra phạm
vi đều dẫn tới **từ chối**; không có nhánh "lỗi thì cho qua". Ví dụ:

- Không đọc được user/role từ DB → 401.
- Tài khoản vai trò Giáo viên chưa có hồ sơ `teachers` hoặc chưa được gán lớp →
  không thấy trẻ nào (404), **không** được hiểu là thấy tất cả.
- Exception khi kiểm tra quyền → 500 theo `ApiResponse<T>` không kèm chi tiết
  (D38), ghi log bằng Serilog (D8).

---

## D50 — Ghi nhận sự kiện bảo mật

**Decision:** Bảng `security_events` ghi các sự kiện liên quan tài khoản, quyền xem
dữ liệu của trẻ và tài chính. Hệ thống **không** có audit log tổng quát cho mọi bảng.

| Cột | Kiểu | Ghi chú |
| :---- | :---- | :---- |
| `id` | uuid PK | |
| `occurred_at` | timestamptz NOT NULL DEFAULT now() | giờ server |
| `event_type` | text NOT NULL | CHECK trong danh sách 9 giá trị dưới đây |
| `actor_user_id` | uuid → `users.id`, cho phép rỗng | ai thực hiện; rỗng khi đăng nhập thất bại hoặc hóa đơn được tự động đối soát |
| `target_user_id` | uuid → `users.id`, cho phép rỗng | bị tác động |
| `target_reference` | text, cho phép rỗng | mã hóa đơn, id trẻ (với liên kết phụ huynh–trẻ), hoặc `login_identifier` đã nhập khi đăng nhập sai |
| `ip_address` | text, cho phép rỗng | |
| `detail` | text, cho phép rỗng | mô tả ngắn; không chứa mật khẩu, token hay secret |

**Chín sự kiện được ghi:** `login_succeeded`, `login_failed`,
`logout`, `role_changed`, `account_activation_changed`, `password_reset_by_admin`,
`self_service_completed`,
`invoice_marked_paid`, `guardian_link_changed`.

`guardian_link_changed` ghi mỗi lần Kế toán tạo hoặc gỡ liên kết phụ huynh–trẻ
(D39 mục 16): `actor_user_id` là Kế toán, `target_user_id` là tài khoản Phụ huynh,
`target_reference` là id trẻ, `detail` là `linked` hoặc `unlinked`. Liên kết quyết
định ai xem được dữ liệu của trẻ, nên ngang hàng với đổi vai trò về mức độ cần truy
vết.

`account_activation_changed` ghi khi Admin vô hiệu hóa hoặc mở lại một tài khoản:
`actor_user_id` là Admin, `target_user_id` là tài khoản bị tác động, `detail` là
`deactivated` hoặc `activated`. `password_reset_by_admin` có `actor_user_id` là Admin,
`target_user_id` là tài khoản được đặt lại mật khẩu, `detail` rỗng. `self_service_completed` ghi chủ tài khoản ở cả hai cột người thực hiện và đối tượng, `detail` chỉ nhận `activated`, `password_reset`, `password_changed` hoặc `email_changed`. `role_changed` có
`actor_user_id` là Admin, `target_user_id` là tài khoản bị đổi vai trò, `detail` là vai
trò mới (`Admin`, `Teacher`, `Accountant`, `Medical` hoặc `Parent`): `users` chỉ giữ vai
trò hiện tại, nên đây là chỗ duy nhất tra được ai đã nâng một tài khoản lên Admin.

`invoice_marked_paid` có `target_reference` là id hóa đơn, `target_user_id` rỗng.
Theo ba đường của D21: Kế toán ghi nhận có `actor_user_id` là Kế toán, `detail` rỗng; tự
động đối soát có `actor_user_id` rỗng, `detail` là `bank_auto`; Kế toán gán giao dịch có
`actor_user_id` là Kế toán, `detail` là `bank_matched`.

`login_succeeded` và `logout` có `actor_user_id` và `target_user_id` cùng là người
dùng đó. `login_failed` có `actor_user_id` rỗng, `target_reference` là
`login_identifier` đã nhập (sau khi chuẩn hóa chữ thường), và `target_user_id` là tài
khoản mang email đó nếu có, để tra được các lần đoán mật khẩu nhắm vào một tài khoản.

**Chỉ ghi, không sửa, không xóa.** Không có endpoint `PUT`/`DELETE` và không có
endpoint đọc; khi cần tra cứu thì truy vấn trực tiếp database.

Ghi `security_events` không được làm hỏng nghiệp vụ chính: lỗi khi ghi thì log bằng
Serilog và đi tiếp, không trả lỗi cho người dùng — bảng này là bằng chứng, không
phải một kiểm soát truy cập.

**Khả năng truy vết còn lại của hệ thống**, ngoài `security_events`:

- Bản ghi liên quan an toàn trẻ — điểm danh, đón về, sức khỏe nhanh, số đo tăng
  trưởng, sự cố, ảnh hoạt động — lưu **người ghi nhận** lấy từ phiên đăng nhập
  (D44), không từ client.
- Bằng chứng không bị mất: khóa ngoại "người ghi nhận" dùng `RESTRICT` (D37); tài
  khoản chỉ vô hiệu hóa (D39 mục 7); bản ghi đón lưu họ tên người đón tại thời
  điểm đón, nên thay hay xóa người đón đã đăng ký không làm mất lịch sử (D24).
- Thanh toán lưu `paid_at`, người ghi nhận hoặc giao dịch ngân hàng làm bằng chứng,
  và mã giao dịch với chuyển khoản (D21). Giao dịch ngân hàng lưu cả bản không khớp,
  cùng người và thời điểm đối soát thủ công.
- Serilog ghi sự kiện ứng dụng (D8), không chứa dữ liệu nhạy cảm.

**Giới hạn đã biết:** hệ thống không truy vết được ai tạo hay sửa biểu phí, thực
đơn, hồ sơ trẻ và hồ sơ giáo viên.

---

## D54 — Giới hạn tần suất

**Decision:** Giới hạn tần suất theo từng nhóm yêu cầu:

| Policy | Ngưỡng | Phân vùng theo | Áp cho |
| :---- | :---- | :---- | :---- |
| `LoginPolicy` | 5 / phút | IP | `/api/auth/login` |
| `WebhookPolicy` | 60 / phút | IP | `/api/bank-webhooks/transactions` |
| `OtpSendPolicy` | 1 / phút và 5 / giờ mỗi địa chỉ, 20 / giờ mỗi IP | Email chuẩn hóa và IP, tính riêng | Mời, gửi lại, khôi phục, xác minh đổi email |
| `OtpVerifyPolicy` | 5 lần / mã và 30 / phút / IP | Thử thách và IP | Xác nhận OTP |

Áp dụng giới hạn gửi cho cả email không tồn tại. Không tiết lộ trạng thái tài khoản qua phản hồi hay thời gian xử lý khôi phục. Hết lượt thử thì hủy mã, không khóa tài khoản. Webhook vẫn kiểm tra chữ ký HMAC (D21 mục 2).

Response 429 đi qua `OnRejected` nên theo khuôn `ApiResponse<T>` (D38).

Việc chống lạm dụng upload ảnh dựa vào giới hạn số lượng và dung lượng mỗi lần
(D39 mục 5), không dựa vào giới hạn tần suất.

Hệ thống không chống DDoS ở tầng hạ tầng (D41).

---

## D55 — Header bảo mật HTTP

**Decision:** Mọi response của API mang hai header sau, gắn bằng một middleware:

| Header | Giá trị (API) | Chặn gì |
| :---- | :---- | :---- |
| `X-Content-Type-Options` | `nosniff` | Trình duyệt đoán lại kiểu nội dung |
| `X-Frame-Options` | `DENY` | Nhúng vào iframe của trang khác |

Hệ thống không khai báo Content-Security-Policy, ở cả API lẫn frontend.

**Giới hạn đã biết:** token nằm trong `localStorage` (D20) nên XSS vẫn đọc được
token trong khoảng thời gian chưa bị thu hồi. Khả năng thu hồi token (D48) là lớp
giảm nhẹ duy nhất cho tình huống này.

---

## D56 — Bảo mật đường truyền

**Decision:** Toàn bộ lưu lượng đi qua kênh mã hóa:

- API bật `UseHttpsRedirection`.
- Connection string tới Supabase giữ SSL, không tắt.

Hệ thống không bật HSTS.

---

## Những gì hệ thống cố ý không có

- **Refresh token.** Access token hạn 10 giờ, thu hồi qua `token_version` (D48). Để
  refresh token trong `localStorage` thì XSS đọc được y hệt access token; để trong
  cookie httpOnly thì phải bật `AllowCredentials` ở CORS và mở ra bề mặt CSRF mà
  kiến trúc hiện tại không có.
- **Bảng permission động.** Phân quyền là 5 vai trò cố định nhân tập chức năng cố
  định (D43); một tầng cấu hình động thêm chỗ cấu hình sai mà không biểu diễn thêm
  được quy tắc nào.
- **Audit log tổng quát.** `security_events` phủ nhóm sự kiện về tài khoản, quyền
  hạn và tiền (D50).
- **Bảng lưu token.** Không token nào được lưu trong database.
- **Cổng thanh toán thẻ hay ví và việc giữ tiền.** Phụ huynh nộp tiền mặt hoặc chuyển
  khoản thẳng vào tài khoản của trường; hệ thống chỉ đối soát giao dịch ngân hàng và ghi
  nhận khoản đã thu (D21). Không hoàn tiền, không thu một phần, không nối ngân hàng thật
  (D57).

---

# 13. Quy ước dữ liệu nghiệp vụ

## D23 — Trạng thái điểm danh

**Decision:** `attendances.status` chỉ nhận đúng 3 giá trị:

| Giá trị lưu trong DB | Hiển thị cho người dùng |
| :---- | :---- |
| `Present` | Có mặt |
| `AbsentExcused` | Vắng có phép |
| `AbsentUnexcused` | Vắng không phép |

Không có trạng thái "Đi muộn" — thông tin này suy ra được từ `check_in_time`.

### Quy ước lưu trữ

- Lưu bằng chuỗi tiếng Anh như trên, hiển thị tiếng Việt ở frontend — cùng nguyên
  tắc với role claim ở D20.
- Khai báo 3 giá trị thành hằng số C# trong `NhaTre.Domain.Constants`, không gõ
  chuỗi tay ở Service hay Controller.
- Validator chặn mọi giá trị ngoài 3 giá trị trên; database chặn thêm bằng CHECK
  (D51).

### Ý nghĩa của `check_in_time`

Cột `check_in_time` là NOT NULL, trong khi trẻ vắng mặt thì không có giờ vào lớp.
Cột này được hiểu là **thời điểm giáo viên ghi nhận bản ghi điểm danh**, không phải
riêng giờ trẻ đến:

- `Present` → chính là giờ trẻ đến lớp.
- `AbsentExcused` / `AbsentUnexcused` → là lúc giáo viên chốt sổ điểm danh buổi đó.

**Hệ quả khi viết báo cáo:** tính "giờ đến trung bình" phải lọc `status = 'Present'`
trước.

### Chỉ điểm danh cho ngày hôm nay

`attendance_date` và `check_in_time` do **server đặt**, client không gửi:
`check_in_time` là giờ server, `attendance_date` là ngày hiện tại theo giờ Việt Nam
(`Asia/Ho_Chi_Minh`, UTC+7). Request gửi kèm ngày hay giờ thì giá trị đó bị bỏ qua
(D44 mục 2). Giáo viên quên điểm danh ngày nào thì ngày đó không có bản ghi; không
ghi bù được.

**Reason:** Cho chọn ngày thì bản ghi điểm danh không còn là bằng chứng trẻ có mặt
vào ngày đó, và giáo viên sửa được lịch sử bằng cách ghi thêm cho ngày cũ còn trống.

---

## D24 — Người đón trẻ đã đăng ký

**Decision:** Mỗi trẻ có đúng **một người đón chính** và **tối đa một người dự
phòng**. Chỉ hai người này được giáo viên giao trẻ trực tiếp. Phụ huynh có tài
khoản muốn tự đón con thì đăng ký chính mình làm người đón chính hoặc dự phòng;
hệ thống không có lựa chọn "phụ huynh trực tiếp đón" riêng.

Mỗi người đón lưu đủ 5 thông tin, tất cả bắt buộc:

| Trường | Cột | Kiểm tra |
| :---- | :---- | :---- |
| Họ tên | `full_name` | Bắt buộc, tối đa 100 ký tự |
| Mối liên hệ với trẻ | `relationship` | Văn bản tự do, bắt buộc, tối đa 50 ký tự (ví dụ "Mẹ", "Bà ngoại") |
| Số điện thoại | `phone_number` | Đúng 10 chữ số, bắt đầu bằng `0` |
| Số CCCD | `citizen_id_number` | Đúng 12 chữ số |
| Ảnh khuôn mặt | `face_photo_reference` | Đúng 1 ảnh, JPEG/PNG, ≤ 5 MB; lưu như ảnh sự cố (D22, D53) |

Thứ tự ưu tiên lưu ở cột `priority`: `1` = người đón chính, `2` = người dự phòng.
UNIQUE (`child_id`, `priority`) bảo đảm mỗi trẻ không có quá một người mỗi loại.

- Phải có người đón chính trước mới thêm được người dự phòng.
- Người dự phòng phải khác người đón chính: trùng số CCCD → 409.
- Người đón chính không xóa được, chỉ thay thông tin; người dự phòng xóa được
  (D40 mục 1).
- Thay ảnh, thay người hay xóa người dự phòng thì backend xóa luôn file ảnh cũ
  khỏi Storage, không để ảnh khuôn mặt của người không còn đăng ký nằm lại.

### Xác nhận đồng ý cung cấp thông tin

Form đăng ký người đón có một ô xác nhận bắt buộc, chưa đánh dấu sẵn:

> Tôi xác nhận người được đăng ký (hoặc chính tôi, nếu tôi tự đăng ký) đồng ý cung
> cấp họ tên, số điện thoại, số CCCD và ảnh khuôn mặt để nhà trường xác minh khi
> đón trẻ. Thông tin chỉ phụ huynh của trẻ và giáo viên phụ trách lớp của trẻ xem
> được, và bị xóa khi người này không còn được đăng ký.

- Ô này phải được đánh dấu ở **mỗi lần lưu** — thêm mới hay sửa người đón chính,
  người dự phòng. Xóa người dự phòng thì không cần.
- Backend kiểm tra: request thiếu `consentConfirmed` hoặc giá trị khác `true` →
  400, không lưu gì, kể cả ảnh. Giao diện ẩn hay bỏ qua ô này không vượt được
  kiểm tra.
- Mỗi lần lưu thành công, backend ghi đè hai cột làm bằng chứng:

  | Cột | Server lấy từ |
  | :---- | :---- |
  | `consent_confirmed_at` | giờ server |
  | `consent_confirmed_by_user_id` | `sub` — phụ huynh đã đánh dấu ô xác nhận |

  Client gửi kèm hai giá trị này thì bị bỏ qua (D44 mục 2).

**Reason:** Người được đăng ký thường là người ngoài nhà trường, không tự nhập
thông tin của mình vào hệ thống. Ô xác nhận buộc phụ huynh hỏi ý người đó trước khi
khai, và hai cột bằng chứng cho biết ai đã xác nhận, vào lúc nào.

### Cách xác minh lúc đón trẻ (FR-PICKUP-02)

Chỉ ghi nhận đón về cho trẻ có bản điểm danh hôm nay với trạng thái `Present`. Trẻ
vắng (`AbsentExcused`, `AbsentUnexcused`) không ở trường nên không có việc giao trẻ
→ 409.

1. Giáo viên mở thông tin người đón của trẻ: người đón chính hiện trước, người dự
   phòng hiện sau, mỗi người có ảnh khuôn mặt, họ tên, mối liên hệ, số điện thoại,
   số CCCD.
2. Giáo viên **so khuôn mặt bằng mắt** với ảnh đã đăng ký; khi cần thì yêu cầu xuất
   trình CCCD và so số CCCD. Hệ thống không nhận diện khuôn mặt tự động.
3. Khớp người chính hoặc người dự phòng → giao trẻ, ghi nhận đón về với
   `pickup_method` là `Primary` hoặc `Backup`.
4. Không khớp ai → xử lý theo D39 mục 11 (gọi điện xác minh).

### Lịch sử đón không phụ thuộc thông tin đăng ký hiện tại

`pickups` **không** có khóa ngoại tới `registered_pickup_persons`. Bản ghi đón lưu
lại họ tên tại thời điểm đón:

| Cột | Ý nghĩa |
| :---- | :---- |
| `pickup_method` | `Primary`, `Backup` hoặc `PhoneConfirmed` (hằng số `PickupMethods`) |
| `picker_full_name` | Họ tên người thực tế đón trẻ |
| `confirmed_by_name` | Họ tên người đã đăng ký xác nhận qua điện thoại; chỉ có khi `PhoneConfirmed` |

Với `Primary`/`Backup`, backend chép `picker_full_name` từ người đón đã đăng ký,
không nhận từ client. Với `PhoneConfirmed`, giáo viên nhập họ tên người đến đón
(bắt buộc, tối đa 100 ký tự như `full_name` của người đón đã đăng ký, đo sau khi
bỏ khoảng trắng hai đầu),
còn `confirmed_by_name` backend chép từ người đã xác nhận. Nhờ vậy phụ huynh thay
người đón bất kỳ lúc nào mà lịch sử ai đã đón trẻ vẫn giữ nguyên.

### Dữ liệu định danh người đón

Số điện thoại, số CCCD và ảnh khuôn mặt là dữ liệu cá nhân của người ngoài nhà
trường.

- Chỉ phụ huynh của trẻ và giáo viên phụ trách lớp của trẻ xem được. Admin, Kế
  toán, Y tế không truy cập (→ 403).
- Ảnh khuôn mặt nằm trong bucket private, xem qua URL ký hạn 60 phút (D53).
- Số CCCD và số điện thoại không được ghi vào log (D45 mục 5).

**Reason:** Người đón quyết định ai được đưa trẻ ra khỏi trường. Ảnh khuôn mặt và
CCCD giúp giáo viên xác minh đúng người chứ không chỉ đúng tên; số điện thoại để
giáo viên gọi xác minh khi người đến đón không khớp. Giới hạn ở hai người giữ danh
sách đủ ngắn để giáo viên đối chiếu nhanh vào giờ đón và thu hẹp lượng dữ liệu định
danh của người ngoài nhà trường phải lưu.

### Quan hệ phụ huynh và trẻ

`child_guardians` chỉ gồm `child_id` + `guardian_user_id`, **không** có cột mô tả
loại quan hệ (bố / mẹ / ông / bà). Hệ thống chỉ cần biết "người này là người giám
hộ của trẻ này" để phân quyền xem dữ liệu; không có nghiệp vụ nào phụ thuộc vào
việc phân biệt bố hay mẹ. Mối liên hệ với trẻ chỉ được lưu cho người đón
(`registered_pickup_persons.relationship`), để giáo viên đối chiếu lúc đón.

---

# 14. Công cụ

## D30 — Kiểm thử API

**Decision:** Postman là công cụ kiểm thử API chính thức. Swagger UI dùng để thử
nhanh và xem tài liệu endpoint.

---

## D31 — Kiểm thử theo kịch bản

**Decision:** Kiểm thử dựa trên kịch bản sử dụng thực tế của từng vai trò: Admin,
Giáo viên, Kế toán / Văn phòng, Y tế, Phụ huynh.

---

## D32 — Sơ đồ

**Decision:** PlantUML cho các sơ đồ của dự án: Use Case Diagram, ERD
(`docs/database/erd.puml`), Architecture Diagram.

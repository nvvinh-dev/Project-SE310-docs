# Thiết kế Database — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Thiết kế database của hệ thống: thực thể, quan hệ, ràng buộc và cách schema hỗ trợ việc
phân quyền ở backend. Nền tảng đích là PostgreSQL trên Supabase, chỉ được truy cập qua
backend.

Database **không** phải lớp duy nhất enforce bảo mật. Tài liệu phân biệt rõ ba thứ: *quy
tắc nghiệp vụ* (`business-rules.md`), *kiểm tra phân quyền và phạm vi ở backend* (D43), và
*ràng buộc toàn vẹn ở database*. Phần rà soát bảo mật của schema ở §9.

---

## 1. Tóm tắt khảo sát ban đầu

- **Cấu trúc repo:** `backend/`, `frontend/`, `database/`, `docs/{requirements,business,database,architecture,api,onboarding}`, `scripts/`, `tests/`. Tại thời điểm soạn tài liệu này, chưa có mã nguồn, chưa có migration, chưa có schema nào tồn tại.
- **Ghi chú:** Schema mô tả dưới đây đã được triển khai bằng EF Core và migrate lên Supabase — xem `backend/NhaTre.Infrastructure/Migrations/`. Mọi thay đổi schema phải cập nhật ở tài liệu này trước.

---

## 2. Ánh xạ Yêu cầu / Quy tắc Nghiệp vụ → Thực thể

| Yêu cầu / Quy tắc Nghiệp vụ | Thực thể / Quan hệ / Ràng buộc |
|---|---|
| FR-AUTH-01, BR-AUTH-01 | Bảng `users`; mọi tác nhân phải tồn tại dưới dạng một dòng trong `users` trước khi dùng hệ thống. |
| FR-AUTH-02, BR-AUTH-02, BR-AUTH-03 | `users.role_id` → `roles`; `users.is_active`; `users.token_version`. Việc giới hạn truy cập do backend thực thi ở mỗi request (D20, D43, D48); schema cung cấp dữ liệu vai trò, trạng thái và phiên bản token. |
| BR-AUTH-05 | Không cần cột nào: giới hạn tần suất đăng nhập do middleware xử lý theo IP, không lưu trạng thái trong database (D54). |
| BR-AUTH-06 | `users.token_version` (D48). Đăng xuất, thay đổi thông tin xác thực và các thao tác quản trị theo D48 tăng cột này; không có bảng token. |
| BR-AUTH-07 | Bảng `security_events` (D50) — danh sách 9 sự kiện đóng, chỉ ghi. |
| FR-AUTH-04, BR-AUTH-08 | Trạng thái tự quản và dữ liệu OTP trên `users`. |
| FR-USER-01, BR-USER-01, BR-USER-03 | `users` (Admin quản lý bảng này); `role_id` NOT NULL, không default; chỉ vô hiệu hóa qua `is_active`. |
| FR-USER-02, BR-USER-02, BR-USER-04 | Bảng tra cứu `roles`; không có bảng quyền riêng (D40 mục 1, D43). |
| FR-CLASS-01, BR-CLASS-01, BR-CLASS-03 | Bảng tra cứu `grade_levels` (`min_age_months`, `max_age_months`); `classes.grade_level_id` NOT NULL; khóa ngoại `children.class_id`. So khớp tuổi theo khối do backend kiểm tra. |
| FR-CLASS-03, BR-CLASS-05 | `classes.name` UNIQUE (kể cả lớp đã lưu trữ); trùng không phân biệt hoa thường do backend kiểm; `classes.archived_at_utc` cho phép rỗng thay cho xóa cứng. Chặn lưu trữ lớp còn trẻ và đổi khối lớp còn trẻ do backend kiểm tra. |
| FR-CLASS-04, BR-CLASS-06 | `classes.min_capacity`, `classes.max_capacity` cho phép rỗng, có CHECK (D51). Chặn vượt sĩ số tối đa do backend kiểm tra, khóa dòng lớp khi xếp trẻ. |
| FR-CLASS-02, BR-CLASS-04 | Bảng `class_teachers` (`class_id`, `teacher_id`); giáo viên không đồng thời là `classes.homeroom_teacher_id` của cùng lớp, do backend kiểm tra. |
| BR-CLASS-02, BR-STUDENT-02 | `children.class_id` cho phép rỗng; tầng ứng dụng đảm bảo bản ghi trẻ phải tồn tại trước khi gán `class_id`. |
| FR-STU-01, BR-STUDENT-01 | Bảng `children` (Kế toán quản lý `full_name`, `date_of_birth`, `enrollment_date`). |
| FR-STU-02, BR-STUDENT-03 | Bảng nối `child_guardians`; Kế toán tạo và gỡ dòng (D39 mục 16). Vai trò Phụ huynh và `is_active` của `guardian_user_id` do backend kiểm tra. |
| FR-TEACHER-01, BR-TEACHER-01 | Bảng `teachers` (1:1 với `users`, Kế toán lập; không sửa, không xóa). |
| FR-ATT-01, BR-ATTENDANCE-01, 02, 04, 05, 06 | Bảng `attendances`; khóa ngoại tới `children` và `teachers`; UNIQUE (`child_id`, `attendance_date`). `attendance_date`, `check_in_time` do server đặt (D23). |
| FR-ATT-04, BR-ATTENDANCE-07, BR-ATTENDANCE-08 | Bảng `absence_follow_ups` (chỉ ghi), khóa ngoại tới `attendances` và `teachers`; CHECK `outcome` (D51). Chỉ ghi cho bản điểm danh `AbsentUnexcused` của hôm nay, do backend kiểm tra. |
| FR-ATT-02, BR-ATTENDANCE-03, BR-SCOPE-01 | Bảng nối `child_guardians` (định nghĩa "con mình"); lọc ở mức truy vấn, không phải một cột riêng. |
| FR-ATT-03, BR-ATTENDANCE-03, BR-SCOPE-02 | Cùng bảng `attendances`; phạm vi lọc theo `classes.homeroom_teacher_id` hoặc `class_teachers` → `children.class_id`, không phải một cột riêng. |
| BR-SCOPE-02 | `classes.homeroom_teacher_id` và `class_teachers.teacher_id` → `teachers.user_id` → `users.id`: nguồn dữ liệu để backend tính "lớp mình phụ trách" của giáo viên. |
| FR-PICKUP-01, BR-PICKUP-01, BR-PICKUP-06 | Bảng `pickups`; khóa ngoại tới `attendances` và `teachers`; UNIQUE `attendance_id`. |
| FR-PICKUP-02, BR-PICKUP-02, BR-PICKUP-04, BR-PICKUP-05 | `pickups.pickup_method`, `picker_full_name`, `confirmed_by_name` (CHECK theo D51). Việc người đón hoặc người xác nhận phải thuộc cùng trẻ với bản điểm danh do backend kiểm tra (§9.5). |
| FR-PICKUP-03, BR-PICKUP-03, BR-PICKUP-07, BR-PICKUP-08, BR-PICKUP-09, BR-PICKUP-10 | Bảng `registered_pickup_persons`; khóa ngoại tới `children`; UNIQUE (`child_id`, `priority`) giới hạn một người chính và một người dự phòng; phân quyền đi qua `child_guardians`. Ảnh khuôn mặt lưu trong bucket private (D53). `consent_confirmed_at`, `consent_confirmed_by_user_id` lưu bằng chứng xác nhận đồng ý. |
| FR-HEALTH-01, BR-HEALTH-01, BR-HEALTH-03, BR-HEALTH-05 | Bảng `quick_health_statuses`; khóa ngoại tới `children`, `teachers`. |
| FR-HEALTH-02/03, BR-HEALTH-02, BR-HEALTH-03, BR-HEALTH-05 | Bảng `growth_measurements`; khóa ngoại tới `children`, `users` (Y tế); CHECK ít nhất một số đo. |
| FR-HEALTH-04, BR-HEALTH-04 | Y tế xem lịch sử gộp `incidents` + `growth_measurements` + `quick_health_statuses` theo `child_id` (D39 mục 9); không cần bảng "lịch sử" riêng. Số ảnh của mỗi sự cố đếm từ `incident_photos`; ảnh đọc theo `incident_id` khi Y tế mở một sự cố. |
| FR-HEALTH-05, BR-HEALTH-06, BR-SCOPE-01 | Phụ huynh đọc `children.health_notes` và hai danh sách `quick_health_statuses`, `growth_measurements` của con mình. Cả ba truy vấn lọc `child_guardians.guardian_user_id` theo `sub`, không phụ thuộc lớp; không gộp `incidents` (FR-INCIDENT-03 riêng). Dùng schema hiện có, không thêm migration (D39 mục 10, D45). |
| FR-HEALTH-06, FR-HEALTH-07, BR-HEALTH-07, BR-HEALTH-08 | Cột `children.health_notes` (cho phép rỗng, tối đa 1000 ký tự); không cần bảng riêng vì mỗi trẻ chỉ có một nội dung lưu ý hiện hành (D39 mục 14). Y tế ghi bằng `PUT /api/children/{childId}/health-notes`, chỉ cập nhật cột này; không lưu lịch sử các lần sửa. Giáo viên đọc qua phạm vi `children.class_id`. |
| FR-HEALTH-08, BR-HEALTH-09 | Bảng tra cứu `allergens` (10 dòng cố định) và bảng nối `child_allergens`. |
| FR-HEALTH-09, BR-HEALTH-10 | Bảng `allergy_acknowledgements` (chỉ ghi); cảnh báo tính lúc đọc từ `child_allergens` và `menu_entry_allergens`, không lưu. Lần xác nhận gần nhất còn hiệu lực khi tạo sau `menu_entries.updated_at` và gồm đủ thành phần gây dị ứng đang trùng. |
| FR-INCIDENT-01, BR-INCIDENT-01, BR-INCIDENT-02 | Bảng `incidents`; khóa ngoại tới `children`, `teachers`. |
| FR-INCIDENT-02, FR-INCIDENT-03, BR-INCIDENT-03, BR-INCIDENT-05, BR-INCIDENT-06 | Bảng `incident_photos`; khóa ngoại tới `incidents`; đính kèm là tùy chọn. Giới hạn upload do backend kiểm tra (D39 mục 5). |
| BR-INCIDENT-04 | Y tế và phụ huynh của trẻ xem được sự cố qua chính bảng `incidents`; khác nhau ở phạm vi lọc. |
| FR-MEDIA-01, BR-MEDIA-01, BR-MEDIA-03 | Bảng `activity_photos`; khóa ngoại tới `classes`, `teachers`. |
| FR-MEDIA-02, BR-MEDIA-02 | Truy vấn trên `activity_photos` lọc theo `class_id` của trẻ mà phụ huynh liên kết (D39 mục 10); không cần ràng buộc DB riêng. |
| FR-TUITION-01, BR-TUITION-01 | Bảng `tuition_fees`. |
| FR-TUITION-02, BR-TUITION-02, BR-TUITION-03, BR-TUITION-09 | Bảng `invoices`; khóa ngoại tới `children`, khóa ngoại cho phép rỗng tới `tuition_fees`; CHECK trạng thái. |
| FR-TUITION-10, BR-TUITION-17 | Không thêm bảng: lập nhiều dòng `invoices` trong một transaction; bỏ qua trẻ đã có hóa đơn cùng `description`, do backend kiểm tra. |
| FR-TUITION-03/04, BR-TUITION-07, BR-TUITION-08 | Tính toán theo yêu cầu từ `invoices` + `payments` (không lưu bảng báo cáo). |
| FR-TUITION-05, BR-TUITION-04 | Truy vấn trên `invoices` lọc theo trẻ mà phụ huynh liên kết. |
| FR-TUITION-06, BR-TUITION-05, 06, 10, 11, 13 | Bảng `payments`; khóa ngoại tới `invoices` và `users` (Kế toán ghi nhận); `payment_method` phân biệt tiền mặt với chuyển khoản (D21); `invoices.status` chuyển sang `paid` khi có thanh toán. |
| FR-TUITION-07, BR-TUITION-14 | Cột `invoices.payment_code` (UNIQUE, CHECK định dạng); tài khoản nhận lấy từ cấu hình, không lưu ở database (D21 mục 1). |
| FR-TUITION-08, FR-TUITION-09, BR-TUITION-15, 16 | Bảng `bank_transactions`; `payments.bank_transaction_id` nối khoản thu với giao dịch làm bằng chứng; `payments.recorded_by_user_id` cho phép rỗng với khoản tự đối soát (D21 mục 2, 3). |
| BR-TUITION-12 | Không có cột riêng: backend từ chối sửa hóa đơn có `status = 'paid'` (D44 mục 4). |
| FR-MENU-01, FR-MENU-02, BR-MENU-01, BR-MENU-02 | Bảng `weekly_menus` + `menu_entries`. |
| FR-MENU-03, BR-MENU-03 | Bảng nối `menu_entry_allergens`; cột `menu_entries.updated_at`. |
| FR-NOTI-01, FR-NOTI-02, FR-NOTI-03, FR-NOTI-04, BR-NOTIFICATION-01, BR-NOTIFICATION-02, BR-NOTIFICATION-03 | Bảng `notifications`; khóa ngoại tới `users` (người nhận là Phụ huynh, Y tế với thông báo sự cố, hoặc Admin với thông báo phản ánh mới; do tầng ứng dụng thực thi). |
| FR-COMPLAINT-01, FR-COMPLAINT-02, BR-COMPLAINT-01, BR-COMPLAINT-02, BR-COMPLAINT-03 | Bảng `complaints`; khóa ngoại tới `children` và `users` (người gửi, người xử lý); CHECK `status`. |
| FR-DASH-01–04, BR-DASHBOARD-01/02/03 | Tính toán theo yêu cầu từ `children`, `attendances`, `invoices`/`payments` (không lưu thực thể dashboard). |

---

## 3. Mô hình dữ liệu khái niệm

### Role
- **Mục đích:** Tập cố định 5 vai trò của hệ thống.
- **Khóa:** id
- **Thuộc tính:** name
- **Quan hệ:** một Role → nhiều User
- **Quy tắc nghiệp vụ:** BR-USER-01 (mọi tài khoản gắn với một vai trò)

### User
- **Mục đích:** Một tài khoản đã xác thực cho bất kỳ vai trò nào trong 5 vai trò.
- **Khóa:** id
- **Thuộc tính:** họ tên, định danh đăng nhập, tham chiếu thông tin xác thực (hash — không bao giờ trả ra API), cờ đang hoạt động, phiên bản token (D48)
- **Quan hệ:** nhiều User → một Role; một User → 0..1 Teacher (khi vai trò = Giáo viên); nhiều User (vai trò Phụ huynh) ↔ nhiều Child qua ChildGuardian; một User (Phụ huynh hoặc Y tế) → nhiều Notification
- **Quy tắc nghiệp vụ:** BR-AUTH-01, BR-USER-01, BR-USER-03

### Teacher
- **Mục đích:** Hồ sơ nhân sự của một Giáo viên, do Kế toán lập.
- **Khóa:** id
- **Thuộc tính:** liên kết với User (không thêm trường nhân sự — đã chốt ở FR-TEACHER-01/D40)
- **Quan hệ:** một User → một Teacher; một Teacher → nhiều Class (với tư cách giáo viên chủ nhiệm); nhiều Teacher ↔ nhiều Class (với tư cách giáo viên phụ, qua ClassTeacher); một Teacher → nhiều Attendance/Pickup/QuickHealthStatus/Incident/ActivityPhoto (với tư cách người ghi nhận/người tải lên)
- **Quy tắc nghiệp vụ:** BR-TEACHER-01, BR-TEACHER-02, BR-SCOPE-02

### Child
- **Mục đích:** Bản ghi/hồ sơ chính của trẻ — thực thể trung tâm mà hầu hết các module khác gắn vào; đồng thời là hồ sơ nhập học (D39 mục 2).
- **Khóa:** id
- **Thuộc tính:** họ tên, ngày sinh, ngày nhập học (Kế toán ghi); lưu ý sức khỏe (Y tế ghi — D39 mục 14)
- **Quan hệ:** một Class → nhiều Child; nhiều Child ↔ nhiều User (Phụ huynh) qua ChildGuardian; một Child → nhiều Attendance, RegisteredPickupPerson, QuickHealthStatus, GrowthMeasurement, Incident, Invoice
- **Quy tắc nghiệp vụ:** BR-STUDENT-01, BR-STUDENT-02, BR-CLASS-02, BR-HEALTH-07, BR-HEALTH-08

### ChildGuardian (bảng nối)
- **Mục đích:** Liên kết một trẻ với (các) phụ huynh/người giám hộ được phép hành động thay mặt trẻ.
- **Khóa:** cặp (child, guardian user)
- **Thuộc tính:** (loại quan hệ **cố ý không mô hình hóa** — xem D24)
- **Quan hệ:** cầu nối nhiều-nhiều giữa Child và User (vai trò Phụ huynh)
- **Quy tắc nghiệp vụ:** BR-SCOPE-01, BR-STUDENT-03, BR-ATTENDANCE-03, BR-PICKUP-03, BR-MEDIA-02, BR-TUITION-04 (mọi quy tắc giới hạn "con mình" đều đi qua bảng này)
- **Bảo mật:** đây là **dữ liệu quyết định phân quyền** (ASSET-02). Chỉ Kế toán / Văn phòng tạo và gỡ dòng của bảng này (D39 mục 16).

### GradeLevel
- **Mục đích:** Tập cố định 3 khối theo độ tuổi (Mầm, Chồi, Lá).
- **Khóa:** id
- **Thuộc tính:** tên, giới hạn khoảng tuổi, thứ tự hiển thị
- **Quan hệ:** một GradeLevel → nhiều Class
- **Quy tắc nghiệp vụ:** BR-CLASS-01, BR-CLASS-03
- **Đã chốt:** 3 khối cố định, không tạo hay sửa (D39 mục 3)

### Class
- **Mục đích:** Lớp học thuộc một khối.
- **Khóa:** id
- **Thuộc tính:** tên, khối, sĩ số tối thiểu và tối đa, thời điểm lưu trữ
- **Quan hệ:** nhiều Class → một GradeLevel; một Class → nhiều Child; một Teacher → nhiều Class (chủ nhiệm); nhiều Teacher ↔ nhiều Class (giáo viên phụ, qua ClassTeacher); một Class → nhiều ActivityPhoto
- **Quy tắc nghiệp vụ:** BR-CLASS-01, BR-CLASS-03, BR-CLASS-04, BR-CLASS-05, BR-CLASS-06, BR-MEDIA-01, BR-SCOPE-02
- **Đã chốt:** Admin tạo lớp trong 3 khối; lưu trữ thay cho xóa (D39 mục 3)

### Attendance
- **Mục đích:** Bản ghi điểm danh hằng ngày của trẻ.
- **Khóa:** id
- **Thuộc tính:** ngày, thời điểm ghi nhận, trạng thái
- **Quan hệ:** nhiều Attendance → một Child; nhiều Attendance → một Teacher (người ghi nhận); một Attendance → 0..1 Pickup
- **Quy tắc nghiệp vụ:** BR-ATTENDANCE-01, BR-ATTENDANCE-02, BR-ATTENDANCE-04, BR-ATTENDANCE-05
- **Đã chốt:** trạng thái là `Present` / `AbsentExcused` / `AbsentUnexcused` (D23)

### Pickup
- **Mục đích:** Ghi nhận rằng trẻ đã được đón, mở rộng bản Attendance của ngày hôm đó.
- **Khóa:** id
- **Thuộc tính:** thời điểm đón, cách đón (người chính / người dự phòng / xác nhận qua điện thoại), họ tên người thực tế đón, họ tên người xác nhận qua điện thoại
- **Quan hệ:** một Attendance → một Pickup; nhiều Pickup → một Teacher (người ghi nhận). **Không** trỏ tới RegisteredPickupPerson: họ tên được chép vào bản ghi lúc đón (D24)
- **Quy tắc nghiệp vụ:** BR-PICKUP-01, BR-PICKUP-02, BR-PICKUP-04, BR-PICKUP-05, BR-PICKUP-06, BR-PICKUP-07

### RegisteredPickupPerson
- **Mục đích:** Người đón chính hoặc người đón dự phòng mà phụ huynh đăng ký cho con mình.
- **Khóa:** id
- **Thuộc tính:** thứ tự ưu tiên (chính / dự phòng), họ tên, mối liên hệ với trẻ, số điện thoại, số CCCD, ảnh khuôn mặt, thời điểm xác nhận đồng ý
- **Quan hệ:** một Child → tối đa hai RegisteredPickupPerson (một chính, một dự phòng); nhiều RegisteredPickupPerson → một User (phụ huynh đã xác nhận đồng ý)
- **Quy tắc nghiệp vụ:** BR-PICKUP-02, BR-PICKUP-03, BR-PICKUP-07, BR-PICKUP-08, BR-PICKUP-09, BR-PICKUP-10
- **Đã chốt:** đủ 5 thông tin định danh, tối đa hai người mỗi trẻ (D24)

### QuickHealthStatus
- **Mục đích:** Quan sát sức khỏe ngắn của giáo viên về một trẻ.
- **Khóa:** id
- **Thuộc tính:** thời điểm ghi nhận, tâm trạng (`mood`), nhiệt độ (tùy chọn), ghi chú
- **Quan hệ:** nhiều QuickHealthStatus → một Child; nhiều → một Teacher (người ghi nhận)
- **Quy tắc nghiệp vụ:** BR-HEALTH-01, BR-HEALTH-03, BR-HEALTH-05
- **Đã chốt:** D39 mục 1 (trường), D39 mục 9 (nằm trong lịch sử Y tế xem)

### GrowthMeasurement
- **Mục đích:** Số đo chiều cao và/hoặc cân nặng do Y tế ghi nhận.
- **Khóa:** id
- **Thuộc tính:** thời điểm đo, chiều cao (cho phép rỗng), cân nặng (cho phép rỗng)
- **Quan hệ:** nhiều GrowthMeasurement → một Child; nhiều → một User (Y tế)
- **Quy tắc nghiệp vụ:** BR-HEALTH-02, BR-HEALTH-03, BR-HEALTH-05
- **Đã chốt:** không có lịch đo (D40 mục 4)

### Incident
- **Mục đích:** Sự cố/tai nạn liên quan tới trẻ do giáo viên ghi nhận.
- **Khóa:** id
- **Thuộc tính:** thời điểm xảy ra, mô tả
- **Quan hệ:** nhiều Incident → một Child; nhiều → một Teacher (người ghi nhận); một Incident → nhiều IncidentPhoto
- **Quy tắc nghiệp vụ:** BR-INCIDENT-01, BR-INCIDENT-02, BR-INCIDENT-04

### IncidentPhoto
- **Mục đích:** Ảnh tùy chọn đính vào một sự cố.
- **Khóa:** id
- **Thuộc tính:** tham chiếu file (khóa đối tượng, độc lập nhà cung cấp lưu trữ)
- **Quan hệ:** nhiều IncidentPhoto → một Incident
- **Quy tắc nghiệp vụ:** BR-INCIDENT-03, BR-INCIDENT-05
- **Đã chốt:** nơi lưu là Supabase Storage, chỉ ảnh (D22); giới hạn upload (D39 mục 5)

### ActivityPhoto
- **Mục đích:** Ảnh hoạt động do giáo viên chia sẻ, giới hạn theo lớp.
- **Khóa:** id
- **Thuộc tính:** thời điểm tải lên, tham chiếu file (khóa đối tượng)
- **Quan hệ:** nhiều ActivityPhoto → một Class; nhiều → một Teacher (người tải lên)
- **Quy tắc nghiệp vụ:** BR-MEDIA-01, BR-MEDIA-02, BR-MEDIA-03
- **Đã chốt:** chỉ ảnh, không video (D22)

### TuitionFee
- **Mục đích:** Thông tin danh mục biểu phí học.
- **Khóa:** id
- **Thuộc tính:** mô tả, số tiền
- **Quan hệ:** một TuitionFee → nhiều Invoice
- **Quy tắc nghiệp vụ:** BR-TUITION-01, BR-TUITION-03
- **Đã chốt:** một mức phí chung (D39 mục 4)

### Invoice
- **Mục đích:** Hóa đơn học phí của một trẻ cụ thể.
- **Khóa:** id
- **Thuộc tính:** số tiền, thời điểm phát hành, trạng thái (`unpaid`/`paid`), mã thanh toán
- **Quan hệ:** nhiều Invoice → một Child; nhiều Invoice → 0..1 TuitionFee; một Invoice → nhiều Payment; một Invoice → nhiều BankTransaction đã khớp (thường một; các giao dịch tới sau khi đã `paid` không nối vào hóa đơn)
- **Quy tắc nghiệp vụ:** BR-TUITION-02, BR-TUITION-03, BR-TUITION-05, BR-TUITION-06, BR-TUITION-09, BR-TUITION-10, BR-TUITION-14
- **Đã chốt:** chỉ hai trạng thái (D40 mục 4)

### Payment
- **Mục đích:** Một lần thanh toán cho một hóa đơn.
- **Khóa:** id
- **Thuộc tính:** số tiền, thời điểm thanh toán, hình thức (tiền mặt / chuyển khoản), mã giao dịch (chỉ với chuyển khoản)
- **Quan hệ:** nhiều Payment → một Invoice; nhiều Payment → 0..1 User (Kế toán ghi nhận); một Payment → 0..1 BankTransaction
- **Quy tắc nghiệp vụ:** BR-TUITION-05, BR-TUITION-06, BR-TUITION-10, BR-TUITION-11, BR-TUITION-13, BR-TUITION-15, BR-TUITION-16
- **Đã chốt:** ba đường — Kế toán ghi nhận, giao dịch ngân hàng tự khớp, Kế toán gán giao dịch; mỗi thanh toán có người ghi nhận hoặc giao dịch ngân hàng làm bằng chứng; không cổng thanh toán thẻ/ví (D21)

### BankTransaction
- **Mục đích:** Một giao dịch tiền vào tài khoản của trường, do ngân hàng báo qua webhook.
- **Khóa:** id; mã giao dịch của ngân hàng duy nhất
- **Thuộc tính:** mã giao dịch, tài khoản nhận, số tiền, nội dung, thời điểm giao dịch, thời điểm nhận, trạng thái đối soát (`Matched`/`Unmatched`/`Dismissed`), lý do không khớp, ghi chú xử lý, người và thời điểm xử lý thủ công
- **Quan hệ:** nhiều BankTransaction → 0..1 Invoice (khi `Matched`); một BankTransaction → 0..1 Payment; nhiều BankTransaction → 0..1 User (Kế toán xử lý)
- **Quy tắc nghiệp vụ:** BR-TUITION-15, BR-TUITION-16
- **Đã chốt:** chỉ ghi, chỉ chuyển `Unmatched → Matched/Dismissed` một lần; không xóa (D21 mục 2, 3)

### WeeklyMenu / MenuEntry
- **Mục đích:** Thực đơn tuần của nhà trường.
- **Khóa:** id (mỗi bảng)
- **Thuộc tính:** ngày bắt đầu tuần; mô tả theo từng ngày
- **Quan hệ:** một WeeklyMenu → nhiều MenuEntry
- **Quy tắc nghiệp vụ:** BR-MENU-01, BR-MENU-02, BR-MENU-03
- **Đã chốt:** chỉ Kế toán tạo và sửa; phụ huynh xem được ở dạng chỉ đọc (D39). Mỗi ngày có thể gắn nhiều thành phần gây dị ứng (MenuEntryAllergen)

### Allergen / ChildAllergen / MenuEntryAllergen
- **Mục đích:** Danh mục thành phần gây dị ứng cố định, thành phần gây dị ứng của từng trẻ và thành phần gây dị ứng của từng ngày thực đơn, để đối chiếu dị ứng (D39 mục 19).
- **Khóa:** Allergen: id; hai bảng nối: cặp khóa ngoại
- **Thuộc tính:** Allergen: mã, tên, thứ tự hiển thị
- **Quan hệ:** nhiều Child ↔ nhiều Allergen qua ChildAllergen; nhiều MenuEntry ↔ nhiều Allergen qua MenuEntryAllergen
- **Quy tắc nghiệp vụ:** BR-HEALTH-09, BR-MENU-03
- **Đã chốt:** 10 thành phần phổ biến tạo sẵn, Y tế hoặc Kế toán thêm được mục "Khác"; không sửa, không xóa mục nào; chỉ Y tế ghi thành phần gây dị ứng của trẻ, chỉ Kế toán ghi thành phần gây dị ứng của thực đơn

### AllergyAcknowledgement
- **Mục đích:** Bằng chứng giáo viên đã xem cảnh báo dị ứng của một trẻ trong ngày.
- **Khóa:** id
- **Thuộc tính:** ngày, thành phần gây dị ứng trùng lúc xác nhận, thời điểm
- **Quan hệ:** nhiều AllergyAcknowledgement → một Child; nhiều AllergyAcknowledgement → một Teacher (người xác nhận)
- **Quy tắc nghiệp vụ:** BR-HEALTH-10
- **Đã chốt:** chỉ ghi, không sửa, không xóa

### AbsenceFollowUp
- **Mục đích:** Một lần giáo viên liên hệ người đón của trẻ vắng không phép.
- **Khóa:** id
- **Thuộc tính:** kết quả, ghi chú, thời điểm
- **Quan hệ:** nhiều AbsenceFollowUp → một Attendance; nhiều AbsenceFollowUp → một Teacher (người ghi)
- **Quy tắc nghiệp vụ:** BR-ATTENDANCE-07, BR-ATTENDANCE-08
- **Đã chốt:** chỉ ghi; kết quả của trẻ là lần ghi sau cùng (D39 mục 20)

### Notification
- **Mục đích:** Một thông báo gửi tới phụ huynh, tới Y tế khi có sự cố, hoặc tới Admin khi có phản ánh mới.
- **Khóa:** id
- **Thuộc tính:** nội dung, thời điểm tạo
- **Quan hệ:** nhiều Notification → một User (Phụ huynh, Y tế hoặc Admin)
- **Quy tắc nghiệp vụ:** BR-NOTIFICATION-01, BR-NOTIFICATION-02
- **Đã chốt:** chỉ in-app, không có cột đánh dấu đã đọc (D25)

### Complaint
- **Mục đích:** Một phản ánh của phụ huynh về con mình, gửi tới Ban giám hiệu.
- **Khóa:** id
- **Thuộc tính:** nội dung, trạng thái, kết quả xử lý, thời điểm gửi, thời điểm xử lý xong
- **Quan hệ:** nhiều Complaint → một Child; nhiều Complaint → một User (Phụ huynh gửi); nhiều Complaint → 0..1 User (Admin xử lý)
- **Quy tắc nghiệp vụ:** BR-COMPLAINT-01, BR-COMPLAINT-02, BR-COMPLAINT-03
- **Đã chốt:** không sửa nội dung, không xóa; trạng thái `New` → `InProgress` → `Resolved` (D39 mục 18)

---

## 4. Mô hình dữ liệu logic (PostgreSQL)

Ghi chú áp dụng cho mọi bảng: khóa chính là `uuid` (qua `gen_random_uuid()`), trừ `roles`, `grade_levels` và `allergens` là bảng tra cứu nhỏ cố định (`smallint`). Dấu thời gian dùng `timestamptz`. Không đưa vào bảng audit-log tổng quát; cột "người ghi nhận" chỉ tồn tại ở nơi có Quy tắc Nghiệp vụ nêu đích danh ai được phép thực hiện hành động đó trên dữ liệu liên quan an toàn trẻ. **Không cột nào của schema chứa secret**; secret (connection string, `Jwt:Key`, Supabase service key) nằm ngoài database (D46).

### `roles`
- Khóa chính: `id` (smallint)
- Trường: `name` text **not null**
- Duy nhất: `name`
- Dữ liệu khởi tạo: 5 vai trò đã xác nhận (Admin, Giáo viên, Kế toán/Văn phòng, Y tế, Phụ huynh) — không thêm vai trò nào khác (BR-USER-01).

### `users`
- Khóa chính: `id`
- Khóa ngoại: `role_id` → `roles.id` **not null**, **không có giá trị mặc định** (D43 mục 5), `ON DELETE RESTRICT` (D37)
- Trường: `full_name` text **not null**; `login_identifier` text **not null** (là email, chuẩn hóa chữ thường — D20); `credential_reference` text **nullable khi chờ kích hoạt** (password hash bằng `PasswordHasher<T>` — D6/D20; **không bao giờ** đưa vào DTO trả ra — D45); `is_active` boolean **not null default true**; `token_version` integer **not null default 0** (D48 — đọc cùng lượt với `is_active`/`role_id` ở mỗi request; **không** đưa vào DTO trả ra); `created_at` timestamptz **not null default now()**
- Duy nhất: `login_identifier`
- `self_managed` boolean NOT NULL mặc định false, bắt buộc true với Phụ huynh và không chuyển ngược. `email_verified_at` timestamptz nullable. CHECK bảo đảm tài khoản tự quản có cả hash và thời điểm xác minh hoặc thiếu cả hai. Nhân sự chưa tự quản bắt buộc có hash.
- `is_active` là cờ cho phép của Admin. Đang hoạt động nghĩa là cờ bật và đã có hash. Cờ tắt ưu tiên hiển thị Đã vô hiệu hóa. Cờ bật nhưng chưa có hash là Chờ kích hoạt. Áp dụng cho đăng nhập, middleware, danh sách chọn, liên kết và nhận thông báo.
- `otp_challenge` jsonb nullable lưu một yêu cầu gồm mục đích, nonce, email nhận, HMAC, hạn UTC, số lần thử còn lại. Đổi email có thêm địa chỉ mới và HMAC thứ hai gắn với địa chỉ đó. Gửi lại thay yêu cầu cũ. Không trả qua DTO. Khóa dòng khi kiểm mã, ghi nhận cả lần thử sai. Thành công thì xóa thử thách và cập nhật thông tin xác thực, phiên trong cùng giao dịch.
- Phụ huynh có sẵn chuyển sang tự quản, xóa hash do Admin đặt và tăng `token_version`. Giữ id, cờ khóa và liên kết. Chỉ mời tới địa chỉ đã đối chiếu với hồ sơ nhà trường.
- Index: `role_id`

### `teachers`
- Khóa chính: `id`
- Khóa ngoại: `user_id` → `users.id` **not null**
- Duy nhất: `user_id` (đảm bảo quan hệ 1:1 với `users`)
- Trường: `created_at` timestamptz **not null default now()** (không thêm trường nhân sự — FR-TEACHER-01 đã chốt)

### `children`
- Khóa chính: `id`
- Khóa ngoại: `class_id` → `classes.id` **cho phép rỗng** (trẻ có thể đã nhập học trước khi được phân lớp; BR-CLASS-02; trẻ nghỉ học → rỗng, D39 mục 2)
- Trường: `full_name` text **not null**; `date_of_birth` date **not null**; `enrollment_date` date **not null**; `health_notes` varchar(1000) **cho phép rỗng**
- **Ghi chú (D39 mục 2, 14):** `health_notes` ghi dị ứng, bệnh nền và điều cần chú ý khi chăm sóc; chỉ Y tế ghi. Ba trường đầu do Kế toán ghi và API hồ sơ trẻ của Kế toán không đọc hay ghi `health_notes` (D45).
- Index: `class_id`
- (Không có cột trạng thái — D39 mục 2.)

### `child_guardians`
- Khóa chính: tổ hợp (`child_id`, `guardian_user_id`) — ngăn liên kết trùng
- Khóa ngoại: `child_id` → `children.id` **not null**; `guardian_user_id` → `users.id` **not null**
- Ý đồ ràng buộc (do ứng dụng thực thi, không phải CHECK ở DB): `guardian_user_id` phải trỏ tới một dòng `users` có vai trò Phụ huynh.
- Index: `guardian_user_id` (phục vụ truy vấn "tìm các con của phụ huynh này" — dùng ở mọi kiểm tra BR-SCOPE-01)

### `grade_levels`
- Khóa chính: `id` (smallint)
- Trường: `name` text **not null**; `min_age_months` integer **not null**; `max_age_months` integer **not null**; `sort_order` smallint **not null**
- Duy nhất: `name`
- Check: `min_age_months < max_age_months`
- Dữ liệu khởi tạo: 3 khối cố định theo D39 mục 3 — `1` Mầm 36–48, `2` Chồi 48–60, `3` Lá 60–72 tháng. Không có API tạo hay sửa.

### `classes`
- Khóa chính: `id`
- Khóa ngoại: `grade_level_id` → `grade_levels.id` **not null** (`ON DELETE RESTRICT` — D37); `homeroom_teacher_id` → `teachers.id` **cho phép rỗng** (lớp chưa có giáo viên chủ nhiệm)
- Trường: `name` text **not null**; `min_capacity` integer **cho phép rỗng**; `max_capacity` integer **cho phép rỗng**; `archived_at_utc` timestamptz **cho phép rỗng** (rỗng là đang hoạt động); `min_age_months` integer **cho phép rỗng**; `max_age_months` integer **cho phép rỗng**
- Duy nhất: `name` (áp dụng cả lớp đã lưu trữ)
- Check: `min_capacity` và `max_capacity` nếu có thì `>= 1`; nếu cả hai đều được đặt thì `min_capacity <= max_capacity` (D51). Nếu cả hai giới hạn tuổi đều được đặt thì `min_age_months <= max_age_months`
- Index: `homeroom_teacher_id` (phục vụ kiểm tra BR-SCOPE-02); `grade_level_id`
- **Ghi chú (D39 mục 3):** khoảng tuổi của lớp lấy từ `grade_levels`; hệ thống không đọc `classes.min_age_months`, `classes.max_age_months`. Ba lớp có sẵn Mầm 1, Chồi 1, Lá 1 giữ id cố định và thuộc ba khối tương ứng. Lớp có `archived_at_utc` không xuất hiện ở danh sách xếp lớp, phân công, dashboard và không thuộc phạm vi giáo viên nào.

### `class_teachers`
- Khóa chính: (`class_id`, `teacher_id`)
- Khóa ngoại: `class_id` → `classes.id` **not null**; `teacher_id` → `teachers.id` **not null** (cả hai `ON DELETE RESTRICT`)
- Ý đồ ràng buộc (do ứng dụng thực thi, không phải CHECK ở DB): `teacher_id` không phải `homeroom_teacher_id` của cùng lớp (BR-CLASS-04).
- Index: `teacher_id` (phục vụ kiểm tra BR-SCOPE-02: tìm các lớp giáo viên làm giáo viên phụ)
- **Ghi chú (D39 mục 3):** giáo viên phụ có quyền như giáo viên chủ nhiệm với trẻ lớp đó. Admin thay toàn bộ danh sách của một lớp; dòng bị gỡ thì xóa khỏi bảng (D40 mục 1, ngoại lệ thứ ba), bản ghi giáo viên đã tạo vẫn giữ người ghi nhận.

### `attendances`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `recorded_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `attendance_date` date **not null**; `check_in_time` timestamptz **not null**; `status` text **not null**
- Duy nhất: (`child_id`, `attendance_date`) — mỗi trẻ một bản ghi điểm danh mỗi ngày (BR-ATTENDANCE-04)
- Index: `child_id`, `attendance_date`
- **Ghi chú quan trọng (D23, D51):** `status` chỉ nhận `Present` / `AbsentExcused` / `AbsentUnexcused`. Validator ở tầng ứng dụng là nơi kiểm tra chính và là nơi duy nhất sinh được thông báo lỗi tiếng Việt; database chặn thêm bằng CHECK. `check_in_time` được hiểu là **"thời điểm giáo viên ghi nhận bản ghi"**, không hẳn là giờ trẻ đến — khi tính "giờ đến trung bình" phải lọc `status = 'Present'` trước. `attendance_date` (ngày hôm nay theo giờ Việt Nam) và `check_in_time` (giờ server) do server đặt, không nhận từ client (D23).

### `pickups`
- Khóa chính: `id`
- Khóa ngoại: `attendance_id` → `attendances.id` **not null**; `recorded_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `pickup_time` timestamptz **not null**; `pickup_method` varchar(20) **not null**; `picker_full_name` text **not null**; `confirmed_by_name` text **cho phép rỗng**
- Duy nhất: `attendance_id` — mỗi bản điểm danh chỉ có một lần đón về (BR-PICKUP-06)
- Check: `pickup_method in ('Primary','Backup','PhoneConfirmed')`; `confirmed_by_name` khác rỗng khi và chỉ khi `pickup_method = 'PhoneConfirmed'` (D51)
- **Ghi chú (D24, D39 mục 11):** `pickup_method` khai báo hằng số ở `NhaTre.Domain.Constants.PickupMethods`. Với `Primary`/`Backup`, `picker_full_name` do backend chép từ người đón đã đăng ký. Với `PhoneConfirmed`, `picker_full_name` là họ tên người đến đón do giáo viên nhập, còn `confirmed_by_name` do backend chép từ người đã xác nhận. Không xác nhận được thì không có bản ghi, nên không cần cột lý do riêng.
- **Ghi chú (D24):** bảng **không** có khóa ngoại tới `registered_pickup_persons`. Họ tên được chép vào bản ghi lúc đón để phụ huynh thay hay xóa người đón mà lịch sử ai đã đón trẻ vẫn giữ nguyên.
- **Ghi chú bảo mật:** người đón hoặc người xác nhận mà giáo viên chọn phải có `registered_pickup_persons.child_id` = `attendances.child_id` của bản điểm danh. Schema không lưu liên kết này nên backend phải kiểm tra trước khi chép họ tên (BR-PICKUP-04, §9.5).

### `registered_pickup_persons`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `consent_confirmed_by_user_id` → `users.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `priority` smallint **not null** (`1` = người đón chính, `2` = người dự phòng); `full_name` varchar(100) **not null**; `relationship` varchar(50) **not null**; `phone_number` varchar(10) **not null**; `citizen_id_number` varchar(12) **not null**; `face_photo_reference` text **not null**; `consent_confirmed_at` timestamptz **not null**
- Duy nhất: (`child_id`, `priority`) — mỗi trẻ tối đa một người đón chính và một người dự phòng
- Check: `priority in (1, 2)` (D51)
- **Ghi chú (D24):** số điện thoại đúng 10 chữ số bắt đầu bằng `0`, số CCCD đúng 12 chữ số — validator kiểm tra. Người dự phòng không được trùng `citizen_id_number` với người đón chính của cùng trẻ và chỉ thêm được khi đã có người đón chính — backend kiểm tra, trả 409. `face_photo_reference` lưu khóa ảnh trong bucket private (D22, D53); thay ảnh, thay người hay xóa người dự phòng thì backend xóa file cũ khỏi Storage. `consent_confirmed_at` và `consent_confirmed_by_user_id` ghi lại lần xác nhận đồng ý gần nhất; backend đặt từ giờ server và `sub` ở mỗi lần thêm hoặc sửa, và từ chối (400) khi request không có `consentConfirmed = true` (BR-PICKUP-10).

### `quick_health_statuses`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `recorded_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `recorded_at` timestamptz **not null**; `mood` varchar(20) **not null**; `temperature_celsius` numeric(4,1) **cho phép rỗng**; `notes` text **not null**
- Index: `child_id`
- **Ghi chú (D39 mục 1, D51):** `mood` nhận đúng 4 giá trị `Happy` / `Normal` / `Tired` / `Fussy`, khai báo hằng số ở `NhaTre.Domain.Constants.HealthMoods`. Validator tầng Application là nơi kiểm tra chính; từ D51 có thêm CHECK ở database cho `mood` và cho miền nhiệt độ 30–45 °C, cùng cách làm với `attendances.status` (D23). `notes` tối đa 1000 ký tự, chỉ kiểm ở validator; cột vẫn là `text`. Hai cột `mood` và `temperature_celsius` được thêm bằng migration `AddHealthMoodAndTemperature_RestrictPickupPerson`. (D39 gọi trường là `temperature`; tên cột thật là `temperature_celsius`.)

### `growth_measurements`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `recorded_by_user_id` → `users.id` **not null** (Y tế; không có bảng hồ sơ riêng — bất đối xứng với `teachers` vì không yêu cầu chức năng nào đòi hồ sơ nhân sự Y tế) (`ON DELETE RESTRICT` — D37)
- Trường: `measured_at` timestamptz **not null**; `height_cm` numeric(5,2) **cho phép rỗng**; `weight_kg` numeric(5,2) **cho phép rỗng**
- Check: `height_cm is not null or weight_kg is not null`
- Index: `child_id`

### `incidents`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `recorded_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `occurred_at` timestamptz **not null**; `description` text **not null**
- Index: `child_id`
- **Ghi chú (D39 mục 17):** `occurred_at` do giáo viên nhập (sự cố ghi sau khi đã xử lý), không lấy giờ server; client phải gửi kèm múi giờ, backend đổi về UTC trước khi lưu. `description` tối đa 1000 ký tự, chỉ kiểm ở validator; cột vẫn là `text`. Bảng không có CHECK của D51.

### `incident_photos`
- Khóa chính: `id`
- Khóa ngoại: `incident_id` → `incidents.id` **not null**
- Trường: `file_reference` text **not null** (khóa đối tượng độc lập nhà cung cấp bên trong bucket `photos` của Supabase Storage, **không bao giờ là URL đầy đủ** — `DECISIONS.md` D22)
- Index: `incident_id`

### `activity_photos`
- Khóa chính: `id`
- Khóa ngoại: `class_id` → `classes.id` **not null**; `uploaded_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `uploaded_at` timestamptz **not null**; `file_reference` text **not null**
- Index: `class_id`

### `tuition_fees`
- Khóa chính: `id`
- Trường: `description` text **not null**; `amount` numeric(12,2) **not null**
- Check: `amount > 0`

### `invoices`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `tuition_fee_id` → `tuition_fees.id` **cho phép rỗng**
- Trường: `amount` numeric(12,2) **not null**; `description` text **not null**; `issued_at` timestamptz **not null**; `status` text **not null**; `payment_code` varchar(10) **not null**, **unique**
- Check: `amount > 0`; `status in ('unpaid', 'paid')` — đúng hai giá trị đã chốt (D40 mục 4); `payment_code ~ '^HP[A-HJ-NP-Z2-9]{8}$'` (D21 mục 1)
- Index: `child_id`, `status`; unique `payment_code`
- **Ghi chú (D21 mục 1):** `payment_code` do server sinh lúc tạo, không đổi khi sửa. Migration thêm cột sinh mã cho hóa đơn đã có rồi mới đặt NOT NULL.
- **Ghi chú (D39 mục 4):** `amount` và `description` chép từ biểu phí lúc tạo; Kế toán ghi kỳ thu vào `description` (ví dụ "Học phí tháng 10/2026"). Sửa `tuition_fees` không làm đổi hóa đơn đã lập. Không có cột kỳ riêng.

### `payments`
- Khóa chính: `id`
- Khóa ngoại: `invoice_id` → `invoices.id` **not null**; `recorded_by_user_id` → `users.id` **cho phép rỗng**; `bank_transaction_id` → `bank_transactions.id` **cho phép rỗng**, **unique** (cả ba `ON DELETE RESTRICT` — D37)
- Trường: `amount` numeric(12,2) **not null**; `paid_at` timestamptz **not null**; `payment_method` varchar(20) **not null**; `external_reference` varchar(100) **cho phép rỗng**
- Check: `amount > 0`; `payment_method in ('Cash','BankTransfer')`; `recorded_by_user_id is not null or bank_transaction_id is not null`; `bank_transaction_id is null or payment_method = 'BankTransfer'` (D51)
- Index: `invoice_id`; unique `bank_transaction_id`
- **Ghi chú (D21):** `payment_method` khai báo hằng số ở `NhaTre.Domain.Constants.PaymentMethods`. `external_reference` là mã giao dịch ngân hàng, bắt buộc với `BankTransfer` (validator kiểm tra ở đường 1; đường 2, 3 chép `transaction_id`), rỗng với `Cash`. Ba đường của D21: Kế toán ghi nhận (`recorded_by_user_id` có, `bank_transaction_id` rỗng), tự đối soát (`recorded_by_user_id` rỗng, `bank_transaction_id` có), Kế toán gán giao dịch (cả hai có). `amount`, `paid_at`, `recorded_by_user_id` do server đặt; `paid_at` của đường 2, 3 là `bank_transactions.transaction_at`. Bản ghi thanh toán không sửa, không xóa. Migration chuyển `recorded_by_user_id` sang cho phép rỗng không đổi dữ liệu cũ: mọi dòng hiện có đều có người ghi nhận.

### `bank_transactions`
- Khóa chính: `id`
- Khóa ngoại: `invoice_id` → `invoices.id` **cho phép rỗng**; `resolved_by_user_id` → `users.id` **cho phép rỗng** (cả hai `ON DELETE RESTRICT` — D37)
- Trường: `transaction_id` varchar(100) **not null**, **unique**; `account_number` varchar(30) **not null**; `amount` numeric(12,2) **not null**; `content` varchar(500) **not null**; `transaction_at` timestamptz **not null**; `received_at` timestamptz **not null default now()**; `status` varchar(20) **not null**; `unmatched_reason` varchar(30) **cho phép rỗng**; `resolution_note` varchar(500) **cho phép rỗng**; `resolved_at` timestamptz **cho phép rỗng**
- Check: `amount > 0`; `status in ('Matched','Unmatched','Dismissed')`; `unmatched_reason is null or unmatched_reason in ('NoInvoiceCode','AmbiguousInvoiceCode','AmountMismatch','InvoiceAlreadyPaid')`; `status <> 'Unmatched' or unmatched_reason is not null`; `(status = 'Matched') = (invoice_id is not null)`; `status <> 'Dismissed' or (resolution_note is not null and resolved_by_user_id is not null)` (D51)
- Index: unique `transaction_id`; `status`; `invoice_id`
- **Ghi chú (D21 mục 2, 3):** dòng được tạo bởi webhook đã xác thực chữ ký; `transaction_id`, `account_number`, `amount`, `content`, `transaction_at` lấy từ body webhook, các cột còn lại do server đặt. `unmatched_reason` giữ lý do ban đầu kể cả khi Kế toán gán sau đó. `resolved_by_user_id`, `resolved_at` chỉ có khi Kế toán xử lý thủ công (gán hoặc đánh dấu). Không sửa nội dung giao dịch, không xóa dòng. Bảng mới bật RLS ngay khi chạy migration, không thêm policy, như các bảng khác.

### `weekly_menus`
- Khóa chính: `id`
- Trường: `week_start_date` date **not null**
- Duy nhất: `week_start_date`

### `menu_entries`
- Khóa chính: `id`
- Khóa ngoại: `weekly_menu_id` → `weekly_menus.id` **not null**
- Trường: `day_of_week` smallint **not null**; `description` text **not null**; `updated_at` timestamptz **not null** (server đặt khi tạo, đổi khi mô tả hoặc thành phần gây dị ứng của ngày đổi)
- Duy nhất: (`weekly_menu_id`, `day_of_week`)
- **Ghi chú (D39 mục 13):** `weekly_menus.week_start_date` luôn là thứ Hai. `day_of_week` theo ISO 8601, chỉ 1 = thứ Hai … 5 = thứ Sáu và `description` tối đa 1000 ký tự sau khi cắt khoảng trắng hai đầu; hai giới hạn này do validator giữ, database chưa có CHECK. Sửa thực đơn xóa dòng `menu_entries` của ngày không còn trong danh sách gửi lại; dòng `weekly_menus` không bị xóa.

### `allergens`
- Khóa chính: `id` (smallint, identity `GENERATED BY DEFAULT` bắt đầu từ 11)
- Trường: `code` varchar(20) **not null**; `name` varchar(100) **not null**; `sort_order` smallint **not null**
- Duy nhất: `code`; `lower(name)` (index `ix_allergens_name_lower`)
- Dữ liệu khởi tạo: 10 thành phần phổ biến của D39 mục 19, id 1–10.
- **Ghi chú (D39 mục 19):** mục "Khác" thêm qua `POST /api/allergens` có id từ 11, `code` = `Other` + id, `sort_order` = id. Không có API sửa hay xóa.

### `child_allergens`
- Khóa chính: (`child_id`, `allergen_id`)
- Khóa ngoại: `child_id` → `children.id` **not null**; `allergen_id` → `allergens.id` **not null** (cả hai `ON DELETE RESTRICT`)
- **Ghi chú (D39 mục 19):** Y tế thay toàn bộ danh sách của trẻ; dòng bị bỏ thì xóa khỏi bảng, như `class_teachers`.

### `menu_entry_allergens`
- Khóa chính: (`menu_entry_id`, `allergen_id`)
- Khóa ngoại: `menu_entry_id` → `menu_entries.id` **not null**; `allergen_id` → `allergens.id` **not null** (cả hai `ON DELETE RESTRICT`)
- **Ghi chú:** ghi cùng transaction với thực đơn tuần; ngày bị gỡ khỏi thực đơn thì xóa dòng của ngày đó trước.

### `allergy_acknowledgements`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `acknowledged_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `ack_date` date **not null** (server đặt, hôm nay theo giờ Việt Nam); `allergen_codes` text[] **not null** (thành phần gây dị ứng trùng lúc xác nhận); `acknowledged_at` timestamptz **not null**
- Index: (`child_id`, `ack_date`)
- (Chỉ ghi — không sửa, không xóa.)

### `absence_follow_ups`
- Khóa chính: `id`
- Khóa ngoại: `attendance_id` → `attendances.id` **not null**; `recorded_by_teacher_id` → `teachers.id` **not null** (`ON DELETE RESTRICT` — D37)
- Trường: `outcome` text **not null**; `note` varchar(500) **cho phép rỗng**; `recorded_at` timestamptz **not null**
- Check: `outcome in ('Reached','Unreachable')`; `outcome <> 'Reached' or note is not null` (D51)
- Index: `attendance_id`
- (Chỉ ghi — không sửa, không xóa. Kết quả của trẻ là dòng có `recorded_at` lớn nhất.)

### `notifications`
- Khóa chính: `id`
- Khóa ngoại: `recipient_user_id` → `users.id` **not null** (tài khoản Phụ huynh, Y tế với thông báo sự cố, hoặc Admin với thông báo phản ánh mới — D39 mục 6; do tầng ứng dụng thực thi)
- Trường: `message` text **not null**; `created_at` timestamptz **not null default now()**
- Index: `recipient_user_id` (phục vụ lọc "thông báo của chính mình" — BR-NOTIFICATION-02)
- (**Không có cột `is_read`**, không có khóa ngoại tới nguồn kích hoạt — cố ý bỏ qua, xem D25.)

### `complaints`
- Khóa chính: `id`
- Khóa ngoại: `child_id` → `children.id` **not null**; `submitted_by_user_id` → `users.id` **not null**; `handled_by_user_id` → `users.id` **cho phép rỗng** (cả ba `ON DELETE RESTRICT` — D37)
- Trường: `content` text **not null**; `status` varchar(20) **not null**; `resolution` text **cho phép rỗng**; `created_at` timestamptz **not null**; `resolved_at` timestamptz **cho phép rỗng**
- Check: `status IN ('New','InProgress','Resolved')`; `resolution` khác rỗng khi `status = 'Resolved'` (D51)
- Ý đồ ràng buộc (do ứng dụng thực thi, không phải CHECK ở DB): `submitted_by_user_id` là tài khoản Phụ huynh có liên kết với `child_id`; `handled_by_user_id` là tài khoản Admin.
- Index: `child_id` (phụ huynh xem phản ánh của con); `status` (Admin lọc phản ánh mới)
- **Ghi chú (D39 mục 18):** `content` và `resolution` tối đa 2000 ký tự, kiểm ở validator. Không sửa nội dung, không xóa dòng.

### `security_events`
- Khóa chính: `id`
- Khóa ngoại: `actor_user_id` → `users.id` **cho phép rỗng**, `ON DELETE RESTRICT` (rỗng khi đăng nhập thất bại — chưa xác định được ai); `target_user_id` → `users.id` **cho phép rỗng**, `ON DELETE RESTRICT`
- Trường: `occurred_at` timestamptz **not null default now()** (giờ server, không nhận từ client — D44); `event_type` text **not null**; `target_reference` text **cho phép rỗng** (mã hóa đơn, id trẻ với `guardian_link_changed`, hoặc `login_identifier` đã nhập khi đăng nhập sai); `ip_address` text **cho phép rỗng**; `detail` text **cho phép rỗng**
- CHECK: `event_type in ('login_succeeded','login_failed','logout','role_changed','account_activation_changed','password_reset_by_admin','self_service_completed','invoice_marked_paid','guardian_link_changed')`
- Index: `occurred_at`; `target_user_id`
- **Chỉ ghi.** Không có endpoint `PUT`, `DELETE` hay endpoint đọc (D50). **Không** lưu mật khẩu, token hay secret (NFR-LOG-02).
- Đây **không** phải audit log tổng quát: danh sách 9 sự kiện là đóng, không ghi vết thao tác CRUD trên các bảng nghiệp vụ (D50).

---

## 5. Các quan hệ chính

| Quan hệ | Mô hình hóa bằng | Ghi chú |
|---|---|---|
| User ↔ Role | `users.role_id` → `roles.id` (nhiều-một) | Đã xác nhận; nguồn cho role check (D43). |
| Child ↔ Hồ sơ nhập học | `children` là bản ghi/hồ sơ chính của trẻ, đồng thời là hồ sơ nhập học | Không có bảng `enrollments` riêng (D39 mục 2). |
| Class ↔ GradeLevel | `classes.grade_level_id` → `grade_levels.id` (nhiều-một) | Lớp lấy khoảng tuổi của khối; dashboard gộp theo khối (D39 mục 3, 12). |
| Child ↔ Class | `children.class_id` → `classes.id` (nhiều-một, cho phép rỗng) | Đã xác nhận (D39 mục 3). Chỉ xếp vào lớp chưa lưu trữ. |
| Teacher ↔ Class | `classes.homeroom_teacher_id` → `teachers.id` (nhiều-một, cho phép rỗng) | Đã xác nhận; nguồn cho phạm vi giáo viên (D40 mục 2). |
| Teacher ↔ Class (giáo viên phụ) | `class_teachers` (nhiều-nhiều) | Nguồn thứ hai cho phạm vi giáo viên (D40 mục 2). |
| Child ↔ Attendance | `attendances.child_id` (một-nhiều) | Đã xác nhận; mỗi trẻ một dòng mỗi ngày. |
| Child ↔ Người đón | `registered_pickup_persons.child_id` (một trẻ – tối đa hai người) | UNIQUE (`child_id`, `priority`): một người đón chính, một người dự phòng (D24). |
| Người đón ↔ Phụ huynh xác nhận đồng ý | `registered_pickup_persons.consent_confirmed_by_user_id` → `users.id` (nhiều-một) | Bằng chứng ai đã xác nhận đồng ý cung cấp thông tin (D24). |
| Child ↔ Bản ghi sức khỏe | `quick_health_statuses.child_id`, `growth_measurements.child_id` (mỗi bảng một-nhiều) | Đã xác nhận. |
| Child ↔ Incident | `incidents.child_id` (một-nhiều) | Đã xác nhận. |
| Incident ↔ Ảnh | `incident_photos.incident_id` (một-nhiều, tùy chọn) | Đã xác nhận. |
| Lớp/Nhóm ↔ Ảnh hoạt động | `activity_photos.class_id` (một-nhiều) | Giả định mô hình hóa: "Nhóm" được coi đồng nghĩa với "Lớp", không có bảng `groups`. Yêu cầu không định nghĩa Nhóm và Lớp có phải hai khái niệm riêng hay không. |
| Child ↔ Hóa đơn học phí | `invoices.child_id` (một-nhiều) | Đã xác nhận. |
| Biểu phí ↔ Hóa đơn | `invoices.tuition_fee_id` (nhiều-một, cho phép rỗng) | |
| Hóa đơn ↔ Thanh toán | `payments.invoice_id` (một-nhiều) | Đã xác nhận. |
| Thanh toán ↔ Người ghi nhận | `payments.recorded_by_user_id` → `users.id` (nhiều-một, cho phép rỗng) | Kế toán ghi nhận thanh toán hoặc gán giao dịch; rỗng khi tự đối soát (D21). |
| Thanh toán ↔ Giao dịch ngân hàng | `payments.bank_transaction_id` → `bank_transactions.id` (một-một, cho phép rỗng) | Bằng chứng của khoản thu qua chuyển khoản được theo dõi (D21). |
| Giao dịch ngân hàng ↔ Hóa đơn | `bank_transactions.invoice_id` → `invoices.id` (nhiều-một, cho phép rỗng) | Có khi và chỉ khi giao dịch `Matched`. |
| Giao dịch ngân hàng ↔ Kế toán xử lý | `bank_transactions.resolved_by_user_id` → `users.id` (nhiều-một, cho phép rỗng) | Có khi Kế toán gán hoặc đánh dấu (D21 mục 3). |
| Thực đơn tuần | `weekly_menus` + `menu_entries` (một-nhiều) | Cấu trúc tối thiểu. |
| Trẻ ↔ Thành phần gây dị ứng, Ngày thực đơn ↔ Thành phần gây dị ứng | `child_allergens`, `menu_entry_allergens` (nhiều-nhiều) | Nguồn của cảnh báo dị ứng (D39 mục 19). |
| Xác nhận dị ứng ↔ Trẻ, Giáo viên | `allergy_acknowledgements.child_id`, `acknowledged_by_teacher_id` (nhiều-một) | Người xác nhận lấy từ phiên đăng nhập (D44 mục 2). |
| Liên hệ vắng không phép ↔ Điểm danh, Giáo viên | `absence_follow_ups.attendance_id`, `recorded_by_teacher_id` (nhiều-một) | Chỉ cho bản `AbsentUnexcused` (D39 mục 20). |
| Phụ huynh ↔ Trẻ | `child_guardians` (nhiều-nhiều) | Thuộc tính loại quan hệ cố ý không mô hình hóa (D24). Nguồn cho phạm vi phụ huynh (D39 mục 10). |
| Thông báo ↔ Người nhận | `notifications.recipient_user_id` → `users.id` (nhiều-một) | Người nhận là Phụ huynh, Y tế với thông báo sự cố, hoặc Admin với thông báo phản ánh mới (D39 mục 6); do tầng ứng dụng thực thi. |
| Phản ánh ↔ Trẻ | `complaints.child_id` → `children.id` (nhiều-một) | Phạm vi phụ huynh qua `child_guardians` (D39 mục 18). |
| Phản ánh ↔ Người gửi, người xử lý | `complaints.submitted_by_user_id`, `complaints.handled_by_user_id` → `users.id` (nhiều-một) | Người gửi là Phụ huynh, người xử lý là Admin; do tầng ứng dụng thực thi. |
| Sự kiện bảo mật ↔ User | `security_events.actor_user_id`, `security_events.target_user_id` → `users.id` (nhiều-một, cả hai cho phép rỗng) | D50. Cho phép rỗng vì đăng nhập thất bại chưa xác định được người thực hiện, và hóa đơn tự đối soát không có người thực hiện. |

---

## 6. Sơ đồ ERD

Xem `docs/database/erd.puml` (PlantUML — D32).

---

## 7. Kiểm tra tính nhất quán của thiết kế

1. **Mọi khái niệm nghiệp vụ cần lưu trữ đều có chỗ trong mô hình** — đúng: toàn bộ FR và Quy tắc Nghiệp vụ đều truy vết được về một bảng hoặc một truy vấn có phạm vi rõ ràng ở §2.
2. **Mọi quan hệ quan trọng mà Quy tắc Nghiệp vụ đòi hỏi đều được biểu diễn** — đúng: vai trò, lớp, người giám hộ, người ghi nhận là giáo viên, và quan hệ hóa đơn/thanh toán đều đã được mô hình hóa (§6).
3. **Không bảng nào tồn tại chỉ vì một tính năng tự nghĩ ra** — không có bảng Group, Permission, AuditLog tổng quát, RefreshToken hay ReportSnapshot; báo cáo và dashboard được tính toán chứ không lưu. Bộ đếm đăng nhập sai để **trên `users`**, không tách thành bảng riêng — đúng mức tối thiểu cần cho BR-AUTH-05.
4. **Không trường nào tồn tại ngoài phạm vi đã chốt** — đã xác nhận: trạng thái điểm danh/hóa đơn giới hạn đúng những giá trị đã chốt; các trường hồ sơ nhập học/người đón/sức khỏe giữ đúng D24/D39.
5. **Không Quy tắc Nghiệp vụ nào bị schema mâu thuẫn** — đã xác nhận: `child_guardians` hỗ trợ việc giới hạn "con mình"; CHECK của `invoices.status` chứa đúng hai giá trị của D40 mục 4.
6. **Quan hệ truy cập của phụ huynh đủ và không bị siết sai tầng** — đã xác nhận: giới hạn chỉ-con-mình (D39 mục 10) được thực thi bằng bộ lọc qua `child_guardians` ở backend; không cần CHECK/ràng buộc DB riêng cho ảnh hay hóa đơn.
7. **Phạm vi của giáo viên không bị mở rộng quá những gì đã xác nhận** — đã xác nhận: khóa ngoại người-ghi-nhận-là-giáo-viên chỉ tồn tại ở những module mà Quy tắc Nghiệp vụ nêu đích danh giáo viên là người ghi nhận duy nhất; phạm vi lớp lấy từ `classes.homeroom_teacher_id`.
8. **Quyền truy cập của Admin không được giả định vượt tài liệu** — đã xác nhận: không bảng nào cho Admin quyền truy cập mức dòng vượt quá việc quản lý `users`/`classes`; dữ liệu dashboard được tính toán (D40 mục 3).
9. **Schema giữ được mức đơn giản hợp lý** — 30 bảng, không dùng pattern nâng cao; bảng nào cũng phục vụ trực tiếp một nhóm yêu cầu, không có lớp trừu tượng khi chưa có nhu cầu thực tế (D35). Bảng thứ 21 (`security_events`) chỉ có 8 cột và một danh sách sự kiện đóng.
10. **Tương thích PostgreSQL** — mọi kiểu (`uuid`, `timestamptz`, `numeric`, `smallint`, `text`, `date`, `varchar`) và cấu trúc (CHECK, khóa duy nhất/khóa chính tổ hợp) đều là gốc của PostgreSQL.
11. **Toàn vẹn tham chiếu** — mọi khóa ngoại đều được nêu rõ có cho phép rỗng hay không. **Mọi** khóa ngoại bắt buộc khai báo `ON DELETE RESTRICT` tường minh (D37), và các khóa ngoại cho phép rỗng của thanh toán cũng vậy. Ngoại lệ duy nhất: `classes.homeroom_teacher_id` cho phép rỗng và dùng `SetNull`.
12. **Quyết định cho phép rỗng / không cho phép rỗng đều có căn cứ từ yêu cầu** — ví dụ `children.class_id` cho phép rỗng vì việc nhập học có thể diễn ra trước khi phân lớp (BR-CLASS-02); `pickups.confirmed_by_name` chỉ có giá trị khi cách đón là `PhoneConfirmed` (D39 mục 11).

---

## 8. Tóm tắt thiết kế

- **Số bảng:** 30 (`roles`, `users`, `teachers`, `children`, `child_guardians`, `grade_levels`, `classes`, `allergens`, `child_allergens`, `menu_entry_allergens`, `allergy_acknowledgements`, `absence_follow_ups`, `class_teachers`, `attendances`, `pickups`, `registered_pickup_persons`, `quick_health_statuses`, `growth_measurements`, `incidents`, `incident_photos`, `activity_photos`, `tuition_fees`, `invoices`, `payments`, `bank_transactions`, `weekly_menus`, `menu_entries`, `notifications`, `complaints`, `security_events`).
- **Thực thể chính:** User/Role, Teacher, Child, GradeLevel/Class, Allergen, AllergyAcknowledgement, AbsenceFollowUp, Attendance/Pickup, Sức khỏe (QuickHealthStatus, GrowthMeasurement), Incident, ActivityPhoto, Học phí (TuitionFee, Invoice, Payment, BankTransaction), WeeklyMenu, Notification, Complaint.
- **Quan hệ chính:** User↔Role, User↔Teacher (1:1), Class↔GradeLevel, Child↔Class, Teacher↔Class (chủ nhiệm), Child↔ChildGuardian↔User(Phụ huynh), Child↔Attendance↔Pickup, Child↔RegisteredPickupPerson, Child↔QuickHealthStatus/GrowthMeasurement/Incident, Incident↔IncidentPhoto, Class↔ActivityPhoto, Child↔Invoice↔Payment, Payment↔BankTransaction, BankTransaction↔Invoice, TuitionFee↔Invoice, WeeklyMenu↔MenuEntry, User(Phụ huynh, Y tế)↔Notification.
- **Ràng buộc được hỗ trợ rõ ràng:** mọi user bắt buộc có vai trò (không default); email duy nhất; quan hệ 1:1 User–Teacher; mỗi trẻ một bản điểm danh mỗi ngày; mỗi bản điểm danh một lần đón về; mỗi trẻ tối đa một người đón chính và một người dự phòng; liên kết phụ huynh–trẻ không trùng; tên lớp duy nhất (không phân biệt hoa thường); sĩ số lớp từ 1 trở lên và tối thiểu không lớn hơn tối đa; ảnh sự cố là tùy chọn; trạng thái hóa đơn giới hạn ở paid/unpaid; mã thanh toán duy nhất; mỗi giao dịch ngân hàng một dòng và gắn tối đa một thanh toán; mỗi thanh toán có người ghi nhận hoặc giao dịch ngân hàng; kiểm tra số tiền dương cho phí/hóa đơn/thanh toán/giao dịch; ít nhất một trong hai giá trị chiều cao/cân nặng mỗi lần đo; CHECK cho trạng thái điểm danh, `mood`, cách đón, thứ tự ưu tiên người đón, hình thức thanh toán, miền nhiệt độ/chiều cao/cân nặng và `event_type` (D51, D50); **mọi** FK bắt buộc dùng RESTRICT tường minh (D37).
- **Cơ chế xem file:** database chỉ lưu khóa đối tượng của ảnh; URL ký hạn 60 phút do backend cấp sau khi kiểm tra phạm vi (D53).

---

## 9. Bảo mật ở tầng database

> Database là **lớp phòng thủ cuối**, không phải nơi duy nhất enforce bảo mật. Phần này ghi
> rõ schema hỗ trợ tới đâu cho các yêu cầu bảo mật, và phần nào **bắt buộc** phải kiểm tra ở
> backend.

### 9.1 Phân tầng kiểm soát

| Quy tắc | Requirement / BR | Backend (mỗi request) | Database constraint |
|---|---|---|---|
| Chỉ vai trò đúng mới thao tác | NFR-SEC-10, BR-AUTH-02 | Role check từ `users.role_id` | — (không có bảng quyền) |
| Tài khoản bị khóa mất quyền ngay | NFR-SEC-08, BR-USER-03 | Đọc `is_active` mỗi request (D20) | `is_active` NOT NULL |
| Đăng xuất chấm dứt phiên thật sự | NFR-SEC-25, BR-AUTH-06 | So `tv` trong token với `token_version` trong DB, cùng lượt query với `is_active` (D48) | `token_version` NOT NULL DEFAULT 0 |
| Ghi vết sự kiện tài khoản, liên kết phụ huynh–trẻ và tiền | NFR-SEC-24, BR-AUTH-07 | Service gọi ghi sự kiện; lỗi ghi không chặn nghiệp vụ (D50) | Bảng `security_events`, CHECK `event_type`, FK RESTRICT |
| Không có vai trò mặc định | BR-USER-01 | Validator bắt buộc chọn vai trò | `role_id` NOT NULL, không default |
| Phụ huynh chỉ thấy con mình | NFR-SEC-11, BR-SCOPE-01 | Lọc qua `child_guardians` theo `sub` | PK tổ hợp `child_guardians` (chống trùng) |
| Giáo viên chỉ thao tác lớp mình | NFR-SEC-12, BR-SCOPE-02 | So `children.class_id` với lớp có `homeroom_teacher_id` hoặc dòng `class_teachers` của giáo viên | FK `class_id`, `homeroom_teacher_id`; PK `class_teachers` |
| Chỉ Y tế ghi lưu ý sức khỏe; Kế toán không đọc | NFR-SEC-13, BR-HEALTH-07, BR-SCOPE-03 | Endpoint riêng cho Y tế chỉ sửa `health_notes`; DTO hồ sơ trẻ của Kế toán không có trường này (D45) | — (cột nằm chung bảng `children`, database không phân quyền theo cột) |
| Người ghi nhận là người đăng nhập | NFR-SEC-15, BR-AUTH-04 | Lấy từ `sub`, không nhận từ client | FK `recorded_by_*` NOT NULL, RESTRICT |
| Một điểm danh/trẻ/ngày | NFR-SEC-16, BR-ATTENDANCE-04 | Kiểm tra trước khi ghi, trả lỗi rõ | UNIQUE (`child_id`, `attendance_date`) |
| Một lần đón/bản điểm danh | BR-PICKUP-06 | Kiểm tra trước khi ghi | UNIQUE `pickups.attendance_id` |
| Người đón thuộc đúng trẻ | NFR-SEC-17, BR-PICKUP-04 | **Bắt buộc** so `registered_pickup_persons.child_id` của người được chọn (người đón hoặc người xác nhận) với `attendances.child_id` trước khi chép họ tên | **Không có** — xem 9.5 |
| Một người đón chính, một người dự phòng | BR-PICKUP-03, BR-PICKUP-07 | Không cho xóa người chính; chặn người dự phòng khi chưa có người chính hoặc trùng CCCD, trả 409 | UNIQUE (`child_id`, `priority`), CHECK `priority in (1, 2)` |
| Lịch sử đón không đổi khi thay người đón | BR-PICKUP-07 | Chép họ tên vào `pickups` lúc đón | Không có khóa ngoại từ `pickups` tới `registered_pickup_persons` |
| Thông tin định danh người đón chỉ phụ huynh và giáo viên lớp đó xem | NFR-SEC-13, NFR-SEC-19, BR-PICKUP-09 | Role check + phạm vi theo `child_guardians` hoặc lớp giáo viên phụ trách; ảnh qua URL ký 60 phút | — (bucket private ở Storage) |
| Giá trị liệt kê (status, mood) | NFR-SEC-14, NFR-SEC-26, BR-ATTENDANCE-05, BR-HEALTH-05 | FluentValidation (nơi sinh thông báo lỗi tiếng Việt) | CHECK `attendances.status`, CHECK `quick_health_statuses.mood` (D51) |
| Miền giá trị số đo | NFR-SEC-26, BR-HEALTH-05 | Validator | CHECK nhiệt độ 30–45, chiều cao 0–200, cân nặng 0–100 (D51) |
| Số đo có ít nhất một giá trị | BR-HEALTH-05 | Validator | CHECK `height_cm is not null or weight_kg is not null` |
| Hóa đơn chỉ `unpaid`/`paid` | BR-TUITION-10 | Server đặt trạng thái | CHECK `status in ('unpaid','paid')` |
| Hóa đơn mới luôn `unpaid` | BR-TUITION-09 | Server đặt, DTO không có `status` | — (không có default ở DB) |
| Không thanh toán hai lần | NFR-SEC-16, BR-TUITION-10 | Cập nhật có điều kiện + transaction (D44 mục 4) | — (không có UNIQUE trên `payments.invoice_id`, xem 9.3) |
| Mỗi giao dịch ngân hàng xử lý một lần | NFR-SEC-16, BR-TUITION-15 | Kiểm `transaction_id` đã có, trả 200 không xử lý lại | UNIQUE `bank_transactions.transaction_id`; UNIQUE `payments.bank_transaction_id` |
| Chỉ ngân hàng tạo giao dịch | BR-TUITION-15, TB-4 | Chữ ký HMAC, tài khoản nhận đúng (D21 mục 2) | — (database không biết chữ ký) |
| Mỗi khoản thu có bằng chứng | BR-AUTH-04, BR-TUITION-15 | Đường 1, 3 lấy người ghi nhận từ `sub`; đường 2 nối giao dịch | CHECK `recorded_by_user_id is not null or bank_transaction_id is not null` |
| Gán giao dịch đúng số tiền, một lần | BR-TUITION-16 | UPDATE có điều kiện trên cả giao dịch và hóa đơn, trong một transaction | CHECK trạng thái và `invoice_id` của `bank_transactions` |
| Số tiền dương | NFR-SEC-14 | Validator | CHECK `amount > 0` (4 bảng) |
| Hóa đơn đã `paid` không sửa được | NFR-SEC-16, BR-TUITION-12 | Kiểm tra `status` trước khi sửa, trả 409 | — (không có trigger chặn UPDATE) |
| Chỉ Kế toán liên kết phụ huynh–trẻ | NFR-SEC-10, BR-STUDENT-03 | Role check; kiểm tra tài khoản là Phụ huynh đã kích hoạt và đang hoạt động; ghi `guardian_link_changed` | PK tổ hợp `child_guardians` (chống trùng) |
| Trẻ xếp đúng lớp theo tuổi | BR-CLASS-03 | Tính tuổi (số tháng tròn) từ `date_of_birth` và so khoảng tuổi nửa mở `min ≤ tuổi < max` của khối chứa lớp (D39 mục 3) | CHECK `grade_levels.min_age_months < max_age_months` (chỉ toàn vẹn khoảng) |
| Lớp không vượt sĩ số tối đa | BR-CLASS-06 | Khóa dòng lớp đích bằng `SELECT ... FOR UPDATE` trong transaction rồi mới đếm trẻ; hạ tối đa dưới số trẻ đang có → 409 | CHECK miền `min_capacity`, `max_capacity` (D51); số trẻ không có CHECK |
| Lớp không bị xóa | BR-CLASS-05 | Không có API xóa; lưu trữ chỉ khi lớp không còn trẻ | FK `activity_photos.class_id`, `class_teachers.class_id` RESTRICT (D37) |
| Xác nhận dị ứng và liên hệ vắng không phép là bằng chứng | BR-HEALTH-10, BR-ATTENDANCE-07 | Không có API sửa, xóa; người ghi lấy từ `sub` (D44 mục 2) | FK RESTRICT (D37); CHECK `absence_follow_ups.outcome` (D51) |
| Không mất lịch sử khi vô hiệu hóa | NFR-SEC-24 | Chỉ `is_active = false` | FK "người ghi nhận" RESTRICT (D37) |
| Một lệnh xóa không kéo sập lịch sử của trẻ | NFR-SEC-26 | Không có chức năng xóa (D40 mục 1) | **Mọi** FK bắt buộc RESTRICT tường minh (D37) |
| Ảnh trẻ không mở được bằng đường dẫn | NFR-SEC-19 | Bucket private; backend kiểm phạm vi rồi cấp URL ký 60 phút (D53) | — (file nằm ngoài database) |

### 9.2 Foreign key và toàn vẹn tham chiếu

- **Có**, cho toàn bộ quan hệ: mọi bảng con đều có FK NOT NULL tới bảng cha, nên không tạo được bản ghi mồ côi (ví dụ điểm danh cho trẻ không tồn tại).
- FK "người ghi nhận" và User → Role dùng `ON DELETE RESTRICT` (D37) — bảo vệ bằng chứng nghiệp vụ. Bằng chứng ai đã đón trẻ không phụ thuộc khóa ngoại: `pickups` lưu họ tên tại thời điểm đón (D24).
- **Mọi** khóa ngoại bắt buộc khai báo `Restrict` tường minh trong `*Configuration.cs`, không để rơi vào quy ước mặc định CASCADE của EF Core. Nếu để CASCADE, một lệnh xóa một dòng `children` sẽ kéo theo toàn bộ điểm danh, sức khỏe, sự cố và hóa đơn của trẻ đó. Việc hệ thống không có chức năng xóa (D40) là kiểm soát ở tầng ứng dụng, không thay được lớp này.
- **Ngoại lệ có chủ đích:** `classes.homeroom_teacher_id` cho phép rỗng và dùng `SetNull` — xóa hồ sơ giáo viên không được kéo xóa lớp.

### 9.3 NOT NULL và UNIQUE

- NOT NULL được dùng đúng chỗ: khóa ngoại bắt buộc, `role_id`, `status`, các dấu thời gian và mô tả nghiệp vụ.
- UNIQUE hiện có chặn trực tiếp các abuse case "gửi lặp": `attendances (child_id, attendance_date)`, `pickups.attendance_id`, `registered_pickup_persons (child_id, priority)`, `users.login_identifier`, `child_guardians` PK tổ hợp, `weekly_menus.week_start_date`, `menu_entries (weekly_menu_id, day_of_week)`.
- **`payments` không có UNIQUE trên `invoice_id`** — đúng với mô hình "một hóa đơn nhiều thanh toán" của schema ban đầu. Hệ quả: việc chống thanh toán lặp/đồng thời **chỉ** dựa vào backend (cập nhật có điều kiện trong transaction — D44 mục 4).
- `bank_transactions.transaction_id` và `payments.bank_transaction_id` có UNIQUE: webhook gửi lại hay gửi đồng thời không tạo hai dòng, và một giao dịch không làm bằng chứng cho hai thanh toán. `invoices.payment_code` có UNIQUE để một nội dung chuyển khoản chỉ trỏ tới một hóa đơn.

### 9.4 CHECK constraint

- Ràng buộc chung: `amount > 0` (`tuition_fees`, `invoices`, `payments`, `bank_transactions`); `invoices.status in ('unpaid','paid')`; định dạng `invoices.payment_code`; `growth_measurements` ít nhất một số đo; `classes.min_age_months <= max_age_months`; `grade_levels.min_age_months < max_age_months`; `classes.min_capacity`, `max_capacity` từ 1 trở lên và `min_capacity <= max_capacity` khi cả hai được đặt (D51); `absence_follow_ups.outcome in ('Reached','Unreachable')` và `Reached` phải có `note` (D51).
- Ràng buộc cho giá trị liệt kê và miền số đo (D51):
  - `attendances.status in ('Present','AbsentExcused','AbsentUnexcused')`
  - `quick_health_statuses.mood in ('Happy','Normal','Tired','Fussy')`
  - `quick_health_statuses.temperature_celsius is null or temperature_celsius between 30 and 45`
  - `growth_measurements.height_cm is null or (height_cm > 0 and height_cm <= 200)`
  - `growth_measurements.weight_kg is null or (weight_kg > 0 and weight_kg <= 100)`
- `security_events.event_type` nằm trong danh sách 9 giá trị đóng (D50).
- `pickups.pickup_method in ('Primary','Backup','PhoneConfirmed')`; `confirmed_by_name` khác rỗng khi và chỉ khi `pickup_method = 'PhoneConfirmed'`.
- `registered_pickup_persons.priority in (1, 2)`.
- `payments.payment_method in ('Cash','BankTransfer')`; `payments.recorded_by_user_id is not null or bank_transaction_id is not null`; `payments.bank_transaction_id is null or payment_method = 'BankTransfer'`.
- `bank_transactions.status in ('Matched','Unmatched','Dismissed')`; `unmatched_reason` trong 4 giá trị; `Unmatched` phải có lý do; `Matched` khi và chỉ khi có `invoice_id`; `Dismissed` phải có ghi chú và người xử lý.
- Các CHECK này **không thay thế** FluentValidation: validator vẫn là nơi kiểm tra chính và là nơi duy nhất sinh được thông báo lỗi tiếng Việt theo `ApiResponse<T>` (D38). CHECK chặn đường ghi dữ liệu không đi qua validator (seed, script sửa dữ liệu, migration).
- Danh sách giá trị hợp lệ vẫn định nghĩa một chỗ trong code (`HealthMoods`, `AttendanceStatuses`, `PickupMethods`, `PaymentMethods`, `BankTransactionStatuses`, `UnmatchedReasons` — NFR-MAINT-02). Thêm một giá trị mới phải kèm migration.
- Miền giá trị số đo là **giới hạn an toàn** chống dữ liệu rác, không phải ngưỡng y tế.

### 9.5 Trường mà schema không tự chặn được, backend phải kiểm

| Trường | Vì sao schema không tự chặn được | Kiểm soát ở backend | Nguồn |
|---|---|---|---|
| `recorded_by_teacher_id`, `uploaded_by_teacher_id`, `recorded_by_user_id` | FK chỉ kiểm tra "là một giáo viên/user tồn tại", không kiểm tra "là người đang đăng nhập" | Lấy từ `sub` | D44, BR-AUTH-04 |
| `pickups.picker_full_name`, `pickups.confirmed_by_name` | Text tự do, không trỏ tới người đón nào | Với `Primary`/`Backup`/người xác nhận: nạp người đón theo id client gửi, so `child_id` với `attendances.child_id`, rồi chép họ tên; không nhận họ tên từ client (D44 mục 2) | BR-PICKUP-04 |
| `registered_pickup_persons.phone_number`, `citizen_id_number` | Kiểu chuỗi nhận mọi ký tự | Validator: đúng 10 chữ số bắt đầu bằng `0`; đúng 12 chữ số; người dự phòng không trùng CCCD người chính | BR-PICKUP-08 |
| `registered_pickup_persons.face_photo_reference` | Text tự do | Backend tự sinh khóa, kiểm tra ảnh trước khi đẩy lên Storage, xóa file cũ khi thay | D24, D53 |
| `registered_pickup_persons.consent_confirmed_at`, `consent_confirmed_by_user_id` | FK chỉ kiểm tra user tồn tại; thời điểm nhận mọi giá trị | Chỉ lưu khi request có `consentConfirmed = true`; đặt từ giờ server và `sub`, không nhận từ client | BR-PICKUP-10, D44 |
| `activity_photos.class_id` | FK chỉ kiểm tra lớp tồn tại | So với lớp giáo viên phụ trách (chủ nhiệm hoặc giáo viên phụ) | BR-MEDIA-03 |
| `invoices.status` | CHECK cho phép cả `paid` khi INSERT | DTO tạo hóa đơn không có `status`; server đặt `unpaid` | BR-TUITION-09 |
| `payments.amount`, `paid_at` | CHECK chỉ yêu cầu dương | Lấy từ `invoices.amount` và giờ server | BR-TUITION-11 |
| `notifications.recipient_user_id` | FK tới mọi user | Backend sinh theo sự kiện; client không chọn người nhận. Riêng Kế toán phát thông báo nghỉ học chỉ gửi phần nội dung, backend ghép tiền tố và chọn mọi Phụ huynh đang hoạt động. Người nhận chỉ là Phụ huynh liên quan, Y tế hoặc Admin đang hoạt động | BR-NOTIFICATION-01, BR-NOTIFICATION-02, BR-NOTIFICATION-03 |
| `complaints.status`, `submitted_by_user_id`, `handled_by_user_id` | CHECK cho phép mọi trạng thái khi INSERT; FK tới mọi user | DTO gửi phản ánh không có trạng thái hay người gửi; server đặt `New`, người gửi và người xử lý lấy từ `sub` | BR-COMPLAINT-01, BR-COMPLAINT-02 |
| `child_guardians.guardian_user_id` | FK tới mọi user, không chỉ Phụ huynh | Kế toán ghi; backend kiểm tra tài khoản có vai trò Phụ huynh và `is_active = true` | BR-STUDENT-03 |
| `payments.recorded_by_user_id`, `paid_at`, `amount` | FK tới mọi user; thời điểm và số tiền nhận mọi giá trị hợp kiểu | Lấy từ `sub`, giờ server và `invoices.amount`; không nhận từ client | D21, D44 |
| `attendances.attendance_date`, `check_in_time` | Kiểu ngày/giờ nhận mọi giá trị | Server đặt ngày hôm nay theo giờ Việt Nam và giờ server; không nhận từ client | D23, BR-ATTENDANCE-06 |
| `incident_photos.file_reference`, `activity_photos.file_reference` | Text tự do | Backend tự sinh khóa, không dùng tên file client (D44 mục 2). Bucket private nên biết khóa cũng không mở được file (D53) | D22, D44, D53 |
| `security_events.occurred_at`, `actor_user_id` | Kiểu dữ liệu nhận mọi giá trị | Backend đặt theo giờ server và `sub`; không có API cho client ghi bảng này | D50 |
| `children.health_notes` | Cột chung bảng với các trường Kế toán ghi | Chỉ endpoint của Y tế ghi cột này; DTO của Kế toán không đọc, không ghi | BR-HEALTH-07, D45 |
| `users.token_version` | Chỉ là một số nguyên | Chỉ `AuthService` và service quản lý user được cập nhật; không nằm trong DTO nhận vào lẫn DTO trả ra | D48, D45 |

### 9.6 Dữ liệu nhạy cảm

- `users.credential_reference`: chỉ hash (D6, D20); không bao giờ vào DTO trả ra (D45). Không lưu mật khẩu thô ở bất kỳ bảng nào.
- `children.date_of_birth`, dữ liệu sức khỏe (`children.health_notes`, `quick_health_statuses`, `growth_measurements`, `incidents`), ảnh: nhạy cảm; schema lưu ở mức tối thiểu đã chốt (D24, D39). Việc **expose** được kiểm soát ở backend theo D45 (DTO tối thiểu, Admin chỉ nhận tổng hợp, Y tế không nhận phân lớp, Kế toán không nhận `health_notes`).
- `registered_pickup_persons`: số điện thoại, số CCCD và ảnh khuôn mặt của người ngoài nhà trường — nhạy cảm. Chỉ phụ huynh của trẻ và giáo viên lớp đó xem được; không ghi vào log; ảnh nằm ở bucket private và bị xóa khi thay (D24). Giới hạn hai người mỗi trẻ để thu hẹp lượng dữ liệu phải lưu.
- `file_reference` lưu khóa, không URL (D22). Rủi ro còn lại: URL đã cấp còn dùng được trong 60 phút kể cả khi phạm vi vừa đổi.
- `users.token_version`: không nhạy cảm như mật khẩu nhưng **không** đưa vào DTO trả ra — nó là trạng thái nội bộ của cơ chế xác thực (D45).
- `security_events.target_reference` có thể chứa `login_identifier` mà người dùng đã nhập khi đăng nhập sai. Đây là email — dữ liệu đã có trong `users` — không phải mật khẩu. Bảng **không** lưu mật khẩu đã nhập, token hay secret (NFR-LOG-02).
- `notifications.message` có thể nhắc tới sự cố/sức khỏe của trẻ; chỉ gửi cho phụ huynh liên quan hoặc Y tế (với sự cố), và chỉ người nhận xem được (BR-NOTIFICATION-02). Thông báo phản ánh mới gửi Admin chỉ ghi họ tên phụ huynh và trẻ, không chép nội dung phản ánh.
- `complaints.content` có thể nêu tên giáo viên và chi tiết nhạy cảm về trẻ; chỉ phụ huynh của trẻ và Admin xem được, giáo viên, Kế toán, Y tế → 403 (BR-COMPLAINT-03).

### 9.7 Secret

- **Không có.** Không bảng hay cột nào lưu connection string, `Jwt:Key`, Supabase service key hay API key. Secret nằm ngoài database, nạp từ user-secrets/biến môi trường (D20, D22, D46).
- Không có bảng token/refresh token (D20, D48), nên không có token nào lưu trong DB để bị lộ. `users.token_version` chỉ là một số đếm, không phải bí mật: biết giá trị của nó cũng không ký được token.
- Hệ thống **không** có refresh token — xem `DECISIONS.md`, mục "Những gì hệ thống cố ý không có".

### 9.8 Quan hệ phục vụ việc phân quyền ở backend

| Kiểm tra backend cần | Đường dữ liệu | Đủ? |
|---|---|---|
| Vai trò, trạng thái tài khoản | `users.role_id`, `users.is_active` | Đủ |
| "Con mình" của phụ huynh | `child_guardians (guardian_user_id → child_id)` | Đủ; Kế toán ghi (D39 mục 16) |
| Ảnh của lớp con mình | `child_guardians → children.class_id → activity_photos.class_id` | Đủ |
| Hóa đơn/thanh toán của con mình | `child_guardians → invoices.child_id → payments.invoice_id` | Đủ |
| "Lớp mình" của giáo viên | `users.id → teachers.user_id → classes.homeroom_teacher_id hoặc class_teachers.teacher_id → children.class_id` | Đủ |
| Đón về: bản điểm danh, người đón của trẻ | `pickups.attendance_id → attendances.child_id`; `registered_pickup_persons.child_id` của người được chọn | Đủ để so khớp trước khi chép họ tên |
| Thông tin người đón của trẻ lớp mình | `classes.homeroom_teacher_id hoặc class_teachers → children.class_id → registered_pickup_persons.child_id` | Đủ |
| Ảnh sự cố thuộc trẻ nào | `incident_photos.incident_id → incidents.child_id → children.class_id` | Đủ |
| Thông báo của chính mình | `notifications.recipient_user_id` | Đủ |
| Phản ánh của con mình | `child_guardians (guardian_user_id → child_id) → complaints.child_id` | Đủ |
| Lưu ý sức khỏe của trẻ lớp mình | `users.id → teachers.user_id → classes.homeroom_teacher_id hoặc class_teachers.teacher_id → children.class_id`, đọc `children.health_notes` | Đủ |
| Người ghi nhận | Các cột `recorded_by_*`, `uploaded_by_*` | Đủ |

| Ai đã làm gì với tài khoản, liên kết phụ huynh–trẻ và tiền | `security_events.actor_user_id`, `target_user_id`, `target_reference`, `event_type` | Đủ cho 9 sự kiện của D50; **không** phủ thao tác CRUD trên bảng nghiệp vụ |

**Kết luận:** quan hệ hiện có **đủ** để enforce toàn bộ quy tắc phân quyền và phạm vi của hệ thống.

Schema giữ mức tối thiểu cần cho bảo mật: không có bảng Permission, không có bảng lưu token, không có audit log tổng quát. Cột `users.token_version` và bảng `security_events` là những bổ sung duy nhất phục vụ bảo mật, mỗi thứ đều ứng với một quy tắc nghiệp vụ (BR-AUTH-06, BR-AUTH-07).

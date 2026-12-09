# Cấu trúc Trello Board — Hệ thống Quản lý Nhà trẻ

Bản dùng để dựng board thật. Mọi mã FR/AC đều đối chiếu với
`docs/requirements/functional-requirements.md` và `docs/requirements/acceptance-criteria.md`;
mã `Dxx` đối chiếu với `DECISIONS.md`.

---

## 1. Cột (List)

| Cột | Dùng khi nào |
| :---- | :---- |
| **Backlog** | Thẻ đã tạo, chưa ai bắt đầu |
| **Chờ quyết định** | Thẻ bị chặn bởi một câu hỏi chưa chốt |
| **Đang làm** | Mỗi người **tối đa 2 thẻ** cùng lúc, để tránh làm dở dang nhiều việc |
| **Chờ Review (PR)** | Đã mở Pull Request vào `develop`, chờ lead backend hoặc lead frontend review |
| **Done** | PR đã merge vào `develop` |

---

## 2. Nhãn (Label) và thành viên

**Theo người:** `Đức` 🔵 · `Giang` 🟢 · `Tiền` 🟡 · `Trang` 🔴 · `Tiên` 🟣 · `vinh - lead` ⚫

**Theo tầng** (nhãn thứ hai, để lọc nhanh): `BE` · `FE` · `test` · `docs`

Một thẻ luôn có **đúng 2 nhãn**: một người + một tầng. Lọc theo `BE` là thấy toàn bộ việc
backend bất kể của ai — lead backend lọc `BE`, lead frontend lọc `FE` để theo dõi tầng của mình.
Mỗi thẻ còn được gán đúng một thành viên là người phụ trách, trùng với nhãn người.

---

## 3. Mẫu thẻ

### 3.1 Tiêu đề

| Tiền tố | Loại thẻ | Ví dụ |
| :---- | :---- | :---- |
| `[FR-XXX-YY]` | Backend của một yêu cầu chức năng | `[FR-ATT-01] Điểm danh vào lớp` |
| `[FE][FR-XXX-YY]` | Giao diện của một yêu cầu chức năng | `[FE][FR-ATT-01] Giao diện điểm danh vào lớp` |
| `[FE]` | Giao diện dùng chung (layout, component) | `[FE] Bộ component dùng chung: bảng, form, phân trang, hộp thoại xác nhận` |
| `[KT]` | Việc kỹ thuật không gắn một FR (migration, hạ tầng) | `[KT] Migration người đón` |
| `[Test]` | Kiểm thử | `[Test] Dựng Postman Collection dùng chung` |
| `[Done]` | Việc đã xong trước khi dựng board | `[Done] CORS + rate limit login` |

### 3.2 Mô tả

```
**Người phụ trách:** <tên> · **Tầng:** <BE | FE | test | docs>
**Hạn:** 23:59 ngày <dd/mm/yyyy>

**Tiêu chí nghiệm thu:** AC-XXX-YY, ... — chép Cho trước / Khi / Thì từ `acceptance-criteria.md`

**Ghi chú:**
<nội dung cột Ghi chú / Phụ thuộc ở mục 4>
```

Dòng "Tiêu chí nghiệm thu" chỉ có ở thẻ mà mục 4 ghi mã AC. Thẻ `[Done]` không có dòng hạn.

### 3.3 Checklist "Definition of Done"

Mỗi thẻ backend, frontend và `[KT]` có đúng một checklist tên **Definition of Done**. Thẻ
`[Test]` và `[Done]` không có checklist.

**Thẻ backend (11 mục):**

- [ ] DTO request/response (record, không dùng Entity làm DTO)
- [ ] Validator FluentValidation, message tiếng Việt
- [ ] Repository + Service (chỉ Repository gọi DbContext)
- [ ] Controller gắn [Authorize(Roles = ...)] bằng hằng số
- [ ] Đăng ký DI đủ Repository + Service + Validator
- [ ] Kiểm tra phạm vi dữ liệu nếu đụng một trẻ/lớp cụ thể (404 khi ngoài phạm vi)
- [ ] Đụng tài khoản / vai trò / liên kết phụ huynh–trẻ / tiền: ghi security_events (D50)
- [ ] Postman: 1 case đúng + 1 case validate lỗi + 1 case sai vai trò
- [ ] Response đúng ApiResponse<T>, status code đúng api-conventions §4
- [ ] dotnet build sạch 0 warning
- [ ] Mở PR vào develop, ghi số PR vào bình luận của thẻ

**Thẻ frontend (8 mục):**

- [ ] Gọi API qua apiClient dùng chung
- [ ] Đọc lỗi bằng toApiError(), hiện message tiếng Việt từ backend
- [ ] React Hook Form cho mọi form (D12), TanStack Query cho đọc/ghi (D13)
- [ ] Đủ 3 trạng thái: đang tải / lỗi / rỗng (AC-NFR-04)
- [ ] Ảnh: xin URL qua API, xử lý URL hết hạn (D53)
- [ ] Responsive desktop + điện thoại (AC-NFR-03)
- [ ] npm run build sạch
- [ ] Mở PR vào develop, ghi số PR vào bình luận của thẻ

**Thẻ `[KT]` (5 mục):**

- [ ] Làm đúng phạm vi ghi ở trên, không thêm package mới (D35)
- [ ] Migration trên DB dùng chung: Lead duyệt trước khi chạy (nếu thẻ có migration)
- [ ] Không commit secret (service key, connection string, Jwt:Key)
- [ ] dotnet build sạch 0 warning
- [ ] Mở PR vào develop, ghi số PR vào bình luận của thẻ

Ba thẻ dashboard của Tiên (`[FR-DASH-01/02]`, `[FR-DASH-03]`, `[FR-DASH-04]`)
làm cả backend lẫn giao diện nên có **17 mục**: 10 mục backend đầu tiên, rồi 6 mục frontend
(bỏ mục ảnh vì dashboard không có ảnh), cuối cùng là mục mở PR.

Riêng `[KT] Đặt bucket Storage sang private` là cấu hình trên Supabase, không có code nên không có
PR; hai mục cuối của thẻ này là "Bucket ở chế độ private: mở thẳng đường dẫn file không xem được
ảnh (D53)" và "Gửi service key riêng cho người làm IFileStorageService, ghi vào bình luận của
thẻ ngày đã gửi".

Mục nào không áp dụng cho thẻ (ví dụ thẻ không đụng dữ liệu một trẻ cụ thể) thì vẫn tick, và ghi
"không áp dụng" trong mô tả PR. Về rate limit: chỉ endpoint đăng nhập gắn `LoginPolicy`, các
endpoint khác không cần (D54).

---

## 4. Thẻ theo người

### ⚫ Lead — Xác thực, bảo mật nền, migration, kiểm thử phần Admin (**19 thẻ**)

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| [Done] FR-AUTH-01/02 Đăng nhập JWT + phân quyền theo vai trò | AC-AUTH-01, AC-AUTH-02 | Đã xong |
| [Done] CORS + rate limit login | AC-AUTH-04, AC-SEC-07 | Đã xong |
| [Done] Ghi D48–D56 vào `DECISIONS.md` và cập nhật 8 tài liệu | — | Đã xong |
| **[KT] Migration bảo mật gộp** | — | **Chặn 2 thẻ `[FR-AUTH-03]` và `[KT] Ghi security_events` bên dưới — làm trước.** Một migration duy nhất gồm: cột `users.token_version`, bảng `security_events`, các CHECK của D51 trên **cột đang có** (`attendances.status`, `mood`, nhiệt độ, chiều cao, cân nặng, `invoices.status`, `amount`, khoảng tuổi của lớp, `event_type`), và đổi `OnDelete` sang `Restrict` cho mọi FK bắt buộc đang có (D37). CHECK và FK của cột mới (`pickups`, `registered_pickup_persons`, `payments`) nằm trong migration của thẻ thêm cột đó, không làm ở đây. Lead duyệt trước khi chạy trên DB dùng chung |
| **[KT] Đặt bucket Storage sang private** | — | **Làm trước `IFileStorageService` của Đức.** Bucket private + cấp service key cho backend (D53). Không có service key nào ra tới frontend |
| [FR-AUTH-03] API đăng xuất + thu hồi token | AC-AUTH-08 | `POST /api/auth/logout` tăng `token_version`; `ActiveUserMiddleware` so `tv` trong token với DB — thêm 1 cột vào câu query đã có, không thêm truy vấn mới (D48) |
| [KT] Ghi `security_events` — service + 3 sự kiện Auth | AC-SEC-15 | Service dùng chung; Lead ghi `login_succeeded`, `login_failed`, `logout`. Lỗi khi ghi thì log Serilog và đi tiếp, **không** chặn nghiệp vụ (D50) |
| [KT] Middleware header bảo mật | AC-SEC-13, AC-SEC-14 | Hai header `X-Content-Type-Options: nosniff` và `X-Frame-Options: DENY` (D55); giữ `UseHttpsRedirection` (D56). **Không chờ migration** |
| **[KT] API Y tế xem ảnh sự cố** | AC-HEALTH-18 | **Đã merge PR #60.** Bổ sung cho FR-HEALTH-04 (D39 mục 9). (1) Mở `GET /api/incidents/{id}` cho Y tế, cùng route với Giáo viên (`Roles.Teacher + "," + Roles.Medical` như `NotificationsController`): Y tế mở được sự cố của mọi trẻ trong trường, chỉ sự cố không tồn tại mới **404**; Giáo viên giữ phạm vi lớp chủ nhiệm; Admin, Kế toán, Phụ huynh → **403**. Response giữ nguyên `IncidentResponse`, ảnh ký URL hạn 60 phút như phía Giáo viên (D53). (2) Mỗi phần tử `Incident` của `GET /api/school-children/{childId}/health-history` thêm `photoCount`, đếm `incident_photos`; lịch sử **không** ký URL. Không migration, không sinh thông báo, không thêm lớp hay người ghi nhận vào response (D45). **Chặn phần ảnh của `[FE][FR-HEALTH-04]` (Tiền)** |
| **[FR-CLASS-02] API phân công giáo viên phụ + migration `class_teachers`** | AC-CLASS-05 | **Chặn `[KT] Mở phạm vi giáo viên cho giáo viên phụ` và `[FE][FR-CLASS-02]` của Tiên.** Migration: bảng `class_teachers` (`class_id`, `teacher_id`), khóa chính gồm hai cột, FK `Restrict`, index `teacher_id`; bật RLS ngay sau khi chạy. `PUT /api/classes/{id}/assistant-teachers`, chỉ Admin, gửi `{ teacherUserIds: [...] }` là **toàn bộ** danh sách (rỗng = gỡ hết, không có `DELETE`); id trùng → **400**, lớp không tồn tại → **404**, tài khoản không phải giáo viên đang hoạt động có hồ sơ hoặc đang là GVCN của lớp → **409**. `PUT .../homeroom-teacher` gán GVCN cho người đang là giáo viên phụ của lớp → **409**. `GET /api/classes` thêm `assistantTeachers: [{ userId, fullName }]` (D39 mục 3, D45). Không ghi `security_events` |
| [KT] Mở phạm vi giáo viên cho giáo viên phụ | AC-CLASS-06 | Chờ `[FR-CLASS-02]`. "Lớp mình" thành lớp mình là GVCN **hoặc** giáo viên phụ (D40 mục 2), ở mọi truy vấn phạm vi của `AttendanceRepository`, `PickupRepository`, `HealthRepository`, `IncidentRepository`, `MediaRepository` (`FindHomeroomClassAsync` của FR-MEDIA-01). Gom điều kiện vào một biểu thức dùng chung ở Infrastructure thay vì sửa từng chỗ. Route giữ nguyên tên (`homeroom-children`, ...), không thêm message lỗi, ngoài phạm vi vẫn **404**. Bản ghi lưu người ghi nhận là giáo viên đã tạo: 5 chỗ ở Service đang lấy người ghi nhận từ GVCN của lớp (`child.Class!.HomeroomTeacherId!.Value` trong `AttendanceService`, `HealthService`, `IncidentService`, `PickupService`; `homeroomClass.HomeroomTeacherId!.Value` trong `MediaService`) phải đổi sang hồ sơ `teachers` của `sub`; nếu không, bản ghi của giáo viên phụ mang tên GVCN (sai AC-CLASS-06 (a)) và lớp có giáo viên phụ mà chưa có GVCN trả 500 |
| **[FR-COMPLAINT-01, FR-COMPLAINT-02] API phản ánh + migration `complaints`** | AC-COMPLAINT-01, AC-COMPLAINT-02, AC-COMPLAINT-03, AC-COMPLAINT-04 | **Chặn `[FE][FR-COMPLAINT-01]` của Trang và `[FE][FR-COMPLAINT-02]` của Tiên.** Migration: bảng `complaints` (`child_id`, `submitted_by_user_id`, `handled_by_user_id`, `content`, `status`, `resolution`, `created_at`, `resolved_at`), CHECK `status` và kết quả khi `Resolved` (D51), FK `Restrict`, index `child_id`, `status`; bật RLS ngay sau khi chạy; hằng số `ComplaintStatuses`. Phụ huynh: `POST`/`GET /api/children/{childId}/complaints`, lọc `child_guardians` theo `sub`, ngoài phạm vi → **404**. Admin: `GET /api/complaints?status=&page=&pageSize=` (khuôn phân trang §2.1), `PUT /api/complaints/{id}/handling` gửi `{ status, resolution }`; `Resolved` thiếu kết quả → **400**, đã `Resolved` → **409**. Thông báo qua `INotificationService`: phản ánh mới → mọi Admin đang hoạt động, xử lý xong → phụ huynh đã gửi; `GET /api/notifications` mở thêm cho Admin (FR-NOTI-04, AC-NOTI-05). Giáo viên, Kế toán, Y tế gọi → **403** (D39 mục 18) |
| [Test] Kịch bản người dùng — Admin | AC-USER-01 … AC-USER-08, AC-CLASS-01 … AC-CLASS-04, AC-DASH-01 … AC-DASH-06 | Chờ Tiên (giao diện Admin, dashboard) và Giang (FR-USER, FR-CLASS). Lead chạy thay Tiên vì Tiên làm giao diện Admin, tự kiểm thử thì không khách quan. Gồm: tạo, vô hiệu hóa, đặt lại mật khẩu tài khoản; đổi vai trò; Admin tự vô hiệu hóa hay tự đổi vai trò → **409**; xếp trẻ sai nhóm tuổi bị từ chối; dashboard chỉ có số liệu tổng hợp |
| [Test] Postman khối lớp | AC-CLASS-07 … AC-CLASS-11 | Chờ `[FR-CLASS-03]`, `[FR-CLASS-04]` của Đức. Hạn 03/12. Thêm request `GET /api/grade-levels`, `POST /api/classes`, `PUT /api/classes/{id}`, `POST /api/classes/{id}/archive` và các ca 409 mới của `PUT /api/class-placements/{childId}`. Hai kiểm tra đang cố định đúng tên 3 lớp phải sửa thành kiểm theo khối. Lớp tạo để test đặt tên bắt đầu bằng `[TEST]`, xong thì lưu trữ |
| [Test] Kịch bản Admin: khối, lớp, sĩ số | AC-CLASS-07 … AC-CLASS-12, AC-DASH-02, AC-DASH-03 | Chờ `[FE][FR-CLASS-03]`, `[FE][FR-CLASS-04]` và `[FR-DASH-02/03] Thống kê theo khối` của Tiên. Hạn 04/12. Gồm: tạo lớp trùng tên, lưu trữ lớp còn trẻ, lưu trữ lớp có ảnh (ảnh còn, giáo viên mất lớp), xếp vào lớp đã đủ sĩ số, hạ sĩ số tối đa, cảnh báo sĩ số tối thiểu, dashboard tách theo khối. Ghi rõ trong kịch bản: trẻ chuyển lớp thì phụ huynh không còn thấy ảnh lớp cũ (D39 mục 10) |
| **[KT] Migration thành phần gây dị ứng và theo dõi vắng không phép** | — | **Hạn 20/11. Chặn mọi thẻ dị ứng, vắng không phép và hàng loạt của đợt này.** Bảng `allergens` (`id` smallint, `code`, `name`, `sort_order`, 10 thành phần gây dị ứng của D39 mục 19), `child_allergens`, `menu_entry_allergens` (khóa chính tổ hợp, FK `Restrict`), `allergy_acknowledgements`, `absence_follow_ups` (CHECK `outcome` của D51), cột `menu_entries.updated_at`; bật RLS ngay khi tạo bảng; hằng số `Allergens`, `AbsenceFollowUpOutcomes`. Chỉ thêm bảng và cột. Nhánh `feature/alerts` |
| [FR-ATT-04] Theo dõi vắng không phép | AC-ATT-12, AC-ATT-13, AC-ATT-14, AC-ATT-15 | Chờ migration. Hạn 23/11. Đức review vì thuộc module điểm danh. Điểm danh `AbsentUnexcused` gửi thông báo cho phụ huynh sau khi lưu. `GET /api/absence-follow-ups/today` (Giáo viên, lớp mình qua `TeacherScope`, kèm người đón chính và dự phòng, không CCCD, ảnh); `POST /api/attendances/{id}/follow-ups` gửi `{ outcome, note }`, khác `AbsentUnexcused` hoặc không phải hôm nay → **409**; `Unreachable` báo mọi Admin đang hoạt động sau khi commit. `GET /api/absence-escalations/today` (Admin): `Unreachable` sau cùng, từ 10:00 thêm trẻ chưa liên hệ; chỉ họ tên trẻ, lớp, các lần liên hệ (D39 mục 20, D40 mục 3) |
| [KT] Điểm danh và sức khỏe nhanh hàng loạt | AC-ATT-11, AC-HEALTH-19 | Chờ migration. Hạn 25/11. Đức review. `POST /api/attendances/batch` và `POST /api/quick-health-statuses/batch` theo `api-conventions.md` §2.3: tối đa 50 dòng, kiểm phạm vi mọi dòng trước khi ghi, một transaction. Điểm danh bỏ qua trẻ đã có bản ghi hôm nay, trả kết quả từng trẻ; sức khỏe nhanh một dòng sai → **400** cả lô. Mỗi bản ghi một thông báo như route từng bản ghi (D39 mục 21) |
| [Test] Kịch bản Admin: vắng không phép, xếp lớp hàng loạt | AC-ATT-13, AC-ATT-14, AC-CLASS-13 | Chờ giao diện Admin của Tiên. Hạn 04/12. Gồm: thông báo không liên lạc được, danh sách cần xử lý trước và sau 10:00 chỉ có họ tên, lớp và lần liên hệ, xếp nhiều trẻ vượt sĩ số → **409** không trẻ nào được xếp |

### 🔵 Đức — Backend Giáo viên + Y tế, webhook thanh toán, quản lý lớp theo khối, dị ứng (**32 thẻ**)

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| [Done] Migration thêm `mood` + `temperature_celsius` | — | Đã áp lên Supabase. Hằng số `HealthMoods` (4 giá trị) đã có trong `NhaTre.Domain.Constants` — dùng lại, đừng gõ chuỗi tay |
| **[KT] Dựng `IFileStorageService` + hiện thực Supabase Storage** | AC-SEC-12 | **Làm TRƯỚC FR-INCIDENT-02, FR-MEDIA-01 và FR-PICKUP-03.** Bucket đã đặt private (thẻ của Lead), nên service phải có thêm `GetSignedUrlAsync` cấp URL ký hạn **60 phút**, và `DeleteAsync` để xóa ảnh khuôn mặt cũ khi phụ huynh thay (D24); không trả đường dẫn file thô ra ngoài (D53) |
| [FR-ATT-01] Điểm danh vào lớp | AC-ATT-01, AC-ATT-02, AC-ATT-10 | Trạng thái `Present`/`AbsentExcused`/`AbsentUnexcused` (D23) — validator chặn, DB cũng có CHECK (D51). Unique (`child_id`,`attendance_date`) → điểm danh trùng trả **409**. DTO **không** có ngày hay giờ: `attendance_date` = hôm nay theo `Asia/Ho_Chi_Minh`, `check_in_time` = giờ server (D23) |
| [FR-ATT-02] API phụ huynh xem lịch sử điểm danh | AC-ATT-03, AC-ATT-04 | Lọc theo `child_guardians`; xem trẻ khác → trả **404** |
| [FR-ATT-03] API giáo viên xem lịch sử điểm danh lớp mình | AC-ATT-08, AC-ATT-09 | Phạm vi lấy từ `classes.homeroom_teacher_id`, **không** từ `classId` client gửi; lớp khác → **404** |
| **[KT] Migration người đón** | — | **Làm trước 3 thẻ FR-PICKUP.** `registered_pickup_persons` thêm `priority`, `relationship`, `phone_number`, `citizen_id_number`, `face_photo_reference`, `consent_confirmed_at`, `consent_confirmed_by_user_id` (FK RESTRICT tới `users`) + UNIQUE (`child_id`,`priority`) + CHECK `priority`; `pickups` bỏ `pickup_person_id`, thêm `pickup_method`, `picker_full_name`, `confirmed_by_name` + 2 CHECK (D24, D51). Hằng số `PickupMethods`. Dữ liệu người đón thử nghiệm hiện có chỉ có họ tên, không thỏa cột NOT NULL mới — Lead duyệt cách xử lý trước khi chạy |
| [FR-PICKUP-01] Điểm danh đón về | AC-PICKUP-01, AC-PICKUP-04, AC-PICKUP-09, AC-PICKUP-14, AC-PICKUP-16 | Unique theo `attendance_id` → mỗi bản điểm danh 1 lần đón. Chỉ trẻ có điểm danh hôm nay `Present`; trẻ vắng → **409**. Nhận `pickupMethod` + `pickupPersonId` (người đón hoặc người xác nhận) + `pickerFullName` (chỉ khi `PhoneConfirmed`). Nạp người đón, so `child_id` với bản điểm danh, rồi **chép họ tên** — không nhận họ tên từ client khi `Primary`/`Backup`. Trẻ chưa có người đón chính → **409** |
| [FR-PICKUP-02] API giáo viên xem thông tin người đón để xác minh | AC-PICKUP-02, AC-PICKUP-05, AC-PICKUP-06 | Trả người đón chính trước, dự phòng sau: họ tên, mối liên hệ, SĐT, CCCD, URL ký hạn 60 phút của ảnh khuôn mặt (D24, D53), kèm `priority` (1 chính, 2 dự phòng) để giao diện gửi đúng `pickupMethod`. Chỉ trẻ lớp mình, lớp khác → **404**. Làm kèm `GET /api/pickups?date=`: chỉ Giáo viên, lọc theo lớp chủ nhiệm ngay trong truy vấn như FR-ATT-03, trả danh sách `PickupResponse` của ngày đó; thiếu `date` → **400** |
| [FR-PICKUP-03] API phụ huynh quản lý người đón (FE do Trang làm) | AC-PICKUP-03, AC-PICKUP-07, AC-PICKUP-08, AC-PICKUP-10, AC-PICKUP-11, AC-PICKUP-12, AC-PICKUP-13, AC-PICKUP-15 | Route `api/children/{childId}/pickup-persons`, cùng tên tài nguyên với route của giáo viên `api/homeroom-children/{childId}/pickup-persons` (FR-PICKUP-02). Multipart: 4 trường + đúng 1 ảnh (bắt buộc khi thêm, tùy chọn khi sửa) + `consentConfirmed` phải là `true` ở mọi lần thêm/sửa, thiếu → **400**. `consent_confirmed_at` = giờ server, `consent_confirmed_by_user_id` = `sub`, không nhận từ client. SĐT 10 số bắt đầu bằng 0, CCCD 12 số. Người dự phòng cần người chính và khác CCCD → **409**. Người chính không xóa được; xóa người dự phòng hoặc thay ảnh thì xóa file cũ trên Storage (dùng `DeleteAsync` của `IFileStorageService`). Không log CCCD/SĐT |
| [FR-HEALTH-01] Ghi nhận sức khỏe nhanh | AC-HEALTH-01, AC-HEALTH-05, AC-NOTI-04 | `Mood` dùng `HealthMoods.IsValid()`, `TemperatureCelsius` nullable (30–45 °C), `Notes` bắt buộc. DB có CHECK cho cả hai (D51). Lưu xong gọi `INotificationService` (thẻ `[KT]` của Giang) gửi phụ huynh của trẻ, không gửi Y tế (D39 mục 6) |
| [FR-HEALTH-02] Theo dõi chiều cao | AC-HEALTH-02, AC-HEALTH-07 | Ít nhất 1 trong 2 giá trị cao/nặng. Miền hợp lệ: cao 0–200 cm (D51) |
| [FR-HEALTH-03] Theo dõi cân nặng | AC-HEALTH-03 | Chung bảng `growth_measurements`. Miền hợp lệ: nặng 0–100 kg (D51) |
| **[KT] API danh sách trẻ cho Y tế chọn** | AC-HEALTH-13 (câu cuối) | **Chặn các màn hình Y tế của Tiền** (`[FE][FR-HEALTH-02/03]`, `[FE][FR-HEALTH-04]`, `[FE][FR-HEALTH-06, FR-NOTI-02]`). Làm thành PR nhỏ riêng **trước FR-HEALTH-04 (hạn 19/10)**; FR-HEALTH-04 và FR-HEALTH-06 dùng lại, không viết lại. Chỉ Y tế, vai trò khác → **403**. Trẻ toàn trường, không lọc theo lớp (D43 mục 2). Trả `id`, `fullName`, `dateOfBirth` (để phân biệt trẻ trùng tên), `healthNotes` (rỗng hoặc chỉ khoảng trắng → `null` như FR-HEALTH-07); **không** kèm lớp, điểm danh hay ngày nhập học (D40 mục 3, D45). Xếp theo họ tên, không phân trang. Không dùng lại `GET /api/children` của Kế toán vì DTO khác (Kế toán không được thấy `health_notes`); route Đức đề xuất trong PR |
| [FR-HEALTH-04] Xem lịch sử sức khỏe/sự cố | AC-HEALTH-04, AC-INCIDENT-04 | **Đã merge PR #56.** `GET /api/school-children/{childId}/health-history`, chỉ Y tế, vai trò khác → **403**; trẻ không tồn tại → **404**. Trả `{ child, items }`: `child` cùng dạng `GET /api/school-children`; `items` gộp **cả 3 nguồn** `incidents` + `quick_health_statuses` + `growth_measurements` (D39 mục 9), mỗi phần tử có `type`, `id`, `occurredAtUtc` rồi đúng các trường của loại đó; mới nhất trước, không phân trang. Chọn trẻ dùng lại `[KT] API danh sách trẻ cho Y tế chọn` |
| [FR-HEALTH-05] API phụ huynh xem sức khỏe của con | AC-HEALTH-10, AC-HEALTH-11, AC-HEALTH-12 | **Đã merge PR #58.** Route riêng `GET /api/children/{childId}/health`, chỉ Phụ huynh, trả `healthNotes`, `quickHealthStatuses`, `growthMeasurements`. Lọc `child_guardians` theo `sub` trong cả ba truy vấn; trẻ ngoài phạm vi/không tồn tại cùng **404**. Mỗi danh sách mới nhất trước, không phân trang; chưa có bản ghi thì rỗng. Route số đo của Y tế giữ nguyên chỉ Y tế; sự cố làm riêng ở FR-INCIDENT-03. Xem [hợp đồng API](../api/parent-health.md) |
| [FR-HEALTH-06] API Y tế ghi lưu ý sức khỏe | AC-HEALTH-13, AC-HEALTH-14, AC-HEALTH-15 | **Đã merge PR #59.** `PUT /api/children/{childId}/health-notes`, chỉ Y tế, vai trò khác → **403**; ghi đè toàn bộ lưu ý. Body `{ healthNotes }` bắt buộc có trường (thiếu → 400); tối đa 1000 ký tự sau trim; rỗng, chỉ khoảng trắng hoặc `null` → lưu `null`. Đây là chỗ chuẩn hóa duy nhất, `HealthService` phía đọc chỉ là chốt chặn. 200 trả trẻ đã sửa, cùng dạng `GET /api/school-children`; trẻ không tồn tại → **404** (D39 mục 14, D45) |
| [FR-HEALTH-07] API giáo viên xem lưu ý sức khỏe trẻ lớp mình | AC-HEALTH-16, AC-HEALTH-17 | Chỉ trả id, họ tên + `health_notes`; id bắt buộc vì đây cũng là danh sách trẻ của lớp cho màn hình điểm danh (D45). Phạm vi từ `classes.homeroom_teacher_id`, lớp khác → **404**. Không trả bản ghi sức khỏe hay sự cố (D45) |
| [FR-INCIDENT-01] Ghi nhận sự cố | AC-INCIDENT-01, AC-NOTI-03 | Người ghi nhận lấy từ phiên đăng nhập, không từ client (D44). Lưu xong thì gọi `INotificationService` (thẻ `[KT]` của Giang) để gửi phụ huynh của trẻ **và** mọi tài khoản Y tế đang hoạt động (D39 mục 6) |
| [FR-INCIDENT-02] Đính ảnh sự cố | AC-INCIDENT-02, AC-INCIDENT-03 | ≤ 5 ảnh/lần, ≤ 5 MB/ảnh, JPEG/PNG — validate ở tầng Api trước khi tới Storage (D39). |
| [FR-INCIDENT-03] API phụ huynh xem sự cố của con | AC-INCIDENT-07, AC-INCIDENT-08 | **Đã merge PR #61.** Lọc theo `child_guardians`; ảnh trả bằng URL ký hạn 60 phút sau khi kiểm phạm vi (D53), **không** trả `file_reference` thô |
| [FR-MEDIA-01] Chia sẻ ảnh hoạt động theo lớp | AC-MEDIA-01 | **Đã merge PR #65.** `POST /api/classes/{classId}/activity-photos`, multipart 1–5 ảnh ở trường `photos`, chỉ Giáo viên. Chỉ ảnh, không video (D22), cùng giới hạn upload với ảnh sự cố. Lớp ngoài phạm vi → **404**, kiểm trước khi upload. 201 trả từng ảnh `id`, `uploadedAtUtc`, `url` ký 60 phút, không kèm `Location` (api-conventions §4, D45). Lưu xong gửi một thông báo cho phụ huynh của lớp (D39 mục 6). Phạm vi giáo viên phụ làm ở `[KT] Mở phạm vi giáo viên cho giáo viên phụ` |
| **[KT] API lớp phụ trách của giáo viên** | AC-MEDIA-01 | Chờ `[KT] Mở phạm vi giáo viên cho giáo viên phụ`. **Chặn `[FE][FR-MEDIA-01]` của Tiền** (màn hình cần `classId`). `GET /api/homeroom-classes`, chỉ Giáo viên, vai trò khác → **403**. Trả các lớp mình phụ trách (GVCN hoặc giáo viên phụ, D40 mục 2) bằng biểu thức phạm vi chung của thẻ KT, không viết lại điều kiện: `[{ id, name }]`, xếp theo khoảng tuổi như `GET /api/classes`, không phân trang; chưa phụ trách lớp nào → danh sách rỗng. Không kèm khoảng tuổi, giáo viên hay trẻ (D45). Không ghi `security_events` |
| [FR-MEDIA-02] API phụ huynh xem ảnh hoạt động | AC-MEDIA-02, AC-MEDIA-04, AC-SEC-12 | Route theo con: `GET /api/children/{childId}/activity-photos?page=&pageSize=`, chỉ Phụ huynh. Lọc **chỉ con mình** qua `child_guardians`, trả ảnh của lớp con đang thuộc; trẻ không liên kết hoặc id lớp đặt vào chỗ id trẻ → **404**, con chưa xếp lớp → trang rỗng (D39 mục 10). Phân trang khuôn api-conventions §2.1 (mặc định 20, tối đa 100), mới nhất trước. **Không trả `file_reference` thô** — trả URL ký hạn 60 phút sau khi kiểm phạm vi, chỉ cho ảnh của trang đang xem (D53, D45) |
| [FR-TUITION-08] Webhook + kiểm chữ ký HMAC | AC-TUITION-22; chạy lại AC-TUITION-20 đầu-cuối | **Bắt đầu ngay, không chờ migration:** chốt với Giang chữ ký `ITuitionService.ReconcileBankTransactionAsync(...)` trước 17/11, viết controller và bộ lọc với service giả, nối bản thật khi thẻ logic của Giang xong (24/11). **Chặn `[KT][D57] Ngân hàng giả lập`.** `POST /api/bank-webhooks/transactions`, `[AllowAnonymous]`; bộ lọc kiểm `X-Signature` (HMAC-SHA256 hex của nguyên body, bật `EnableBuffering`, so bằng `FixedTimeEquals`) trước action, sai → **401**; body sai → **400**. Khóa `BankWebhook:SecretKey` ≥ 32 byte trong user-secrets, thiếu khóa thì app dừng lúc khởi động. Thêm `WebhookPolicy` 60/phút theo IP (D54). Response 200 chỉ báo đã nhận (D45). Không đụng `TuitionRepository` (module của Giang) |
| [KT][D57] Ngân hàng giả lập | AC-TUITION-27, AC-SEC-04 | Sau thẻ webhook của chính Đức; phần ký và gọi HTTP viết được ngay. **Chặn màn hình ngân hàng giả lập trong `[FE][FR-TUITION-07]` của Trang.** `POST /api/mock-bank/transfers` gửi `{ amount, content }`, chỉ Phụ huynh. Chỉ đăng ký khi `IsDevelopment()` **và** `MockBank:Enabled`; ngoài ra 404. Sinh `transactionId`, ký body bằng `BankWebhook:SecretKey`, gọi `MockBank:WebhookUrl` qua `HttpClient` (không gọi thẳng service đối soát); webhook không trả 2xx → **502**. Trả biên lai, không trả kết quả đối soát |
| **[KT] Migration khối lớp và lưu trữ lớp** | — | **Chặn `[FR-CLASS-03]`, `[FR-CLASS-04]` và giao diện lớp của Tiên.** Hạn 25/11. Bảng `grade_levels` (`id` smallint, `name`, `min_age_months`, `max_age_months`, `sort_order`), tạo sẵn 3 khối id 1–3, CHECK `min_age_months < max_age_months`, bật RLS ngay khi tạo bảng. `classes` thêm `grade_level_id` NOT NULL (FK `Restrict`, D37), `archived_at_utc`, `min_capacity`, `max_capacity` cho phép rỗng, CHECK sĩ số của D51. Gán 3 lớp có sẵn vào 3 khối bằng id cố định, đổi tên thành Mầm 1, Chồi 1, Lá 1. Chỉ thêm bảng và cột, **không** xóa `classes.min_age_months`, `max_age_months` (ngừng đọc). Gửi script SQL cho Lead duyệt trước khi chạy |
| [FR-CLASS-03] Admin tạo, sửa, lưu trữ lớp theo khối | AC-CLASS-07, AC-CLASS-08, AC-CLASS-09 | Chờ migration. Hạn 28/11. `GET /api/grade-levels`; `POST /api/classes` (`{ gradeLevelId, name, minCapacity, maxCapacity }`); `PUT /api/classes/{id}`; `POST /api/classes/{id}/archive`, chỉ Admin. Trùng tên kể cả lớp đã lưu trữ, đổi khối hay lưu trữ lớp còn trẻ, thao tác trên lớp đã lưu trữ → **409**. Lưu trữ gỡ GVCN và giáo viên phụ trong cùng transaction; `TeacherScope.ClassIdsInScope` bỏ lớp đã lưu trữ. `GET /api/classes` chỉ trả lớp đang hoạt động, thêm khối, số trẻ, sĩ số, vẫn giữ `minAgeMonths`/`maxAgeMonths` (lấy từ khối). Xếp lớp lấy khoảng tuổi từ khối, lớp đã lưu trữ → **409**. Không xóa ảnh, không ghi `security_events` (D39 mục 3) |
| [FR-CLASS-04] Sĩ số tối thiểu, tối đa của lớp | AC-CLASS-10, AC-CLASS-11, AC-CLASS-12 | Chờ `[FR-CLASS-03]`. Hạn 30/11. `PUT /api/class-placements/{childId}` khóa dòng lớp đích bằng `SELECT ... FOR UPDATE` trong transaction rồi đếm trẻ; đủ `maxCapacity` → **409** (trẻ đã ở lớp đó không tính thêm). Hạ `maxCapacity` dưới số trẻ đang có → **409**. Sĩ số nhỏ hơn 1 hoặc tối thiểu lớn hơn tối đa → **400**. Tối thiểu không chặn gì, chỉ trả số liệu để giao diện cảnh báo. Nếu trễ hạn: làm chặn tối đa trước, cảnh báo tối thiểu sau cùng |
| [FR-HEALTH-08] Y tế ghi thành phần gây dị ứng của trẻ, phụ huynh xem | AC-HEALTH-20 | Chờ migration của Lead. Hạn 30/11, sau ba thẻ khối lớp. `GET /api/allergens`; `PUT /api/children/{childId}/allergens` (Y tế, gửi toàn bộ `{ allergenCodes }`, rỗng là bỏ hết, mã ngoài danh mục hoặc trùng → **400**); `GET /api/children/{childId}/allergens` cho Giáo viên (lớp mình), Phụ huynh (con mình), Y tế. Kế toán, Admin → **403** (D39 mục 19) |
| [FR-HEALTH-09] Cảnh báo dị ứng và giáo viên xác nhận | AC-HEALTH-21, AC-HEALTH-22, AC-HEALTH-23 | Chờ `[FR-HEALTH-08]` và `[FR-MENU-03]` của Giang. Hạn 01/12. `GET /api/homeroom-allergy-warnings` (Giáo viên, hôm nay); `POST /api/allergy-acknowledgements` gửi `{ childId }`, server đặt ngày và người xác nhận, chép thành phần gây dị ứng trùng; không có cảnh báo → **409**. Đã xác nhận khi lần gần nhất của hôm nay mới hơn `menu_entries.updated_at` và gồm đủ thành phần gây dị ứng đang trùng. `GET /api/allergy-warnings?weekStartDate=` (Y tế, toàn trường, không kèm lớp). Cảnh báo tính lúc đọc, không lưu (D39 mục 19) |
| [FR-CLASS-03] Tên lớp trùng không phân biệt hoa thường | AC-CLASS-07 | Hạn 12/12. Phát hiện khi chạy `[Test] Kịch bản Admin: khối, lớp, sĩ số` (09/12): đã có lớp "[TEST] Mầm A 116" mà `POST /api/classes` tên "[test] mầm a 116" vẫn **201**. `ClassService` đã trim tên, nhưng `ClassRepository.NameExistsAsync` so `c.Name == name` nên phân biệt hoa thường; unique index `classes.name` cũng vậy. Sửa `NameExistsAsync` so không phân biệt hoa thường (`c.Name.ToLower() == name.ToLower()`, EF dịch thành `lower()`), dùng chung cho tạo lớp (`POST /api/classes`) và đổi tên (`PUT /api/classes/{id}`, vẫn bỏ qua chính lớp đang sửa). Trùng tên khác hoa thường, kể cả với lớp đã lưu trữ → **409** cùng message hiện có. Đổi tên lớp chỉ khác hoa thường so với tên cũ của chính nó (ví dụ "Chồi 1" → "CHỒI 1") vẫn **200**. **Không migration**: giữ unique index hiện có; DB đang có đúng một cặp trùng khác hoa thường là hai lớp test đã lưu trữ ("[TEST] Mầm A 116", "[test] mầm a 116"), nên index trên `lower(name)` sẽ không tạo được nếu sau này cần. Nhánh `feature/grade-level` |
| [KT] Xếp nhiều trẻ vào một lớp | AC-CLASS-13 | Chờ `[FR-CLASS-04]` của chính Đức. Hạn 01/12. `PUT /api/class-placements/batch` gửi `{ classId, childIds }`, tối đa 50; khóa dòng lớp đích như `[FR-CLASS-04]`, tất cả hoặc không: một trẻ sai tuổi → **400**, lớp đã lưu trữ hoặc không đủ chỗ cho cả lô → **409**. Nếu khối lớp trễ thì Lead nhận thẻ này. Nhánh `feature/grade-level` |

### 🟢 Giang — Backend Kế toán/Văn phòng + Phụ huynh + Admin, thanh toán chuyển khoản (**25 thẻ**)

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| **[KT] Bổ sung `fullName` vào `GET /api/auth/me`** | — | **Làm sớm.** Hiện FE hiển thị tên rỗng sau khi reload — chặn phần header của mọi màn hình, cả Tiền lẫn Trang đều chờ |
| [FR-USER-01] Quản lý tài khoản | AC-USER-01, AC-USER-03, AC-USER-08, AC-SEC-15 | Admin tự nhập mật khẩu khi tạo (D20). Chỉ **vô hiệu hóa**, không xóa cứng (D39). Vô hiệu hóa và đặt lại mật khẩu đều phải **tăng `token_version`** và ghi `security_events` (D48, D50). Không vô hiệu hóa chính mình; đếm lại số Admin đang hoạt động trong cùng transaction, về 0 → **409** (D39 mục 7) |
| [FR-USER-02] Quản lý vai trò/phân quyền | AC-USER-02, AC-USER-08, AC-SEC-15 | Phạm vi = **chỉ đổi vai trò** của một user trong 5 vai trò cố định. Đổi vai trò phải **tăng `token_version`** và ghi `role_changed` (D48, D50). Không đổi vai trò chính mình; không hạ Admin đang hoạt động cuối cùng → **409** (D39 mục 7) |
| [FR-CLASS-01] Quản lý lớp theo độ tuổi | AC-CLASS-01, AC-CLASS-02 | Xếp trẻ vào lớp thuộc khối khớp tuổi — 36–48 / 48–60 / 60–72 tháng (D39 mục 3) |
| **[KT] Thêm cột `children.health_notes`** | — | **Chặn 2 thẻ lưu ý sức khỏe của Đức.** Entity `Child` + configuration + migration: `varchar(1000)` cho phép rỗng (D39 mục 14). Migration phải được Lead duyệt trước khi chạy. Chỉ thêm cột, không viết API ghi cột này (thuộc Đức) |
| **[KT] Dựng `INotificationService` dùng chung** | — | **Chặn FR-HEALTH-01 của Đức (hạn 09/10)**, cùng FR-INCIDENT-01, FR-MEDIA-01, FR-TUITION-02 và FR-NOTI-03. Interface và service ở Application, phần đọc/ghi DB ở `NotificationRepository` (Infrastructure), đăng ký DI trong `Program.cs`. Bốn nhóm người nhận: phụ huynh của một trẻ, phụ huynh của một lớp, mọi tài khoản Y tế đang hoạt động, mọi tài khoản Phụ huynh đang hoạt động (D39 mục 6). Module gọi tự soạn nội dung; service chỉ chọn người nhận và ghi `notifications`. Không có API cho client tạo thông báo. Mở PR riêng, không gộp với API xem thông báo |
| [FR-STU-01] Hồ sơ nhập học trẻ | AC-STU-01, AC-STU-02 | Kế toán chỉ ghi họ tên, ngày sinh, ngày nhập học. DTO nhận vào và trả ra **không** có `health_notes` — trường này của Y tế (D39 mục 2, D45). Không thêm cột trạng thái |
| [FR-STU-02] API liên kết phụ huynh–trẻ | AC-STU-03, AC-STU-04, AC-STU-05, AC-STU-06 | Chỉ Kế toán. API tìm tài khoản Phụ huynh đang hoạt động theo họ tên/email, chỉ trả id, họ tên + email (D45); API xem phụ huynh đã liên kết với trẻ. Tạo dòng `child_guardians`: tài khoản không tồn tại, không phải Phụ huynh hoặc đã vô hiệu hóa → **400** cùng một message, trùng → **409**. Gỡ liên kết = xóa dòng (D39 mục 16, D40 mục 1). Tạo và gỡ đều ghi `guardian_link_changed` (target = phụ huynh, `target_reference` = id trẻ, `detail` = `linked`/`unlinked` — D50) |
| **[KT] API danh sách con của phụ huynh** | — | **Chặn các màn hình phụ huynh cần chọn con của Trang** (FR-ATT-02, FR-HEALTH-05/FR-INCIDENT-03, FR-PICKUP-03). `GET /api/children/mine`, chỉ Phụ huynh, vai trò khác → **403**; `GET /api/children` của Kế toán giữ nguyên. Trả `id`, `fullName` của các trẻ có liên kết với tài khoản đang đăng nhập trong `child_guardians`, lọc theo `sub` ngay trong truy vấn (BR-SCOPE-01), xếp theo họ tên; không kèm ngày sinh, lớp hay `health_notes` (D45). Chưa liên kết trẻ nào → danh sách rỗng. `ChildrenController` chuyển sang `[Authorize]` ở mức class và `Roles` ở từng action, như `AttendanceController`. Test bằng `phuhuynh.test` (đã liên kết `PR27 Test Bé A`) |
| [FR-TEACHER-01] Hồ sơ giáo viên | AC-TEACHER-01 | Quan hệ 1:1 với `users` |
| [FR-TUITION-01] Quản lý biểu phí | AC-TUITION-01 | **1 mức phí chung toàn trường** (D39) |
| [FR-TUITION-02] Quản lý hóa đơn | AC-TUITION-02, AC-TUITION-13 | `status` chỉ `unpaid`/`paid`; hóa đơn mới luôn `unpaid` do server đặt (BR-TUITION-09). Sửa hóa đơn `paid` → **409** (BR-TUITION-12). Thêm `Invoice.Description` + configuration + migration cột `invoices.description` text not null (bảng đang trống) — Lead duyệt trước khi chạy. Số tiền và mô tả lấy mặc định từ biểu phí rồi chép vào hóa đơn, Kế toán ghi kỳ thu vào mô tả (D39 mục 4). Tạo và sửa xong gọi `INotificationService` gửi phụ huynh của trẻ; sửa sang trẻ khác thì báo cả phụ huynh trẻ cũ (D39 mục 6) |
| [FR-TUITION-03] Báo cáo doanh thu | AC-TUITION-03 | Là nguồn dữ liệu cho Dashboard của Tiên và màn hình báo cáo doanh thu của Trang (xem + xuất Excel/PDF ở giao diện) — **ưu tiên làm sớm** |
| [FR-TUITION-05] API phụ huynh xem hóa đơn | AC-TUITION-05, AC-TUITION-07 | Lọc **chỉ con mình** qua `child_guardians`; hóa đơn trẻ khác → **404** |
| [FR-TUITION-06] API ghi nhận thanh toán + migration `payments` | AC-TUITION-06, AC-TUITION-08, AC-TUITION-09, AC-TUITION-10, AC-TUITION-11, AC-TUITION-14, AC-TUITION-15, AC-TUITION-16, AC-SEC-15 | Migration: `payments` thêm `payment_method` (CHECK 2 giá trị `Cash`/`BankTransfer`, hằng số `PaymentMethods`) và `recorded_by_user_id` (FK RESTRICT); bản ghi thử nghiệm cũ gán `Cash` — Lead duyệt trước khi chạy. Giữ `external_reference` làm mã giao dịch ngân hàng và sửa chú thích của `Payment.ExternalReference` cho khớp. API chỉ Kế toán, là đường ghi nhận tay của D21 (hai đường còn lại là webhook tự đối soát và gán giao dịch, FR-TUITION-08/09): `Cash` hoặc `BankTransfer` (mã giao dịch bắt buộc, ≤ 100 ký tự). Hóa đơn không tồn tại → **404**, đã `paid` → **409**. Cập nhật có điều kiện `WHERE status='unpaid'` và tạo `payments` trong cùng transaction để bấm hai lần chỉ tạo một bản ghi (D44). Số tiền ghi vào `payments` lấy bằng `RETURNING amount` của chính câu cập nhật đó, không lấy từ lần đọc trước (D44 mục 4). Số tiền, thời điểm, người ghi nhận do server đặt. Ghi `invoice_marked_paid` (D50) |
| **[KT] Migration thanh toán chuyển khoản** | AC-SEC-11 | **Làm đầu tiên, chặn mọi thẻ thanh toán chuyển khoản.** Gửi script cho Lead duyệt trước 18/11. Một migration: (1) `invoices.payment_code` varchar(10): thêm cột cho phép rỗng, sinh mã cho hóa đơn đã có, rồi đặt NOT NULL + UNIQUE + CHECK định dạng; (2) bảng `bank_transactions` đủ cột, CHECK và FK `Restrict` theo `database-design.md` §4; (3) `payments.recorded_by_user_id` cho phép rỗng, thêm `bank_transaction_id` (FK `Restrict`, UNIQUE) và hai CHECK của D51. Hằng số `BankTransactionStatuses`, `UnmatchedReasons`. Sinh mã bằng một hàm dùng chung cho tạo hóa đơn và migration. Lead chạy lên DB dùng chung, bật RLS cho `bank_transactions` và kiểm cảnh báo bảo mật Supabase |
| [FR-TUITION-07] API thông tin chuyển khoản + mã thanh toán | AC-TUITION-17, AC-TUITION-18, AC-TUITION-19 | Sau migration. **Chặn `[FE][FR-TUITION-07]` của Trang.** Tạo hóa đơn sinh `payment_code`, DTO không nhận mã; `InvoiceResponse` thêm `paymentCode`. `GET /api/children/{childId}/invoices/{invoiceId}/payment-instruction`, chỉ Phụ huynh, phạm vi như FR-TUITION-05; hóa đơn `paid` → **409**. Cấu hình `PaymentAccount` trong `appsettings.json` với số tài khoản **giả**; `qrImageUrl` theo mẫu `https://img.vietqr.io/image/{BankBin}-{AccountNumber}-compact2.png?amount=…&addInfo=…&accountName=…`, mã hóa tham số URL (D21 mục 1, D45) |
| [FR-TUITION-08] Logic tự đối soát giao dịch ngân hàng | AC-TUITION-20, AC-TUITION-21, AC-TUITION-23, AC-SEC-15 | Sau migration. **Chặn `[FR-TUITION-08] Webhook + kiểm chữ ký HMAC` của Đức.** Chốt với Đức chữ ký hàm `ITuitionService.ReconcileBankTransactionAsync(...)` (đầu vào `transactionId`, `accountNumber`, `amount`, `content`, `transactionAtUtc`) **trước 17/11**. Không biết gì về HTTP hay chữ ký: kiểm tài khoản nhận, trùng `transaction_id` (kể cả bắt lỗi UNIQUE khi gửi đồng thời), chuẩn hóa nội dung, các lý do không khớp và câu UPDATE có điều kiện `amount =` theo D21 mục 2; lưu `bank_transactions` + `payments` trong một transaction. Sau commit ghi `invoice_marked_paid`, `actor_user_id` rỗng, `detail` `bank_auto` |
| [FR-TUITION-09] API đối soát giao dịch | AC-TUITION-24, AC-TUITION-25, AC-TUITION-26 | Sau thẻ logic tự đối soát (cùng khuôn UPDATE có điều kiện). **Chặn `[FE][FR-TUITION-09]` của Trang.** Chỉ Kế toán. `GET /api/bank-transactions?status=` (mới nhất trước, DTO theo D45); `POST /api/bank-transactions/{id}/match` gửi `{ invoiceId }`; `POST /api/bank-transactions/{id}/dismiss` gửi `{ note }` (bắt buộc, ≤ 500). Gán: UPDATE có điều kiện trên giao dịch (`Unmatched`) và hóa đơn (`unpaid`, cùng số tiền) + tạo `payments` trong một transaction; lệch số tiền, đã xử lý, đã `paid` → **409**. `invoice_marked_paid` với `detail` `bank_matched` (D21 mục 3) |
| [FR-MENU-01, FR-MENU-02] Thực đơn tuần: quản lý + API phụ huynh xem | AC-MENU-01, AC-MENU-02, AC-MENU-03 | **Đã merge PR #62.** Unique (`weekly_menu_id`,`day_of_week`). Chỉ Kế toán tạo/sửa; phụ huynh **chỉ đọc**, không lọc theo trẻ vì thực đơn là dữ liệu toàn trường |
| [FR-NOTI-01, FR-NOTI-02] API thông báo | AC-NOTI-01, AC-NOTI-02, AC-NOTI-03, AC-NOTI-04, AC-NOTI-05 | Chỉ in-app, không cột `is_read` (D25). Thông báo do `INotificationService` ghi (thẻ `[KT]` cùng nhánh, D39 mục 6). Phụ huynh và Y tế dùng chung API xem thông báo của chính mình; vai trò khác → **403**. Sự cố gửi thêm cho mọi tài khoản Y tế `is_active = true`, nội dung không ghi lớp; sức khỏe nhanh thì không gửi Y tế |
| [FR-NOTI-03] API phát thông báo nghỉ học | AC-NOTI-06, AC-NOTI-07 | **Đã merge PR #64.** `POST /api/notifications/school-closures`, chỉ Kế toán, body `{ content }`; 200 trả `{ recipientCount }` (api-conventions §4, D45). Nội dung bắt buộc, ≤ 500 ký tự đo sau Trim. Tạo một thông báo cho mỗi tài khoản vai trò Phụ huynh `is_active = true`, `message` = tiền tố "Nhà trường thông báo nghỉ học: " + nội dung (D25), ghi qua `INotificationService`. Không có API sửa hay thu hồi |
| [FR-MENU-03] Gắn thành phần gây dị ứng cho thực đơn tuần + thông báo trùng dị ứng | AC-MENU-04, AC-MENU-05 | Chờ migration của Lead. Hạn 24/11. `POST`/`PUT /api/weekly-menus` mỗi ngày thêm `allergenCodes`; `menu_entries.updated_at` đổi khi mô tả hoặc thành phần gây dị ứng của ngày đổi. `GET` trả `allergenCodes`; phụ huynh thêm `?childId=` (con mình, khác → **404**) để đánh dấu ngày trùng. Tạo/sửa có ngày trùng thành phần gây dị ứng của trẻ → thông báo phụ huynh của trẻ và mọi Y tế; tập trùng không đổi thì không gửi lại (D39 mục 6, 19) |
| [FR-TUITION-10] Lập hóa đơn hàng loạt | AC-TUITION-28, AC-TUITION-29 | Chờ migration của Lead. Hạn 25/11. `POST /api/invoices/bulk/preview` và `POST /api/invoices/bulk` gửi `{ tuitionFeeId, description, amount, scope: { type: class / gradeLevel / school, id } }`; chỉ trẻ ở lớp chưa lưu trữ; bỏ qua trẻ đã có hóa đơn cùng mô tả; một transaction, mỗi hóa đơn một mã thanh toán và một thông báo sau commit; không còn trẻ nào để lập → **409** (D39 mục 21) |
| [FR-TUITION-10] Kế toán xem danh sách lớp để chọn phạm vi lập hóa đơn hàng loạt | AC-TUITION-30 | Hạn 03/12. **Chặn phạm vi "Một lớp" của `[FE][FR-TUITION-10]`.** Cho Kế toán gọi `GET /api/classes`, giữ route và response; gỡ `[Authorize(Roles = Roles.Admin)]` ở mức class của `ClassesController` rồi gắn quyền từng action (`GET classes` → Admin + Accountant, còn lại giữ Admin). Không migration |

### 🟡 Tiền — Frontend Giáo viên + Y tế (**16 thẻ**)

| Thẻ | Phụ thuộc |
| :---- | :---- |
| **[FE] Layout + menu điều hướng cho vai trò Giáo viên và Y tế** | **Không phụ thuộc ai — làm ngay.** Menu phải có nút **Đăng xuất** gọi `POST /api/auth/logout` **trước khi** xóa Context và `localStorage` (D48) |
| **[FE] Chuyển trang đăng nhập sang React Hook Form** | **Không phụ thuộc ai — làm ngay.** Hiện là bản khung dùng `useState`, chưa đúng D12. Xử lý thêm trạng thái 429 khi vượt giới hạn tần suất đăng nhập (D54). Đăng nhập xong chỉ gọi `router.replace("/")`; trang chủ `/` lo việc chuyển tới trang đầu của vai trò (`/teacher`, `/medical`, `/accountant`, `/parent`, `/admin`, xem `onboarding-guide.md` §4.0.1). Mở trang đăng nhập khi đã có phiên thì cũng chuyển về `/`; phần này cần trang chủ đã chuyển theo vai trò, nếu không `/` và `/login` sẽ chuyển qua lại mãi |
| **[FE] Đọc `fullName` từ `GET /api/auth/me` khi khôi phục phiên** | **Không phụ thuộc ai — làm ngay.** Backend đã trả `fullName` trong `GET /api/auth/me`, nhưng `restoreSession` trong `AuthContext.tsx` vẫn gán `fullName: ""` nên header mất họ tên sau khi reload. Đọc `fullName` từ `data` và thêm trường này vào kiểu response của `/me` |
| [FE][FR-ATT-01] Giao diện điểm danh vào lớp | API điểm danh đã có: `POST /api/attendances` gửi `{ childId, status }`, `status` là `Present` / `AbsentExcused` / `AbsentUnexcused` (hiển thị tiếng Việt); ngày và giờ do server đặt. Trẻ đã điểm danh hôm nay → 409, trẻ ngoài lớp mình → 404. Danh sách trẻ của lớp lấy từ `GET /api/homeroom-children` (FR-HEALTH-07, đã có), mỗi trẻ có `id`, `fullName` |
| [FE][FR-PICKUP-01/02] Giao diện đón về + xác minh người đón | API đã có: `GET /api/homeroom-children/{childId}/pickup-persons` trả người đón chính trước, dự phòng sau, mỗi người `id`, `priority`, `fullName`, `relationship`, `phoneNumber`, `citizenIdNumber`, `facePhotoUrl` (URL ký 60 phút); trẻ chưa có người đón → danh sách rỗng, hiện "chưa đăng ký người đón". `GET /api/pickups?date=yyyy-MM-dd` trả bản ghi đón về trong ngày của các lớp mình (`childId`, `pickupTimeUtc`, `pickupMethod`, `pickerFullName`, `confirmedByName`, ...). `POST /api/pickups` gửi `childId`, `pickupPersonId` (`id` của người đón), `pickupMethod`, `pickerFullName` (chỉ khi `PhoneConfirmed`). Hiện người đón chính trước, dự phòng sau, mỗi người có ảnh khuôn mặt, họ tên, mối liên hệ, SĐT, CCCD. Mỗi người có nút "Giao cho người này", gửi `pickupMethod` theo `priority` của người đó (1 → `Primary`, 2 → `Backup`). Trẻ đã được đón trong ngày (ghép `GET /api/pickups?date=` với `GET /api/attendances?date=` theo `childId`) thì ẩn nút giao trẻ. Hệ thống **không** gọi điện: chỉ hiện số để giáo viên tự gọi bằng điện thoại của mình. Người lạ đến đón và đã được xác nhận qua điện thoại thì giáo viên bấm "Người khác đến đón — đã gọi xác nhận", nhập họ tên người đến đón và chọn ai đã đồng ý (người chính hoặc dự phòng). **Không** còn nút "Phụ huynh trực tiếp đón". Ảnh hết hạn thì gọi lại API người đón để nhận URL mới (D53) |
| [FE][FR-HEALTH-01, FR-INCIDENT-01/02] Giao diện sức khỏe nhanh + ghi sự cố kèm ảnh | Chờ Đức. Form sức khỏe 3 trường: tâm trạng (dropdown 4 giá trị), nhiệt độ (tùy chọn), ghi chú (bắt buộc, tối đa 1000 ký tự). Chặn upload quá 5 ảnh hoặc ảnh > 5MB ngay ở FE. Ảnh sự cố hiển thị qua URL xin từ API (D53) |
| [FE][FR-HEALTH-04] Giao diện xem lịch sử sức khỏe/sự cố | **API lịch sử đã có (PR #56):** `GET /api/school-children/{childId}/health-history` trả `{ child, items }`; `child` cùng dạng một phần tử của `school-children`. Mỗi phần tử `items` có `type`, `id`, `occurredAtUtc` rồi đúng các trường của loại đó: `Incident` → `description`; `QuickHealthStatus` → `mood`, `temperatureCelsius`, `notes`; `GrowthMeasurement` → `heightCm`, `weightKg`. Đã xếp mới nhất trước, không phân trang; `mood` hiển thị tiếng Việt, `occurredAtUtc` đổi sang giờ địa phương, nhiệt độ, chiều cao, cân nặng có thể `null`. Danh sách trẻ để chọn: `GET /api/school-children` (đã có, chỉ Y tế): mỗi trẻ `id`, `fullName`, `dateOfBirth`, `healthNotes` (`null` khi không có lưu ý), không có lớp; xếp theo họ tên, không phân trang. Hiển thị trộn 3 loại bản ghi theo thời gian, có nhãn phân biệt loại. **API ảnh sự cố đã có (PR #60):** mỗi phần tử `Incident` có `photoCount`; lớn hơn 0 thì hiện nút xem ảnh, bấm thì gọi `GET /api/incidents/{id}` lấy `photos` (`id`, `url` ký hạn 60 phút). Ảnh tải lỗi thì gọi lại route đó để nhận URL mới (D53) |
| [FE][FR-ATT-03] Giao diện giáo viên xem lịch sử điểm danh lớp mình | API đã có: `GET /api/attendances?childId=&date=&classId=`. Chọn trẻ hoặc ngày (`yyyy-MM-dd`), thiếu cả hai → 400; `classId` chỉ để lọc khi giáo viên chủ nhiệm nhiều lớp. Trẻ hoặc lớp ngoài phạm vi → 404; ngày không có bản ghi hoặc giáo viên chưa có lớp → danh sách rỗng. Xem theo ngày làm được ngay; chọn theo trẻ lấy danh sách trẻ của lớp từ `GET /api/homeroom-children` (FR-HEALTH-07, đã có), mỗi trẻ có `id`, `fullName`. Chỉ xem, không có nút sửa (BR-ATTENDANCE-04) |
| [FE][FR-HEALTH-02/03] Giao diện Y tế theo dõi chiều cao/cân nặng | API số đo đã có: `POST /api/children/{childId}/growth-measurements` gửi `{ heightCm, weightKg }`, mỗi trường tùy chọn nhưng phải có ít nhất một, lớn hơn 0, cao ≤ 200 cm, nặng ≤ 100 kg, tối đa 2 chữ số thập phân → 201. `GET /api/children/{childId}/growth-measurements` trả toàn bộ số đo, mới nhất trước, mỗi số đo `id`, `childId`, `measuredAtUtc`, `heightCm`, `weightKg` (không đo → `null`); trẻ chưa có số đo → danh sách rỗng. Thời điểm đo do server đặt, form không có ô ngày đo. Hiển thị số kiểu Việt Nam (dấu phẩy thập phân). Danh sách trẻ để Y tế chọn: `GET /api/school-children` (đã có, chỉ Y tế): mỗi trẻ `id`, `fullName`, `dateOfBirth`, `healthNotes` (`null` khi không có lưu ý), không có lớp; xếp theo họ tên, không phân trang; dùng `id` làm `childId` |
| [FE][FR-HEALTH-07] Đánh dấu lưu ý sức khỏe trong danh sách lớp của giáo viên | API đã có: `GET /api/homeroom-children` trả `id`, `fullName`, `healthNotes` (`null` khi trẻ không có lưu ý). Trẻ có lưu ý phải **nổi bật** (biểu tượng hoặc màu) ngay trên màn hình điểm danh; bấm vào xem nội dung. Giáo viên chỉ xem, không có nút sửa |
| [FE][FR-MEDIA-01] Giáo viên chia sẻ ảnh hoạt động theo lớp | Chờ **Đức** (`[KT] API lớp phụ trách của giáo viên`; FR-MEDIA-01 đã merge PR #65). Chỉ ảnh, không video (D22). Chọn lớp từ `GET /api/homeroom-classes`, chọn một hoặc nhiều ảnh, chặn ngay ở FE quá 5 ảnh một lần, ảnh > 5 MB hoặc không phải JPEG/PNG (D39 mục 5); gửi multipart, ảnh ở trường `photos`. Chỉ đăng cho lớp mình phụ trách |
| [FE][FR-HEALTH-06, FR-NOTI-02] Y tế ghi lưu ý sức khỏe + xem thông báo sự cố | **API lưu ý đã có (PR #59):** `PUT /api/children/{childId}/health-notes` gửi `{ healthNotes }`; luôn gửi trường này (thiếu → 400), xóa trắng thì gửi `""`. Response là trẻ đã sửa, cùng dạng một phần tử của `school-children`: thay thẳng vào danh sách, không tải lại. Danh sách trẻ để chọn: `GET /api/school-children` (đã có, chỉ Y tế): mỗi trẻ `id`, `fullName`, `dateOfBirth`, `healthNotes` (`null` khi không có lưu ý), không có lớp; xếp theo họ tên, không phân trang. API thông báo đã có: `GET /api/notifications?page=&pageSize=` trả `{ items: [{ id, message, createdAtUtc }], page, pageSize, totalCount }`, mới nhất trước, `pageSize` 1–100 (mặc định 20). Ô văn bản tối đa 1000 ký tự, đếm bằng `.length` sau khi bỏ khoảng trắng hai đầu, cho phép xóa trắng. Thông báo sự cố mở sang lịch sử của trẻ (FR-HEALTH-04) |
| [FE][FR-ATT-04] Giáo viên liên hệ trẻ vắng không phép | Chờ Lead (`[FR-ATT-04]`, 23/11); dựng trước bằng dữ liệu giả từ 24/11. Hạn 30/11. Danh sách trẻ vắng không phép hôm nay, số điện thoại người đón chính trước, nút ghi "liên lạc được" (ghi chú bắt buộc) hoặc "không liên lạc được" |
| [FE] Điểm danh và sức khỏe nhanh hàng loạt | Chờ Lead (`[KT] Điểm danh và sức khỏe nhanh hàng loạt`, 25/11). Hạn 29/11. Màn hình điểm danh mặc định cả lớp có mặt, đổi trẻ vắng rồi lưu một lần; bảng sức khỏe nhanh cho cả lớp. Hiện kết quả từng trẻ, trẻ đã điểm danh báo bỏ qua |
| [FE][FR-HEALTH-09] Giáo viên xem và xác nhận cảnh báo dị ứng | Chờ Đức (`[FR-HEALTH-09]`, 01/12); dựng trước bằng dữ liệu giả từ 24/11. Hạn 03/12. Trên màn hình lớp hôm nay: trẻ chưa xác nhận hiện đỏ kèm thành phần gây dị ứng và mô tả món, nút xác nhận từng trẻ, hiện người và giờ xác nhận |
| [FE][FR-HEALTH-08] Y tế ghi thành phần gây dị ứng và xem cảnh báo tuần | Chờ Đức (`[FR-HEALTH-08]`, `[FR-HEALTH-09]`). Hạn 03/12. Ô chọn nhiều thành phần gây dị ứng cạnh lưu ý sức khỏe; trang cảnh báo cả tuần theo ngày, không hiện lớp |

### 🔴 Trang — Frontend Kế toán/Văn phòng + Phụ huynh (**20 thẻ**)

| Thẻ | Phụ thuộc |
| :---- | :---- |
| **[FE] Layout + menu điều hướng cho vai trò Kế toán và Phụ huynh** | **Không phụ thuộc ai — làm ngay.** Menu phải có nút **Đăng xuất** gọi `POST /api/auth/logout` **trước khi** xóa Context và `localStorage` (D48) |
| **[FE] Bộ component dùng chung: bảng, form, phân trang, hộp thoại xác nhận** | **Không phụ thuộc ai — làm ngay.** Cả Tiền cũng dùng lại |
| [FE][FR-STU-01/02] Giao diện hồ sơ trẻ + liên kết phụ huynh | Chờ Giang. 3 trường họ tên, ngày sinh, ngày nhập học; **không** có ô lưu ý sức khỏe (của Y tế). Khung "Phụ huynh": tìm tài khoản theo họ tên/email, hiện họ tên + email để đối chiếu trước khi lưu; nút gỡ liên kết có hộp thoại xác nhận |
| [FE][FR-TEACHER-01] Giao diện hồ sơ giáo viên | Chờ Giang |
| [FE][FR-TUITION-01/02/06] Giao diện học phí + hóa đơn + ghi nhận thanh toán | Chờ Giang. Biểu phí chỉ 1 mức chung. Hóa đơn `paid` không có nút sửa. Nút "Ghi nhận đã thu" cho hóa đơn `unpaid`: chọn tiền mặt/chuyển khoản (ô mã giao dịch khi chuyển khoản), rồi hộp thoại xác nhận lại hóa đơn, số tiền, hình thức — ghi nhận không hủy được |
| [FE][FR-NOTI-03] Kế toán phát thông báo nghỉ học | API đã merge PR #64: `POST /api/notifications/school-closures` gửi `{ content }`, 200 trả `{ recipientCount }`; bằng 0 thì báo chưa có phụ huynh nào nhận. Ô nội dung ≤ 500 ký tự có đếm ký tự; hộp thoại xác nhận trước khi gửi vì không thu hồi được |
| [FE][FR-MENU-01] Giao diện thực đơn tuần cho Kế toán (tạo/sửa) | API đã có (PR #62), route `api/weekly-menus`. `GET /api/weekly-menus?weekStartDate=yyyy-MM-dd` (Kế toán và Phụ huynh): `weekStartDate` phải là **thứ Hai** (khác → 400), FE tự tính thứ Hai của tuần đang chọn; trả `{ id, weekStartDate, entries: [{ dayOfWeek, description }] }`, `entries` xếp theo `dayOfWeek` (1 = thứ Hai … 7 = Chủ nhật), chỉ gồm ngày có thực đơn. Tuần chưa có thực đơn → 404 "Chưa có thực đơn cho tuần này.": hiện form tạo mới, không báo lỗi. `POST /api/weekly-menus` gửi `{ weekStartDate, entries }` → 201; tuần đã có → 409. `PUT /api/weekly-menus/{id}` gửi `{ entries }` là **toàn bộ** các ngày của tuần: ngày không gửi bị gỡ, không đổi được tuần; trả thực đơn sau khi sửa. Thực đơn 1–7 ngày, mỗi ngày một mô tả không trống tối đa 1000 ký tự (có đếm ký tự); 400 báo theo tên ngày ("Thực đơn thứ Ba không được để trống.") nên gắn lỗi vào đúng ô. Chỉ Kế toán có nút tạo/sửa; không có nút xóa (D40 mục 1) |
| [FE][FR-TUITION-03/04] Kế toán xem + xuất báo cáo doanh thu | API đã có: `GET /api/revenue-reports/current` trả `year`, `month`, `periodStartUtc`, `periodEndUtc`, `generatedAtUtc`, `totalCollected`, `unpaidInvoiceCount`. Hiển thị kỳ bằng `year`/`month`: `periodEndUtc` là mốc không tính vào kỳ (00:00 ngày 01 tháng sau, giờ Việt Nam), lấy làm "đến ngày" sẽ ra ngày 01 tháng sau. Kỳ báo cáo là **tháng hiện tại**, không có bộ lọc khoảng ngày: tổng thu trong tháng + số hóa đơn chưa thanh toán (D39 mục 12). Nút xuất Excel/PDF (FR-TUITION-04) tạo file từ dữ liệu báo cáo đang hiển thị, chỉ có ở báo cáo doanh thu (D39 mục 8); thư viện tạo file là package mới, hỏi Lead trước (D35). Chỉ Kế toán có màn hình này; Admin xem số liệu doanh thu qua dashboard |
| [FE][FR-TUITION-09] Giao diện đối soát chuyển khoản | Màn hình mới của Kế toán: danh sách giao dịch ngân hàng theo trạng thái, gán giao dịch chưa khớp vào hóa đơn hoặc bỏ qua kèm ghi chú (D21 mục 3). Chờ `[FR-TUITION-09]` của Giang (27/11); dựng với dữ liệu giả trước. Thêm cột mã thanh toán vào màn hình hóa đơn (chờ `[FR-TUITION-07]`, 22/11) và câu nhắc kiểm tra đối soát trước khi ghi nhận chuyển khoản tay |
| [FE][FR-MENU-02] Giao diện thực đơn tuần cho phụ huynh (chỉ đọc) | API đã có (PR #62): `GET /api/weekly-menus?weekStartDate=yyyy-MM-dd`, `weekStartDate` là **thứ Hai** của tuần (khác → 400). Trả `{ id, weekStartDate, entries: [{ dayOfWeek, description }] }`, `entries` xếp theo `dayOfWeek` (1 = thứ Hai … 7 = Chủ nhật), chỉ gồm ngày có thực đơn nên ngày thiếu hiện "chưa có thực đơn". Tuần chưa có thực đơn → 404 "Chưa có thực đơn cho tuần này.": hiện thông báo trống, không phải lỗi. Thực đơn của toàn trường, không phụ thuộc trẻ nào phụ huynh liên kết. Chỉ xem, không có nút sửa (BR-MENU-02) |
| [FE][FR-ATT-02] Phụ huynh xem lịch sử điểm danh | API đã có: `GET /api/children/{childId}/attendances`, trả `id`, `attendanceDate`, `checkInTimeUtc`, `status` (`Present` / `AbsentExcused` / `AbsentUnexcused`, hiển thị tiếng Việt), ngày mới nhất trước. Trẻ không phải con mình → 404; con mình chưa có bản ghi → danh sách rỗng. Tài khoản `phuhuynh.test` đã liên kết với trẻ `PR27 Test Bé A` (`huong-dan-test-hien-tai.md` §1.3). Chỉ xem, không có nút sửa (BR-ATTENDANCE-04). Danh sách con để chọn trẻ lấy từ `GET /api/children/mine` (`[KT] API danh sách con của phụ huynh`, đã có), mỗi trẻ có `id`, `fullName` |
| [FE][FR-MEDIA-02] Phụ huynh xem ảnh hoạt động | Chờ **Đức** (FR-MEDIA-02). Chọn con từ `GET /api/children/mine`, gọi `GET /api/children/{childId}/activity-photos?page=&pageSize=` (mặc định 20, tối đa 100), dùng `totalCount` để tính số trang; con chưa xếp lớp → trang rỗng. Ảnh hiển thị bằng URL xin từ API, hạn 60 phút — hết hạn thì gọi lại trang đó, **không** cache URL (D53) |
| [FE][FR-HEALTH-05, FR-INCIDENT-03] Phụ huynh xem sức khỏe + sự cố của con | **Phần sức khỏe đã có API:** chọn trẻ bằng `GET /api/children/mine`, rồi gọi `GET /api/children/{childId}/health` (PR #58). Hiển thị `healthNotes` ở đầu trang, kèm nhắc "sai hoặc thiếu thì báo Y tế"; `quickHealthStatuses` thành danh sách, `growthMeasurements` thành bảng/biểu đồ. `mood` hiển thị tiếng Việt, thời điểm UTC đổi sang giờ địa phương; giữ phân biệt `null` và số 0. Chi tiết ở [hợp đồng API](../api/parent-health.md). **Phần sự cố đã có API (PR #61)**, không có trong response sức khỏe: `GET /api/children/{childId}/incidents` trả danh sách `id`, `occurredAtUtc`, `description`, `photoCount`, mới nhất trước, không phân trang, không kèm URL ảnh; con chưa có sự cố → danh sách rỗng. Bấm một sự cố thì gọi `GET /api/children/{childId}/incidents/{incidentId}` lấy `photos` (`id`, `url` ký hạn 60 phút); sự cố không ảnh → `photos` rỗng. Ảnh tải lỗi thì gọi lại route chi tiết để nhận URL mới (D53). `occurredAtUtc` đổi sang giờ địa phương. Thông báo sự cố không kèm id sự cố nên chưa mở thẳng sự cố từ thông báo |
| [FE][FR-TUITION-05] Phụ huynh xem hóa đơn | Chờ Giang. Hiện trạng thái chưa thanh toán / đã thanh toán bằng tiếng Việt. **Không** có nút "đã thanh toán"; thông tin chuyển khoản và ngân hàng giả lập ở thẻ `[FE][FR-TUITION-07]` (D21) |
| [FE][FR-TUITION-07] Thông tin chuyển khoản + Ngân hàng giả lập | Sau `[FE][FR-TUITION-05]`. Hộp thoại chuyển khoản trên màn hình hóa đơn của phụ huynh (số tài khoản, số tiền, mã thanh toán, ảnh QR) chờ `[FR-TUITION-07]` của Giang (22/11); màn hình ngân hàng giả lập chờ `[KT][D57]` của Đức (25/11); dựng với dữ liệu giả trước. Không có nút "đã thanh toán": hóa đơn chỉ sang `paid` qua đối soát. Thêm `img.vietqr.io` vào `remotePatterns` của `next.config.ts` (D11, D17) và `NEXT_PUBLIC_MOCK_BANK_ENABLED` vào `.env.example` |
| [FE][FR-PICKUP-03, FR-NOTI-01] Phụ huynh đăng ký người đón + xem thông báo | Chờ Đức (người đón). API đã có: danh sách con để chọn trẻ `GET /api/children/mine`; thông báo `GET /api/notifications?page=&pageSize=` trả `{ items: [{ id, message, createdAtUtc }], page, pageSize, totalCount }`, mới nhất trước, `pageSize` 1–100 (mặc định 20). Hai khung: người đón chính (bắt buộc) và người dự phòng (tùy chọn, chỉ mở khi đã có người chính). Mỗi khung đủ họ tên, mối liên hệ, SĐT, CCCD, 1 ảnh khuôn mặt, và **ô xác nhận đồng ý** chưa đánh dấu sẵn, dùng đúng câu chữ ở D24; nút Lưu chỉ bật khi đã đánh dấu. Kiểm tra định dạng và ảnh ≤ 5 MB ngay ở FE. Người chính không có nút xóa |
| [FE][FR-COMPLAINT-01] Phụ huynh gửi và theo dõi phản ánh | Chờ Lead (`[FR-COMPLAINT-01, FR-COMPLAINT-02]`). Chọn con bằng `GET /api/children/mine`; ô nội dung ≤ 2000 ký tự có đếm ký tự, hộp thoại xác nhận trước khi gửi vì gửi xong không sửa, không xóa được. Gửi `POST /api/children/{childId}/complaints` `{ content }`. Danh sách `GET /api/children/{childId}/complaints`, mới nhất trước: trạng thái hiển thị tiếng Việt (`New` → Mới, `InProgress` → Đang xử lý, `Resolved` → Đã xử lý), kèm kết quả khi đã xử lý. Nội dung hiển thị dạng văn bản thuần |
| [FE][FR-MENU-03] Thực đơn tuần có thành phần gây dị ứng | Chờ Giang (`[FR-MENU-03]`, 24/11). Hạn 30/11. Form thực đơn tuần: mỗi ngày thêm ô chọn nhiều thành phần gây dị ứng từ `GET /api/allergens` |
| [FE][FR-TUITION-10] Lập hóa đơn hàng loạt | Chờ Giang (`[FR-TUITION-10]`, 25/11). Hạn 30/11. Chọn biểu phí, mô tả kỳ thu, phạm vi (lớp, khối, toàn trường), bấm xem trước để thấy số trẻ sẽ lập và trẻ bị bỏ qua, hộp thoại xác nhận rồi lập |
| [FE][FR-HEALTH-08] Phụ huynh xem thành phần gây dị ứng và cảnh báo trên thực đơn | Chờ Đức (`[FR-HEALTH-08]`) và Giang (`[FR-MENU-03]`). Hạn 03/12. Màn hình sức khỏe của con hiện danh sách thành phần gây dị ứng; thực đơn tuần đánh dấu ngày trùng thành phần gây dị ứng của con đang chọn |

### 🟣 Tiên — Tester + Dashboard + Giao diện Admin (**23 thẻ**)

| Thẻ | Ghi chú |
| :---- | :---- |
| **[Test] Dựng Postman Collection dùng chung** | **Làm ngay, không phụ thuộc ai.** Bắt đầu từ 2 request Auth đã chạy được |
| **[Test] Kiểm thử 5 tiêu chí phi chức năng** | **Làm được sớm.** AC-NFR-01 tới AC-NFR-05 — test được ngay trên phần Auth hiện có |
| **[Test] Kiểm thử tiêu chí bảo mật** | AC-AUTH-08 và AC-SEC-11..15. Gồm: dùng lại token sau khi đăng xuất phải ra 401; ghi thẳng DB giá trị sai phải bị CHECK chặn; ghép link ảnh không mở được; hai header bảo mật; 429 khi vượt giới hạn đăng nhập; `security_events` có đủ 8 loại sự kiện |
| [Test] Postman nhóm thanh toán chuyển khoản | Chờ bốn thẻ API của Giang và Đức. AC-TUITION-17..27. Thêm request theo từng API khi vào `develop`: `[FR-TUITION-07]` (22/11), webhook (24/11), `[FR-TUITION-09]` (27/11), ngân hàng giả lập (25/11). Pre-request script tính HMAC bằng `CryptoJS` có sẵn trong Postman; khóa webhook để ở biến môi trường cục bộ, **không** lưu vào collection dùng chung. Nhóm ghi dữ liệu dùng trẻ `[TEST] Bé Postman` |
| [Test] Kịch bản người dùng — Giáo viên | Chạy song song khi Đức xong từng module (D31). Với đón trả: khớp người chính, khớp người dự phòng, không khớp nhưng gọi xác nhận được, không ai xác nhận (không có bản ghi), trẻ chưa có người đón chính (409) |
| [Test] Kịch bản người dùng — Kế toán/Văn phòng | Chạy song song khi Giang xong từng module. Gồm: liên kết/gỡ liên kết phụ huynh rồi kiểm tra phụ huynh thấy/mất dữ liệu con ngay; Kế toán bấm ghi nhận hai lần cho cùng hóa đơn (chỉ 1 thanh toán), rồi phụ huynh thấy hóa đơn đã thanh toán; phát thông báo nghỉ học |
| [Test] Kịch bản người dùng — Y tế / Phụ huynh | Chạy song song. Kịch bản Admin do Lead chạy. Nhớ test cả 3 luồng phụ huynh xem trẻ khác → phải ra **404**. Với lưu ý sức khỏe: Kế toán không thấy, giáo viên lớp khác ra **404**, chỉ Y tế sửa được; tạo sự cố thì Y tế đang hoạt động nhận thông báo, Y tế bị vô hiệu hóa thì không |
| [FR-DASH-01/02] Dashboard tổng quan + thống kê số trẻ | Chờ Giang xong FR-STU-01. Tổng số trẻ; phần tách theo khối ở thẻ `[FR-DASH-02/03] Thống kê theo khối` |
| [FR-DASH-03] Thống kê điểm danh | Chờ Đức xong FR-ATT-01. Tỷ lệ có mặt **theo tháng hiện tại**; phần tách theo khối ở thẻ `[FR-DASH-02/03] Thống kê theo khối`. Nhớ lọc `status = 'Present'` (xem ghi chú `check_in_time` ở D23) |
| **[FE] Layout + menu điều hướng cho vai trò Admin** | **Không phụ thuộc ai — làm ngay.** Nhóm route `(admin)/`, dùng chung cho dashboard và các màn hình quản lý. Menu phải có nút **Đăng xuất** gọi `POST /api/auth/logout` **trước khi** xóa Context và `localStorage` (D48) |
| [FE][FR-USER-01/02] Giao diện quản lý tài khoản + đổi vai trò | Chờ Giang (FR-USER-01, FR-USER-02). Tạo tài khoản bắt buộc chọn 1 trong 5 vai trò, không có giá trị chọn sẵn (D43 mục 5). Danh sách không bao giờ hiện mật khẩu. Ẩn nút vô hiệu hóa và đổi vai trò trên chính tài khoản đang đăng nhập — backend vẫn chặn (409, D39 mục 7). Vô hiệu hóa, đổi vai trò, đặt lại mật khẩu đều có hộp thoại xác nhận |
| [FE][FR-CLASS-01] Giao diện xếp trẻ vào lớp + gán giáo viên chủ nhiệm | Chờ Giang (FR-CLASS-01). Tạo, sửa, lưu trữ lớp thuộc thẻ `[FE][FR-CLASS-03]`. Danh sách trẻ chỉ hiện họ tên, ngày sinh, lớp hiện tại (D45). Xếp sai nhóm tuổi thì hiện nguyên message từ backend |
| [FE][FR-CLASS-02] Giao diện phân công giáo viên phụ | Chờ Lead (`[FR-CLASS-02]`). Trên màn hình xếp lớp và GVCN: mỗi lớp hiện GVCN và danh sách giáo viên phụ (`assistantTeachers` của `GET /api/classes`). Nút sửa mở hộp chọn nhiều giáo viên (tài khoản vai trò Giáo viên từ `GET /api/users`, bỏ GVCN của lớp), lưu bằng `PUT /api/classes/{id}/assistant-teachers` gửi **toàn bộ** danh sách; bỏ hết thì gửi `[]`. 409 (tài khoản chưa có hồ sơ giáo viên hoặc đang là GVCN) thì hiện nguyên message từ backend. Giáo viên phụ bị vô hiệu hóa sau khi gán vẫn có trong `assistantTeachers`, mà giữ họ trong danh sách gửi lên thì bị 409 với message chung: đánh dấu họ (đối chiếu `isActive` từ `GET /api/users`) để Admin gỡ ra. `PUT .../homeroom-teacher` có thêm 409 khi chọn người đang là giáo viên phụ của lớp; hộp gán GVCN hiện nguyên message |
| [FE][FR-COMPLAINT-02] Ban giám hiệu xử lý phản ánh + xem thông báo | Chờ Lead (`[FR-COMPLAINT-01, FR-COMPLAINT-02]`). Mục mới trên menu Admin: danh sách `GET /api/complaints?status=&page=&pageSize=`, lọc theo trạng thái (mặc định Mới), mỗi phản ánh hiện họ tên trẻ, lớp, phụ huynh gửi, nội dung, trạng thái tiếng Việt. Nút "Đang xử lý" và "Đã xử lý" (ô kết quả bắt buộc, ≤ 2000 ký tự, hộp thoại xác nhận vì không đổi lại được) gọi `PUT /api/complaints/{id}/handling`. Thêm trang thông báo cho Admin dùng `GET /api/notifications` (FR-NOTI-04). 409 thì tải lại danh sách |
| **[FE] Chuyển ba hộp thoại Admin sang React Hook Form** | **Không phụ thuộc ai — làm ngay.** `AssignClassModal`, `AssignHomeroomTeacherModal` và `ChangeRoleModal` đang giữ giá trị form bằng `useState`, chưa đúng D12. Chuyển sang React Hook Form như các hộp thoại còn lại của Admin, giữ nguyên giao diện, message lỗi và cách gọi API |
| [FR-DASH-04] Thống kê doanh thu | Tổng thu **tháng hiện tại** + số hóa đơn chưa thanh toán. Lấy số liệu bằng `ITuitionService.GetRevenueReportAsync()` (FR-TUITION-03, đã có, cùng nguồn với `GET /api/revenue-reports/current`), không tự tính lại. Hiển thị kỳ bằng `year`/`month`, không lấy `periodEndUtc` làm "đến ngày". Không có nút xuất file: xuất Excel/PDF chỉ dành cho Kế toán (FR-TUITION-04) |
| [FE][FR-CLASS-03] Giao diện quản lý lớp theo khối | Chờ Đức (`[FR-CLASS-03]`); dựng trước bằng dữ liệu giả theo hợp đồng API từ 25/11. Hạn 02/12. Màn hình Lớp và giáo viên nhóm lớp theo 3 khối (`GET /api/grade-levels`), mỗi thẻ lớp hiện tên, số trẻ, sĩ số, GVCN, giáo viên phụ. Nút tạo lớp (chọn khối, nhập tên), sửa lớp, lưu trữ lớp (hộp thoại xác nhận vì không mở lại được). Không có nút xóa lớp hay sửa khối. 409 thì hiện nguyên message từ backend |
| [FE][FR-CLASS-04] Giao diện sĩ số lớp | Chờ Đức (`[FR-CLASS-04]`). Hạn 02/12. Ô sĩ số tối thiểu, tối đa trong form tạo/sửa lớp, để trống là không giới hạn. Thẻ lớp dưới sĩ số tối thiểu hiện cảnh báo, không khóa nút xếp hay gỡ trẻ. Xếp vào lớp đã đủ thì hiện nguyên message 409 |
| [FR-DASH-02/03] Thống kê theo khối | Chờ Đức (migration khối lớp). Hạn 02/12. Sửa backend và giao diện dashboard: số trẻ và tỷ lệ có mặt tháng hiện tại tách theo 3 khối thay vì theo lớp; trẻ và điểm danh tính vào khối của lớp hiện tại (D39 mục 12). Vẫn chỉ số liệu tổng hợp (AC-DASH-06) |
| [FE][FR-ATT-04] Admin xem trẻ vắng không phép cần xử lý | Chờ Lead (`[FR-ATT-04]`, 23/11). Hạn 30/11. Mục mới trên menu Admin, chỉ hôm nay: họ tên trẻ, lớp, các lần liên hệ; không có nút ghi |
| [FE] Xếp nhiều trẻ vào một lớp | Chờ Đức (`[KT] Xếp nhiều trẻ vào một lớp`, 01/12). Hạn 03/12. Trên màn hình xếp lớp: chọn nhiều trẻ chưa xếp lớp, chọn một lớp, hộp thoại xác nhận; 400, 409 hiện nguyên message, không trẻ nào được xếp |
| [Test] Postman cảnh báo và hàng loạt | Chờ các thẻ backend của đợt. Hạn 03/12. Thêm request cho thành phần gây dị ứng, cảnh báo, xác nhận, vắng không phép, bốn route hàng loạt, theo AC-ATT-11 … AC-ATT-15, AC-HEALTH-19 … AC-HEALTH-23, AC-MENU-04, AC-MENU-05, AC-TUITION-28, AC-TUITION-29, AC-TUITION-30, AC-CLASS-13. Dữ liệu ghi dùng trẻ `[TEST]` |
| [Test] Kịch bản dị ứng, vắng không phép, hàng loạt | Chờ giao diện của Tiền và Trang. Hạn 04/12. Giáo viên: cảnh báo đỏ, xác nhận, thực đơn đổi phải xác nhận lại, vắng không phép gọi người đón; Kế toán: thực đơn có thành phần gây dị ứng, lập hóa đơn khối Chồi hai lần; Y tế: ghi thành phần gây dị ứng, cảnh báo tuần; Phụ huynh: nhận thông báo, thấy ngày trùng. Kịch bản Admin do Lead chạy |

---

## 5. Tổng số thẻ

| Người | Số thẻ | Bắt đầu được ngay | Chờ người khác |
| :---- | ----: | ----: | ----: |
| Lead ⚫ | 19 | 10 | 9 |
| Đức 🔵 | 32 | 20 | 12 |
| Giang 🟢 | 25 | 20 | 5 |
| Tiền 🟡 | 16 | 3 | 13 |
| Trang 🔴 | 20 | 2 | 18 |
| Tiên 🟣 | 23 | 5 | 18 |
| **Tổng** | **135** | **60** | **75** |

Lead có 3 thẻ `[Done]`, 2 thẻ chờ `[KT] Migration bảo mật gộp`, 1 thẻ chờ `[FR-CLASS-02]`, 1 thẻ kiểm thử chờ giao diện Admin của Tiên, 2 thẻ kiểm thử khối lớp chờ Đức và Tiên, 3 thẻ đợt dị ứng và vắng không phép chờ migration của chính Lead hoặc giao diện của Tiên. Đức có 11 thẻ chờ:
hai thẻ lưu ý sức khỏe chờ cột `children.health_notes` của Giang; FR-HEALTH-01, FR-INCIDENT-01 và
FR-MEDIA-01 chờ `INotificationService` của Giang; `[KT] API lớp phụ trách của giáo viên` chờ thẻ KT
giáo viên phụ của Lead; `[KT][D57] Ngân hàng giả lập` chờ thẻ webhook của chính Đức; `[FR-CLASS-03]` và
`[FR-CLASS-04]` chờ migration khối lớp của chính Đức; `[FR-HEALTH-08]`, `[FR-HEALTH-09]` chờ migration thành phần gây dị ứng của Lead, `[KT] Xếp nhiều trẻ vào một lớp` chờ `[FR-CLASS-04]`.

**Thứ tự thẻ thanh toán chuyển khoản** (D21, D57; hạn xếp để người sau không phải chờ):
migration (Giang, 19/11) → API thông tin chuyển khoản (Giang, 22/11) → logic tự đối soát (Giang,
24/11) → webhook (Đức, 24/11, làm song song từ đầu với service giả) → API đối soát (Giang, 27/11) →
ngân hàng giả lập (Đức, 25/11) → hai thẻ giao diện của Trang (28/11, 02/12) → Postman của Tiên (03/12).
Giang và Đức chốt chữ ký `ITuitionService.ReconcileBankTransactionAsync(...)` trước 17/11.

**Thứ tự thẻ khối lớp** (D39 mục 3, 12; hạn chung 10/12): migration (Đức, 25/11) → `[FR-CLASS-03]`
(Đức, 28/11) → `[FR-CLASS-04]` (Đức, 30/11) → ba thẻ giao diện và dashboard của Tiên (02/12, dựng
trước bằng dữ liệu giả từ 25/11) → Postman (Lead, 03/12) → kịch bản Admin (Lead, 04/12). Đức bắt
đầu sau khi xong ngân hàng giả lập. Nếu backend trễ thì ưu tiên `[FR-CLASS-03]` và phần chặn sĩ số
tối đa, cảnh báo sĩ số tối thiểu làm sau cùng.

**Thứ tự thẻ dị ứng, vắng không phép và hàng loạt** (D39 mục 19–21; hạn chung 10/12, chạy song song
với đợt khối lớp): migration (Lead, 20/11) → `[FR-ATT-04]` (Lead, 23/11), `[FR-MENU-03]` (Giang,
24/11) → hàng loạt điểm danh, sức khỏe nhanh (Lead, 25/11), `[FR-TUITION-10]` (Giang, 25/11) →
`[FR-HEALTH-08]` (Đức, 30/11) → `[FR-HEALTH-09]` và xếp nhiều trẻ (Đức, 01/12) → giao diện (29/11, 30/11
cho phần của Lead và Giang, 03/12 cho phần của Đức; dựng bằng dữ liệu giả từ 24/11) → Postman (Tiên,
03/12) → kịch bản (Tiên, Lead, 04/12). Lead làm phần điểm danh dù thuộc module của Đức vì Đức kín
lịch khối lớp tới 30/11; Đức review các PR đó.

---

## 6. Ba vấn đề về tiến độ cần chú ý

**1. Hai bạn Frontend có rất ít thẻ khởi động.** Tiền có 3 thẻ, Trang có 2 thẻ làm được ngay,
phần còn lại chờ backend. Nếu hết các thẻ đó mà backend chưa xong, cho họ làm trước giao diện
tĩnh với dữ liệu giả rồi nối API sau, đừng để ngồi không.

**2. Ba API phía phụ huynh dễ bị bỏ sót.** FR-ATT-02, FR-MEDIA-02 (Đức) và FR-TUITION-05
(Giang) là thẻ backend tương ứng với các màn hình phụ huynh của Trang — thiếu chúng thì Trang
bị chặn.

**3. Tám thẻ kỹ thuật phải làm trước.** `[KT] Migration bảo mật gộp` chặn 2 thẻ khác của Lead;
`[KT] Đặt bucket Storage private` chặn `IFileStorageService` của Đức, mà thẻ này lại chặn
FR-INCIDENT-02, FR-MEDIA-01 và FR-PICKUP-03; `[KT] Thêm cột children.health_notes` của Giang
chặn FR-HEALTH-06 và FR-HEALTH-07 của Đức; `[KT] Migration người đón` của Đức chặn cả 3 thẻ
FR-PICKUP; `[KT] Dựng INotificationService dùng chung` của Giang chặn FR-HEALTH-01, FR-INCIDENT-01
và FR-MEDIA-01 của Đức; `[KT] API danh sách con của phụ huynh` của Giang chặn các màn hình phụ
huynh cần chọn con của Trang (FR-ATT-02, FR-HEALTH-05/FR-INCIDENT-03, FR-PICKUP-03);
`[KT] API danh sách trẻ cho Y tế chọn` của Đức chặn các màn hình Y tế cần chọn trẻ của Tiền
(FR-HEALTH-02/03, FR-HEALTH-04, FR-HEALTH-06). Đừng nhảy cóc.

---

## 7. Quy ước vận hành board

Cách một thẻ đi qua các cột trong một vòng làm việc, kèm lệnh git tương ứng: `team-workflow.md`.

- **Giới hạn việc đang làm:** mỗi người tối đa **2 thẻ** ở cột "Đang làm".
- **Thẻ chỉ được kéo sang "Chờ Review"** khi đã đủ checklist Definition of Done ở
  `onboarding-guide.md` §7.1.
- **Thứ tự ưu tiên theo số người đang chờ:**
  1. `[KT] Migration bảo mật gộp` (Lead) — chặn 2 thẻ bảo mật
  2. `[KT] Đặt bucket Storage private` (Lead) — chặn `IFileStorageService` và 3 thẻ ảnh
  3. `[KT] fullName vào /api/auth/me` (Giang) — Tiền và Trang đều chờ
  4. `[KT] IFileStorageService` (Đức) — chặn FR-INCIDENT-02, FR-MEDIA-01 và FR-PICKUP-03
  5. `[KT] INotificationService` (Giang) — chặn 3 thẻ của Đức, sớm nhất FR-HEALTH-01 hạn 09/10
  6. FR-ATT-01 (Đức) — Tiền và Tiên chờ
  7. FR-STU-01 (Giang) — Trang và Tiên chờ
  8. `[KT] Thêm cột children.health_notes` (Giang) — 2 thẻ của Đức chờ, kéo theo 2 thẻ của Tiền
  9. `[KT] Migration người đón` (Đức) — chặn 3 thẻ FR-PICKUP, kéo theo 2 thẻ giao diện của Tiền và Trang
  10. FR-TUITION-03 (Giang) — Tiên và Trang chờ
  11. `[KT] Migration thanh toán chuyển khoản` (Giang) — chặn mọi thẻ thanh toán chuyển khoản
  12. `[KT] Migration khối lớp và lưu trữ lớp` (Đức) — chặn `[FR-CLASS-03]`, `[FR-CLASS-04]` và ba thẻ của Tiên
  13. `[KT] Migration thành phần gây dị ứng và theo dõi vắng không phép` (Lead) — chặn mọi thẻ dị ứng, vắng không phép và hàng loạt
- **Migration trên DB dùng chung phải được Lead duyệt trước khi chạy** (guide §6). Hiện có
  **mười một** migration được duyệt: thêm `mood` + `temperature_celsius`, migration bảo mật gộp,
  thêm cột `children.health_notes` (thẻ `[KT]` của Giang), migration người đón (thẻ `[KT]`
  của Đức), thêm cột `invoices.description` (thẻ FR-TUITION-02 của Giang), tạo sẵn 3 lớp
  `SeedClasses` (thẻ FR-CLASS-01 của Giang, chỉ thêm dữ liệu), và migration `payments`
  (thẻ FR-TUITION-06 của Giang), bảng `class_teachers` (thẻ FR-CLASS-02 của Lead), bảng `complaints` (thẻ FR-COMPLAINT-01, FR-COMPLAINT-02 của Lead), và migration khối lớp và lưu trữ lớp
  (thẻ `[KT]` của Đức, chỉ thêm bảng và cột, giữ id 3 lớp có sẵn), và migration thành phần gây dị ứng và theo dõi vắng
  không phép (thẻ `[KT]` của Lead, chỉ thêm bảng và cột). Sắp tới: migration thanh toán
  chuyển khoản (thẻ `[KT]` của Giang), gửi script cho Lead duyệt trước 18/11; migration khối lớp
  (Đức), gửi script cho Lead duyệt trước 25/11; migration thành phần gây dị ứng (Lead), chạy 20/11.
- **Thẻ bị chặn quá 3 ngày** → chuyển sang "Chờ quyết định" và báo Lead trong group.
- Mỗi thẻ khi làm xong ghi số PR vào phần bình luận để truy vết lúc báo cáo.

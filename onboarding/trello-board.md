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
| **Chờ Review (PR)** | Đã mở Pull Request vào `develop`, chờ người review backend hoặc frontend |
| **Done** | PR đã merge vào `develop` |

---

## 2. Nhãn (Label) và thành viên

**Theo người:** `Đức` 🔵 · `Giang` 🟢 · `Kiệt` 🟡 · `vinh - lead` 🔴

**Theo tầng** (nhãn thứ hai, để lọc nhanh): `BE` · `FE` · `test` · `docs`

Một thẻ luôn có **đúng 2 nhãn**: một người + một tầng. Lọc theo `BE` là thấy toàn bộ việc
backend bất kể của ai — người review backend lọc `BE`, người review frontend lọc `FE` để theo dõi
tầng của mình.
Mỗi thẻ còn được gán đúng một thành viên là người phụ trách, trùng với nhãn người.

---

## 3. Mẫu thẻ

### 3.1 Tiêu đề

| Tiền tố | Loại thẻ | Ví dụ |
| :---- | :---- | :---- |
| `[FR-XXX-YY]` | Backend của một yêu cầu chức năng | `[FR-ATT-01] Điểm danh vào lớp` |
| `[BE][FR-AUTH-04]` | Backend OTP của Đức | `[BE][FR-AUTH-04] Gửi OTP qua Gmail SMTP và giới hạn tần suất` |
| `[FE][FR-XXX-YY]` | Giao diện của một yêu cầu chức năng | `[FE][FR-ATT-01] Giao diện điểm danh vào lớp` |
| `[FE]` | Giao diện dùng chung (layout, component) | `[FE] Bộ component dùng chung: bảng, form, phân trang, hộp thoại xác nhận` |
| `[KT]` | Việc kỹ thuật không gắn một FR (migration, hạ tầng) | `[KT] Migration người đón` |
| `[Test]` | Kiểm thử | `[Test] Dựng Postman Collection dùng chung` |
| `[Done]` | Việc đã xong trước khi dựng board | `[Done] CORS + rate limit login` |

### 3.2 Mô tả

```
**Người phụ trách:** <tên> · **Tầng:** <BE | FE | test | docs>
**Hạn:** 23:59 ngày <dd/mm/yyyy>
**Màn hình:** SCR-XXX-NN — đặc tả ở `docs/frontend/ui-screens.md`

**Tiêu chí nghiệm thu:** AC-XXX-YY, ... — chép Cho trước / Khi / Thì từ `acceptance-criteria.md`

**Ghi chú:**
<nội dung cột Ghi chú / Phụ thuộc ở mục 4>
```

Dòng "Tiêu chí nghiệm thu" chỉ có ở thẻ mà mục 4 ghi mã AC. Thẻ `[Done]` không có dòng hạn.

Dòng "Màn hình" chỉ có ở thẻ giao diện, kể cả ba thẻ dashboard. Bố cục, API, trạng thái và hành vi
của màn hình nằm ở `frontend/ui-screens.md` theo mã SCR, không chép vào thẻ; "Ghi chú" của thẻ giao
diện chỉ ghi phụ thuộc (API nào đã có, còn chờ ai). Đổi hành vi một màn hình thì sửa
`ui-screens.md`, không sửa thẻ.

### 3.3 Checklist "Definition of Done"

Mỗi thẻ frontend, dashboard, #218–#221 và thẻ `[KT] Đặt bucket Storage sang private` có đúng một checklist **Definition of Done**. Thẻ backend do Lead cập nhật, thẻ gửi connection string, các thẻ kiểm thử khác và thẻ `[Done]` không có checklist.

**OTP email:** #217 dùng 9 mục frontend. Mỗi thẻ #218–#220 có 7 mục gồm 3 mục riêng trong bảng phân công của Đức và 4 mục chung (giữ bí mật và duyệt package, build 0 cảnh báo, ghi kết quả theo AC, mở PR vào `develop` và ghi số PR). #221 có 5 mục kiểm thử ở bảng của Đức.

**Danh sách backend (11 mục)** — phần backend của ba thẻ dashboard dùng 10 mục đầu (xem dưới):

- [ ] DTO request/response (record, không dùng Entity làm DTO)
- [ ] Validator FluentValidation, message tiếng Việt
- [ ] Repository + Service (chỉ Repository gọi DbContext)
- [ ] Controller khai báo vai trò bằng hằng số với endpoint cần JWT. Phân biệt các endpoint không cần phiên theo D20 và D21.
- [ ] Đăng ký DI đủ Repository + Service + Validator
- [ ] Kiểm tra phạm vi dữ liệu nếu đụng một trẻ/lớp cụ thể (404 khi ngoài phạm vi)
- [ ] Đụng tài khoản / vai trò / liên kết phụ huynh–trẻ / tiền: ghi security_events (D50)
- [ ] Postman: 1 case đúng + 1 case validate lỗi + 1 case sai vai trò
- [ ] Response đúng ApiResponse<T>, status code đúng api-conventions §4
- [ ] dotnet build sạch 0 warning
- [ ] Mở PR vào develop, ghi số PR vào bình luận của thẻ

**Thẻ frontend (9 mục):**

- [ ] Gọi API qua apiClient dùng chung
- [ ] Đọc lỗi bằng toApiError(), hiện message tiếng Việt từ backend
- [ ] React Hook Form cho mọi form (D12), TanStack Query cho đọc/ghi (D13)
- [ ] Đủ 3 trạng thái: đang tải / lỗi / rỗng (AC-NFR-04)
- [ ] Ảnh: xin URL qua API, xử lý URL hết hạn (D53)
- [ ] Responsive desktop + điện thoại (AC-NFR-03)
- [ ] Kiểm tay theo checklist testing-strategy.md §3.3, ghi kết quả theo mã AC trong PR
- [ ] npm run build sạch
- [ ] Mở PR vào develop, ghi số PR vào bình luận của thẻ

**Thẻ `[KT] Đặt bucket Storage sang private` (5 mục)** — cấu hình trên Supabase, không có code
nên không có PR:

- [ ] Làm đúng phạm vi ghi ở trên, không thêm package mới (D35)
- [ ] Migration trên DB dùng chung: Lead duyệt trước khi chạy (nếu thẻ có migration)
- [ ] Không commit secret (service key, connection string, Jwt:Key)
- [ ] Bucket ở chế độ private: mở thẳng đường dẫn file không xem được ảnh (D53)
- [ ] Gửi service key riêng cho từng thành viên chạy backend, ghi vào bình luận của thẻ ngày đã gửi

Ba thẻ dashboard của Giang (`[FR-DASH-01/02]`, `[FR-DASH-03]`, `[FR-DASH-04]`)
làm cả backend lẫn giao diện nên có **18 mục**: 10 mục đầu của danh sách backend, rồi 7 mục
frontend (bỏ mục ảnh vì dashboard không có ảnh), cuối cùng là mục mở PR.

Mục "Kiểm tay theo checklist testing-strategy.md §3.3" thêm ngày 17/10/2026, sau khi có
`testing/testing-strategy.md`. Đã thêm vào checklist của mọi thẻ frontend và dashboard chưa xong;
thẻ đã xong trước ngày đó giữ checklist cũ.

Mục nào không áp dụng cho thẻ (ví dụ thẻ không đụng dữ liệu một trẻ cụ thể) thì vẫn tick, và ghi
"không áp dụng" trong mô tả PR. Kiểm tra giới hạn đăng nhập, webhook và OTP theo D54.

### 3.4 Thẻ backend

Giang làm dashboard qua PR. Đức làm trực tiếp backend Project-SE310 trên `feature/be-auth-otp` cho đúng #218, #219 và #220. Lead duyệt PR, chỉ #218 cho phép tạo migration và phải có Lead duyệt SQL, chạy và kiểm tra trên DB chung trước khi Done. #221 chỉ kiểm thử. Xem `team-workflow.md` mục 3.4.

Các thẻ backend còn lại, ngoài thẻ cấu hình bucket, theo quy trình sau.

- Thẻ backend có tiêu đề, người phụ trách, hạn và ghi chú như ở mục 4, không có checklist.
- Thẻ sang thẳng **Done** khi code của thẻ đã vào `develop` qua commit `chore: cập nhật backend`;
  thẻ có migration thì sang **Done** khi migration đã chạy lên database. Bình luận hash commit đó
  vào thẻ.
- `[KT] Đặt bucket Storage sang private` là cấu hình trên Supabase của repo này, có checklist
  riêng ở mục 3.3.

---

## 4. Thẻ theo người

### 🔴 Lead — Dựng dự án, xác thực, bảo mật nền, giao diện Kế toán, Postman (**31 thẻ**)

#### Dựng dự án

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| [Done] Dựng repo GitHub SE310 | — | Repo `Project-SE310`: nhánh mặc định `develop` được bảo vệ (bắt buộc pull request, code owner duyệt, cấm force push và xóa nhánh), chỉ cho merge commit. `CODEOWNERS`: backend do Vinh hoặc Đức duyệt, frontend do Giang hoặc Kiệt duyệt |
| [Done] Tạo repo tài liệu SE310 | — | Repo private `Project-SE310-docs`, clone vào thư mục `docs/` của repo mã nguồn (`onboarding-guide.md` §3.1) |
| [Done] Dựng board Trello SE310 | — | 5 cột, nhãn theo người và theo tầng (mục 2), thẻ theo mục 4 |
| [Done] Tạo database SE310 trên Supabase | — | Project `Project-SE310` (Singapore). Đã chạy 5 migration hiện có, bật RLS cho mọi bảng, Data API không mở schema nào; tài khoản Admin đã được seed |
| [KT] Gửi connection string và khóa JWT cho nhóm | — | Gửi riêng từng người, Giang trước; không gửi vào nhóm chung, không đưa vào repo. Mỗi người `git pull` nhánh `develop`, kiểm `dotnet user-secrets list` trống rồi mới đặt secret (`onboarding-guide.md` §3.3) |

#### Backend và hạ tầng

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| [Done] FR-AUTH-01/02 Đăng nhập JWT + phân quyền theo vai trò | AC-AUTH-01, AC-AUTH-02 | Đã xong |
| [Done] CORS + rate limit login | AC-AUTH-04, AC-SEC-07 | Đã xong |
| [Done] Ghi D48–D56 vào `DECISIONS.md` và cập nhật 8 tài liệu | — | Đã xong |
| **[KT] Migration bảo mật gộp** | — | **Chặn 2 thẻ `[FR-AUTH-03]` và `[KT] Ghi security_events` bên dưới — làm trước.** Một migration duy nhất gồm: cột `users.token_version`, bảng `security_events`, các CHECK của D51 trên **cột đang có** (`attendances.status`, `mood`, nhiệt độ, chiều cao, cân nặng, `invoices.status`, `amount`, khoảng tuổi của lớp, `event_type`), và đổi `OnDelete` sang `Restrict` cho mọi FK bắt buộc đang có (D37). CHECK và FK của cột mới (`pickups`, `registered_pickup_persons`, `payments`) nằm trong migration của thẻ thêm cột đó, không làm ở đây. Lead duyệt trước khi chạy trên DB dùng chung |
| **[KT] Đặt bucket Storage sang private** | — | **Làm trước khi `IFileStorageService` của Đức vào `develop`.** Bucket trên Supabase của repo này đặt private + cấp service key cho backend (D53). Không có service key nào ra tới frontend |
| [FR-AUTH-03] API đăng xuất + thu hồi token | AC-AUTH-08 | `POST /api/auth/logout` tăng `token_version`; `ActiveUserMiddleware` so `tv` trong token với DB — thêm 1 cột vào câu query đã có, không thêm truy vấn mới (D48) |
| [KT] Ghi `security_events` — service + 3 sự kiện Auth | AC-SEC-15 | Service dùng chung; Lead ghi `login_succeeded`, `login_failed`, `logout`. Lỗi khi ghi thì log Serilog và đi tiếp, **không** chặn nghiệp vụ (D50) |
| [KT] Middleware header bảo mật | AC-SEC-13, AC-SEC-14 | Hai header `X-Content-Type-Options: nosniff` và `X-Frame-Options: DENY` (D55); giữ `UseHttpsRedirection` (D56). **Không chờ migration** |
| **[KT] API Y tế xem ảnh sự cố** | AC-HEALTH-18 | Bổ sung cho FR-HEALTH-04 (D39 mục 9). (1) Mở `GET /api/incidents/{id}` cho Y tế, cùng route với Giáo viên (`Roles.Teacher + "," + Roles.Medical` như `NotificationsController`): Y tế mở được sự cố của mọi trẻ trong trường, chỉ sự cố không tồn tại mới **404**; Giáo viên giữ phạm vi lớp chủ nhiệm; Admin, Kế toán, Phụ huynh → **403**. Response giữ nguyên `IncidentResponse`, ảnh ký URL hạn 60 phút như phía Giáo viên (D53). (2) Mỗi phần tử `Incident` của `GET /api/school-children/{childId}/health-history` thêm `photoCount`, đếm `incident_photos`; lịch sử **không** ký URL. Không migration, không sinh thông báo, không thêm lớp hay người ghi nhận vào response (D45). **Chặn phần ảnh của `[FE][FR-HEALTH-04]` (Kiệt)** |
| **[FR-CLASS-02] API phân công giáo viên phụ + migration `class_teachers`** | AC-CLASS-05 | **Chặn `[KT] Mở phạm vi giáo viên cho giáo viên phụ` và `[FE][FR-CLASS-02]` của Giang.** Migration: bảng `class_teachers` (`class_id`, `teacher_id`), khóa chính gồm hai cột, FK `Restrict`, index `teacher_id`; bật RLS ngay sau khi chạy. `PUT /api/classes/{id}/assistant-teachers`, chỉ Admin, gửi `{ teacherUserIds: [...] }` là **toàn bộ** danh sách (rỗng = gỡ hết, không có `DELETE`); id trùng → **400**, lớp không tồn tại → **404**, tài khoản không phải giáo viên đang hoạt động có hồ sơ hoặc đang là GVCN của lớp → **409**. `PUT .../homeroom-teacher` gán GVCN cho người đang là giáo viên phụ của lớp → **409**. `GET /api/classes` thêm `assistantTeachers: [{ userId, fullName }]` (D39 mục 3, D45). Không ghi `security_events` |
| [KT] Mở phạm vi giáo viên cho giáo viên phụ | AC-CLASS-06 | Chờ `[FR-CLASS-02]`. "Lớp mình" thành lớp mình là GVCN **hoặc** giáo viên phụ (D40 mục 2), ở mọi truy vấn phạm vi của `AttendanceRepository`, `PickupRepository`, `HealthRepository`, `IncidentRepository`, `MediaRepository` (`FindHomeroomClassAsync` của FR-MEDIA-01). Gom điều kiện vào một biểu thức dùng chung ở Infrastructure thay vì sửa từng chỗ. Route giữ nguyên tên (`homeroom-children`, ...), không thêm message lỗi, ngoài phạm vi vẫn **404**. Bản ghi lưu người ghi nhận là giáo viên đã tạo: 5 chỗ ở Service đang lấy người ghi nhận từ GVCN của lớp (`child.Class!.HomeroomTeacherId!.Value` trong `AttendanceService`, `HealthService`, `IncidentService`, `PickupService`; `homeroomClass.HomeroomTeacherId!.Value` trong `MediaService`) phải đổi sang hồ sơ `teachers` của `sub`; nếu không, bản ghi của giáo viên phụ mang tên GVCN (sai AC-CLASS-06 (a)) và lớp có giáo viên phụ mà chưa có GVCN trả 500 |
| **[FR-COMPLAINT-01, FR-COMPLAINT-02] API phản ánh + migration `complaints`** | AC-COMPLAINT-01, AC-COMPLAINT-02, AC-COMPLAINT-03, AC-COMPLAINT-04 | **Chặn `[FE][FR-COMPLAINT-01]` của Kiệt và `[FE][FR-COMPLAINT-02]` của Giang.** Migration: bảng `complaints` (`child_id`, `submitted_by_user_id`, `handled_by_user_id`, `content`, `status`, `resolution`, `created_at`, `resolved_at`), CHECK `status` và kết quả khi `Resolved` (D51), FK `Restrict`, index `child_id`, `status`; bật RLS ngay sau khi chạy; hằng số `ComplaintStatuses`. Phụ huynh: `POST`/`GET /api/children/{childId}/complaints`, lọc `child_guardians` theo `sub`, ngoài phạm vi → **404**. Admin: `GET /api/complaints?status=&page=&pageSize=` (khuôn phân trang §2.1), `PUT /api/complaints/{id}/handling` gửi `{ status, resolution }`; `Resolved` thiếu kết quả → **400**, đã `Resolved` → **409**. Thông báo qua `INotificationService`: phản ánh mới → mọi Admin đang hoạt động, xử lý xong → phụ huynh đã gửi; `GET /api/notifications` mở thêm cho Admin (FR-NOTI-04, AC-NOTI-05). Giáo viên, Kế toán, Y tế gọi → **403** (D39 mục 18) |
| **[KT] Migration thành phần gây dị ứng và theo dõi vắng không phép** | — | **Hạn 27/11. Chặn mọi thẻ dị ứng, vắng không phép và hàng loạt.** Bảng `allergens` (10 thành phần gây dị ứng của D39 mục 19), `child_allergens`, `menu_entry_allergens`, `allergy_acknowledgements`, `absence_follow_ups` (CHECK `outcome`, D51), cột `menu_entries.updated_at`; bật RLS ngay khi tạo bảng. Lead duyệt script SQL rồi chạy lên database của repo này |
| [FR-ATT-04] Theo dõi vắng không phép | AC-ATT-12, AC-ATT-13, AC-ATT-14, AC-ATT-15 | **Hạn 27/11.** Điểm danh vắng không phép báo phụ huynh; giáo viên xem trẻ vắng không phép hôm nay kèm người đón và ghi kết quả liên hệ; không liên lạc được báo mọi Admin; Admin xem danh sách cần xử lý, từ 10:00 thêm trẻ chưa liên hệ (D39 mục 20) |
| [KT] Điểm danh và sức khỏe nhanh hàng loạt | AC-ATT-11, AC-HEALTH-19 | **Hạn 27/11.** `POST /api/attendances/batch`, `POST /api/quick-health-statuses/batch` theo `api-conventions.md` §2.3, tối đa 50 dòng (D39 mục 21) |

#### Giao diện Kế toán và kiểm thử

| Thẻ | Phụ thuộc |
| :---- | :---- |
| [FE][FR-STU-01/02] Giao diện hồ sơ trẻ + liên kết phụ huynh | SCR-ACC-04. API đã có |
| [FE][FR-TEACHER-01] Giao diện hồ sơ giáo viên | SCR-ACC-05. API đã có |
| [FE][FR-TUITION-01/02/06] Giao diện học phí + hóa đơn + ghi nhận thanh toán | SCR-ACC-02. API đã có |
| [FE][FR-NOTI-03] Kế toán phát thông báo nghỉ học | SCR-ACC-07. API đã có |
| [FE][FR-MENU-01] Giao diện thực đơn tuần cho Kế toán (tạo/sửa) | SCR-ACC-06. API đã có |
| [FE][FR-TUITION-03/04] Kế toán xem + xuất báo cáo doanh thu | SCR-ACC-03. API đã có. Thư viện xuất Excel/PDF là package mới, hỏi Lead trước (D35) |
| [FE][FR-TUITION-09] Giao diện đối soát chuyển khoản | SCR-ACC-08, trên `feature/fe-accounting`. **Hạn 02/12.** Chờ `[FR-TUITION-09]` của Giang (27/11); dựng với dữ liệu giả trước. Cột mã thanh toán ở SCR-ACC-02 chờ `[FR-TUITION-07]` (22/11). Thêm câu nhắc kiểm tra đối soát trước khi ghi nhận chuyển khoản tay ở SCR-ACC-02 |
| **[Test] Dựng Postman Collection dùng chung** | **Làm ngay, không phụ thuộc ai.** Bắt đầu từ 2 request Auth đã chạy được |
| [Test] Kịch bản người dùng — Y tế / Phụ huynh | Chạy song song khi Đức và Giang xong từng module. Nhớ test cả 3 luồng phụ huynh xem trẻ khác → phải ra **404**. Với lưu ý sức khỏe: Kế toán không thấy, giáo viên lớp khác ra **404**, chỉ Y tế sửa được; tạo sự cố thì Y tế đang hoạt động nhận thông báo, Y tế bị vô hiệu hóa thì không |
| [FE][FR-MENU-03] Thực đơn tuần có dị nguyên | SCR-ACC-06. **Hạn 29/11.** Chờ `[FR-MENU-03]` vào `develop` (27/11); dựng trước bằng dữ liệu giả từ 24/11 |
| [FE][FR-TUITION-10] Lập hóa đơn hàng loạt | SCR-ACC-02. **Hạn 29/11.** Chờ `[FR-TUITION-10]` vào `develop` (27/11); dựng trước bằng dữ liệu giả từ 24/11. Danh sách lớp để chọn phạm vi lấy từ `GET /api/classes` (AC-TUITION-30) |

### 🔵 Đức — Backend Giáo viên + Y tế, webhook thanh toán, quản lý lớp theo khối, dị ứng, OTP email, kiểm thử (**43 thẻ**)

#### Backend

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| [BE][FR-AUTH-04] Migration và trạng thái tài khoản chờ kích hoạt | AC-AUTH-09, AC-AUTH-12, AC-AUTH-13 | [#218](https://trello.com/c/5eLqHHdX) · Kiểm tra ràng buộc và ba trạng thái tài khoản. Giữ liên kết trẻ và bảo vệ dữ liệu demo. Sinh SQL gửi Lead duyệt (D20, D48, D50, D51). |
| [BE][FR-AUTH-04] Gửi OTP qua Gmail SMTP và giới hạn tần suất | AC-AUTH-10..12 | [#219](https://trello.com/c/6XmEwWbx) · Sau #218. Kiểm tra gửi thư, mã cũ, hạn và số lần thử. Kiểm hạn mức email/IP, lỗi SMTP và xác minh đồng thời. Bảo vệ mã và khóa (D20, D54). |
| [BE][FR-AUTH-04] API kích hoạt, khôi phục, đổi mật khẩu, đổi email và giới hạn quyền Admin | AC-AUTH-09..13 | [#220](https://trello.com/c/dVM98Yzr) · Sau #218, #219. Kiểm các endpoint tự quản. Kiểm quyền Admin, liên kết trẻ, thu hồi phiên và D50. Gửi thay đổi API và ca Postman cho Lead cập nhật tài liệu, bàn giao cho Giang (#217). |
| [Done] Migration thêm `mood` + `temperature_celsius` | — | Đã áp lên Supabase. Hằng số `HealthMoods` (4 giá trị) đã có trong `NhaTre.Domain.Constants` — dùng lại, đừng gõ chuỗi tay |
| **[KT] Dựng `IFileStorageService` + hiện thực Supabase Storage** | AC-SEC-12 | **Làm TRƯỚC FR-INCIDENT-02, FR-MEDIA-01 và FR-PICKUP-03.** Bucket đã đặt private (thẻ của Lead), nên service phải có thêm `GetSignedUrlAsync` cấp URL ký hạn **60 phút**, và `DeleteAsync` để xóa ảnh khuôn mặt cũ khi phụ huynh thay (D24); không trả đường dẫn file thô ra ngoài (D53) |
| [FR-ATT-01] Điểm danh vào lớp | AC-ATT-01, AC-ATT-02, AC-ATT-10 | Trạng thái `Present`/`AbsentExcused`/`AbsentUnexcused` (D23) — validator chặn, DB cũng có CHECK (D51). Unique (`child_id`,`attendance_date`) → điểm danh trùng trả **409**. DTO **không** có ngày hay giờ: `attendance_date` = hôm nay theo `Asia/Ho_Chi_Minh`, `check_in_time` = giờ server (D23) |
| [FR-ATT-02] API phụ huynh xem lịch sử điểm danh | AC-ATT-03, AC-ATT-04 | Lọc theo `child_guardians`; xem trẻ khác → trả **404** |
| [FR-ATT-03] API giáo viên xem lịch sử điểm danh lớp mình | AC-ATT-08, AC-ATT-09 | Phạm vi lấy từ `classes.homeroom_teacher_id`, **không** từ `classId` client gửi; lớp khác → **404** |
| **[KT] Migration người đón** | — | **Làm trước 3 thẻ FR-PICKUP.** `registered_pickup_persons` thêm `priority`, `relationship`, `phone_number`, `citizen_id_number`, `face_photo_reference`, `consent_confirmed_at`, `consent_confirmed_by_user_id` (FK RESTRICT tới `users`) + UNIQUE (`child_id`,`priority`) + CHECK `priority`; `pickups` bỏ `pickup_person_id`, thêm `pickup_method`, `picker_full_name`, `confirmed_by_name` + 2 CHECK (D24, D51). Hằng số `PickupMethods`. Dữ liệu người đón thử nghiệm hiện có chỉ có họ tên, không thỏa cột NOT NULL mới — Lead duyệt cách xử lý trước khi chạy |
| [FR-PICKUP-01] Điểm danh đón về | AC-PICKUP-01, AC-PICKUP-04, AC-PICKUP-09, AC-PICKUP-14, AC-PICKUP-16 | Unique theo `attendance_id` → mỗi bản điểm danh 1 lần đón. Chỉ trẻ có điểm danh hôm nay `Present`; trẻ vắng → **409**. Nhận `pickupMethod` + `pickupPersonId` (người đón hoặc người xác nhận) + `pickerFullName` (chỉ khi `PhoneConfirmed`). Nạp người đón, so `child_id` với bản điểm danh, rồi **chép họ tên** — không nhận họ tên từ client khi `Primary`/`Backup`. Trẻ chưa có người đón chính → **409** |
| [FR-PICKUP-02] API giáo viên xem thông tin người đón để xác minh | AC-PICKUP-02, AC-PICKUP-05, AC-PICKUP-06 | Trả người đón chính trước, dự phòng sau: họ tên, mối liên hệ, SĐT, CCCD, URL ký hạn 60 phút của ảnh khuôn mặt (D24, D53), kèm `priority` (1 chính, 2 dự phòng) để giao diện gửi đúng `pickupMethod`. Chỉ trẻ lớp mình, lớp khác → **404**. Làm kèm `GET /api/pickups?date=`: chỉ Giáo viên, lọc theo lớp chủ nhiệm ngay trong truy vấn như FR-ATT-03, trả danh sách `PickupResponse` của ngày đó; thiếu `date` → **400** |
| [FR-PICKUP-03] API phụ huynh quản lý người đón (FE do Kiệt làm) | AC-PICKUP-03, AC-PICKUP-07, AC-PICKUP-08, AC-PICKUP-10, AC-PICKUP-11, AC-PICKUP-12, AC-PICKUP-13, AC-PICKUP-15 | Route `api/children/{childId}/pickup-persons`, cùng tên tài nguyên với route của giáo viên `api/homeroom-children/{childId}/pickup-persons` (FR-PICKUP-02). Multipart: 4 trường + đúng 1 ảnh (bắt buộc khi thêm, tùy chọn khi sửa) + `consentConfirmed` phải là `true` ở mọi lần thêm/sửa, thiếu → **400**. `consent_confirmed_at` = giờ server, `consent_confirmed_by_user_id` = `sub`, không nhận từ client. SĐT 10 số bắt đầu bằng 0, CCCD 12 số. Người dự phòng cần người chính và khác CCCD → **409**. Người chính không xóa được; xóa người dự phòng hoặc thay ảnh thì xóa file cũ trên Storage (dùng `DeleteAsync` của `IFileStorageService`). Không log CCCD/SĐT |
| [FR-HEALTH-01] Ghi nhận sức khỏe nhanh | AC-HEALTH-01, AC-HEALTH-05, AC-NOTI-04 | `Mood` dùng `HealthMoods.IsValid()`, `TemperatureCelsius` nullable (30–45 °C), `Notes` bắt buộc. DB có CHECK cho cả hai (D51). Lưu xong gọi `INotificationService` (thẻ `[KT]` của Giang) gửi phụ huynh của trẻ, không gửi Y tế (D39 mục 6) |
| [FR-HEALTH-02] Theo dõi chiều cao | AC-HEALTH-02, AC-HEALTH-07 | Ít nhất 1 trong 2 giá trị cao/nặng. Miền hợp lệ: cao 0–200 cm (D51) |
| [FR-HEALTH-03] Theo dõi cân nặng | AC-HEALTH-03 | Chung bảng `growth_measurements`. Miền hợp lệ: nặng 0–100 kg (D51) |
| **[KT] API danh sách trẻ cho Y tế chọn** | AC-HEALTH-13 (câu cuối) | **Chặn các màn hình Y tế của Kiệt** (`[FE][FR-HEALTH-02/03]`, `[FE][FR-HEALTH-04]`, `[FE][FR-HEALTH-06, FR-NOTI-02]`). Làm **trước FR-HEALTH-04**; FR-HEALTH-04 và FR-HEALTH-06 dùng lại, không viết lại. Chỉ Y tế, vai trò khác → **403**. Trẻ toàn trường, không lọc theo lớp (D43 mục 2). Trả `id`, `fullName`, `dateOfBirth` (để phân biệt trẻ trùng tên), `healthNotes` (rỗng hoặc chỉ khoảng trắng → `null` như FR-HEALTH-07); **không** kèm lớp, điểm danh hay ngày nhập học (D40 mục 3, D45). Xếp theo họ tên, không phân trang. Không dùng lại `GET /api/children` của Kế toán vì DTO khác (Kế toán không được thấy `health_notes`) |
| [FR-HEALTH-04] Xem lịch sử sức khỏe/sự cố | AC-HEALTH-04, AC-INCIDENT-04 | `GET /api/school-children/{childId}/health-history`, chỉ Y tế, vai trò khác → **403**; trẻ không tồn tại → **404**. Trả `{ child, items }`: `child` cùng dạng `GET /api/school-children`; `items` gộp **cả 3 nguồn** `incidents` + `quick_health_statuses` + `growth_measurements` (D39 mục 9), mỗi phần tử có `type`, `id`, `occurredAtUtc` rồi đúng các trường của loại đó; mới nhất trước, không phân trang. Chọn trẻ dùng lại `[KT] API danh sách trẻ cho Y tế chọn` |
| [FR-HEALTH-05] API phụ huynh xem sức khỏe của con | AC-HEALTH-10, AC-HEALTH-11, AC-HEALTH-12 | Route riêng `GET /api/children/{childId}/health`, chỉ Phụ huynh, trả `healthNotes`, `quickHealthStatuses`, `growthMeasurements`. Lọc `child_guardians` theo `sub` trong cả ba truy vấn; trẻ ngoài phạm vi/không tồn tại cùng **404**. Mỗi danh sách mới nhất trước, không phân trang; chưa có bản ghi thì rỗng. Route số đo của Y tế giữ nguyên chỉ Y tế; sự cố làm riêng ở FR-INCIDENT-03. Xem [hợp đồng API](../api/parent-health.md) |
| [FR-HEALTH-06] API Y tế ghi lưu ý sức khỏe | AC-HEALTH-13, AC-HEALTH-14, AC-HEALTH-15 | `PUT /api/children/{childId}/health-notes`, chỉ Y tế, vai trò khác → **403**; ghi đè toàn bộ lưu ý. Body `{ healthNotes }` bắt buộc có trường (thiếu → 400); tối đa 1000 ký tự sau trim; rỗng, chỉ khoảng trắng hoặc `null` → lưu `null`. Đây là chỗ chuẩn hóa duy nhất, `HealthService` phía đọc chỉ là chốt chặn. 200 trả trẻ đã sửa, cùng dạng `GET /api/school-children`; trẻ không tồn tại → **404** (D39 mục 14, D45) |
| [FR-HEALTH-07] API giáo viên xem lưu ý sức khỏe trẻ lớp mình | AC-HEALTH-16, AC-HEALTH-17 | Chỉ trả id, họ tên + `health_notes`; id bắt buộc vì đây cũng là danh sách trẻ của lớp cho màn hình điểm danh (D45). Phạm vi từ `classes.homeroom_teacher_id`, lớp khác → **404**. Không trả bản ghi sức khỏe hay sự cố (D45) |
| [FR-INCIDENT-01] Ghi nhận sự cố | AC-INCIDENT-01, AC-NOTI-03 | Người ghi nhận lấy từ phiên đăng nhập, không từ client (D44). Lưu xong thì gọi `INotificationService` (thẻ `[KT]` của Giang) để gửi phụ huynh của trẻ **và** mọi tài khoản Y tế đang hoạt động (D39 mục 6) |
| [FR-INCIDENT-02] Đính ảnh sự cố | AC-INCIDENT-02, AC-INCIDENT-03 | ≤ 5 ảnh/lần, ≤ 5 MB/ảnh, JPEG/PNG — validate ở tầng Api trước khi tới Storage (D39). |
| [FR-INCIDENT-03] API phụ huynh xem sự cố của con | AC-INCIDENT-07, AC-INCIDENT-08 | Lọc theo `child_guardians`; ảnh trả bằng URL ký hạn 60 phút sau khi kiểm phạm vi (D53), **không** trả `file_reference` thô |
| [FR-MEDIA-01] Chia sẻ ảnh hoạt động theo lớp | AC-MEDIA-01 | `POST /api/classes/{classId}/activity-photos`, multipart 1–5 ảnh ở trường `photos`, chỉ Giáo viên. Chỉ ảnh, không video (D22), cùng giới hạn upload với ảnh sự cố. Lớp ngoài phạm vi → **404**, kiểm trước khi upload. 201 trả từng ảnh `id`, `uploadedAtUtc`, `url` ký 60 phút, không kèm `Location` (api-conventions §4, D45). Lưu xong gửi một thông báo cho phụ huynh của lớp (D39 mục 6). Phạm vi giáo viên phụ làm ở `[KT] Mở phạm vi giáo viên cho giáo viên phụ` |
| **[KT] API lớp phụ trách của giáo viên** | AC-MEDIA-01 | Chờ `[KT] Mở phạm vi giáo viên cho giáo viên phụ`. **Chặn `[FE][FR-MEDIA-01]` của Kiệt** (màn hình cần `classId`). `GET /api/homeroom-classes`, chỉ Giáo viên, vai trò khác → **403**. Trả các lớp mình phụ trách (GVCN hoặc giáo viên phụ, D40 mục 2) bằng biểu thức phạm vi chung của thẻ KT, không viết lại điều kiện: `[{ id, name }]`, xếp theo khoảng tuổi như `GET /api/classes`, không phân trang; chưa phụ trách lớp nào → danh sách rỗng. Không kèm khoảng tuổi, giáo viên hay trẻ (D45). Không ghi `security_events` |
| [FR-MEDIA-02] API phụ huynh xem ảnh hoạt động | AC-MEDIA-02, AC-MEDIA-04, AC-SEC-12 | Route theo con: `GET /api/children/{childId}/activity-photos?page=&pageSize=`, chỉ Phụ huynh. Lọc **chỉ con mình** qua `child_guardians`, trả ảnh của lớp con đang thuộc; trẻ không liên kết hoặc id lớp đặt vào chỗ id trẻ → **404**, con chưa xếp lớp → trang rỗng (D39 mục 10). Phân trang khuôn api-conventions §2.1 (mặc định 20, tối đa 100), mới nhất trước. **Không trả `file_reference` thô** — trả URL ký hạn 60 phút sau khi kiểm phạm vi, chỉ cho ảnh của trang đang xem (D53, D45) |
| [FR-TUITION-08] Webhook + kiểm chữ ký HMAC | AC-TUITION-22; chạy lại AC-TUITION-20 đầu-cuối | **Hạn 24/11. Bắt đầu ngay, không chờ migration:** chốt với Giang chữ ký `ITuitionService.ReconcileBankTransactionAsync(...)` trước 17/11, viết controller và bộ lọc với service giả, nối bản thật khi thẻ logic của Giang xong (24/11). **Chặn `[KT][D57] Ngân hàng giả lập`.** `POST /api/bank-webhooks/transactions`, `[AllowAnonymous]`; bộ lọc kiểm `X-Signature` (HMAC-SHA256 hex của nguyên body, bật `EnableBuffering`, so bằng `FixedTimeEquals`) trước action, sai → **401**; body sai → **400**. Khóa `BankWebhook:SecretKey` ≥ 32 byte trong user-secrets, thiếu khóa thì app dừng lúc khởi động. Thêm `WebhookPolicy` 60/phút theo IP (D54). Response 200 chỉ báo đã nhận (D45). Không đụng `TuitionRepository` (module của Giang) |
| [KT][D57] Ngân hàng giả lập | AC-TUITION-27, AC-SEC-04 | **Hạn 25/11.** Sau thẻ webhook của chính Đức; phần ký và gọi HTTP viết được ngay. **Chặn SCR-PAR-10 của `[FE][FR-TUITION-07]` (Kiệt).** `POST /api/mock-bank/transfers` gửi `{ amount, content }`, chỉ Phụ huynh. Chỉ đăng ký khi `IsDevelopment()` **và** `MockBank:Enabled`; ngoài ra 404. Sinh `transactionId`, ký body bằng `BankWebhook:SecretKey`, gọi `MockBank:WebhookUrl` qua `HttpClient` (không gọi thẳng service đối soát); webhook không trả 2xx → **502**. Trả biên lai, không trả kết quả đối soát |
| **[KT] Migration khối lớp và lưu trữ lớp** | — | **Hạn 01/12. Chặn `[FR-CLASS-03]`, `[FR-CLASS-04]` và ba thẻ giao diện lớp, dashboard của Giang.** Bảng `grade_levels` (`id` smallint, `name`, `min_age_months`, `max_age_months`, `sort_order`), tạo sẵn 3 khối id 1–3, CHECK `min_age_months < max_age_months`, bật RLS ngay khi tạo bảng. `classes` thêm `grade_level_id` NOT NULL (FK `Restrict`, D37), `archived_at_utc`, `min_capacity`, `max_capacity` cho phép rỗng, CHECK sĩ số của D51. Gán 3 lớp có sẵn vào 3 khối bằng id cố định, đổi tên thành Mầm 1, Chồi 1, Lá 1. Chỉ thêm bảng và cột, không xóa `classes.min_age_months`, `max_age_months`. Lead duyệt script SQL rồi chạy lên database của repo này |
| [FR-CLASS-03] Admin tạo, sửa, lưu trữ lớp theo khối | AC-CLASS-07, AC-CLASS-08, AC-CLASS-09 | **Hạn 01/12.** `GET /api/grade-levels`; `POST /api/classes`; `PUT /api/classes/{id}`; `POST /api/classes/{id}/archive`, chỉ Admin. Trùng tên kể cả lớp đã lưu trữ, đổi khối hay lưu trữ lớp còn trẻ, thao tác trên lớp đã lưu trữ → **409**. Lưu trữ gỡ GVCN và giáo viên phụ; giáo viên mất phạm vi trên lớp đó. `GET /api/classes` chỉ trả lớp đang hoạt động, thêm khối, số trẻ, sĩ số, vẫn giữ `minAgeMonths`/`maxAgeMonths`. Ảnh của lớp đã lưu trữ được giữ nguyên (D39 mục 3) |
| [FR-CLASS-04] Sĩ số tối thiểu, tối đa của lớp | AC-CLASS-10, AC-CLASS-11, AC-CLASS-12 | **Hạn 01/12.** Xếp vào lớp đã đủ sĩ số tối đa → **409**, hai Admin cùng xếp vào chỗ trống cuối cùng thì chỉ một yêu cầu thành công. Hạ sĩ số tối đa dưới số trẻ đang có → **409**. Sĩ số tối thiểu chỉ để giao diện cảnh báo, không chặn gì |
| [FR-HEALTH-08] Y tế ghi thành phần gây dị ứng của trẻ, phụ huynh xem | AC-HEALTH-20 | **Hạn 02/12.** Y tế thay toàn bộ danh sách thành phần gây dị ứng của trẻ; giáo viên, phụ huynh xem (D39 mục 19) |
| [FR-HEALTH-09] Cảnh báo dị ứng và giáo viên xác nhận | AC-HEALTH-21, AC-HEALTH-22, AC-HEALTH-23 | **Hạn 02/12.** Cảnh báo hôm nay của lớp, xác nhận từng trẻ, xác nhận cũ hết hiệu lực khi thực đơn của ngày đổi; Y tế xem cảnh báo tuần không kèm lớp (D39 mục 19) |
| [KT] Xếp nhiều trẻ vào một lớp | AC-CLASS-13 | **Hạn 02/12.** `PUT /api/class-placements/batch`, tất cả hoặc không theo tuổi và sĩ số (D39 mục 21) |
| [FR-CLASS-03] Tên lớp trùng không phân biệt hoa thường | AC-CLASS-07 | **Hạn 10/12.** Tạo và đổi tên lớp so trùng tên không phân biệt hoa thường, kể cả lớp đã lưu trữ → **409**; đổi tên chỉ khác hoa thường so với tên cũ của chính lớp đó → **200**. Không migration (D39 mục 3) |

#### Kiểm thử

| Thẻ | Ghi chú |
| :---- | :---- |
| [Test][FR-AUTH-04] Kiểm thử OTP email, phân quyền và thu hồi phiên | [#221](https://trello.com/c/NJUTppYC) · Kiểm API sau #220, giao diện sau #217. Năm mục gồm kích hoạt và quyền Admin (AC-AUTH-09, 13), khôi phục và giới hạn OTP (10, 11), đổi thông tin và thu hồi phiên (12), nhật ký và hồi quy nhân sự (AC-SEC-15), ghi kết quả và bằng chứng đã che bí mật. |
| **[Test] Kiểm thử 5 tiêu chí phi chức năng** | **Làm được sớm.** AC-NFR-01 tới AC-NFR-05 — test được ngay trên phần Auth hiện có |
| **[Test] Kiểm thử tiêu chí bảo mật** | AC-AUTH-08 và AC-SEC-11..15. Gồm: dùng lại token sau khi đăng xuất phải ra 401; ghi thẳng DB giá trị sai phải bị CHECK chặn; ghép link ảnh không mở được; hai header bảo mật; 429 khi vượt giới hạn đăng nhập; `security_events` có đủ 9 loại sự kiện |
| [Test] Kịch bản người dùng — Kế toán/Văn phòng | Chạy song song khi Giang xong từng module và Lead xong giao diện Kế toán. Gồm: liên kết/gỡ liên kết phụ huynh rồi kiểm tra phụ huynh thấy/mất dữ liệu con ngay; Kế toán bấm ghi nhận hai lần cho cùng hóa đơn (chỉ 1 thanh toán), rồi phụ huynh thấy hóa đơn đã thanh toán; phát thông báo nghỉ học |
| [Test] Postman nhóm thanh toán chuyển khoản | **Hạn 03/12.** AC-TUITION-17..27. Thêm request theo từng API khi vào `develop`: `[FR-TUITION-07]` (22/11), webhook (24/11), `[FR-TUITION-09]` (27/11), ngân hàng giả lập (25/11). Pre-request script tính HMAC bằng `CryptoJS` có sẵn trong Postman; khóa webhook để ở biến môi trường cục bộ, **không** lưu vào collection dùng chung. Nhóm ghi dữ liệu dùng trẻ `[TEST] Bé Postman` |
| [Test] Kịch bản người dùng — Admin | AC-USER-01 … AC-USER-08, AC-CLASS-01 … AC-CLASS-04, AC-DASH-01 … AC-DASH-06. Chờ Giang (FR-USER, FR-CLASS, giao diện Admin, dashboard). Gồm: tạo, vô hiệu hóa, gửi lại lời mời, chặn đặt mật khẩu thay Phụ huynh; đổi vai trò; Admin tự vô hiệu hóa hay tự đổi vai trò → **409**; xếp trẻ sai nhóm tuổi bị từ chối; dashboard chỉ có số liệu tổng hợp |
| [Test] Postman khối lớp | **Hạn 03/12.** AC-CLASS-07 … AC-CLASS-11. Chờ `[FR-CLASS-03]`, `[FR-CLASS-04]` vào `develop`. Thêm request `GET /api/grade-levels`, `POST /api/classes`, `PUT /api/classes/{id}`, `POST /api/classes/{id}/archive` và các ca 409 mới của `PUT /api/class-placements/{childId}`. Hai kiểm tra đang cố định đúng tên 3 lớp phải sửa thành kiểm theo khối. Lớp tạo để test đặt tên bắt đầu bằng `[TEST]`, xong thì lưu trữ |
| [Test] Postman cảnh báo và hàng loạt | **Hạn 03/12.** AC-ATT-11 … AC-ATT-15, AC-HEALTH-19 … AC-HEALTH-23, AC-MENU-04, AC-MENU-05, AC-TUITION-28, AC-TUITION-29, AC-CLASS-13. Thêm request khi từng API vào `develop` (27/11 và 02/12). Dữ liệu ghi dùng trẻ `[TEST]` |

### 🟢 Giang — Backend Kế toán/Văn phòng + Phụ huynh + Admin, thanh toán chuyển khoản, giao diện Admin, dashboard (**42 thẻ**)

#### Backend

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| **[KT] Bổ sung `fullName` vào `GET /api/auth/me`** | — | **Làm sớm.** Hiện FE hiển thị tên rỗng sau khi reload — chặn phần header của mọi màn hình, cả Kiệt lẫn Lead đều chờ |
| [FR-USER-01] Quản lý tài khoản | AC-USER-01, AC-USER-03, AC-USER-08, AC-SEC-15 | Phụ huynh nhận lời mời, Admin chỉ đặt mật khẩu cho nhân sự chưa tự quản (D20). Chỉ **vô hiệu hóa**, không xóa cứng (D39). Vô hiệu hóa và đặt lại mật khẩu đều phải **tăng `token_version`** và ghi `security_events` (D48, D50). Không vô hiệu hóa chính mình; đếm lại số Admin đang hoạt động trong cùng transaction, về 0 → **409** (D39 mục 7) |
| [FR-USER-02] Quản lý vai trò/phân quyền | AC-USER-02, AC-USER-08, AC-SEC-15 | Phạm vi = **chỉ đổi vai trò** của một user trong 5 vai trò cố định. Đổi vai trò phải **tăng `token_version`** và ghi `role_changed` (D48, D50). Không đổi vai trò chính mình; không hạ Admin đang hoạt động cuối cùng → **409** (D39 mục 7) |
| [FR-CLASS-01] Quản lý lớp theo độ tuổi | AC-CLASS-01, AC-CLASS-02 | Xếp trẻ vào lớp thuộc khối khớp tuổi — 36–48 / 48–60 / 60–72 tháng (D39 mục 3) |
| **[KT] Thêm cột `children.health_notes`** | — | **Chặn 2 thẻ lưu ý sức khỏe của Đức.** Entity `Child` + configuration + migration: `varchar(1000)` cho phép rỗng (D39 mục 14). Migration phải được Lead duyệt trước khi chạy. Chỉ thêm cột, không viết API ghi cột này (thuộc Đức) |
| **[KT] Dựng `INotificationService` dùng chung** | — | **Chặn FR-HEALTH-01 của Đức (hạn 09/10)**, cùng FR-INCIDENT-01, FR-MEDIA-01, FR-TUITION-02 và FR-NOTI-03. Interface và service ở Application, phần đọc/ghi DB ở `NotificationRepository` (Infrastructure), đăng ký DI trong `Program.cs`. Bốn nhóm người nhận: phụ huynh của một trẻ, phụ huynh của một lớp, mọi tài khoản Y tế đang hoạt động, mọi tài khoản Phụ huynh đang hoạt động (D39 mục 6). Module gọi tự soạn nội dung; service chỉ chọn người nhận và ghi `notifications`. Không có API cho client tạo thông báo. Mở PR riêng, không gộp với API xem thông báo |
| [FR-STU-01] Hồ sơ nhập học trẻ | AC-STU-01, AC-STU-02 | Kế toán chỉ ghi họ tên, ngày sinh, ngày nhập học. DTO nhận vào và trả ra **không** có `health_notes` — trường này của Y tế (D39 mục 2, D45). Không thêm cột trạng thái |
| [FR-STU-02] API liên kết phụ huynh–trẻ | AC-STU-03, AC-STU-04, AC-STU-05, AC-STU-06 | Chỉ Kế toán. API tìm tài khoản Phụ huynh đã kích hoạt và đang hoạt động theo họ tên/email, chỉ trả id, họ tên + email (D45); API xem phụ huynh đã liên kết với trẻ. Tạo dòng `child_guardians`: tài khoản không tồn tại, không phải Phụ huynh hoặc đã vô hiệu hóa → **400** cùng một message, trùng → **409**. Gỡ liên kết = xóa dòng (D39 mục 16, D40 mục 1). Tạo và gỡ đều ghi `guardian_link_changed` (target = phụ huynh, `target_reference` = id trẻ, `detail` = `linked`/`unlinked` — D50) |
| **[KT] API danh sách con của phụ huynh** | — | **Chặn các màn hình phụ huynh cần chọn con của Kiệt** (FR-ATT-02, FR-HEALTH-05/FR-INCIDENT-03, FR-PICKUP-03). `GET /api/children/mine`, chỉ Phụ huynh, vai trò khác → **403**; `GET /api/children` của Kế toán giữ nguyên. Trả `id`, `fullName` của các trẻ có liên kết với tài khoản đang đăng nhập trong `child_guardians`, lọc theo `sub` ngay trong truy vấn (BR-SCOPE-01), xếp theo họ tên; không kèm ngày sinh, lớp hay `health_notes` (D45). Chưa liên kết trẻ nào → danh sách rỗng. `ChildrenController` chuyển sang `[Authorize]` ở mức class và `Roles` ở từng action, như `AttendanceController` |
| [FR-TEACHER-01] Hồ sơ giáo viên | AC-TEACHER-01 | Quan hệ 1:1 với `users` |
| [FR-TUITION-01] Quản lý biểu phí | AC-TUITION-01 | **1 mức phí chung toàn trường** (D39) |
| [FR-TUITION-02] Quản lý hóa đơn | AC-TUITION-02, AC-TUITION-13 | `status` chỉ `unpaid`/`paid`; hóa đơn mới luôn `unpaid` do server đặt (BR-TUITION-09). Sửa hóa đơn `paid` → **409** (BR-TUITION-12). Thêm `Invoice.Description` + configuration + migration cột `invoices.description` text not null (bảng đang trống) — Lead duyệt trước khi chạy. Số tiền và mô tả lấy mặc định từ biểu phí rồi chép vào hóa đơn, Kế toán ghi kỳ thu vào mô tả (D39 mục 4). Tạo và sửa xong gọi `INotificationService` gửi phụ huynh của trẻ; sửa sang trẻ khác thì báo cả phụ huynh trẻ cũ (D39 mục 6) |
| [FR-TUITION-03] Báo cáo doanh thu | AC-TUITION-03 | Là nguồn dữ liệu cho dashboard doanh thu (FR-DASH-04) và màn hình báo cáo doanh thu của Kế toán (xem + xuất Excel/PDF ở giao diện) — **ưu tiên làm sớm** |
| [FR-TUITION-05] API phụ huynh xem hóa đơn | AC-TUITION-05, AC-TUITION-07 | Lọc **chỉ con mình** qua `child_guardians`; hóa đơn trẻ khác → **404** |
| [FR-TUITION-06] API ghi nhận thanh toán + migration `payments` | AC-TUITION-06, AC-TUITION-08, AC-TUITION-09, AC-TUITION-10, AC-TUITION-11, AC-TUITION-14, AC-TUITION-15, AC-TUITION-16, AC-SEC-15 | Migration: `payments` thêm `payment_method` (CHECK 2 giá trị `Cash`/`BankTransfer`, hằng số `PaymentMethods`) và `recorded_by_user_id` (FK RESTRICT); bản ghi thử nghiệm cũ gán `Cash` — Lead duyệt trước khi chạy. Giữ `external_reference` làm mã giao dịch ngân hàng và sửa chú thích của `Payment.ExternalReference` cho khớp. API chỉ Kế toán, là đường duy nhất để hóa đơn sang `paid` (D21): `Cash` hoặc `BankTransfer` (mã giao dịch bắt buộc, ≤ 100 ký tự). Hóa đơn không tồn tại → **404**, đã `paid` → **409**. Cập nhật có điều kiện `WHERE status='unpaid'` và tạo `payments` trong cùng transaction để bấm hai lần chỉ tạo một bản ghi (D44). Số tiền ghi vào `payments` lấy bằng `RETURNING amount` của chính câu cập nhật đó, không lấy từ lần đọc trước (D44 mục 4). Số tiền, thời điểm, người ghi nhận do server đặt. Ghi `invoice_marked_paid` (D50) |
| [FR-MENU-01, FR-MENU-02] Thực đơn tuần: quản lý + API phụ huynh xem | AC-MENU-01, AC-MENU-02, AC-MENU-03 | Unique (`weekly_menu_id`,`day_of_week`). Chỉ Kế toán tạo/sửa; phụ huynh **chỉ đọc**, không lọc theo trẻ vì thực đơn là dữ liệu toàn trường |
| [FR-NOTI-01, FR-NOTI-02] API thông báo | AC-NOTI-01, AC-NOTI-02, AC-NOTI-03, AC-NOTI-04, AC-NOTI-05 | Chỉ in-app, không cột `is_read` (D25). Thông báo do `INotificationService` ghi (thẻ `[KT]` cùng nhánh, D39 mục 6). Phụ huynh và Y tế dùng chung API xem thông báo của chính mình; vai trò khác → **403**. Sự cố gửi thêm cho mọi tài khoản Y tế `is_active = true`, nội dung không ghi lớp; sức khỏe nhanh thì không gửi Y tế |
| [FR-NOTI-03] API phát thông báo nghỉ học | AC-NOTI-06, AC-NOTI-07 | `POST /api/notifications/school-closures`, chỉ Kế toán, body `{ content }`; 200 trả `{ recipientCount }` (api-conventions §4, D45). Nội dung bắt buộc, ≤ 500 ký tự đo sau Trim. Tạo một thông báo cho mỗi tài khoản vai trò Phụ huynh `is_active = true`, `message` = tiền tố "Nhà trường thông báo nghỉ học: " + nội dung (D25), ghi qua `INotificationService`. Không có API sửa hay thu hồi |
| **[KT] Migration thanh toán chuyển khoản** | AC-SEC-11 | **Hạn 19/11 — làm đầu tiên, chặn mọi thẻ thanh toán chuyển khoản.** Gửi script cho Lead duyệt trước 18/11. Một migration: (1) `invoices.payment_code` varchar(10): thêm cột cho phép rỗng, sinh mã cho hóa đơn đã có, rồi đặt NOT NULL + UNIQUE + CHECK định dạng; (2) bảng `bank_transactions` đủ cột, CHECK và FK `Restrict` theo `database-design.md` §4; (3) `payments.recorded_by_user_id` cho phép rỗng, thêm `bank_transaction_id` (FK `Restrict`, UNIQUE) và hai CHECK của D51. Hằng số `BankTransactionStatuses`, `UnmatchedReasons`. Sinh mã bằng một hàm dùng chung cho tạo hóa đơn và migration. Lead chạy lên DB dùng chung, bật RLS cho `bank_transactions` và kiểm cảnh báo bảo mật Supabase |
| [FR-TUITION-07] API thông tin chuyển khoản + mã thanh toán | AC-TUITION-17, AC-TUITION-18, AC-TUITION-19 | **Hạn 22/11.** Sau migration. **Chặn `[FE][FR-TUITION-07]` của Kiệt.** Tạo hóa đơn sinh `payment_code`, DTO không nhận mã; `InvoiceResponse` thêm `paymentCode`. `GET /api/children/{childId}/invoices/{invoiceId}/payment-instruction`, chỉ Phụ huynh, phạm vi như FR-TUITION-05; hóa đơn `paid` → **409**. Cấu hình `PaymentAccount` trong `appsettings.json` với số tài khoản **giả**; `qrImageUrl` theo mẫu `https://img.vietqr.io/image/{BankBin}-{AccountNumber}-compact2.png?amount=…&addInfo=…&accountName=…`, mã hóa tham số URL (D21 mục 1, D45) |
| [FR-TUITION-08] Logic tự đối soát giao dịch ngân hàng | AC-TUITION-20, AC-TUITION-21, AC-TUITION-23, AC-SEC-15 | **Hạn 24/11.** Sau migration. **Chặn `[FR-TUITION-08] Webhook + kiểm chữ ký HMAC` của Đức.** Chốt với Đức chữ ký hàm `ITuitionService.ReconcileBankTransactionAsync(...)` (đầu vào `transactionId`, `accountNumber`, `amount`, `content`, `transactionAtUtc`) **trước 17/11**. Không biết gì về HTTP hay chữ ký: kiểm tài khoản nhận, trùng `transaction_id` (kể cả bắt lỗi UNIQUE khi gửi đồng thời), chuẩn hóa nội dung, các lý do không khớp và câu UPDATE có điều kiện `amount =` theo D21 mục 2; lưu `bank_transactions` + `payments` trong một transaction. Sau commit ghi `invoice_marked_paid`, `actor_user_id` rỗng, `detail` `bank_auto` |
| [FR-TUITION-09] API đối soát giao dịch | AC-TUITION-24, AC-TUITION-25, AC-TUITION-26 | **Hạn 27/11.** Sau thẻ logic tự đối soát (cùng khuôn UPDATE có điều kiện). **Chặn `[FE][FR-TUITION-09]` của Lead.** Chỉ Kế toán. `GET /api/bank-transactions?status=` (mới nhất trước, DTO theo D45); `POST /api/bank-transactions/{id}/match` gửi `{ invoiceId }`; `POST /api/bank-transactions/{id}/dismiss` gửi `{ note }` (bắt buộc, ≤ 500). Gán: UPDATE có điều kiện trên giao dịch (`Unmatched`) và hóa đơn (`unpaid`, cùng số tiền) + tạo `payments` trong một transaction; lệch số tiền, đã xử lý, đã `paid` → **409**. `invoice_marked_paid` với `detail` `bank_matched` (D21 mục 3) |
| [FR-MENU-03] Gắn thành phần gây dị ứng cho thực đơn tuần + thông báo trùng dị ứng | AC-MENU-04, AC-MENU-05 | **Hạn 27/11.** Mỗi ngày thực đơn có `allergenCodes`; tạo/sửa có ngày trùng thành phần gây dị ứng của trẻ thì báo phụ huynh của trẻ và Y tế (D39 mục 6, 19) |
| [FR-TUITION-10] Lập hóa đơn hàng loạt | AC-TUITION-28, AC-TUITION-29 | **Hạn 27/11.** Xem trước rồi lập cho một lớp, một khối hoặc toàn trường; bỏ qua trẻ đã có hóa đơn cùng mô tả (D39 mục 21) |

#### Giao diện Admin, dashboard, kiểm thử

| Thẻ | Ghi chú |
| :---- | :---- |
| [FE][FR-AUTH-04] Xác thực OTP email và bảo vệ tài khoản phụ huynh | [#217](https://trello.com/c/8eayzDyH) · Giang làm SCR-AUTH-01, SCR-AUTH-02 và SCR-ADM-02 trên `feature/fe-admin`. Tích hợp API #220 của Đức sau #218, #219. Phối hợp kiểm thử #221 theo AC-AUTH-09..13. |
| **[FE] Layout + menu điều hướng cho vai trò Admin** | Đã xong. Khung trang và điều hướng: `ui-screens.md` §2.1, §4.1 |
| [FE][FR-USER-01/02] Giao diện quản lý tài khoản + đổi vai trò | SCR-ADM-02. Tách gửi lời mời Phụ huynh khỏi đặt mật khẩu nhân sự, hiển thị trạng thái chờ theo FR-AUTH-04 |
| [FE][FR-CLASS-01] Giao diện xếp trẻ vào lớp + gán giáo viên chủ nhiệm | SCR-ADM-03. API đã có |
| [FE][FR-CLASS-02] Giao diện phân công giáo viên phụ | SCR-ADM-03, thêm phần giáo viên phụ; hành vi theo FR-CLASS-02 và D39 mục 3. API đã có |
| [FE][FR-COMPLAINT-02] Ban giám hiệu xử lý phản ánh + xem thông báo | SCR-ADM-04, SCR-ADM-05; hành vi theo FR-COMPLAINT-02, FR-NOTI-04 và D39 mục 18. API đã có |
| [FE][FR-CLASS-03] Giao diện quản lý lớp theo khối | SCR-ADM-03. **Hạn 02/12.** Chờ `[FR-CLASS-03]` vào `develop` (01/12); dựng trước bằng dữ liệu giả theo hợp đồng API từ 25/11 |
| [FE][FR-CLASS-04] Giao diện sĩ số lớp | SCR-ADM-03. **Hạn 02/12.** Chờ `[FR-CLASS-04]` vào `develop` (01/12) |
| [FE] Trang đăng nhập dùng token màu của design system | SCR-AUTH-01. **Hạn 29/11**, chuyển từ Kiệt ngày 14/11; làm sau các thẻ backend thanh toán. Đổi màu `gray`, `black` mặc định sang token (`design-system.md` §3.1, §8), không đổi hành vi. Nhánh `feature/fe-admin` |
| [FE] Bỏ bản trùng normalizeForSearch ở màn hình tài khoản | SCR-ADM-02. Xóa bản trong `admin/users/_lib/user-rules.ts`, import từ `src/lib/text.ts` |
| [FR-DASH-01/02] Dashboard tổng quan + thống kê số trẻ | Cần FR-STU-01. Tổng số trẻ; phần tách theo khối ở thẻ `[FR-DASH-02/03] Thống kê theo khối`. Màn hình: SCR-ADM-01 |
| [FR-DASH-03] Thống kê điểm danh | Chờ Đức xong FR-ATT-01. Tỷ lệ có mặt **theo tháng hiện tại**; phần tách theo khối ở thẻ `[FR-DASH-02/03] Thống kê theo khối`. Nhớ lọc `status = 'Present'` (xem ghi chú `check_in_time` ở D23). Màn hình: SCR-ADM-01 |
| [FR-DASH-04] Thống kê doanh thu | Tổng thu **tháng hiện tại** + số hóa đơn chưa thanh toán. Lấy số liệu bằng `ITuitionService.GetRevenueReportAsync()` (FR-TUITION-03, đã có, cùng nguồn với `GET /api/revenue-reports/current`), không tự tính lại. Màn hình: SCR-ADM-01 |
| [FR-DASH-02/03] Thống kê theo khối | SCR-ADM-01. **Hạn 02/12.** Chờ migration khối lớp vào `develop` (01/12). Sửa backend và giao diện dashboard: số trẻ và tỷ lệ có mặt tháng hiện tại tách theo 3 khối thay vì theo lớp; trẻ và điểm danh tính vào khối của lớp hiện tại (D39 mục 12). Vẫn chỉ số liệu tổng hợp (AC-DASH-06) |
| [Test] Kịch bản người dùng — Giáo viên | Chạy song song khi Đức xong từng module và Kiệt xong giao diện Giáo viên (D31). Với đón trả: khớp người chính, khớp người dự phòng, không khớp nhưng gọi xác nhận được, không ai xác nhận (không có bản ghi), trẻ chưa có người đón chính (409) |
| [FE] Khung đăng nhập mới và logo | SCR-AUTH-01. **Hạn 24/11.** Không phụ thuộc backend. Vẽ logo SVG, nhóm duyệt trước 21/11; dùng cho trang đăng nhập, header các cổng và favicon |
| [FE][FR-ATT-04] Admin xem trẻ vắng không phép cần xử lý | SCR-ADM-06. **Hạn 29/11.** Chờ `[FR-ATT-04]` vào `develop` (27/11); dựng trước bằng dữ liệu giả từ 24/11 |
| [FE] Xếp nhiều trẻ vào một lớp | SCR-ADM-03. **Hạn 03/12.** Chờ `[KT] Xếp nhiều trẻ vào một lớp` vào `develop` (02/12) |

### 🟡 Kiệt — Giao diện Giáo viên + Y tế + Phụ huynh, kiểm thử (**31 thẻ**)

| Thẻ | Phụ thuộc |
| :---- | :---- |
| **[FE] Layout + menu điều hướng cho vai trò Giáo viên và Y tế** | Đã xong. Khung trang và điều hướng: `ui-screens.md` §2.1, §4.1 |
| **[FE] Chuyển trang đăng nhập sang React Hook Form** | Đã xong. SCR-AUTH-01 |
| **[FE] Đọc `fullName` từ `GET /api/auth/me` khi khôi phục phiên** | Đã xong |
| [FE][FR-ATT-01] Giao diện điểm danh vào lớp | SCR-TCH-01. API đã có |
| [FE][FR-PICKUP-01/02] Giao diện đón về + xác minh người đón | SCR-TCH-04. API đã có |
| [FE][FR-HEALTH-01, FR-INCIDENT-01/02] Giao diện sức khỏe nhanh + ghi sự cố kèm ảnh | SCR-TCH-03. API đã có |
| [FE][FR-HEALTH-04] Giao diện xem lịch sử sức khỏe/sự cố | SCR-MED-02. API đã có |
| [FE][FR-ATT-03] Giao diện giáo viên xem lịch sử điểm danh lớp mình | SCR-TCH-02. API đã có |
| [FE][FR-HEALTH-02/03] Giao diện Y tế theo dõi chiều cao/cân nặng | SCR-MED-01. API đã có |
| [FE][FR-HEALTH-07] Đánh dấu lưu ý sức khỏe trong danh sách lớp của giáo viên | SCR-TCH-01 (đánh dấu trên danh sách điểm danh). API đã có |
| [FE][FR-HEALTH-07] Màn hình lưu ý sức khỏe của lớp | SCR-TCH-05, tách từ thẻ trên. API đã có |
| [FE][FR-MEDIA-01] Giáo viên chia sẻ ảnh hoạt động theo lớp | SCR-TCH-06. API đã có: chia sẻ ảnh và chọn lớp (`GET /api/homeroom-classes`) |
| [FE][FR-HEALTH-06, FR-NOTI-02] Y tế ghi lưu ý sức khỏe + xem thông báo sự cố | SCR-MED-03, SCR-MED-04. API đã có |
| **[FE] Layout + menu điều hướng cho vai trò Kế toán và Phụ huynh** | Đã xong. Khung trang và điều hướng: `ui-screens.md` §2.1, §4.1 |
| **[FE] Bộ component dùng chung: bảng, form, phân trang, hộp thoại xác nhận** | Đã xong. Props và cách dùng: `design-system.md` §5; trong màn hình: `ui-screens.md` §4.2, §4.3 |
| [FE][FR-MENU-02] Giao diện thực đơn tuần cho phụ huynh (chỉ đọc) | SCR-PAR-07. API đã có |
| [FE][FR-ATT-02] Phụ huynh xem lịch sử điểm danh | SCR-PAR-02. API đã có |
| [FE][FR-MEDIA-02] Phụ huynh xem ảnh hoạt động | SCR-PAR-05. API đã có |
| [FE][FR-HEALTH-05, FR-INCIDENT-03] Phụ huynh xem sức khỏe + sự cố của con | SCR-PAR-03. API đã có |
| [FE][FR-TUITION-05] Phụ huynh xem hóa đơn | SCR-PAR-06. API đã có |
| [FE][FR-PICKUP-03, FR-NOTI-01] Phụ huynh đăng ký người đón + xem thông báo | SCR-PAR-04, SCR-PAR-08. API đã có |
| [FE][FR-COMPLAINT-01] Phụ huynh gửi và theo dõi phản ánh | SCR-PAR-09; hành vi theo FR-COMPLAINT-01 và D39 mục 18. API đã có |
| [FE][FR-TUITION-07] Thông tin chuyển khoản + Ngân hàng giả lập | SCR-PAR-06 (hộp thoại chuyển khoản), SCR-PAR-10. **Hạn 02/12**; làm sau hai thẻ đang quá hạn. SCR-PAR-06 chờ `[FR-TUITION-07]` của Giang (22/11); SCR-PAR-10 chờ `[KT][D57]` của Đức (25/11); dựng với dữ liệu giả trước. Thêm `img.vietqr.io` vào `remotePatterns` của `next.config.ts` (D11, D17) và `NEXT_PUBLIC_MOCK_BANK_ENABLED` vào `.env.example` |
| [FE] Gom component trùng giữa các vai trò vào src/components | `AttendanceStatusBadge`, `IncidentPhotosModal` (`frontend-conventions.md` §1). Chờ PR `[FE][FR-HEALTH-05, FR-INCIDENT-03]` merge. **Hạn lùi tới 10/12**: chỉ làm khi mọi thẻ chức năng của Kiệt đã xong, không kịp thì bỏ |
| [Test] Kịch bản Admin: khối, lớp, sĩ số | **Hạn 04/12.** AC-CLASS-07 … AC-CLASS-12, AC-DASH-02, AC-DASH-03. Chờ ba thẻ giao diện lớp và dashboard của Giang. Gồm: tạo lớp trùng tên, lưu trữ lớp còn trẻ, lưu trữ lớp có ảnh (ảnh còn, giáo viên mất lớp), xếp vào lớp đã đủ sĩ số, hạ sĩ số tối đa, cảnh báo sĩ số tối thiểu, dashboard tách theo khối. Ghi rõ trong kịch bản: trẻ chuyển lớp thì phụ huynh không còn thấy ảnh lớp cũ (D39 mục 10) |
| [FE][FR-ATT-04] Giáo viên liên hệ trẻ vắng không phép | SCR-TCH-07. **Hạn 29/11.** Chờ `[FR-ATT-04]` vào `develop` (27/11); dựng trước bằng dữ liệu giả từ 24/11 |
| [FE] Điểm danh và sức khỏe nhanh hàng loạt | SCR-TCH-01, SCR-TCH-03. **Hạn 29/11.** Chờ `[KT] Điểm danh và sức khỏe nhanh hàng loạt` vào `develop` (27/11) |
| [FE][FR-HEALTH-09] Giáo viên xem và xác nhận cảnh báo dị ứng | SCR-TCH-05, SCR-TCH-01. **Hạn 03/12.** Chờ `[FR-HEALTH-09]` vào `develop` (02/12); dựng trước bằng dữ liệu giả từ 24/11 |
| [FE][FR-HEALTH-08] Y tế ghi dị nguyên và xem cảnh báo tuần | SCR-MED-03, SCR-MED-05. **Hạn 03/12.** Chờ `[FR-HEALTH-08]`, `[FR-HEALTH-09]` vào `develop` (02/12) |
| [FE][FR-HEALTH-08] Phụ huynh xem dị nguyên và cảnh báo trên thực đơn | SCR-PAR-03, SCR-PAR-07. **Hạn 03/12.** Chờ `[FR-HEALTH-08]` (02/12) và `[FR-MENU-03]` (27/11) |
| [Test] Kịch bản dị ứng, vắng không phép, hàng loạt | **Hạn 04/12.** Chờ giao diện của đợt. Giáo viên, Kế toán, Y tế, Phụ huynh và Admin theo AC của đợt; Kiệt không làm giao diện Admin và Kế toán nên kiểm thử hai vai trò này khách quan |

---

## 5. Tổng số thẻ

| Người | Số thẻ | Cập nhật backend | Làm trên repo này |
| :---- | ----: | ----: | ----: |
| Lead 🔴 | 31 | 14 | 17 |
| Đức 🔵 | 43 | 32 | 11 |
| Giang 🟢 | 42 | 24 | 18 |
| Kiệt 🟡 | 31 | 0 | 31 |
| **Tổng** | **147** | **70** | **77** |

Kiệt làm 29 thẻ giao diện và 2 thẻ kiểm thử. Lead phụ trách 5 thẻ dựng dự án, 9 thẻ giao diện Kế toán, thẻ bucket Storage và 2 thẻ kiểm thử. Giang làm 13 thẻ giao diện, 4 thẻ dashboard và 1 thẻ kiểm thử. Đức làm 3 thẻ backend OTP và 8 thẻ kiểm thử.

**Thứ tự OTP:** Đức làm #218 → #219 → #220. Giang tích hợp #217 khi API sẵn sàng. Đức kiểm thử #221 và ghi kết quả. Cả năm thẻ chưa đặt hạn.

**Thứ tự thẻ thanh toán chuyển khoản** (chia lại ngày 14/11, hạn xếp để người sau không phải chờ):
migration (Giang, 19/11) → API thông tin chuyển khoản (Giang, 22/11) → logic tự đối soát (Giang,
24/11) → webhook (Đức, 24/11, làm song song từ đầu với service giả) → API đối soát (Giang, 27/11) →
ngân hàng giả lập (Đức, 25/11) → giao diện SCR-ACC-08 (Lead) và SCR-PAR-06/10 (Kiệt), 02/12 →
Postman (Đức, 03/12). Mỗi thẻ backend xong thì Lead đưa vào `develop` trong một ngày để người sau
dùng được API thật.

**Thứ tự thẻ khối lớp** (D39 mục 3, 12; hạn chung 10/12): ba thẻ backend khối lớp vào `develop` và
migration chạy lên database (Lead, 01/12) → hai thẻ giao diện lớp và thẻ dashboard theo khối (Giang,
02/12, dựng trước bằng dữ liệu giả từ 25/11) → Postman (Đức, 03/12) → kịch bản Admin (Kiệt,
04/12). Kiệt không làm giao diện Admin nên kiểm thử kịch bản được khách quan.

**Thứ tự thẻ dị ứng, vắng không phép và hàng loạt** (D39 mục 19–21; hạn chung 10/12): migration cùng
phần vắng không phép, hàng loạt, thực đơn có thành phần gây dị ứng, lập hóa đơn hàng loạt vào `develop` và chạy
lên database (Lead, 27/11) → phần thành phần gây dị ứng, cảnh báo dị ứng, xếp nhiều trẻ (Lead, 02/12) → giao diện
(29/11 cho phần vào `develop` ngày 27/11, 03/12 cho phần còn lại; dựng bằng dữ liệu giả từ 24/11) →
Postman (Đức, 03/12) → kịch bản (Kiệt, 04/12). Khung đăng nhập mới và logo của Giang (24/11) không
phụ thuộc backend.

---

## 6. Ba vấn đề về tiến độ cần chú ý

Hiện trạng ngày 13/11/2026.

**1. PR chờ review chặn thẻ cùng nhánh.** Commit mới trên một nhánh đang có PR mở sẽ lẫn vào PR
đó (`team-workflow.md` §3.1), nên PR chưa được duyệt thì các thẻ còn lại của nhánh phải chờ. Nhánh
`feature/fe-parent` còn bốn thẻ phụ huynh của Kiệt sau PR `[FE][FR-HEALTH-05, FR-INCIDENT-03]`;
nhánh `feature/fe-admin` còn `[FE][FR-COMPLAINT-02]` sau PR `[FE][FR-CLASS-02]`.

**2. Kiệt giữ phần lớn thẻ giao diện còn lại.** Thứ tự làm trên `feature/fe-parent`:
`[FE][FR-TUITION-05]`, `[FE][FR-PICKUP-03, FR-NOTI-01]`, `[FE][FR-MEDIA-02]`,
`[FE][FR-COMPLAINT-01]`. `[FE][FR-MEDIA-01]` và `[FE][FR-HEALTH-07] Màn hình lưu ý sức khỏe của lớp`
nằm ở `feature/fe-teacher`, không bị PR nào chặn, làm song song được. API của mọi thẻ này đã có.

**3. Năm thẻ kịch bản người dùng chạy cuối kỳ.** Mỗi thẻ `[Test] Kịch bản người dùng` chỉ bắt đầu
được khi giao diện của vai trò đó đã vào `develop`; giao diện Phụ huynh xong muộn nhất nên thẻ Y tế /
Phụ huynh chạy sau cùng.

---

## 7. Quy ước vận hành board

Cách một thẻ đi qua các cột trong một vòng làm việc, kèm lệnh git tương ứng: `team-workflow.md`.

- **Giới hạn việc đang làm:** mỗi người tối đa **2 thẻ** ở cột "Đang làm".
- **Thẻ chỉ được kéo sang "Chờ Review"** khi đã đủ checklist Definition of Done ở
  `onboarding-guide.md` §7.1.
- **Thứ tự ưu tiên:** review PR đang mở trước, rồi tới thẻ đang bị nhiều thẻ khác chờ nhất (mục 6).
- **Migration trên DB dùng chung phải được Lead duyệt trước khi chạy** (guide mục 6). #218 do Đức tạo qua PR riêng. Lead duyệt SQL và chạy khi code vào `develop`. Các migration qua commit cập nhật backend do Lead phụ trách. Danh sách dưới đây gồm
  **mười một** migration được duyệt: thêm `mood` + `temperature_celsius`, migration bảo mật gộp,
  thêm cột `children.health_notes` (thẻ `[KT]` của Giang), migration người đón (thẻ `[KT]`
  của Đức), thêm cột `invoices.description` (thẻ FR-TUITION-02 của Giang), tạo sẵn 3 lớp
  `SeedClasses` (thẻ FR-CLASS-01 của Giang, chỉ thêm dữ liệu), migration `payments`
  (thẻ FR-TUITION-06 của Giang), bảng `class_teachers` (thẻ FR-CLASS-02 của Lead), bảng
  `complaints` (thẻ FR-COMPLAINT-01, FR-COMPLAINT-02 của Lead) và migration khối lớp và lưu trữ lớp
  (thẻ `[KT]` của Đức, chỉ thêm bảng và cột, giữ id 3 lớp có sẵn), và migration thành phần gây dị ứng và theo dõi
  vắng không phép (thẻ `[KT]` của Lead, chỉ thêm bảng và cột).
- **Thẻ bị chặn quá 3 ngày** → chuyển sang "Chờ quyết định" và báo Lead trong group.
- Thẻ có PR ghi số PR vào bình luận. Thẻ kiểm thử #221 ghi kết quả theo AC, không cần PR mã nguồn.

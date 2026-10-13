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

Mỗi thẻ frontend, mỗi thẻ dashboard và thẻ `[KT] Đặt bucket Storage sang private` có đúng một
checklist tên **Definition of Done**. Các thẻ backend còn lại (§3.4), thẻ `[KT] Gửi connection string
và khóa JWT cho nhóm`, thẻ `[Test]` và `[Done]` không có checklist.

**Danh sách backend (11 mục)** — phần backend của ba thẻ dashboard dùng 10 mục đầu (xem dưới):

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

**Thẻ `[KT] Đặt bucket Storage sang private` (5 mục)** — cấu hình trên Supabase, không có code
nên không có PR:

- [ ] Làm đúng phạm vi ghi ở trên, không thêm package mới (D35)
- [ ] Migration trên DB dùng chung: Lead duyệt trước khi chạy (nếu thẻ có migration)
- [ ] Không commit secret (service key, connection string, Jwt:Key)
- [ ] Bucket ở chế độ private: mở thẳng đường dẫn file không xem được ảnh (D53)
- [ ] Gửi service key riêng cho từng thành viên chạy backend, ghi vào bình luận của thẻ ngày đã gửi

Ba thẻ dashboard của Giang (`[FR-DASH-01/02]`, `[FR-DASH-03]`, `[FR-DASH-04]`)
làm cả backend lẫn giao diện nên có **17 mục**: 10 mục đầu của danh sách backend, rồi 6 mục
frontend (bỏ mục ảnh vì dashboard không có ảnh), cuối cùng là mục mở PR.

Mục nào không áp dụng cho thẻ (ví dụ thẻ không đụng dữ liệu một trẻ cụ thể) thì vẫn tick, và ghi
"không áp dụng" trong mô tả PR. Về rate limit: chỉ endpoint đăng nhập gắn `LoginPolicy`, các
endpoint khác không cần (D54).

### 3.4 Thẻ backend

Mọi thẻ backend, trừ ba thẻ dashboard và `[KT] Đặt bucket Storage sang private`, vào repo này qua
commit `chore: cập nhật backend` của Lead (`team-workflow.md` §3.4). Trên board này:

- Thẻ backend có tiêu đề, người phụ trách, hạn và ghi chú như ở mục 4, không có checklist.
- Thẻ sang thẳng **Done** khi code của thẻ đã vào `develop` qua commit `chore: cập nhật backend`;
  thẻ có migration thì sang **Done** khi migration đã chạy lên database. Bình luận hash commit đó
  vào thẻ.
- `[KT] Đặt bucket Storage sang private` là cấu hình trên Supabase của repo này, có checklist
  riêng ở mục 3.3.

---

## 4. Thẻ theo người

### 🔴 Lead — Dựng dự án, xác thực, bảo mật nền, giao diện Kế toán, Postman (**21 thẻ**)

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

#### Giao diện Kế toán và kiểm thử

| Thẻ | Phụ thuộc |
| :---- | :---- |
| [FE][FR-STU-01/02] Giao diện hồ sơ trẻ + liên kết phụ huynh | Chờ Giang. 3 trường họ tên, ngày sinh, ngày nhập học; **không** có ô lưu ý sức khỏe (của Y tế). Khung "Phụ huynh": tìm tài khoản theo họ tên/email, hiện họ tên + email để đối chiếu trước khi lưu; nút gỡ liên kết có hộp thoại xác nhận |
| [FE][FR-TEACHER-01] Giao diện hồ sơ giáo viên | Chờ Giang |
| [FE][FR-TUITION-01/02/06] Giao diện học phí + hóa đơn + ghi nhận thanh toán | Chờ Giang. Biểu phí chỉ 1 mức chung. Hóa đơn `paid` không có nút sửa. Nút "Ghi nhận đã thu" cho hóa đơn `unpaid`: chọn tiền mặt/chuyển khoản (ô mã giao dịch khi chuyển khoản), rồi hộp thoại xác nhận lại hóa đơn, số tiền, hình thức — ghi nhận không hủy được |
| [FE][FR-NOTI-03] Kế toán phát thông báo nghỉ học | Chờ Giang. Ô nội dung ≤ 500 ký tự có đếm ký tự; hộp thoại xác nhận trước khi gửi vì không thu hồi được |
| [FE][FR-MENU-01] Giao diện thực đơn tuần cho Kế toán (tạo/sửa) | Chờ Giang |
| [FE][FR-TUITION-03/04] Kế toán xem + xuất báo cáo doanh thu | API đã có: `GET /api/revenue-reports/current` trả `year`, `month`, `periodStartUtc`, `periodEndUtc`, `generatedAtUtc`, `totalCollected`, `unpaidInvoiceCount`. Hiển thị kỳ bằng `year`/`month`: `periodEndUtc` là mốc không tính vào kỳ (00:00 ngày 01 tháng sau, giờ Việt Nam), lấy làm "đến ngày" sẽ ra ngày 01 tháng sau. Kỳ báo cáo là **tháng hiện tại**, không có bộ lọc khoảng ngày: tổng thu trong tháng + số hóa đơn chưa thanh toán (D39 mục 12). Nút xuất Excel/PDF (FR-TUITION-04) tạo file từ dữ liệu báo cáo đang hiển thị, chỉ có ở báo cáo doanh thu (D39 mục 8); thư viện tạo file là package mới, hỏi Lead trước (D35). Chỉ Kế toán có màn hình này; Admin xem số liệu doanh thu qua dashboard |
| **[Test] Dựng Postman Collection dùng chung** | **Làm ngay, không phụ thuộc ai.** Bắt đầu từ 2 request Auth đã chạy được |
| [Test] Kịch bản người dùng — Y tế / Phụ huynh | Chạy song song khi Đức và Giang xong từng module. Nhớ test cả 3 luồng phụ huynh xem trẻ khác → phải ra **404**. Với lưu ý sức khỏe: Kế toán không thấy, giáo viên lớp khác ra **404**, chỉ Y tế sửa được; tạo sự cố thì Y tế đang hoạt động nhận thông báo, Y tế bị vô hiệu hóa thì không |

### 🔵 Đức — Backend Giáo viên + Y tế, kiểm thử (**25 thẻ**)

#### Backend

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
| [FR-PICKUP-03] API phụ huynh quản lý người đón (FE do Kiệt làm) | AC-PICKUP-03, AC-PICKUP-07, AC-PICKUP-08, AC-PICKUP-10, AC-PICKUP-11, AC-PICKUP-12, AC-PICKUP-13, AC-PICKUP-15 | Multipart: 4 trường + đúng 1 ảnh (bắt buộc khi thêm, tùy chọn khi sửa) + `consentConfirmed` phải là `true` ở mọi lần thêm/sửa, thiếu → **400**. `consent_confirmed_at` = giờ server, `consent_confirmed_by_user_id` = `sub`, không nhận từ client. SĐT 10 số bắt đầu bằng 0, CCCD 12 số. Người dự phòng cần người chính và khác CCCD → **409**. Người chính không xóa được; xóa người dự phòng hoặc thay ảnh thì xóa file cũ trên Storage (dùng `DeleteAsync` của `IFileStorageService`). Không log CCCD/SĐT |
| [FR-HEALTH-01] Ghi nhận sức khỏe nhanh | AC-HEALTH-01, AC-HEALTH-05, AC-NOTI-04 | `Mood` dùng `HealthMoods.IsValid()`, `TemperatureCelsius` nullable (30–45 °C), `Notes` bắt buộc. DB có CHECK cho cả hai (D51). Lưu xong gọi `INotificationService` (thẻ `[KT]` của Giang) gửi phụ huynh của trẻ, không gửi Y tế (D39 mục 6) |
| [FR-HEALTH-02] Theo dõi chiều cao | AC-HEALTH-02, AC-HEALTH-07 | Ít nhất 1 trong 2 giá trị cao/nặng. Miền hợp lệ: cao 0–200 cm (D51) |
| [FR-HEALTH-03] Theo dõi cân nặng | AC-HEALTH-03 | Chung bảng `growth_measurements`. Miền hợp lệ: nặng 0–100 kg (D51) |
| [FR-HEALTH-04] Xem lịch sử sức khỏe/sự cố | AC-HEALTH-04, AC-INCIDENT-04 | Gộp **cả 3 nguồn** theo thứ tự thời gian: `incidents` + `growth_measurements` + `quick_health_statuses` (D39) |
| [FR-HEALTH-05] API phụ huynh xem sức khỏe của con | AC-HEALTH-10, AC-HEALTH-11, AC-HEALTH-12 | Trả `children.health_notes` kèm `quick_health_statuses` + `growth_measurements`, lọc theo `child_guardians`; trẻ khác → **404**; phụ huynh chỉ đọc |
| [FR-HEALTH-06] API Y tế ghi lưu ý sức khỏe | AC-HEALTH-13, AC-HEALTH-14, AC-HEALTH-15 | Endpoint riêng của Y tế chỉ sửa `health_notes`, ví dụ `PUT /api/children/{id}/health-notes`; cho phép chuỗi rỗng, tối đa 1000 ký tự. Trim rồi mới đo độ dài và lưu; rỗng hoặc chỉ khoảng trắng → lưu `null`. Đây là chỗ chuẩn hóa duy nhất, `HealthService` phía đọc chỉ là chốt chặn. Y tế chọn trẻ ở FR-HEALTH-04 thì trả kèm lưu ý (D39 mục 14, D45). Kiểm cả ca Giáo viên gọi endpoint ghi → **403** (AC-HEALTH-15) |
| [FR-HEALTH-07] API giáo viên xem lưu ý sức khỏe trẻ lớp mình | AC-HEALTH-16, AC-HEALTH-17 | Chỉ trả id, họ tên + `health_notes`; id bắt buộc vì đây cũng là danh sách trẻ của lớp cho màn hình điểm danh (D45). Phạm vi từ `classes.homeroom_teacher_id`, lớp khác → **404**. Không trả bản ghi sức khỏe hay sự cố (D45) |
| [FR-INCIDENT-01] Ghi nhận sự cố | AC-INCIDENT-01, AC-NOTI-03 | Người ghi nhận lấy từ phiên đăng nhập, không từ client (D44). Lưu xong thì gọi `INotificationService` (thẻ `[KT]` của Giang) để gửi phụ huynh của trẻ **và** mọi tài khoản Y tế đang hoạt động (D39 mục 6) |
| [FR-INCIDENT-02] Đính ảnh sự cố | AC-INCIDENT-02, AC-INCIDENT-03 | ≤ 5 ảnh/lần, ≤ 5 MB/ảnh, JPEG/PNG — validate ở tầng Api trước khi tới Storage (D39). |
| [FR-INCIDENT-03] API phụ huynh xem sự cố của con | AC-INCIDENT-07, AC-INCIDENT-08 | Lọc theo `child_guardians`; ảnh trả bằng URL ký hạn 60 phút sau khi kiểm phạm vi (D53), **không** trả `file_reference` thô |
| [FR-MEDIA-01] Chia sẻ ảnh hoạt động theo lớp | AC-MEDIA-01 | Chỉ ảnh, không video (D22). Cùng giới hạn upload. Lưu xong gọi `INotificationService` (thẻ `[KT]` của Giang) gửi phụ huynh của các trẻ trong lớp (D39 mục 6) |
| [FR-MEDIA-02] API phụ huynh xem ảnh hoạt động | AC-MEDIA-02, AC-SEC-12 | Lọc **chỉ con mình** qua `child_guardians` → `class_id`; lớp khác → **404**. **Không trả `file_reference` thô** — trả URL ký hạn 60 phút sau khi kiểm phạm vi (D53) |

#### Kiểm thử

| Thẻ | Ghi chú |
| :---- | :---- |
| **[Test] Kiểm thử 5 tiêu chí phi chức năng** | **Làm được sớm.** AC-NFR-01 tới AC-NFR-05 — test được ngay trên phần Auth hiện có |
| **[Test] Kiểm thử tiêu chí bảo mật** | AC-AUTH-08 và AC-SEC-11..15. Gồm: dùng lại token sau khi đăng xuất phải ra 401; ghi thẳng DB giá trị sai phải bị CHECK chặn; ghép link ảnh không mở được; hai header bảo mật; 429 khi vượt giới hạn đăng nhập; `security_events` có đủ 8 loại sự kiện |
| [Test] Kịch bản người dùng — Kế toán/Văn phòng | Chạy song song khi Giang xong từng module và Lead xong giao diện Kế toán. Gồm: liên kết/gỡ liên kết phụ huynh rồi kiểm tra phụ huynh thấy/mất dữ liệu con ngay; Kế toán bấm ghi nhận hai lần cho cùng hóa đơn (chỉ 1 thanh toán), rồi phụ huynh thấy hóa đơn đã thanh toán; phát thông báo nghỉ học |
| [Test] Kịch bản người dùng — Admin | AC-USER-01 … AC-USER-08, AC-CLASS-01 … AC-CLASS-04, AC-DASH-01 … AC-DASH-06. Chờ Giang (FR-USER, FR-CLASS, giao diện Admin, dashboard). Gồm: tạo, vô hiệu hóa, đặt lại mật khẩu tài khoản; đổi vai trò; Admin tự vô hiệu hóa hay tự đổi vai trò → **409**; xếp trẻ sai nhóm tuổi bị từ chối; dashboard chỉ có số liệu tổng hợp |

### 🟢 Giang — Backend Kế toán/Văn phòng + Phụ huynh + Admin, giao diện Admin, dashboard (**25 thẻ**)

#### Backend

| Thẻ | AC liên quan | Ghi chú |
| :---- | :---- | :---- |
| **[KT] Bổ sung `fullName` vào `GET /api/auth/me`** | — | **Làm sớm.** Hiện FE hiển thị tên rỗng sau khi reload — chặn phần header của mọi màn hình, cả Kiệt lẫn Lead đều chờ |
| [FR-USER-01] Quản lý tài khoản | AC-USER-01, AC-USER-03, AC-USER-08, AC-SEC-15 | Admin tự nhập mật khẩu khi tạo (D20). Chỉ **vô hiệu hóa**, không xóa cứng (D39). Vô hiệu hóa và đặt lại mật khẩu đều phải **tăng `token_version`** và ghi `security_events` (D48, D50). Không vô hiệu hóa chính mình; đếm lại số Admin đang hoạt động trong cùng transaction, về 0 → **409** (D39 mục 7) |
| [FR-USER-02] Quản lý vai trò/phân quyền | AC-USER-02, AC-USER-08, AC-SEC-15 | Phạm vi = **chỉ đổi vai trò** của một user trong 5 vai trò cố định. Đổi vai trò phải **tăng `token_version`** và ghi `role_changed` (D48, D50). Không đổi vai trò chính mình; không hạ Admin đang hoạt động cuối cùng → **409** (D39 mục 7) |
| [FR-CLASS-01] Quản lý lớp theo độ tuổi | AC-CLASS-01, AC-CLASS-02 | 3 lớp cố định — 36–48 / 48–60 / 60–72 tháng (D39) |
| **[KT] Thêm cột `children.health_notes`** | — | **Chặn 2 thẻ lưu ý sức khỏe của Đức.** Entity `Child` + configuration + migration: `varchar(1000)` cho phép rỗng (D39 mục 14). Migration phải được Lead duyệt trước khi chạy. Chỉ thêm cột, không viết API ghi cột này (thuộc Đức) |
| **[KT] Dựng `INotificationService` dùng chung** | — | **Chặn FR-HEALTH-01 của Đức (hạn 09/10)**, cùng FR-INCIDENT-01, FR-MEDIA-01, FR-TUITION-02 và FR-NOTI-03. Interface và service ở Application, phần đọc/ghi DB ở `NotificationRepository` (Infrastructure), đăng ký DI trong `Program.cs`. Bốn nhóm người nhận: phụ huynh của một trẻ, phụ huynh của một lớp, mọi tài khoản Y tế đang hoạt động, mọi tài khoản Phụ huynh đang hoạt động (D39 mục 6). Module gọi tự soạn nội dung; service chỉ chọn người nhận và ghi `notifications`. Không có API cho client tạo thông báo. Mở PR riêng, không gộp với API xem thông báo |
| [FR-STU-01] Hồ sơ nhập học trẻ | AC-STU-01, AC-STU-02 | Kế toán chỉ ghi họ tên, ngày sinh, ngày nhập học. DTO nhận vào và trả ra **không** có `health_notes` — trường này của Y tế (D39 mục 2, D45). Không thêm cột trạng thái |
| [FR-STU-02] API liên kết phụ huynh–trẻ | AC-STU-03, AC-STU-04, AC-STU-05, AC-STU-06 | Chỉ Kế toán. API tìm tài khoản Phụ huynh đang hoạt động theo họ tên/email, chỉ trả id, họ tên + email (D45); API xem phụ huynh đã liên kết với trẻ. Tạo dòng `child_guardians`: tài khoản không tồn tại, không phải Phụ huynh hoặc đã vô hiệu hóa → **400** cùng một message, trùng → **409**. Gỡ liên kết = xóa dòng (D39 mục 16, D40 mục 1). Tạo và gỡ đều ghi `guardian_link_changed` (target = phụ huynh, `target_reference` = id trẻ, `detail` = `linked`/`unlinked` — D50) |
| **[KT] API danh sách con của phụ huynh** | — | **Chặn các màn hình phụ huynh cần chọn con của Kiệt** (FR-ATT-02, FR-HEALTH-05/FR-INCIDENT-03, FR-PICKUP-03). `GET /api/children/mine`, chỉ Phụ huynh, vai trò khác → **403**; `GET /api/children` của Kế toán giữ nguyên. Trả `id`, `fullName` của các trẻ có liên kết với tài khoản đang đăng nhập trong `child_guardians`, lọc theo `sub` ngay trong truy vấn (BR-SCOPE-01), xếp theo họ tên; không kèm ngày sinh, lớp hay `health_notes` (D45). Chưa liên kết trẻ nào → danh sách rỗng. `ChildrenController` chuyển sang `[Authorize]` ở mức class và `Roles` ở từng action, như `AttendanceController` |
| [FR-TEACHER-01] Hồ sơ giáo viên | AC-TEACHER-01 | Quan hệ 1:1 với `users` |
| [FR-TUITION-01] Quản lý biểu phí | AC-TUITION-01 | **1 mức phí chung toàn trường** (D39) |
| [FR-TUITION-02] Quản lý hóa đơn | AC-TUITION-02, AC-TUITION-13 | `status` chỉ `unpaid`/`paid`; hóa đơn mới luôn `unpaid` do server đặt (BR-TUITION-09). Sửa hóa đơn `paid` → **409** (BR-TUITION-12). Thêm `Invoice.Description` + configuration + migration cột `invoices.description` text not null (bảng đang trống) — Lead duyệt trước khi chạy. Số tiền và mô tả lấy mặc định từ biểu phí rồi chép vào hóa đơn, Kế toán ghi kỳ thu vào mô tả (D39 mục 4). Tạo và sửa xong gọi `INotificationService` gửi phụ huynh của trẻ; sửa sang trẻ khác thì báo cả phụ huynh trẻ cũ (D39 mục 6) |
| [FR-TUITION-03] Báo cáo doanh thu | AC-TUITION-03 | Là nguồn dữ liệu cho dashboard doanh thu (FR-DASH-04) và màn hình báo cáo doanh thu của Kế toán (xem + xuất Excel/PDF ở giao diện) — **ưu tiên làm sớm** |
| [FR-TUITION-05] API phụ huynh xem hóa đơn | AC-TUITION-05, AC-TUITION-07 | Lọc **chỉ con mình** qua `child_guardians`; hóa đơn trẻ khác → **404** |
| [FR-TUITION-06] API ghi nhận thanh toán + migration `payments` | AC-TUITION-06, AC-TUITION-08, AC-TUITION-09, AC-TUITION-10, AC-TUITION-11, AC-TUITION-14, AC-TUITION-15, AC-TUITION-16, AC-SEC-15 | Migration: `payments` thêm `payment_method` (CHECK 2 giá trị `Cash`/`BankTransfer`, hằng số `PaymentMethods`) và `recorded_by_user_id` (FK RESTRICT); bản ghi thử nghiệm cũ gán `Cash` — Lead duyệt trước khi chạy. Giữ `external_reference` làm mã giao dịch ngân hàng và sửa chú thích của `Payment.ExternalReference` cho khớp. API chỉ Kế toán, là đường duy nhất để hóa đơn sang `paid` (D21): `Cash` hoặc `BankTransfer` (mã giao dịch bắt buộc, ≤ 100 ký tự). Hóa đơn không tồn tại → **404**, đã `paid` → **409**. Cập nhật có điều kiện `WHERE status='unpaid'` và tạo `payments` trong cùng transaction để bấm hai lần chỉ tạo một bản ghi (D44). Số tiền ghi vào `payments` lấy bằng `RETURNING amount` của chính câu cập nhật đó, không lấy từ lần đọc trước (D44 mục 4). Số tiền, thời điểm, người ghi nhận do server đặt. Ghi `invoice_marked_paid` (D50) |
| [FR-MENU-01, FR-MENU-02] Thực đơn tuần: quản lý + API phụ huynh xem | AC-MENU-01, AC-MENU-02, AC-MENU-03 | Unique (`weekly_menu_id`,`day_of_week`). Chỉ Kế toán tạo/sửa; phụ huynh **chỉ đọc**, không lọc theo trẻ vì thực đơn là dữ liệu toàn trường |
| [FR-NOTI-01, FR-NOTI-02] API thông báo | AC-NOTI-01, AC-NOTI-02, AC-NOTI-03, AC-NOTI-04, AC-NOTI-05 | Chỉ in-app, không cột `is_read` (D25). Thông báo do `INotificationService` ghi (thẻ `[KT]` cùng nhánh, D39 mục 6). Phụ huynh và Y tế dùng chung API xem thông báo của chính mình; vai trò khác → **403**. Sự cố gửi thêm cho mọi tài khoản Y tế `is_active = true`, nội dung không ghi lớp; sức khỏe nhanh thì không gửi Y tế |
| [FR-NOTI-03] API phát thông báo nghỉ học | AC-NOTI-06, AC-NOTI-07 | Chỉ Kế toán. Nội dung bắt buộc, ≤ 500 ký tự. Tạo một thông báo cho mỗi tài khoản vai trò Phụ huynh `is_active = true`, `message` = tiền tố "Nhà trường thông báo nghỉ học: " + nội dung (D25), ghi qua `INotificationService`. Không có API sửa hay thu hồi |

#### Giao diện Admin, dashboard, kiểm thử

| Thẻ | Ghi chú |
| :---- | :---- |
| **[FE] Layout + menu điều hướng cho vai trò Admin** | **Không phụ thuộc ai — làm ngay.** Nhóm route `(admin)/`, dùng chung cho dashboard và các màn hình quản lý. Menu phải có nút **Đăng xuất** gọi `POST /api/auth/logout` **trước khi** xóa Context và `localStorage` (D48) |
| [FE][FR-USER-01/02] Giao diện quản lý tài khoản + đổi vai trò | Chờ backend FR-USER-01, FR-USER-02. Tạo tài khoản bắt buộc chọn 1 trong 5 vai trò, không có giá trị chọn sẵn (D43 mục 5). Danh sách không bao giờ hiện mật khẩu. Ẩn nút vô hiệu hóa và đổi vai trò trên chính tài khoản đang đăng nhập — backend vẫn chặn (409, D39 mục 7). Vô hiệu hóa, đổi vai trò, đặt lại mật khẩu đều có hộp thoại xác nhận |
| [FE][FR-CLASS-01] Giao diện xếp trẻ vào lớp + gán giáo viên chủ nhiệm | Chờ backend FR-CLASS-01. 3 lớp cố định, không có nút tạo lớp (D39 mục 3). Danh sách trẻ chỉ hiện họ tên, ngày sinh, lớp hiện tại (D45). Xếp sai nhóm tuổi thì hiện nguyên message từ backend |
| [FR-DASH-01/02] Dashboard tổng quan + thống kê số trẻ | Cần FR-STU-01. Tổng số trẻ + tách theo 3 lớp |
| [FR-DASH-03] Thống kê điểm danh | Chờ Đức xong FR-ATT-01. Tỷ lệ có mặt **theo tháng hiện tại**, tách theo lớp. Nhớ lọc `status = 'Present'` (xem ghi chú `check_in_time` ở D23) |
| [FR-DASH-04] Thống kê doanh thu | Tổng thu **tháng hiện tại** + số hóa đơn chưa thanh toán. Lấy số liệu bằng `ITuitionService.GetRevenueReportAsync()` (FR-TUITION-03, đã có, cùng nguồn với `GET /api/revenue-reports/current`), không tự tính lại. Hiển thị kỳ bằng `year`/`month`, không lấy `periodEndUtc` làm "đến ngày". Không có nút xuất file: xuất Excel/PDF chỉ dành cho Kế toán (FR-TUITION-04) |
| [Test] Kịch bản người dùng — Giáo viên | Chạy song song khi Đức xong từng module và Kiệt xong giao diện Giáo viên (D31). Với đón trả: khớp người chính, khớp người dự phòng, không khớp nhưng gọi xác nhận được, không ai xác nhận (không có bản ghi), trẻ chưa có người đón chính (409) |

### 🟡 Kiệt — Giao diện Giáo viên + Y tế + Phụ huynh (**20 thẻ**)

| Thẻ | Phụ thuộc |
| :---- | :---- |
| **[FE] Layout + menu điều hướng cho vai trò Giáo viên và Y tế** | **Không phụ thuộc ai — làm ngay.** Menu phải có nút **Đăng xuất** gọi `POST /api/auth/logout` **trước khi** xóa Context và `localStorage` (D48); timer hết hạn token chỉ xóa phiên ở máy, không gọi API (`onboarding-guide.md` §4.0.3). Làm luôn trang chủ `src/app/page.tsx`: chờ khôi phục phiên xong (`isLoading` = `false`), chưa đăng nhập thì sang `/login`, đã đăng nhập thì chuyển tới trang đầu của vai trò (§4.0.1); layout gặp người sai vai trò thì `router.replace("/")` |
| **[FE] Chuyển trang đăng nhập sang React Hook Form** | **Không phụ thuộc ai — làm ngay.** Hiện là bản khung dùng `useState`, chưa đúng D12. Xử lý thêm trạng thái 429 khi vượt giới hạn tần suất đăng nhập (D54). Đăng nhập xong chỉ gọi `router.replace("/")`; trang chủ `/` lo việc chuyển tới trang đầu của vai trò (`/teacher`, `/medical`, `/accountant`, `/parent`, `/admin`, xem `onboarding-guide.md` §4.0.1). Mở trang đăng nhập khi đã có phiên thì cũng chuyển về `/`; phần này cần trang chủ đã chuyển theo vai trò (làm trong thẻ layout Giáo viên và Y tế), nếu không `/` và `/login` sẽ chuyển qua lại mãi |
| **[FE] Đọc `fullName` từ `GET /api/auth/me` khi khôi phục phiên** | **Không phụ thuộc ai — làm ngay.** Backend đã trả `fullName` trong `GET /api/auth/me`, nhưng `restoreSession` trong `AuthContext.tsx` vẫn gán `fullName: ""` nên header mất họ tên sau khi reload. Đọc `fullName` từ `data` và thêm trường này vào kiểu response của `/me` |
| [FE][FR-ATT-01] Giao diện điểm danh vào lớp | API điểm danh đã có: `POST /api/attendances` gửi `{ childId, status }`, `status` là `Present` / `AbsentExcused` / `AbsentUnexcused` (hiển thị tiếng Việt); ngày và giờ do server đặt. Trẻ đã điểm danh hôm nay → 409, trẻ ngoài lớp mình → 404. Danh sách trẻ của lớp lấy từ API FR-HEALTH-07, còn chờ Đức |
| [FE][FR-PICKUP-01/02] Giao diện đón về + xác minh người đón | Chờ Đức. Hiện người đón chính trước, dự phòng sau, mỗi người có ảnh khuôn mặt, họ tên, mối liên hệ, SĐT, CCCD. Mỗi người có nút "Giao cho người này", gửi `pickupMethod` theo `priority` của người đó. Trẻ đã được đón trong ngày (ghép `GET /api/pickups?date=` với `GET /api/attendances?date=` theo `childId`) thì ẩn nút giao trẻ. Hệ thống **không** gọi điện: chỉ hiện số để giáo viên tự gọi bằng điện thoại của mình. Người lạ đến đón và đã được xác nhận qua điện thoại thì giáo viên bấm "Người khác đến đón — đã gọi xác nhận", nhập họ tên người đến đón và chọn ai đã đồng ý (người chính hoặc dự phòng). **Không** còn nút "Phụ huynh trực tiếp đón". Ảnh hết hạn thì xin URL mới (D53) |
| [FE][FR-HEALTH-01, FR-INCIDENT-01/02] Giao diện sức khỏe nhanh + ghi sự cố kèm ảnh | Chờ Đức. Form sức khỏe 3 trường: tâm trạng (dropdown 4 giá trị), nhiệt độ (tùy chọn), ghi chú (bắt buộc, tối đa 1000 ký tự). Chặn upload quá 5 ảnh hoặc ảnh > 5MB ngay ở FE. Ảnh sự cố hiển thị qua URL xin từ API (D53) |
| [FE][FR-HEALTH-04] Giao diện xem lịch sử sức khỏe/sự cố | Chờ Đức. Hiển thị trộn 3 loại bản ghi theo thời gian, có nhãn phân biệt loại |
| [FE][FR-ATT-03] Giao diện giáo viên xem lịch sử điểm danh lớp mình | API đã có: `GET /api/attendances?childId=&date=&classId=`. Chọn trẻ hoặc ngày (`yyyy-MM-dd`), thiếu cả hai → 400; `classId` chỉ để lọc khi giáo viên chủ nhiệm nhiều lớp. Trẻ hoặc lớp ngoài phạm vi → 404; ngày không có bản ghi hoặc giáo viên chưa có lớp → danh sách rỗng. Xem theo ngày làm được ngay; chọn theo trẻ lấy danh sách trẻ của lớp từ `GET /api/homeroom-children` (FR-HEALTH-07, đã có), mỗi trẻ có `id`, `fullName`. Chỉ xem, không có nút sửa (BR-ATTENDANCE-04) |
| [FE][FR-HEALTH-02/03] Giao diện Y tế theo dõi chiều cao/cân nặng | Chờ Đức |
| [FE][FR-HEALTH-07] Đánh dấu lưu ý sức khỏe trong danh sách lớp của giáo viên | API đã có: `GET /api/homeroom-children` trả `id`, `fullName`, `healthNotes` (`null` khi trẻ không có lưu ý). Trẻ có lưu ý phải **nổi bật** (biểu tượng hoặc màu) ngay trên màn hình điểm danh; bấm vào xem nội dung. Giáo viên chỉ xem, không có nút sửa |
| [FE][FR-MEDIA-01] Giáo viên chia sẻ ảnh hoạt động theo lớp | Chờ **Đức** (FR-MEDIA-01). Chỉ ảnh, không video (D22). Chọn một hoặc nhiều ảnh, chặn ngay ở FE quá 5 ảnh một lần, ảnh > 5 MB hoặc không phải JPEG/PNG (D39 mục 5). Chỉ đăng cho lớp mình chủ nhiệm |
| [FE][FR-HEALTH-06, FR-NOTI-02] Y tế ghi lưu ý sức khỏe + xem thông báo sự cố | Chờ Đức (lưu ý). API thông báo đã có: `GET /api/notifications?page=&pageSize=` trả `{ items: [{ id, message, createdAtUtc }], page, pageSize, totalCount }`, mới nhất trước, `pageSize` 1–100 (mặc định 20). Ô văn bản tối đa 1000 ký tự, có đếm ký tự, cho phép xóa trắng. Thông báo sự cố mở sang lịch sử của trẻ (FR-HEALTH-04) |
| **[FE] Layout + menu điều hướng cho vai trò Kế toán và Phụ huynh** | **Không phụ thuộc ai — làm ngay.** Menu phải có nút **Đăng xuất** gọi `POST /api/auth/logout` **trước khi** xóa Context và `localStorage` (D48) |
| **[FE] Bộ component dùng chung: bảng, form, phân trang, hộp thoại xác nhận** | **Không phụ thuộc ai — làm ngay.** Lead và Giang cũng dùng lại |
| [FE][FR-MENU-02] Giao diện thực đơn tuần cho phụ huynh (chỉ đọc) | Chờ Giang |
| [FE][FR-ATT-02] Phụ huynh xem lịch sử điểm danh | API đã có: `GET /api/children/{childId}/attendances`, trả `id`, `attendanceDate`, `checkInTimeUtc`, `status` (`Present` / `AbsentExcused` / `AbsentUnexcused`, hiển thị tiếng Việt), ngày mới nhất trước. Trẻ không phải con mình → 404; con mình chưa có bản ghi → danh sách rỗng. Chỉ xem, không có nút sửa (BR-ATTENDANCE-04). Danh sách con để chọn trẻ lấy từ `GET /api/children/mine` (`[KT] API danh sách con của phụ huynh`), còn chờ Giang |
| [FE][FR-MEDIA-02] Phụ huynh xem ảnh hoạt động | Chờ **Đức** (FR-MEDIA-02). Ảnh hiển thị bằng URL xin từ API, hạn 60 phút — hết hạn thì xin lại, **không** cache URL (D53) |
| [FE][FR-HEALTH-05, FR-INCIDENT-03] Phụ huynh xem sức khỏe + sự cố của con | Chờ **Đức** (sức khỏe, sự cố) và **Giang** (danh sách con để chọn trẻ, `GET /api/children/mine`). Lưu ý sức khỏe hiện ở đầu trang, kèm một dòng nhắc "sai hoặc thiếu thì báo Y tế". Ảnh sự cố hiển thị bằng URL xin từ API, hạn 60 phút |
| [FE][FR-TUITION-05] Phụ huynh xem hóa đơn | Chờ Giang. Hiện trạng thái chưa thanh toán / đã thanh toán bằng tiếng Việt. **Không** có nút thanh toán — phụ huynh nộp tiền trực tiếp cho nhà trường, Kế toán ghi nhận (D21) |
| [FE][FR-PICKUP-03, FR-NOTI-01] Phụ huynh đăng ký người đón + xem thông báo | Chờ Đức (người đón). API đã có: danh sách con để chọn trẻ `GET /api/children/mine`; thông báo `GET /api/notifications?page=&pageSize=` trả `{ items: [{ id, message, createdAtUtc }], page, pageSize, totalCount }`, mới nhất trước, `pageSize` 1–100 (mặc định 20). Hai khung: người đón chính (bắt buộc) và người dự phòng (tùy chọn, chỉ mở khi đã có người chính). Mỗi khung đủ họ tên, mối liên hệ, SĐT, CCCD, 1 ảnh khuôn mặt, và **ô xác nhận đồng ý** chưa đánh dấu sẵn, dùng đúng câu chữ ở D24; nút Lưu chỉ bật khi đã đánh dấu. Kiểm tra định dạng và ảnh ≤ 5 MB ngay ở FE. Người chính không có nút xóa |

---

## 5. Tổng số thẻ

| Người | Số thẻ | Cập nhật backend | Làm trên repo này |
| :---- | ----: | ----: | ----: |
| Lead 🔴 | 21 | 7 | 14 |
| Đức 🔵 | 25 | 21 | 4 |
| Giang 🟢 | 25 | 18 | 7 |
| Kiệt 🟡 | 20 | 0 | 20 |
| **Tổng** | **91** | **46** | **45** |

Thẻ cập nhật backend sang Done khi code vào `develop` (§3.4). Việc làm trên repo này tập trung ở
giao diện và kiểm thử: Kiệt 20 thẻ giao diện; Lead 5 thẻ dựng dự án, 6 thẻ giao diện Kế
toán, thẻ bucket Storage và 2 thẻ kiểm thử; Giang 3 thẻ giao diện Admin, 3 thẻ dashboard và 1 thẻ kiểm thử; Đức 4
thẻ kiểm thử.

---

## 6. Ba vấn đề về tiến độ cần chú ý

**1. Giao diện chờ backend.** Kiệt có 5 thẻ làm được ngay (hai layout, trang đăng nhập,
khôi phục phiên, bộ component dùng chung), phần còn lại chờ backend đã vào repo này. Lead cập nhật
backend ngay khi có code mới, đừng dồn nhiều tuần. Hết thẻ khởi động mà
backend chưa có thì làm giao diện với dữ liệu giả rồi nối API sau, đừng để ngồi không.

**2. Kiệt có nhiều thẻ giao diện nhất.** 20 thẻ, phần lớn dồn vào lúc backend Giáo viên, Y tế và
Phụ huynh xong. Giang review PR của Kiệt sớm để Kiệt không bị kẹt nhiều PR cùng lúc; các API phía
phụ huynh FR-MEDIA-02 (Đức), FR-TUITION-05 và `[KT] API danh sách con của phụ huynh` (Giang) cần
vào `develop` sớm vì các màn hình phụ huynh của Kiệt chờ chúng.

**3. Bucket Storage phải đặt trước khi chức năng ảnh vào `develop`.** `[KT] Đặt bucket Storage
sang private` là cấu hình trên Supabase của repo này. Chưa làm thẻ này thì `IFileStorageService`
vào `develop` rồi vẫn không chạy được, kéo theo FR-INCIDENT-02, FR-MEDIA-01 và FR-PICKUP-03. Thứ
tự các thẻ `[KT]` backend còn lại theo ghi chú của từng thẻ ở mục 4.

---

## 7. Quy ước vận hành board

Cách một thẻ đi qua các cột trong một vòng làm việc, kèm lệnh git tương ứng: `team-workflow.md`.

- **Giới hạn việc đang làm:** mỗi người tối đa **2 thẻ** ở cột "Đang làm".
- **Thẻ chỉ được kéo sang "Chờ Review"** khi đã đủ checklist Definition of Done ở
  `onboarding-guide.md` §7.1.
- **Thứ tự ưu tiên theo số người đang chờ:**
  1. `[KT] Đặt bucket Storage private` (Lead) — chức năng ảnh cần nó
  2. `[FE] Layout + menu điều hướng cho vai trò Kế toán và Phụ huynh` và `[FE] Bộ component dùng
     chung` (Kiệt) — giao diện Kế toán của Lead chờ
  3. `[FE] Layout + menu điều hướng cho vai trò Giáo viên và Y tế` (Kiệt) — mọi màn hình Giáo viên,
     Y tế chờ
  4. `[FE] Layout + menu điều hướng cho vai trò Admin` (Giang) — dashboard và màn hình Admin chờ
  5. Cập nhật backend của FR-ATT-01, FR-STU-02 và FR-TUITION-03 sớm — giao diện và dashboard chờ
     nhiều nhất
- **Migration trên DB dùng chung phải được Lead duyệt trước khi chạy** (guide §6). Migration đến
  qua commit cập nhật backend; Lead chạy lên database của repo này ngay khi code vào `develop`. Hiện có
  **bảy** migration được duyệt: thêm `mood` + `temperature_celsius`, migration bảo mật gộp,
  thêm cột `children.health_notes` (thẻ `[KT]` của Giang), migration người đón (thẻ `[KT]`
  của Đức), thêm cột `invoices.description` (thẻ FR-TUITION-02 của Giang), tạo sẵn 3 lớp cố
  định `SeedClasses` (thẻ FR-CLASS-01 của Giang, chỉ thêm dữ liệu), và migration `payments`
  (thẻ FR-TUITION-06 của Giang).
- **Thẻ bị chặn quá 3 ngày** → chuyển sang "Chờ quyết định" và báo Lead trong group.
- Mỗi thẻ khi làm xong ghi số PR vào phần bình luận để truy vết lúc báo cáo.

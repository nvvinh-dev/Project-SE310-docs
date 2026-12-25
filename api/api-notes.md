# Ghi chú API — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

> Phạm vi tích hợp OTP và lời mời phụ huynh nằm trong [quy ước API](api-conventions.md). Các đường dẫn thiết kế chưa có trong OpenAPI không dùng được trên bản backend mô tả ở đây.

`api/openapi.json` là hợp đồng API giữa frontend và backend, xuất từ Swagger của backend
(`/swagger/v1/swagger.json`) theo code trên nhánh `develop` ở commit `aabf81e`,
ngày 13/11/2026: OpenAPI 3.0.4, 84 endpoint, 130 schema. File được sinh ra, không sửa tay; cách tạo lại ở §4.

File này bổ sung những gì `openapi.json` không có hoặc ghi chưa đúng: vai trò được gọi từng endpoint,
status thành công thật, mã lỗi và quy ước chung.

| Tài liệu | Dùng khi |
| :---- | :---- |
| `api/openapi.json` | Tra đường dẫn, tham số, body request, schema response của một endpoint |
| File này | Tra vai trò được gọi, status thành công, mã lỗi chung; tạo lại `openapi.json` |
| `api/api-conventions.md` | Viết controller: route, status code, khuôn response, checklist PR |
| `frontend/ui-screens.md` | Màn hình nào gọi endpoint nào, hiện lỗi ra sao |

---

## 1. `openapi.json` có gì, thiếu gì

**Có:** method, đường dẫn, tham số path và query, body request, schema response. Tên schema trùng tên
record DTO của backend (`CheckInRequest`, `AttendanceResponse`...); response bọc trong `ApiResponse<T>`
nên có thêm schema ghép như `AttendanceResponseApiResponse`,
`AttendanceResponseIReadOnlyListApiResponse`. Tên trường camelCase, đúng như JSON thật.

**Thiếu hoặc ghi chưa đúng:**

| Điểm | Thực tế | Tra ở đâu |
| :---- | :---- | :---- |
| Mọi endpoint chỉ ghi response `200` | Endpoint tạo mới trả `201`; còn có các mã lỗi | §2, §3 |
| Không có vai trò | Mỗi action có `[Authorize(Roles = ...)]` riêng | §3 |
| Mọi endpoint gắn `security: Bearer`, kể cả đăng nhập | `POST /api/auth/login` không cần token | §3 |
| Giá trị liệt kê chỉ ghi `type: string` | Chỉ nhận đúng các giá trị trong `NhaTre.Domain.Constants` (`AttendanceStatuses`, `HealthMoods`, `Roles`...) | `frontend/ui-screens.md` §4.4 |
| Nhiều trường chuỗi ghi `nullable: true` | Swagger không đọc nullable của C#; trường như `childFullName`, `status` luôn có giá trị | DTO trong `backend/NhaTre.Application/DTOs/<Module>/` (`string?` mới là cho phép `null`) |
| Không có ràng buộc độ dài, định dạng, bắt buộc | Kiểm ở validator FluentValidation | `backend/NhaTre.Application/Validators/<Module>/`; giới hạn hiển thị trên form ghi ở mục SCR của `ui-screens.md` |
| Tham số query đều ghi không bắt buộc | `GET /api/attendances` phải có `childId` hoặc `date`, `GET /api/pickups` phải có `date`; thiếu thì 400. `GET /api/weekly-menus` phải có `weekStartDate` là ngày thứ Hai; thiếu hoặc không phải thứ Hai thì 400 | Mục SCR gọi endpoint đó trong `ui-screens.md` |
| Trường thời điểm trong body chỉ ghi `format: date-time` | `occurredAtUtc` của `POST /api/incidents` phải kèm múi giờ (`...Z` hoặc `...+07:00`) và không được sau hiện tại quá 5 phút; thiếu múi giờ thì 400 | D39 mục 17; SCR-TCH-03 |
| Body multipart của `POST` và `PUT /api/children/{childId}/pickup-persons...` ghi tên trường PascalCase (`FullName`...), `facePhoto` là mảng | Tên trường form không phân biệt hoa thường nên gửi camelCase như JSON. `facePhoto` đúng 1 ảnh khi thêm, tối đa 1 khi sửa; JPEG hoặc PNG, tối đa 5 MB; cả request tối đa 10 MB, quá thì 413 | D24, D39 mục 5; SCR-PAR-04 |
| Body multipart của `POST /api/incidents/{id}/photos` và `POST /api/classes/{classId}/activity-photos` không ghi giới hạn | `photos` từ 1 tới 5 ảnh, JPEG hoặc PNG theo cả `Content-Type` lẫn đuôi tên file, mỗi ảnh tối đa 5 MB; một ảnh sai thì cả lần gửi bị từ chối (400). Cả request tối đa 40 MB, quá thì 413 | D39 mục 5; SCR-TCH-03, SCR-TCH-06 |
| `HealthHistoryItemResponse` (phần tử `items` của `GET /api/school-children/{childId}/health-history`) chỉ ghi `id`, `occurredAtUtc` | Swagger không đọc `[JsonPolymorphic]`. Mỗi phần tử có `type` đứng đầu, rồi `id`, `occurredAtUtc` và đúng các trường của loại đó: `Incident` thêm `description`, `photoCount`; `QuickHealthStatus` thêm `mood`, `temperatureCelsius`, `notes`; `GrowthMeasurement` thêm `heightCm`, `weightKg` | `backend/NhaTre.Application/DTOs/Health/HealthHistoryItemResponse.cs`; SCR-MED-02 |
| Không có mô tả nghiệp vụ | | FR, BR, UC, AC của chức năng |

---

## 2. Mã lỗi

Mọi response, kể cả lỗi, theo khuôn `ApiResponse<T>` `{ success, data, message, errors }` (D38).
Quy ước chung (`api/api-conventions.md` §4):

| Mã | Khi nào |
| :---- | :---- |
| 400 | Dữ liệu tự nó sai: validator hoặc model binding; `errors` liệt kê từng lỗi |
| 401 | Thiếu token, token sai hay hết hạn, tài khoản bị vô hiệu hóa, bị đổi vai trò, phiên bị thu hồi (D48); đăng nhập sai |
| 403 | Đúng là đã đăng nhập nhưng sai vai trò |
| 404 | Bản ghi không tồn tại, hoặc ngoài phạm vi của người gọi (không phải con mình, không thuộc lớp mình) |
| 405, 415 | Sai method, sai `Content-Type` (framework sinh) |
| 409 | Dữ liệu hợp lệ nhưng xung đột trạng thái nghiệp vụ (gần như mọi vi phạm BR) |
| 413 | Body vượt giới hạn dung lượng: request multipart người đón quá 10 MB, ảnh sự cố quá 40 MB (framework sinh, message chung) |
| 429 | Chỉ `POST /api/auth/login`: quá 5 lần một phút theo IP |
| 500 | Lỗi ngoài dự đoán; message chung, không lộ chi tiết |

Một endpoint cụ thể trả những mã nào thì xem `switch` theo `Outcome` trong action của controller
(`backend/NhaTre.API/Controllers/`), hoặc mục Hành vi của màn hình gọi nó trong `ui-screens.md`.

---

## 3. Danh sách endpoint

Vai trò ghi theo claim `role` (`Admin`, `Teacher`, `Accountant`, `Medical`, `Parent`). "Thành công"
là status khi thao tác thành công. Nhóm là tag trong `openapi.json`, trùng tên controller. Bảng lấy
từ code controller và khớp đủ 84 endpoint của `openapi.json`.

| Nhóm | Method | Đường dẫn | Vai trò | Thành công |
| :---- | :---- | :---- | :---- | :---- |
| Attendance | GET | `/api/attendances` | Teacher | 200 |
| Attendance | POST | `/api/attendances` | Teacher | 201 |
| Attendance | GET | `/api/attendances/{id}` | Teacher | 200 |
| Attendance | GET | `/api/children/{childId}/attendances` | Parent | 200 |
| Auth | POST | `/api/auth/login` | Không cần đăng nhập | 200 |
| Auth | POST | `/api/auth/logout` | Mọi vai trò | 200 |
| Auth | GET | `/api/auth/me` | Mọi vai trò | 200 |
| ChildGuardians | GET | `/api/children/{childId}/guardians` | Accountant | 200 |
| ChildGuardians | POST | `/api/children/{childId}/guardians` | Accountant | 201 |
| ChildGuardians | DELETE | `/api/children/{childId}/guardians/{guardianUserId}` | Accountant | 200 |
| ChildGuardians | GET | `/api/parent-accounts` | Accountant | 200 |
| Children | GET | `/api/children` | Accountant | 200 |
| Children | POST | `/api/children` | Accountant | 201 |
| Children | GET | `/api/children/mine` | Parent | 200 |
| Children | GET | `/api/children/{id}` | Accountant | 200 |
| Children | PUT | `/api/children/{id}` | Accountant | 200 |
| Classes | GET | `/api/class-placements` | Admin | 200 |
| Classes | PUT | `/api/class-placements/{childId}` | Admin | 200 |
| Classes | GET | `/api/classes` | Admin | 200 |
| Classes | PUT | `/api/classes/{id}/assistant-teachers` | Admin | 200 |
| Classes | PUT | `/api/classes/{id}/homeroom-teacher` | Admin | 200 |
| Complaints | GET | `/api/children/{childId}/complaints` | Parent | 200 |
| Complaints | POST | `/api/children/{childId}/complaints` | Parent | 201 |
| Complaints | GET | `/api/complaints` | Admin | 200 |
| Complaints | PUT | `/api/complaints/{id}/handling` | Admin | 200 |
| Dashboard | GET | `/api/dashboard/attendance-statistics` | Admin | 200 |
| Dashboard | GET | `/api/dashboard/child-statistics` | Admin | 200 |
| Health | GET | `/api/children/{childId}/growth-measurements` | Medical | 200 |
| Health | POST | `/api/children/{childId}/growth-measurements` | Medical | 201 |
| Health | GET | `/api/children/{childId}/health` | Parent | 200 |
| Health | PUT | `/api/children/{childId}/health-notes` | Medical | 200 |
| Health | GET | `/api/growth-measurements/{id}` | Medical | 200 |
| Health | GET | `/api/homeroom-children` | Teacher | 200 |
| Health | GET | `/api/homeroom-children/{childId}` | Teacher | 200 |
| Health | POST | `/api/quick-health-statuses` | Teacher | 201 |
| Health | GET | `/api/quick-health-statuses/{id}` | Teacher | 200 |
| Health | GET | `/api/school-children` | Medical | 200 |
| Health | GET | `/api/school-children/{childId}/health-history` | Medical | 200 |
| Incidents | GET | `/api/children/{childId}/incidents` | Parent | 200 |
| Incidents | GET | `/api/children/{childId}/incidents/{incidentId}` | Parent | 200 |
| Incidents | POST | `/api/incidents` | Teacher | 201 |
| Incidents | GET | `/api/incidents/{id}` | Teacher, Medical | 200 |
| Incidents | POST | `/api/incidents/{id}/photos` | Teacher | 201 |
| Media | GET | `/api/children/{childId}/activity-photos` | Parent | 200 |
| Media | POST | `/api/classes/{classId}/activity-photos` | Teacher | 201 |
| Media | GET | `/api/homeroom-classes` | Teacher | 200 |
| Menu | GET | `/api/weekly-menus` | Accountant, Parent | 200 |
| Menu | POST | `/api/weekly-menus` | Accountant | 201 |
| Menu | PUT | `/api/weekly-menus/{id}` | Accountant | 200 |
| Notifications | GET | `/api/notifications` | Parent, Medical, Admin | 200 |
| Notifications | POST | `/api/notifications/school-closures` | Accountant | 200 |
| Pickup | GET | `/api/children/{childId}/pickup-persons` | Parent | 200 |
| Pickup | POST | `/api/children/{childId}/pickup-persons` | Parent | 201 |
| Pickup | GET | `/api/children/{childId}/pickup-persons/{id}` | Parent | 200 |
| Pickup | PUT | `/api/children/{childId}/pickup-persons/{id}` | Parent | 200 |
| Pickup | DELETE | `/api/children/{childId}/pickup-persons/{id}` | Parent | 200 |
| Pickup | GET | `/api/homeroom-children/{childId}/pickup-persons` | Teacher | 200 |
| Pickup | GET | `/api/pickups` | Teacher | 200 |
| Pickup | POST | `/api/pickups` | Teacher | 201 |
| Pickup | GET | `/api/pickups/{id}` | Teacher | 200 |
| Teachers | GET | `/api/teacher-accounts` | Accountant | 200 |
| Teachers | GET | `/api/teachers` | Accountant | 200 |
| Teachers | POST | `/api/teachers` | Accountant | 201 |
| Teachers | GET | `/api/teachers/{id}` | Accountant | 200 |
| Tuition | GET | `/api/children/{childId}/invoices` | Parent | 200 |
| Tuition | GET | `/api/children/{childId}/invoices/{invoiceId}` | Parent | 200 |
| Tuition | GET | `/api/invoices` | Accountant | 200 |
| Tuition | POST | `/api/invoices` | Accountant | 201 |
| Tuition | GET | `/api/invoices/{id}` | Accountant | 200 |
| Tuition | PUT | `/api/invoices/{id}` | Accountant | 200 |
| Tuition | POST | `/api/invoices/{id}/record-payment` | Accountant | 200 |
| Tuition | GET | `/api/revenue-reports/current` | Accountant | 200 |
| Tuition | GET | `/api/tuition-fees` | Accountant | 200 |
| Tuition | POST | `/api/tuition-fees` | Accountant | 201 |
| Tuition | GET | `/api/tuition-fees/{id}` | Accountant | 200 |
| Tuition | PUT | `/api/tuition-fees/{id}` | Accountant | 200 |
| Users | GET | `/api/users` | Admin | 200 |
| Users | POST | `/api/users` | Admin | 201 |
| Users | GET | `/api/users/{id}` | Admin | 200 |
| Users | PUT | `/api/users/{id}` | Admin | 200 |
| Users | POST | `/api/users/{id}/activate` | Admin | 200 |
| Users | POST | `/api/users/{id}/change-role` | Admin | 200 |
| Users | POST | `/api/users/{id}/deactivate` | Admin | 200 |
| Users | POST | `/api/users/{id}/reset-password` | Admin | 200 |

Các thống kê của dashboard Admin (FR-DASH) chung tiền tố `/api/dashboard/`, mỗi thống kê một đường
dẫn con. Đây là ngoại lệ của quy tắc danh từ số nhiều (`api/api-conventions.md` §2.1): dashboard
không phải một tập bản ghi; FR-DASH-03, FR-DASH-04 dùng tiếp tiền tố này.

Endpoint mà màn hình cần nhưng chưa có trong bảng là endpoint còn chờ; `ui-screens.md` ghi "Chờ" kèm
thẻ backend.

---

## 4. Tạo lại `openapi.json`

Làm mỗi khi backend trên `develop` đổi (sau mỗi commit `chore: cập nhật backend`), rồi sửa commit
và ngày ở §0, cập nhật bảng §3 nếu có endpoint thêm, bớt hay đổi vai trò.

1. Ở nhánh `develop` mới nhất, chạy backend ở chế độ Development (Swagger chỉ bật ở Development):

   ```bash
   dotnet run --project backend/NhaTre.API
   ```

2. Tải file Swagger, định dạng thụt lề 2 cho dễ đọc diff, ghi đè `docs/api/openapi.json`:

   ```bash
   curl -s http://localhost:5015/swagger/v1/swagger.json \
     | python -X utf8 -c "import json,sys; d=json.load(sys.stdin); print(json.dumps(d, ensure_ascii=False, indent=2))" \
     > docs/api/openapi.json
   ```

   Phải có `-X utf8`: trên Windows thiếu cờ này thì chữ tiếng Việt trong file bị hỏng mã hóa.

3. Xem `git -C docs diff api/openapi.json` để biết endpoint nào đổi, rồi commit trong repo tài liệu.

Backend chạy lúc này kết nối vào database dùng chung, nhưng chỉ đọc file Swagger nên không ghi dữ
liệu.

---

## 5. Frontend dùng thế nào

- Kiểu dữ liệu trong `src/types/` vẫn viết tay (`frontend/frontend-architecture.md` §5). Khi viết
  hay sửa kiểu, mở `openapi.json`, tìm schema trùng tên DTO (`components.schemas.<Tên>`) và chép
  đúng tên trường, kiểu, định dạng (`uuid`, `date`, `date-time`).
- Trường `nullable` và giá trị liệt kê thì đối chiếu thêm với §1, vì Swagger ghi chưa đúng.
- Không sinh code client hay kiểu từ `openapi.json`: việc đó cần thêm package (D35).

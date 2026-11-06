# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tổng quan

Web quản lý nhà trẻ cho 5 vai trò: Admin, Giáo viên, Kế toán/Văn phòng, Y tế, Phụ huynh.
Backend ASP.NET Core 10 (4 project), frontend Next.js 16 (App Router, React 19, Tailwind 4).
Database PostgreSQL trên Supabase — **cả nhóm dùng chung một database**, không có DB riêng
từng máy. Code, chú thích, message lỗi và commit đều viết bằng tiếng Việt.

## Lệnh

Chạy từ thư mục gốc:

```bash
dotnet build backend/NhaTreManagement.slnx          # DoD: 0 warning
dotnet run --project backend/NhaTre.API             # http://localhost:5015, Swagger ở /swagger (chỉ Development)
dotnet run --project backend/NhaTre.API --launch-profile https   # thêm https://localhost:7137; chỉ profile này mới thử được chuyển hướng HTTPS (D56)
dotnet ef migrations add <Ten> --project backend/NhaTre.Infrastructure --startup-project backend/NhaTre.API
dotnet ef database update --project backend/NhaTre.Infrastructure --startup-project backend/NhaTre.API
```

```bash
cd frontend
npm run dev      # http://localhost:3000
npm run build    # DoD: build sạch
npm run lint     # không nằm trong DoD; code khung hiện có vẫn còn cảnh báo lint sẵn
```

- Secret đặt bằng `dotnet user-secrets` trong `backend/NhaTre.API`:
  `ConnectionStrings:DefaultConnection` và `Jwt:Key`. Thiếu `Jwt:Key` thì app dừng ngay lúc
  khởi động. Chức năng ảnh cần thêm `Supabase:Url` (`https://<mã-project>.supabase.co`) và
  `Supabase:ServiceKey`; hai giá trị này đọc lúc gọi hàm, không chặn khởi động: máy thiếu thì app
  vẫn chạy, chỉ request đụng tới ảnh trả 500. Không đưa các giá trị này vào file nào trong repo.
- Frontend đọc `NEXT_PUBLIC_API_BASE_URL` từ `frontend/.env.local` (mẫu ở `.env.example`).
  Đổi cổng frontend thì phải thêm origin vào `Cors:AllowedOrigins` trong `appsettings.json`.
- **Chưa có project test tự động** (`tests/` rỗng). API được kiểm bằng Swagger, Postman hoặc
  `backend/NhaTre.API/NhaTre.API.http`. Tài khoản seed: `admin@nhatre.local` / `Admin@123456`.
- Postman Collection dùng chung: `docs/testing/NhaTre.postman_collection.json`, chạy cả bộ bằng
  `npx newman run docs/testing/NhaTre.postman_collection.json` khi backend đang chạy. Biến của
  collection có 4 tài khoản test tạo thẳng trong DB dùng chung (`giaovien.test@`, `ketoan.test@`,
  `yte.test@`, `phuhuynh.test@` + `nhatre.local`, mật khẩu cùng khuôn Admin, ví dụ
  `KeToan@123456`); không vô hiệu hóa, đổi vai trò hay đặt lại mật khẩu của chúng. Nhóm W của
  collection ghi dữ liệu thật (trẻ `[TEST] Bé Postman`, hóa đơn của trẻ đó, biểu phí nếu trường
  chưa có) và dùng lại bản ghi đã có; nhóm F đăng xuất tài khoản Phụ huynh test. Thêm endpoint
  mới thì thêm request vào collection.
- `POST /api/auth/login` giới hạn 5 lần/phút theo IP. Mỗi lần gọi (kể cả sai mật khẩu) tốn một
  lượt; gặp 429 khi test thì chờ hết phút.
- `dotnet run` kết nối thẳng vào DB dùng chung. App không tự chạy migration, chỉ seed Admin khi
  bảng `users` trống.

## Kiến trúc backend

Chiều phụ thuộc: `Domain ← Application ← Infrastructure`, `API → Application + Infrastructure`.
Application khai báo interface (`IAuthRepository`, `ITokenService`, `IPasswordHasher`),
Infrastructure hiện thực. **Chỉ Repository ở Infrastructure được gọi `AppDbContext`** (ngoại lệ
duy nhất: `ActiveUserMiddleware`). Repository viết theo từng tính năng, chỉ khai báo đúng method
cần dùng — không làm generic repository hay unit-of-work (D35).

**Thêm một module** — chép đúng khuôn của Auth:

1. DTO dạng `record` ở `NhaTre.Application/DTOs/{Module}/`, không dùng Entity làm DTO.
2. Validator FluentValidation ở `NhaTre.Application/Validators/{Module}/`, message tiếng Việt.
   Validator chỉ kiểm tra hình dạng dữ liệu; kiểm tra trạng thái nghiệp vụ nằm ở Service.
3. Interface repository/service ở `NhaTre.Application/Interfaces/`, service ở
   `NhaTre.Application/Services/`, repository ở `NhaTre.Infrastructure/Persistence/Repositories/`.
4. Controller ở `NhaTre.API/Controllers/`, gọi validator **tường minh** (không có auto-validation),
   rồi gọi Service, rồi dịch kết quả sang status code.
5. Đăng ký DI trong `Program.cs` đủ 3 dòng: repository, service, `IValidator<TRequest>`. Thiếu
   validator thì lỗi lúc gọi endpoint, không phải lúc build.

Thư mục `NhaTre.Application/common/` viết thường nhưng namespace là `NhaTre.Application.Common`.

**Khuôn response.** Mọi response là `ApiResponse<T>` `{ success, data, message, errors }`, kể cả
lỗi (D38). `Program.cs` đã bọc tập trung: 400 do model binding (`InvalidModelStateResponseFactory`),
401/403 (`JwtBearerEvents`), 404/405/415 (`SuppressMapClientErrors` + `UseStatusCodePages`), 429
(`AddRateLimiter.OnRejected`), 500 (`GlobalExceptionHandler`). Controller không tự viết lại các
trường hợp này và không bắt `Exception` chung chung.

**Status code** (chi tiết ở `docs/api/api-conventions.md` §4):
- 400 = dữ liệu tự nó sai (validator). 409 = hợp lệ nhưng xung đột trạng thái trong DB (Service,
  gần như mọi vi phạm BR-*). 201 dùng `CreatedAtAction`.
- Đúng vai trò nhưng bản ghi ngoài phạm vi (không phải con mình, không phải lớp mình) trả **404,
  không phải 403**. `[Authorize(Roles = ...)]` không chặn được việc này; Service phải tự kiểm tra
  quan hệ sở hữu cho mọi endpoint mà Parent/Teacher đụng vào một trẻ/lớp cụ thể.
- Message tiếng Việt, không lộ tên bảng/cột/class hay nội dung exception (NFR-SEC-03).

**Xác thực** (D20):
- JWT HS256 hạn 10 giờ, claim `sub` (Guid của user) và `role`. `MapInboundClaims = false` nên đọc
  bằng `User.FindFirst(JwtRegisteredClaimNames.Sub)` và `User.FindFirst("role")`. Thêm claim mới
  phải sửa đồng bộ `TokenService` và mọi nơi đọc.
- Claim `role` là hằng số tiếng Anh trong `NhaTre.Domain.Constants.Roles`, ánh xạ từ `role_id`
  1–5 qua `Roles.FromRoleId`, chiều ngược lại qua `Roles.ToRoleId` (`Roles.IsValid` cho
  validator). Không gõ số `role_id` tay. Không dùng `roles.name` (tiếng Việt) làm claim.
- Mọi action phải có `[Authorize(Roles = Roles.X)]` bằng hằng số; public duy nhất là login.
- `ActiveUserMiddleware` đọc lại `is_active` và `role_id` ở **mỗi** request đã đăng nhập, lệch với
  token thì trả 401. Query thêm này là chủ ý — không "tối ưu" bỏ đi.
- Email (`login_identifier`) chuẩn hóa `Trim().ToLowerInvariant()` ở tầng Application, cả trước
  khi lưu lẫn trước khi so sánh.

**Thứ tự pipeline** trong `Program.cs`: `SecurityHeadersMiddleware` → ExceptionHandler →
StatusCodePages → HttpsRedirection → CORS → RateLimiter → Authentication → `ActiveUserMiddleware` →
Authorization. `SecurityHeadersMiddleware` (D55) đứng đầu và gắn header trong `Response.OnStarting`,
vì `UseExceptionHandler` xóa header trước khi ghi lỗi 500. CORS phải đứng trước
Authentication để preflight không bị 401. Rate limit chỉ gắn cho login (`[EnableRateLimiting("LoginPolicy")]`).

**EF Core / dữ liệu:**
- Tên bảng/cột `snake_case` nhờ `UseSnakeCaseNamingConvention()`; entity vẫn viết PascalCase.
- Cấu hình Fluent API đặt ở `Persistence/Configurations/*Configuration.cs`, tự nạp bằng
  `ApplyConfigurationsFromAssembly`.
- Khóa ngoại kiểu "người ghi nhận" (`recorded_by_...`) dùng `DeleteBehavior.Restrict` (D37).
- Không xóa cứng dữ liệu nghiệp vụ. Xóa tài khoản = `users.is_active = false`. Cả hệ thống chỉ có
  hai endpoint `DELETE` (phụ huynh xóa người đón dự phòng, Kế toán gỡ liên kết phụ huynh–trẻ).
- Giá trị liệt kê lưu chuỗi tiếng Anh, định nghĩa một chỗ trong `NhaTre.Domain.Constants`
  (`Roles`, `HealthMoods`, ...), frontend hiển thị tiếng Việt. Không gõ chuỗi tay ở Service/Controller.
- `DateTime` trả ra luôn là UTC, tên trường kết thúc bằng `Utc`. JSON camelCase mặc định.
- Mọi bảng trong schema `public` bật RLS, không có policy: chặn Data API của Supabase (vai trò
  `anon`, `authenticated`; Data API cũng không mở schema nào). Backend kết nối bằng `postgres`
  (BYPASSRLS) nên không bị ảnh hưởng. Migration tạo bảng mới thì bật RLS cho bảng đó ngay sau khi
  chạy (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`), rồi kiểm cảnh báo bảo mật của Supabase: mức
  ERROR phải về 0, mức INFO "RLS enabled no policy" là chủ ý.

**Ảnh** (D22, D53): mọi thao tác đi qua `IFileStorageService` (Application), hiện thực
`SupabaseFileStorageService` (Infrastructure) gọi REST API của Supabase Storage bằng typed
`HttpClient`, không dùng SDK. Bucket `photos` private, ba thư mục là hằng số `StorageFolders`.
- `UploadAsync(stream, StorageFolders.X, ImageContentTypes.X)` tự sinh tên file và trả khóa dạng
  `incidents/<guid>.jpg` để lưu vào `file_reference` / `face_photo_reference`; database không lưu
  URL. Số lượng, dung lượng, Content-Type và phần mở rộng kiểm ở tầng Api trước khi gọi
  (D39 mục 5, D44 mục 5).
- `GetSignedUrlAsync` cấp URL ký hạn 60 phút; chỉ gọi sau khi đã kiểm phạm vi (ngoài phạm vi → 404).
- `DeleteAsync` xóa file cũ khi thay ảnh, thay người hoặc xóa người đón dự phòng (D24); file không
  còn trên Storage thì không lỗi.
- Lỗi từ Storage hoặc thiếu `Supabase:*` ném exception, `GlobalExceptionHandler` trả 500.

## Kiến trúc frontend

Tóm tắt; đầy đủ ở `docs/frontend/frontend-architecture.md`.

- `src/lib/axios.ts` export `apiClient` — Axios instance duy nhất. Token giữ trong biến in-memory
  (`setAuthToken`), localStorage chỉ để khôi phục phiên lúc tải lại trang. Interceptor tự đính
  `Bearer`; gặp 401 (trừ request login) thì xóa token và chuyển về `/login`.
- Đọc lỗi luôn qua `toApiError(err)` → `ApiError { message, errors, status }`, hiển thị `message`
  tiếng Việt từ backend, không if/else theo từng status.
- `src/context/AuthContext.tsx`: `useAuth()` trả `user`, `token`, `login`, `logout`; khôi phục phiên
  bằng `GET /api/auth/me` và tự xóa phiên ở máy đúng lúc `expiresAtUtc`. Chỉ nút Đăng xuất gọi
  `logout()` (gọi `POST /api/auth/logout` rồi xóa phiên); timer hết hạn không gọi API, vì gọi sẽ
  đăng xuất mọi máy khác và ghi `logout` giả vào `security_events` (D48). `src/app/providers.tsx`
  gắn `QueryClientProvider` và `AuthProvider`.
- Route chia theo nhóm vai trò: `(auth)`, `(admin)`, `(teacher)`, `(accountant)`, `(medical)`,
  `(parent)`. URL có tiền tố vai trò (onboarding §4.0.1): `(teacher)/teacher/attendance/page.tsx` →
  `/teacher/attendance`; tiền tố là claim `role` viết thường, trang đầu của vai trò là `/<vai-trò>`.
  Chuyển hướng theo vai trò chỉ nằm ở `src/app/page.tsx` (chờ `isLoading` xong mới chuyển); login
  xong và layout gặp sai vai trò chỉ `router.replace("/")`.
  Alias `@/*` → `src/*`. `src/types/auth.ts` phản chiếu `ApiResponse<T>` của backend.
- Quy ước: React Hook Form cho mọi form (D12), TanStack Query cho đọc/ghi (D13); đủ 3 trạng thái
  đang tải / lỗi / rỗng; ảnh xin URL ký qua API và xử lý URL hết hạn (D53). Frontend không bao giờ
  gọi Supabase trực tiếp (D17).
- Một font Be Vietnam Pro qua `next/font/google`, icon SVG viết thẳng, không nạp gì từ CDN (D11).
  `app/layout.tsx` và `app/globals.css` là file khung chung, sửa phải được Lead đồng ý.

## Tài liệu và quyết định

`docs/` là **một repo git riêng, private**: `nvvinh-dev/Project-SE310-docs`, nhánh `main`, clone
lồng vào thư mục `docs/` của dự án (repo mã nguồn bỏ qua `docs/` qua `.gitignore`). `DECISIONS.md`
nằm trong đó: `docs/DECISIONS.md`. Chú thích dạng `D20`, `D38`, `D39 mục 1` trong code trỏ tới mục
`## Dxx — ...` của file này.

- `docs/api/api-conventions.md` — Controller mẫu, route, status code, checklist PR. Đọc trước khi
  viết Controller.
- `docs/api/openapi.json` — hợp đồng API xuất từ Swagger của backend trên `develop` (sinh ra, không
  sửa tay). `docs/api/api-notes.md` bổ sung vai trò và status thành công của từng endpoint, mã lỗi
  chung, những gì `openapi.json` ghi chưa đúng, và cách tạo lại file.
- `docs/api/parent-health.md` — hợp đồng FR-HEALTH-05 đã merge: route phụ huynh, JSON và mã lỗi.
- `docs/business/user-roles.md` §7 — ma trận vai trò–quyền, dùng để quyết định `[Authorize]`.
- `docs/business/business-rules.md` (mã BR-*), `docs/requirements/functional-requirements.md`
  (mã FR-*), `docs/database/database-design.md` (thiết kế bảng).
- `docs/onboarding/onboarding-guide.md` §8.1 — bảng nào thuộc thành viên nào.
- `docs/frontend/ui-screens.md` — mã màn hình `SCR-*`, điều hướng theo vai trò, bố cục, API, trạng
  thái và hành vi từng màn hình. Đọc trước khi làm một màn hình; đổi hành vi màn hình thì sửa file
  này trước rồi mới sửa code. Thẻ `[FE]` trên Trello chỉ ghi mã SCR và phụ thuộc.
- `docs/frontend/design-system.md` — token màu, tông trạng thái, chữ, khoảng cách, component dùng
  chung và props, responsive, truy cập. Đọc trước khi dựng giao diện một màn hình.
- `docs/frontend/frontend-conventions.md` — thư mục một màn hình, đặt tên, query key và làm mới sau
  khi ghi, phân trang, form, lỗi, ngày giờ, từ ngữ trên giao diện, danh sách cấm. Module mẫu là SCR-ADM-02
  (`src/app/(admin)/admin/users/`).
- `docs/frontend/frontend-architecture.md` — công nghệ và phiên bản, thư mục, routing và
  `RoleGuard`, render và lấy dữ liệu, state, xác thực, biến môi trường, cách chạy.
- `docs/testing/testing-strategy.md` — các loại kiểm thử, gắn ca kiểm với mã AC, dữ liệu test trên
  DB dùng chung, Postman cho backend, dữ liệu giả và checklist kiểm tay một màn hình cho frontend.

**Làm việc gì thì đọc file nào.** Không đọc hết tài liệu; mỗi việc đọc đúng các file dưới (đường dẫn
tính từ `docs/`):

| Việc | Đọc |
| :---- | :---- |
| Code một màn hình | Mục SCR của màn hình và §4 trong `frontend/ui-screens.md`; `frontend/design-system.md`; `frontend/frontend-conventions.md`; `frontend/frontend-architecture.md` khi đụng routing, phiên đăng nhập hay cách gọi API; FR, BR, AC ghi ở dòng "Yêu cầu" của màn hình; schema của endpoint trong `api/openapi.json`, vai trò và chỗ Swagger ghi chưa đúng ở `api/api-notes.md`; module mẫu `src/app/(admin)/admin/users/` |
| Thêm hay sửa component dùng chung | `frontend/design-system.md` §1, §5; `frontend/frontend-conventions.md`; các component đang có trong `src/components/` |
| Code một API | `api/api-conventions.md`; FR, BR, UC, AC của thẻ; `business/user-roles.md` §7; `database/database-design.md`; các mục D được trích; khuôn module Auth (mục "Kiến trúc backend") |
| Đổi bảng hay viết migration | `database/database-design.md`; BR liên quan; D51; quy tắc migration ở mục "Backend và tài liệu nghiệp vụ" |
| Kiểm thử một màn hình trước khi mở PR | `testing/testing-strategy.md` §0.2, §0.3, §3; mục SCR trong `frontend/ui-screens.md` |
| Review PR frontend | Mục SCR trong `frontend/ui-screens.md`; `frontend/design-system.md`; `frontend/frontend-conventions.md` §8, §9; checklist và cách review ở `testing/testing-strategy.md` §3.3, §3.4; Definition of Done thẻ frontend ở `onboarding/trello-board.md` §3.3 |
| Review PR backend | Checklist PR trong `api/api-conventions.md`; BR và AC của thẻ; `business/user-roles.md` §7 |
| Đổi hành vi một màn hình hay một quy tắc | Sửa D, BR, FR liên quan trước, rồi `frontend/ui-screens.md`, rồi mới sửa code |
| Chạy thử API | `testing/testing-strategy.md` §0.3, §2; `testing/NhaTre.postman_collection.json`; mục "Lệnh" ở trên |

**Khi tài liệu mâu thuẫn**, tài liệu đứng trước trong danh sách dưới đúng, tài liệu đứng sau phải sửa
theo:

1. `DECISIONS.md` (D) — quyết định hiện hành.
2. `business/business-rules.md` (BR) và ma trận quyền `business/user-roles.md` §7.
3. `requirements/functional-requirements.md` (FR), rồi `business/use-cases.md` (UC), rồi
   `requirements/acceptance-criteria.md` (AC).
4. Tài liệu thiết kế: `database/database-design.md`, `api/api-conventions.md`,
   `architecture/architecture.md`.
5. Tài liệu frontend: `frontend/ui-screens.md` về hành vi màn hình; `frontend/design-system.md` về
   hình thức; `frontend/frontend-conventions.md` và `frontend/frontend-architecture.md` về cách viết
   code.
6. Mô tả thẻ Trello, chú thích trong code, code hiện có.

Gặp mâu thuẫn thì báo Lead (`onboarding/team-workflow.md` §10), không tự chọn một bên rồi code theo.

Tài liệu mô tả **thiết kế đích**; code mới xong phần Auth (gồm đăng xuất và thu hồi token: claim
`tv` so với `users.token_version` ở `ActiveUserMiddleware` — D48), schema ban đầu, hồ sơ trẻ
(FR-STU-01), biểu phí, hóa đơn và báo cáo doanh thu (FR-TUITION-01, FR-TUITION-02,
FR-TUITION-03: `GET /api/revenue-reports/current`, kỳ là tháng hiện tại theo giờ Việt Nam,
`[periodStartUtc, periodEndUtc)`; `unpaidInvoiceCount` đếm mọi hóa đơn còn `unpaid`, không lọc theo
tháng; dashboard FR-DASH-04 gọi lại `ITuitionService.GetRevenueReportAsync()`), phụ huynh xem
hóa đơn của con (FR-TUITION-05: `GET /api/children/{childId}/invoices` và `.../{invoiceId}` trong
`TuitionController`, giờ đặt `[Authorize]` ở mức class và `Roles` ở từng action; phạm vi lọc qua
`child_guardians` theo `sub` ngay trong truy vấn, Service kiểm liên kết trước bằng
`IChildGuardianRepository.LinkExistsAsync` để tách trẻ ngoài phạm vi (404) với con mình chưa có
hóa đơn (danh sách rỗng); hóa đơn không thuộc trẻ trên URL → 404; trả `id`, `amount`,
`description`, `status`, `issuedAtUtc`, mới lập trước, không phân trang), Kế toán ghi nhận thanh
toán (FR-TUITION-06: `POST /api/invoices/{id}/record-payment` trong `TuitionController`, chỉ Kế
toán, gửi `{ paymentMethod, externalReference }` → 200; hóa đơn không tồn tại → 404, đã `paid` →
409; `TuitionRepository.RecordPaymentAsync` chạy `UPDATE invoices ... WHERE status = 'unpaid'
RETURNING amount` rồi tạo `payments` trong cùng transaction, nên hai yêu cầu cùng lúc chỉ một yêu
cầu thành công; số tiền lấy từ `RETURNING`, không từ lần đọc trước; commit xong mới ghi
`invoice_marked_paid`), thực đơn tuần (FR-MENU-01, FR-MENU-02: `MenuController` đặt
`[Route("api/weekly-menus")]`, `[Authorize]` ở mức class và `Roles` ở từng action; `GET
?weekStartDate=` cho Kế toán và Phụ huynh dùng chung một DTO, không lọc theo trẻ hay lớp, tuần
không phải thứ Hai → 400, tuần chưa có → 404 không tạo bản ghi rỗng; `POST` chỉ Kế toán, tuần đã
có → 409 nhờ unique `week_start_date` (`23505` dịch ở `MenuRepository`, không kiểm trước);
`PUT /{id}` gửi lại đủ các ngày: ngày đã có giữ dòng và sửa mô tả, ngày mới thì thêm, ngày không
gửi bị gỡ — D40 mục 1; `MenuRepository.ReplaceEntriesAsync` khóa dòng thực đơn bằng `SELECT ...
FOR UPDATE` viết qua `SqlQuery` trong transaction, bỏ khóa thì PUT đồng thời vấp unique
`(weekly_menu_id, day_of_week)` và trả 500; 1–7 ngày, mô tả ≤ 1000 ký tự sau Trim, `dayOfWeek` theo
ISO 1–7 chỉ do validator giữ chưa có CHECK; không có `DELETE` nên trả 405; không sinh thông báo,
không ghi `security_events`), điểm danh vào lớp (FR-ATT-01:
phạm vi giáo viên lọc ngay trong truy vấn theo `classes.homeroom_teacher_id` của `sub`; ngày
"hôm nay" theo `Asia/Ho_Chi_Minh` lấy từ `VietnamTime.DateOf` (`NhaTre.Application/common/`), riêng
`ClassService` còn tự tính; trùng UNIQUE
`23505` dịch thành 409 ở `AttendanceRepository`), giáo viên xem lịch sử điểm danh lớp mình
(FR-ATT-03: `GET /api/attendances` phải có `childId` hoặc `date`, thiếu cả hai → 400; `classId` chỉ
thu hẹp; cùng phạm vi lớp chủ nhiệm như FR-ATT-01), phụ huynh xem lịch sử điểm danh của con
(FR-ATT-02: `GET /api/children/{childId}/attendances` nằm trong `AttendanceController`, nên
controller đặt `[Route("api")]`, `[Authorize]` ở mức class và `Roles` ở từng action; phạm vi lọc
qua `child_guardians` theo `sub`, không phụ thuộc lớp; trẻ ngoài phạm vi → 404, con mình chưa có
bản ghi → danh sách rỗng), Kế toán liên kết phụ huynh–trẻ (FR-STU-02: `ChildGuardiansController`
đặt `[Route("api")]` vì có hai tài nguyên `parent-accounts` và `children/{childId}/guardians`;
trùng khóa chính `23505` dịch thành 409 ở `ChildGuardianRepository`; gỡ liên kết là một trong hai
endpoint `DELETE`), Kế toán lập và xem hồ sơ giáo viên (FR-TEACHER-01: `TeachersController` đặt
`[Route("api")]` vì có hai tài nguyên `teachers` và `teacher-accounts`; chỉ Tạo + Xem, không có
`PUT` — D40 mục 1; trùng unique `user_id` `23505` dịch thành 409 ở `TeacherRepository`), quản lý
tài khoản và đổi vai trò (FR-USER-01,
FR-USER-02: vô hiệu hóa và đổi vai trò cùng gọi `UserRepository.LockActiveAdminIdsAsync`, khóa các
Admin đang hoạt động bằng `SELECT ... ORDER BY id FOR UPDATE` trong transaction rồi mới xét quy
tắc Admin cuối cùng — D39 mục 7; `ORDER BY id` để hai transaction khóa cùng thứ tự, không
deadlock), ghi nhận sức khỏe nhanh (FR-HEALTH-01: `HealthController` dùng chung cho các thẻ
FR-HEALTH sau nên đặt `[Route("api")]` và route ở từng action; phạm vi lọc theo
`classes.homeroom_teacher_id` như FR-ATT-01; lưu bản ghi xong mới gọi `NotifyParentsOfChildAsync`,
tâm trạng trong thông báo viết tiếng Việt), số đo chiều cao, cân nặng (FR-HEALTH-02, FR-HEALTH-03:
`POST`/`GET /api/children/{childId}/growth-measurements` và `GET /api/growth-measurements/{id}`
trong `HealthController`, chỉ Y tế; trẻ toàn trường nên chỉ trẻ không tồn tại mới 404; ít nhất một
giá trị, tối đa 2 chữ số thập phân như cột `numeric(5,2)`; `measured_at` là giờ server; không sinh
thông báo), xếp lớp và gán giáo viên chủ nhiệm (FR-CLASS-01:
3 lớp seed bằng `HasData` trong `ClassConfiguration`, id cố định; `ClassesController` đặt
`[Route("api")]` vì có hai tài nguyên `classes` và `class-placements`; tuổi tính ở hàm thuần
`ClassAgeRules`; xếp sai nhóm tuổi trả 400 theo AC-CLASS-03, không phải 409; lưu lớp bằng
UPDATE có điều kiện `date_of_birth`, ngày sinh bị sửa xen giữa thì 409; GVCN chọn bằng id tài
khoản, backend tự tìm hồ sơ `teachers`; `null` nghĩa là gỡ lớp/bỏ GVCN nên DTO đánh
`[JsonRequired]`, thiếu trường là 400 chứ không bị hiểu thành `null`), điểm danh đón về
(FR-PICKUP-01: `POST /api/pickups` gửi `childId`, backend tự tìm bản điểm danh hôm nay của trẻ;
`Primary`/`Backup` chép họ tên người đón đã đăng ký, bỏ qua `pickerFullName` client gửi;
`pickupPersonId` không thuộc trẻ → 404; chưa điểm danh hôm nay, trẻ vắng, đã đón hoặc cách đón
không khớp người được chọn → 409), giáo viên xem người đón và bản ghi đón về (FR-PICKUP-02:
`GET /api/homeroom-children/{childId}/pickup-persons` và `GET /api/pickups?date=` trong
`PickupController`; người đón trả `id`, `priority`, họ tên, mối liên hệ, SĐT, CCCD và URL ký của
ảnh ngay trong danh sách, kiểm phạm vi xong mới ký; trẻ lớp mình chưa có người đón → danh sách
rỗng; đón về trong ngày lọc theo `attendances.attendance_date`, gộp các lớp chủ nhiệm, không
phân trang, thiếu `date` → 400), giáo viên xem lưu ý sức khỏe trẻ lớp mình (FR-HEALTH-07:
`GET /api/homeroom-children` và `/{childId}` trong `HealthController`, cũng là danh sách trẻ cho
màn hình điểm danh; trả `id`, `fullName`, `healthNotes`, lưu ý rỗng → `null`), danh sách con của
phụ huynh (`GET /api/children/mine` trong `ChildrenController`, giờ đặt `[Authorize]` ở mức class
và `Roles` ở từng action; lọc qua `child_guardians` theo `sub`; trả `id`, `fullName`; chưa liên
kết trẻ nào → danh sách rỗng; các route `{id:guid}` còn lại của Kế toán, phụ huynh gọi → 403),
danh sách trẻ cho Y tế chọn (`GET /api/school-children` trong `HealthController`, chỉ Y tế; trẻ toàn
trường kể cả trẻ chưa xếp lớp, xếp theo họ tên rồi id, không phân trang; trả `id`, `fullName`,
`dateOfBirth`, `healthNotes`, không kèm lớp; lưu ý rỗng → `null` qua hàm dùng chung
`HealthNotesOrNull` trong `HealthService`, FR-HEALTH-04 và FR-HEALTH-06 dùng lại),
Y tế xem lịch sử gộp của trẻ (FR-HEALTH-04: `GET /api/school-children/{childId}/health-history`
trong `HealthController`, chỉ Y tế; trẻ toàn trường nên chỉ trẻ không tồn tại mới 404; trả
`{ child, items }`, `child` cùng dạng `school-children`; `items` gộp `incidents`,
`quick_health_statuses`, `growth_measurements`, mới nhất trước rồi id tăng dần, không phân trang;
mỗi phần tử có `type` (`Incident`, `QuickHealthStatus`, `GrowthMeasurement`), `id`, `occurredAtUtc`
rồi đúng các trường của loại đó, nhờ `[JsonPolymorphic]` trên `HealthHistoryItemResponse`; không
kèm lớp hay người ghi nhận; phần tử `Incident` có thêm `photoCount`, đếm `incident_photos`
nạp kèm bằng `Include`, lịch sử không ký URL),
Y tế xem ảnh sự cố (`GET /api/incidents/{id}` nhận cả Giáo viên lẫn Y tế, controller rẽ
nhánh bằng `User.IsInRole(Roles.Medical)`; Y tế đi qua `GetIncidentForMedicalAsync` →
`IncidentRepository.FindIncidentAsync`, không lọc lớp, chỉ sự cố không tồn tại mới 404; giáo viên
giữ luồng lớp chủ nhiệm; thêm vai trò vào `Roles` thì phải thêm nhánh — `api-conventions.md` §7.2;
Y tế vẫn không đính ảnh),
phụ huynh xem sức khỏe của con (FR-HEALTH-05: `GET /api/children/{childId}/health`
trong `HealthController`, chỉ Phụ huynh; cả ba truy vấn lọc `child_guardians` theo `sub`,
không phụ thuộc lớp; trẻ ngoài phạm vi/không tồn tại cùng 404; trả `healthNotes`,
`quickHealthStatuses`, `growthMeasurements`, mỗi danh sách mới nhất trước rồi id tăng dần,
không phân trang; con chưa có bản ghi thì hai danh sách rỗng; lưu ý rỗng → `null` qua
`HealthNotesOrNull`; route số đo của Y tế giữ nguyên chỉ Y tế; sự cố có route riêng của
FR-INCIDENT-03, không gộp vào response này; hợp đồng chi tiết ở `docs/api/parent-health.md`),
Y tế ghi lưu ý sức khỏe (FR-HEALTH-06: `PUT /api/children/{childId}/health-notes` trong
`HealthController`, chỉ Y tế; trẻ toàn trường nên chỉ trẻ không tồn tại mới 404; ghi đè toàn
bộ lưu ý; DTO đánh `[JsonRequired]` nên thiếu trường `healthNotes` là 400, không bị hiểu thành
xóa trắng; `UpdateHealthNotesAsync` là chỗ chuẩn hóa duy nhất: trim rồi đo ≤ 1000 ký tự,
rỗng/whitespace/`null` → lưu `null`; repository đọc trẻ có theo dõi nên EF chỉ `UPDATE` cột
`health_notes`; 200 trả trẻ đã sửa cùng dạng `school-children`; không sinh thông báo, không ghi
`security_events`, không lưu lịch sử),
ghi nhận sự cố (FR-INCIDENT-01: module riêng `IncidentsController` → `IncidentService` →
`IncidentRepository`, FR-INCIDENT-02/03 cũng nằm trong module này; controller đặt
`[Route("api")]` vì có hai tài nguyên `incidents` và `children/{childId}/incidents`, `[Authorize]`
ở mức class và `Roles` ở từng action; `POST /api/incidents` gửi
`{ childId, occurredAtUtc, description }` → 201, `GET /api/incidents/{id}` cho `Location`, chỉ
Giáo viên (riêng `GET /api/incidents/{id}` mở thêm cho Y tế); phạm vi lọc theo
`classes.homeroom_teacher_id` như FR-ATT-01, `GET` xét theo lớp hiện tại của trẻ;
`occurredAtUtc` đọc thành `DateTime`, chuỗi không múi giờ có `Kind` `Unspecified` nên
validator từ chối (D39 mục 17); lưu xong mới gọi `NotifyParentsOfChildAsync` rồi
`NotifyActiveMedicalUsersAsync`, giờ trong thông báo đổi bằng `VietnamTime.ToVietnamTime`),
phụ huynh xem sự cố của con (FR-INCIDENT-03: `GET /api/children/{childId}/incidents` và
`.../{incidentId}` trong `IncidentsController`, chỉ Phụ huynh; cả hai truy vấn lọc
`child_guardians` theo `sub` ngay trong câu SQL, không phụ thuộc lớp; danh sách kiểm liên kết
trước bằng `IChildGuardianRepository.LinkExistsAsync` như FR-TUITION-05: trẻ ngoài phạm vi → 404
"Không tìm thấy trẻ.", con mình chưa có sự cố → danh sách rỗng; danh sách trả `id`,
`occurredAtUtc`, `description`, `photoCount`, mới nhất trước rồi id tăng dần, không phân trang,
không ký URL; một sự cố trả `id`, `occurredAtUtc`, `description`, `photos` (`id`, `url` ký 60
phút, xếp theo id), sự cố không tồn tại/của trẻ khác/trẻ không liên kết cùng 404 "Không tìm thấy
sự cố."; ký URL qua hàm dùng chung `SignPhotosAsync` của `IncidentService`; không kèm trẻ, lớp,
người ghi nhận hay khóa file — D45; thông báo sự cố không kèm id sự cố),
giáo viên chia sẻ ảnh hoạt động (FR-MEDIA-01: module riêng `MediaController` →
`MediaService` → `MediaRepository`, controller đặt `[Route("api")]`; `POST
/api/classes/{classId}/activity-photos`, chỉ Giáo viên, multipart 1–5 ảnh ở trường `photos`, cùng
giới hạn và cùng thứ tự với đính ảnh sự cố: validator (400) → kiểm lớp (404, trước khi upload) →
upload `activities/` → thêm `activity_photos` → ký URL → lưu → thông báo, lỗi trước khi lưu xong thì
xóa mọi ảnh vừa upload; phạm vi hiện theo `classes.homeroom_teacher_id`, giáo viên phụ chờ thẻ KT;
các ảnh của một lần cùng `uploaded_at`; 201 trả `[{ id, uploadedAtUtc, url }]` không kèm `Location`
vì chưa có route xem — ngoại lệ ghi ở `api-conventions.md` §4; lưu xong gọi
`NotifyParentsOfClassAsync` một lần cho cả lượt chia sẻ; không ghi `security_events`),
xem thông báo của chính mình (FR-NOTI-01, FR-NOTI-02: `GET /api/notifications?page=&pageSize=`
trong `NotificationsController`, Phụ huynh và Y tế; trả `{ items, page, pageSize, totalCount }`,
mới nhất trước; khuôn phân trang chung ở `api-conventions.md` §2.1),
Kế toán phát thông báo nghỉ học (FR-NOTI-03: `POST /api/notifications/school-closures` trong
`NotificationsController`, chỉ Kế toán; body `{ content }`, bắt buộc, ≤ 500 ký tự đo sau Trim;
`NotificationService.BroadcastSchoolClosureAsync` ghép tiền tố "Nhà trường thông báo nghỉ học: " rồi
gọi `NotifyActiveParentsAsync`, giờ trả `Task<int>` là số người nhận; trả 200 kèm `{ recipientCount }`,
không 201 vì là hành động nghiệp vụ — `api-conventions.md` §4; không chống trùng, không ghi
`security_events`),
dashboard Admin thống kê số trẻ (FR-DASH-01, FR-DASH-02: `GET /api/dashboard/child-statistics` trong
`DashboardController` → `DashboardService` → `DashboardRepository`, chỉ Admin; vào `develop` qua PR
từ `feature/dashboard`, không qua `chore: cập nhật backend`; trả
`{ totalChildren, classes: [{ className, childCount }] }`, đủ 3 lớp xếp theo `MinAgeMonths`, lớp
chưa có trẻ là 0; tổng bằng cộng 3 lớp, trẻ `class_id = null` không tính (D39 mục 12); không nhận
tham số nên không có validator;
FR-DASH-03/04 thêm action vào controller này, cùng tiền tố `/api/dashboard/`, ngoại lệ của quy tắc
số nhiều ghi ở `api-notes.md` §3),
migration bảo mật gộp (cột
`users.token_version`, bảng `security_events`, CHECK của D51 trên các cột đang có, FK
`Restrict`), migration người đón, middleware header bảo mật (D55), `INotificationService` dùng
chung (D39 mục 6: `NotificationService` ở Application, truy vấn ở `NotificationRepository`;
module khác chỉ gọi qua interface này, không tự ghi `notifications`), `ISecurityEventService`
dùng chung (D50: module gọi sau khi đã commit, không gọi trong transaction; eventType/detail lấy
từ `SecurityEventTypes`/`SecurityEventDetails`; hiện ghi `login_succeeded`, `login_failed`,
`logout`, `account_activation_changed`, `password_reset_by_admin`, `guardian_link_changed`,
`invoice_marked_paid`, `role_changed` — `detail` của sự kiện cuối là tên vai trò mới lấy từ
`Roles`, `target_reference` của `guardian_link_changed` là id trẻ, của `invoice_marked_paid` là id
hóa đơn) và `IFileStorageService` dùng
chung (mục **Ảnh** ở trên). Một số thứ tài liệu nhắc tới chưa có trong code (ví dụ CHECK của D51
trên các cột chưa thêm). Thanh toán không có cổng hay luồng
thanh toán của phụ huynh: chỉ Kế toán ghi nhận tiền mặt/chuyển khoản (D21).
Kiểm tra code trước khi coi là đã có.

Tài liệu liên kết chéo rất dày theo mã FR/BR/UC/AC: một thay đổi nghiệp vụ thường phải sửa đồng
bộ nhiều file (FR, BR, use case, user-roles, acceptance criteria, database design, trello-board).

## Quy tắc repo

- Repo `nvvinh-dev/Project-SE310` **chỉ chứa mã nguồn**. Không bao giờ `git add` vào repo này (kể
  cả `-f`): `docs/`, `*.docx`, `.postman/`, `postman/`, `.codegraph/`, `.claude/`, `CLAUDE.md`.
- Nội dung file này nằm ở `docs/CLAUDE.md` trong repo tài liệu (repo này không đưa thầy đọc).
  `CLAUDE.md` ở gốc dự án chỉ có một dòng `@docs/CLAUDE.md` và bị bỏ qua qua `.git/info/exclude`.
  Sửa hướng dẫn thì sửa `docs/CLAUDE.md`, commit trong repo tài liệu.
- Sửa tài liệu thì commit thẳng lên `main` của repo tài liệu, không tạo nhánh, không mở PR; chỉ
  push khi người dùng đồng ý. Phiên làm việc chạy trong `git worktree` không ghi được vào `docs/`
  của thư mục chính, nên làm qua một worktree tạm của repo tài liệu:
  `git -C <thư mục chính>/docs worktree add --detach <thư mục tạm> origin/main`, sửa và commit ở
  đó, `git push origin HEAD:main`, rồi `git -C <thư mục chính>/docs pull --ff-only` và gỡ worktree
  tạm. Thành viên nhận bản mới bằng `git -C docs pull`, không gửi file qua chat nữa.
- Không commit thẳng lên `develop`; làm trên `feature/<module>` rồi mở PR vào `develop`. Không ai
  mở PR vào `main`. Bảng ghép thẻ Trello vào nhánh ở `docs/onboarding/team-workflow.md` §3.1;
  mỗi nhánh chỉ một người làm.
- Người review do `.github/CODEOWNERS` quyết: file ở gốc → `@nvvinh-dev`; `backend/` →
  `@nvvinh-dev` hoặc `@broccoli2609` (Đức); `frontend/` → `@QuangGiang06` (Giang) hoặc
  `@Ender-Via` (Kiệt). Không ai tự duyệt PR của mình. "Lead" trong tài liệu là nhóm trưởng.
- Backend (trừ dashboard) chỉ vào repo này qua commit `chore: cập nhật backend` của Lead (mục
  "Backend và tài liệu nghiệp vụ").
- Commit theo Conventional Commits, mô tả tiếng Việt: `feat(scope): ...`. Không thêm trailer
  `Co-Authored-By` hay bất kỳ dấu vết AI nào trong file lẫn commit.
- Không thêm package mới khi chưa hỏi Lead (D35).
- Không tạo migration khi chưa hỏi Lead; không `dotnet ef database drop`, không `database update`
  về migration cũ — DB dùng chung, một lệnh sai mất dữ liệu cả nhóm.
- Không sửa file thuộc module của người khác; đụng `Program.cs` thì chỉ thêm dòng DI của module mình.

## Backend và tài liệu nghiệp vụ

- Backend (trừ dashboard) do Lead cập nhật vào `develop` bằng commit `chore: cập nhật backend`,
  không qua PR. Không sửa backend trực tiếp trong phiên làm việc khác; cần sửa thì báo Lead.
- Lần cập nhật có migration mới: sinh script SQL, Lead duyệt, rồi chạy lên database của repo này
  (Supabase project `Project-SE310`) ngay khi code vào `develop`. Không `database update` về
  migration cũ. Bảng mới tạo ra thì bật RLS ngay sau khi chạy (quy tắc RLS ở mục "Kiến trúc
  backend" → EF Core / dữ liệu).
- Sau mỗi commit `chore: cập nhật backend`, tạo lại `docs/api/openapi.json` và cập nhật
  `docs/api/api-notes.md` theo §4 của file đó.
- `UserSecretsId` trong `backend/NhaTre.API/NhaTre.API.csproj` là của riêng repo này; không đổi.
- File nghiệp vụ (FR, BR, UC, AC, database, API, `DECISIONS.md`) chỉ Lead cập nhật.
- README chỉ nói về phần mềm.

## Trello và GitHub

Người dùng trong các phiên làm việc là nhóm trưởng (`@nvvinh-dev`, nhãn Trello `vinh - lead`).

- Board Trello: `ari:cloud:trello::board/workspace/6aa3d2ce9e49c234b450c061/6ab686b61dd3681ff85c4992`.
  Cột: Backlog, Chờ quyết định, Đang làm, Chờ Review (PR), Done. Thẻ code có checklist
  **Definition of Done**. Vòng đời thẻ theo `team-workflow.md` §7 và §9.
- `gh` đã đăng nhập bằng `nvvinh-dev`. Nếu không có trong PATH, gọi qua Bash bằng
  `"/c/Program Files/GitHub CLI/gh.exe"`. Không dùng `--jq` trong PowerShell 5.1 (hỏng dấu nháy).
- Repo chỉ cho merge commit: `gh pr merge <n> --merge`. Không squash, không rebase, không xóa
  nhánh sau khi merge (nhánh module dùng suốt module).
- `develop` cần approve của code owner, không ai tự approve PR của mình. PR backend của lead do
  `@broccoli2609` approve; PR sửa `frontend/` cần `@QuangGiang06` hoặc `@Ender-Via` approve.
  Commit `chore: cập nhật backend` không qua PR: lead push thẳng lên `develop` (quyền admin bỏ qua bảo vệ
  nhánh). PR sửa file ở gốc repo chỉ có lead là code owner nên merge bằng `--admin`,
  và chỉ khi người dùng xác nhận.
- Review PR của thành viên thì làm trong `git worktree` riêng, không checkout trên thư mục chính
  (người dùng có thể đang làm dở thẻ ở đó). Tài liệu vẫn đọc từ `docs/` của thư mục chính.
- Chạy thử trên DB dùng chung: ưu tiên ca không ghi dữ liệu (GET, 400/401/403/404). Ca tạo dữ
  liệu thì hỏi trước; dữ liệu test đặt tên dễ nhận ra.

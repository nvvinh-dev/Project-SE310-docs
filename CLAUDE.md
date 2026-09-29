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
  khởi động. Không đưa hai giá trị này vào file nào trong repo.
- Frontend đọc `NEXT_PUBLIC_API_BASE_URL` từ `frontend/.env.local` (mẫu ở `.env.example`).
  Đổi cổng frontend thì phải thêm origin vào `Cors:AllowedOrigins` trong `appsettings.json`.
- **Chưa có project test tự động** (`tests/` rỗng). API được kiểm bằng Swagger, Postman hoặc
  `backend/NhaTre.API/NhaTre.API.http`. Tài khoản seed: `admin@nhatre.local` / `Admin@123456`.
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
  1–5 qua `Roles.FromRoleId`. Không dùng `roles.name` (tiếng Việt) làm claim.
- Mọi action phải có `[Authorize(Roles = Roles.X)]` bằng hằng số; public duy nhất là login.
- `ActiveUserMiddleware` đọc lại `is_active` và `role_id` ở **mỗi** request đã đăng nhập, lệch với
  token thì trả 401. Query thêm này là chủ ý — không "tối ưu" bỏ đi.
- Email (`login_identifier`) chuẩn hóa `Trim().ToLowerInvariant()` ở tầng Application, cả trước
  khi lưu lẫn trước khi so sánh.

**Thứ tự pipeline** trong `Program.cs`: ExceptionHandler → StatusCodePages → HttpsRedirection →
CORS → RateLimiter → Authentication → `ActiveUserMiddleware` → Authorization. CORS phải đứng trước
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

## Kiến trúc frontend

- `src/lib/axios.ts` export `apiClient` — Axios instance duy nhất. Token giữ trong biến in-memory
  (`setAuthToken`), localStorage chỉ để khôi phục phiên lúc tải lại trang. Interceptor tự đính
  `Bearer`; gặp 401 (trừ request login) thì xóa token và chuyển về `/login`.
- Đọc lỗi luôn qua `toApiError(err)` → `ApiError { message, errors, status }`, hiển thị `message`
  tiếng Việt từ backend, không if/else theo từng status.
- `src/context/AuthContext.tsx`: `useAuth()` trả `user`, `token`, `login`, `logout`; khôi phục phiên
  bằng `GET /api/auth/me` và tự logout đúng lúc `expiresAtUtc`. `src/app/providers.tsx` gắn
  `QueryClientProvider` và `AuthProvider`.
- Route chia theo nhóm vai trò: `(auth)`, `(admin)`, `(teacher)`, `(accountant)`, `(medical)`,
  `(parent)`. Alias `@/*` → `src/*`. `src/types/auth.ts` phản chiếu `ApiResponse<T>` của backend.
- Quy ước: React Hook Form cho mọi form (D12), TanStack Query cho đọc/ghi (D13); đủ 3 trạng thái
  đang tải / lỗi / rỗng; ảnh xin URL ký qua API và xử lý URL hết hạn (D53). Frontend không bao giờ
  gọi Supabase trực tiếp (D17). Trang login hiện dùng `useState` vì là khung test tay, chưa theo D12.

## Tài liệu và quyết định

`docs/` là **một repo git riêng, private**: `nvvinh-dev/Project-SE310-docs`, nhánh `main`, clone
lồng vào thư mục `docs/` của dự án (repo mã nguồn bỏ qua `docs/` qua `.gitignore`). `DECISIONS.md`
nằm trong đó: `docs/DECISIONS.md`. Chú thích dạng `D20`, `D38`, `D39 mục 1` trong code trỏ tới mục
`## Dxx — ...` của file này.

- `docs/api/api-conventions.md` — Controller mẫu, route, status code, checklist PR. Đọc trước khi
  viết Controller.
- `docs/business/user-roles.md` §7 — ma trận vai trò–quyền, dùng để quyết định `[Authorize]`.
- `docs/business/business-rules.md` (mã BR-*), `docs/requirements/functional-requirements.md`
  (mã FR-*), `docs/database/database-design.md` (thiết kế bảng).
- `docs/onboarding/onboarding-guide.md` §8.1 — bảng nào thuộc thành viên nào.

Tài liệu mô tả **thiết kế đích**; code mới xong phần Auth, schema ban đầu, hồ sơ trẻ (FR-STU-01),
biểu phí (FR-TUITION-01), migration bảo mật gộp (cột `users.token_version`, bảng
`security_events`, CHECK của D51 trên các cột đang có, FK `Restrict`) và `INotificationService`
dùng chung (D39 mục 6: `NotificationService` ở Application, truy vấn ở `NotificationRepository`;
module khác chỉ gọi qua interface này, không tự ghi `notifications`). Một số thứ tài liệu nhắc
tới chưa có trong code (ví dụ việc so `token_version` với claim `tv` của D48, service ghi
`security_events` của D50, CHECK của D51 trên các cột chưa thêm, header bảo mật của D55,
`IFileStorageService`, cột `invoices.description` của D39 mục 4). Thanh toán không
có cổng hay luồng thanh toán của phụ huynh: chỉ Kế toán ghi nhận tiền mặt/chuyển khoản (D21).
Kiểm tra code trước khi coi là đã có.

Tài liệu liên kết chéo rất dày theo mã FR/BR/UC/AC: một thay đổi nghiệp vụ thường phải sửa đồng
bộ nhiều file (FR, BR, use case, user-roles, acceptance criteria, database design, trello-board).

## Quy tắc repo

- Repo `nvvinh-dev/Project-SE310` **chỉ chứa mã nguồn**. Không bao giờ `git add` vào repo này (kể
  cả `-f`): `docs/`, `*.docx`, `.postman/`, `postman/`, `.codegraph/`, `.claude/`, `CLAUDE.md`.
- Nội dung file này nằm ở `docs/CLAUDE.md` trong repo tài liệu (repo này không đưa thầy đọc).
  `CLAUDE.md` ở gốc dự án chỉ có một dòng `@docs/CLAUDE.md` và bị bỏ qua qua `.git/info/exclude`.
  Sửa hướng dẫn thì sửa `docs/CLAUDE.md`, commit trong repo tài liệu.
- Sửa tài liệu thì làm trên một nhánh riêng trong repo tài liệu (`git -C docs ...`), mở PR vào
  `main` rồi merge bằng merge commit, chỉ khi người dùng yêu cầu; thành viên nhận bản mới bằng
  `git -C docs pull`, không gửi file qua chat nữa.
- Không commit thẳng lên `develop`; làm trên `feature/<module>` rồi mở PR vào `develop`. Không ai
  mở PR vào `main`. Bảng ghép thẻ Trello vào nhánh ở `docs/onboarding/team-workflow.md` §3.1;
  mỗi nhánh chỉ một người làm.
- Người review do `.github/CODEOWNERS` quyết: file ở gốc → `@nvvinh-dev`; `backend/` →
  `@nvvinh-dev` hoặc `@broccoli2609` (Đức); `frontend/` → `@QuangGiang06` (Giang) hoặc
  `@Ender-Via` (Kiệt). Không ai tự duyệt PR của mình. "Lead" trong tài liệu là nhóm trưởng.
- Backend (trừ dashboard) chỉ vào repo này qua đồng bộ backend (mục "Đồng bộ với Project-SE347").
- Commit theo Conventional Commits, mô tả tiếng Việt: `feat(scope): ...`. Không thêm trailer
  `Co-Authored-By` hay bất kỳ dấu vết AI nào trong file lẫn commit.
- Không thêm package mới khi chưa hỏi Lead (D35).
- Không tạo migration khi chưa hỏi Lead; không `dotnet ef database drop`, không `database update`
  về migration cũ — DB dùng chung, một lệnh sai mất dữ liệu cả nhóm.
- Không sửa file thuộc module của người khác; đụng `Program.cs` thì chỉ thêm dòng DI của module mình.

## Đồng bộ với Project-SE347

Backend (trừ dashboard) và tài liệu nghiệp vụ dùng chung với repo `nvvinh-dev/Project-SE347` và
`nvvinh-dev/Project-SE347-docs`. Vinh, Giang và Đức làm backend ở SE347; giao diện, dashboard và
kiểm thử của repo này do nhóm SE310 tự làm.

- **"Đồng bộ SE347" (code):** lấy các commit không phải merge trên `develop` của SE347 chưa có
  ở đây, chỉ của Vinh (`VietVinh`, `nvvinh-dev`), Giang (`QuangGiang06`), Đức (`broccoli2609`).
  Cherry-pick giữ nguyên tác giả vào nhánh cục bộ `sync/se347-<yyyymmdd>` tạo từ `develop`
  mới nhất, build 0 warning, rồi `git merge --no-ff` nhánh đó vào `develop` với message
  `chore: cập nhật backend` và push thẳng lên `develop`. Không mở PR, không cần ai duyệt; nhánh
  `sync/...` không push lên GitHub. Bỏ commit của tác giả khác, commit sửa giao diện theo vai
  trò hay dashboard của SE347; commit vừa có backend vừa có phần đó thì chỉ lấy phần backend.
- Lần đồng bộ có migration mới: sinh script SQL, Lead duyệt, rồi chạy lên database SE310
  (Supabase project `Project-SE310`) ngay khi code vào `develop`. Không `database update` về
  migration cũ. Bảng mới tạo ra thì bật RLS ngay sau khi chạy (quy tắc RLS ở mục "Kiến trúc
  backend" → EF Core / dữ liệu).
- Sửa backend thì sửa ở SE347 trước rồi đồng bộ sang; không sửa backend trực tiếp ở đây. Ngoại lệ
  duy nhất: `UserSecretsId` trong `backend/NhaTre.API/NhaTre.API.csproj` của repo này khác SE347
  để hai repo không đọc chung secret (trùng ID thì app SE310 kết nối nhầm database SE347). Đồng bộ
  mà file này xung đột thì giữ ID của repo này.
- **Đồng bộ tài liệu:** trong `docs/`, remote `se347` trỏ tới `Project-SE347-docs`;
  `git -C docs fetch se347` rồi merge `se347/main` thẳng vào `main` và push, không mở PR. Xung
  đột ở `onboarding/`, `CLAUDE.md`, `README.md` thì giữ bản của repo này. File nghiệp vụ (FR, BR,
  UC, AC, database, API, `DECISIONS.md`) không sửa ở repo này.
- README hai repo chỉ nói về phần mềm: không ghi nguồn gốc hay việc dùng chung vào README.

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
  Đồng bộ backend từ SE347 không qua PR: lead push thẳng lên `develop` (quyền admin bỏ qua bảo vệ
  nhánh). PR sửa file ở gốc repo chỉ có lead là code owner nên merge bằng `--admin`,
  và chỉ khi người dùng xác nhận.
- Review PR của thành viên thì làm trong `git worktree` riêng, không checkout trên thư mục chính
  (người dùng có thể đang làm dở thẻ ở đó). Tài liệu vẫn đọc từ `docs/` của thư mục chính.
- Chạy thử trên DB dùng chung: ưu tiên ca không ghi dữ liệu (GET, 400/401/403/404). Ca tạo dữ
  liệu thì hỏi trước; dữ liệu test đặt tên dễ nhận ra.

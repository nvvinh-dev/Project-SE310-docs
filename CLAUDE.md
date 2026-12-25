# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tổng quan

Web quản lý nhà trẻ cho 5 vai trò: Admin, Giáo viên, Kế toán/Văn phòng, Y tế, Phụ huynh.
Backend ASP.NET Core 10 (4 project), frontend Next.js 16 (App Router, React 19, Tailwind 4).
Database PostgreSQL trên Supabase — **cả nhóm dùng chung một database**, không có DB riêng
từng máy. Code, chú thích, message lỗi và commit đều viết bằng tiếng Việt.

Người dùng trong các phiên làm việc là nhóm trưởng (`@nvvinh-dev`, nhãn Trello `vinh - lead`);
"Lead" trong tài liệu là nhóm trưởng.

## Lệnh

Chạy từ thư mục gốc:

```bash
dotnet build backend/NhaTreManagement.slnx          # DoD: 0 warning
dotnet run --project backend/NhaTre.API             # http://localhost:5015, Swagger ở /swagger (chỉ Development)
dotnet run --project backend/NhaTre.API --launch-profile https   # thêm https://localhost:7137; chỉ profile này mới thử được chuyển hướng HTTPS (D56)
```

```bash
cd frontend
npm run dev      # http://localhost:3000
npm run build    # DoD: build sạch
npm run lint     # không nằm trong DoD; hiện đang sạch, file mình sửa không được thêm cảnh báo
```

- Secret đặt bằng `dotnet user-secrets` trong `backend/NhaTre.API`:
  `ConnectionStrings:DefaultConnection`, `Jwt:Key` và `BankWebhook:SecretKey` (khóa ký webhook
  ngân hàng, D21 mục 2). Thiếu `Jwt:Key`, hoặc thiếu `BankWebhook:SecretKey` hay khóa ngắn hơn 32
  byte, thì app dừng lúc khởi động. `BankWebhook:SecretKey` mỗi máy tự tạo (`openssl rand -hex 32`),
  không dùng chung; request gửi vào webhook ký bằng khóa của chính máy đó. Chức năng ảnh cần thêm
  `Supabase:Url` và `Supabase:ServiceKey`; thiếu thì app vẫn chạy, chỉ request đụng tới ảnh trả 500.
  Không đưa các giá trị này vào file nào trong repo.
- Frontend đọc `NEXT_PUBLIC_API_BASE_URL` từ `frontend/.env.local` (mẫu ở `.env.example`).
  Đổi cổng frontend thì phải thêm origin vào `Cors:AllowedOrigins` trong `appsettings.json`.
- **Chưa có project test tự động.** API được kiểm bằng Swagger, Postman hoặc
  `backend/NhaTre.API/NhaTre.API.http`. Tài khoản seed: `admin@nhatre.local` / `Admin@123456`.
- Postman Collection dùng chung: `docs/testing/NhaTre.postman_collection.json`, chạy bằng
  `npx newman run <file>` khi backend đang chạy. Biến của collection là Admin seed và 4 tài khoản
  demo trong DB dùng chung (`lan.gv@`, `mai.ketoan@`, `minh.yte@`, `thu.ph@` + `demo.nhatre.local`,
  mật khẩu `Demo@123456`, danh sách ở `Kich-ban-demo-SE310.docx` mục 3.1); không vô hiệu hóa, đổi
  vai trò hay đặt lại mật khẩu của chúng. Nhóm W ghi dữ liệu thật (trẻ `[TEST] Bé Postman`), nhóm F
  đăng xuất tài khoản Phụ huynh Võ Thị Thu; không chạy hai nhóm này trong ngày demo. Thêm endpoint
  mới thì thêm request vào collection.
- `POST /api/auth/login` giới hạn 5 lần/phút theo IP, kể cả lần sai mật khẩu; gặp 429 thì chờ hết
  phút.
- `dotnet run` kết nối thẳng vào DB dùng chung. App không tự chạy migration, chỉ seed Admin khi
  bảng `users` trống. Chạy thử: ưu tiên ca không ghi dữ liệu (GET, 400/401/403/404); ca tạo dữ
  liệu thì hỏi trước, dữ liệu test đặt tên dễ nhận ra.

## Backend

Chỉ hai phạm vi được sửa `backend/` trực tiếp trên repo này và mở PR vào `develop`:

- Giang làm dashboard trên `feature/dashboard`.
- Đức (`@broccoli2609`) làm FR-AUTH-04 trên `feature/be-auth-otp`, giới hạn ở #218 (migration và trạng thái tài khoản), #219 (Gmail SMTP, OTP và hạn mức), #220 (API và phân quyền). Chỉ #218 được tạo migration và sinh SQL. Với #219–#220, chỉ sửa `Program.cs` cho DI, cấu hình và hạn mức OTP theo D54. Lead (`@nvvinh-dev`) duyệt PR, duyệt SQL và trực tiếp áp dụng trên Project-SE310. Đức không tự chạy migration trên DB chung. #221 chỉ kiểm thử. Giang làm giao diện #217 trên `feature/fe-admin`. Xem `onboarding/team-workflow.md` mục 3.4.

Backend ngoài hai phạm vi này do Lead đưa vào `develop` qua commit `chore: cập nhật backend`. Cần sửa thì báo Lead.
`UserSecretsId` trong `NhaTre.API.csproj` là của riêng repo này, không đổi.

Cần đọc hay review code backend thì đọc `docs/api/backend-notes.md` trước: chiều phụ thuộc 4 lớp,
khuôn thêm module, `ApiResponse<T>`, status code, xác thực JWT và `ActiveUserMiddleware`, thứ tự
pipeline, quy ước EF Core, RLS, ảnh qua `IFileStorageService`, `TeacherScope`, ba dịch vụ dùng
chung. Ba điều frontend cũng phải biết:

- Mọi response là `ApiResponse<T>` `{ success, data, message, errors }`, kể cả lỗi (D38).
- Đúng vai trò nhưng bản ghi ngoài phạm vi (không phải con mình, lớp mình) trả **404, không phải
  403**. 400 = dữ liệu tự nó sai; 409 = xung đột trạng thái nghiệp vụ.
- Claim `role` là hằng số tiếng Anh (`Admin`, `Teacher`, `Accountant`, `Medical`, `Parent`); giá trị
  liệt kê lưu chuỗi tiếng Anh, frontend hiển thị tiếng Việt; `DateTime` luôn là UTC, tên trường
  kết thúc bằng `Utc`.

Sau mỗi commit `chore: cập nhật backend` hoặc khi merge PR backend trực tiếp, thực hiện các bước liên quan.

- Có migration mới: sinh script SQL, Lead duyệt, chạy lên Supabase project `Project-SE310` ngay
  khi code vào `develop`; bảng mới thì bật RLS ngay (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`)
  rồi kiểm cảnh báo bảo mật của Supabase (mức ERROR phải về 0; INFO "RLS enabled no policy" là chủ
  ý). Chỉ Đức được tạo migration cho #218, không `dotnet ef database drop`, không `database update` về migration
  cũ — DB dùng chung, một lệnh sai mất dữ liệu cả nhóm.
- Tạo lại `docs/api/openapi.json` và cập nhật `docs/api/api-notes.md` theo §4 của file đó; cập
  nhật `docs/api/da-trien-khai.md`.

## Frontend

Đầy đủ ở `docs/frontend/frontend-architecture.md`.

- `src/lib/axios.ts` export `apiClient`, Axios instance duy nhất; interceptor tự đính `Bearer`, gặp
  401 (trừ request login) thì xóa token và chuyển về `/login`.
- Đọc lỗi luôn qua `toApiError(err)` → `ApiError { message, errors, status }`, hiển thị `message`
  tiếng Việt từ backend, không if/else theo từng status.
- `src/context/AuthContext.tsx`: `useAuth()` trả `user`, `token`, `login`, `logout`. Chỉ nút Đăng
  xuất gọi `logout()`; timer hết hạn chỉ xóa phiên ở máy, không gọi API (D48).
- Route chia theo nhóm vai trò `(auth)`, `(admin)`, `(teacher)`, `(accountant)`, `(medical)`,
  `(parent)`; URL có tiền tố là claim `role` viết thường (`/teacher/attendance`). Chuyển hướng theo
  vai trò chỉ nằm ở `src/app/page.tsx`; nơi khác chỉ `router.replace("/")`. Alias `@/*` → `src/*`.
- React Hook Form cho mọi form (D12), TanStack Query cho đọc/ghi (D13); đủ 3 trạng thái đang tải /
  lỗi / rỗng; ảnh xin URL ký qua API và xử lý URL hết hạn (D53). Frontend không gọi Supabase trực
  tiếp (D17). Không nạp gì từ CDN (D11).
- `app/layout.tsx` và `app/globals.css` là file khung chung, sửa phải được Lead đồng ý.

## Tài liệu

`docs/` là **repo git riêng, private** (`nvvinh-dev/Project-SE310-docs`, nhánh `main`), clone lồng
vào thư mục `docs/`; repo mã nguồn bỏ qua nó. Chú thích `D20`, `D39 mục 1` trong code trỏ tới mục
`## Dxx` của `docs/DECISIONS.md`.

**Làm việc gì thì đọc file nào.** Không đọc hết tài liệu; mỗi việc đọc đúng các file dưới (đường
dẫn tính từ `docs/`):

| Việc | Đọc |
| :---- | :---- |
| Code một màn hình | Mục SCR của màn hình và §4 trong `frontend/ui-screens.md`; `frontend/design-system.md`; `frontend/frontend-conventions.md`; `frontend/frontend-architecture.md` khi đụng routing, phiên đăng nhập hay cách gọi API; FR, BR, AC ghi ở dòng "Yêu cầu" của màn hình; schema của endpoint trong `api/openapi.json`, vai trò và chỗ Swagger ghi chưa đúng ở `api/api-notes.md`; module mẫu `src/app/(admin)/admin/users/` |
| Thêm hay sửa component dùng chung | `frontend/design-system.md` §1, §5; `frontend/frontend-conventions.md`; các component đang có trong `src/components/` |
| Đọc, review hay gọi một API | `api/backend-notes.md`; `api/api-conventions.md`; tìm mã FR hoặc tên controller trong `api/da-trien-khai.md` bằng Grep; `business/user-roles.md` §7 |
| Đổi bảng hay viết migration | `database/database-design.md`; BR liên quan; D51; mục "Backend" ở trên |
| Kiểm thử một màn hình trước khi mở PR | `testing/testing-strategy.md` §0.2, §0.3, §3; mục SCR trong `frontend/ui-screens.md` |
| Review PR frontend | Mục SCR trong `frontend/ui-screens.md`; `frontend/design-system.md`; `frontend/frontend-conventions.md` §8, §9; `testing/testing-strategy.md` §3.3, §3.4; Definition of Done ở `onboarding/trello-board.md` §3.3 |
| Review PR backend | Checklist PR trong `api/api-conventions.md` §10; BR và AC của thẻ; `business/user-roles.md` §7 |
| Đổi hành vi một màn hình hay một quy tắc | Sửa D, BR, FR liên quan trước, rồi `frontend/ui-screens.md`, rồi mới sửa code |
| Chạy thử API | `testing/testing-strategy.md` §0.3, §2; `testing/NhaTre.postman_collection.json` |
| Nhánh, thẻ, vòng đời thẻ | `onboarding/team-workflow.md` §3.1, §7, §9; `onboarding/trello-board.md` |

**Khi tài liệu mâu thuẫn**, tài liệu đứng trước đúng, tài liệu đứng sau phải sửa theo:

1. `DECISIONS.md` (D).
2. `business/business-rules.md` (BR) và ma trận quyền `business/user-roles.md` §7.
3. `requirements/functional-requirements.md` (FR), rồi `business/use-cases.md` (UC), rồi
   `requirements/acceptance-criteria.md` (AC).
4. `database/database-design.md`, `api/api-conventions.md`, `architecture/architecture.md`.
5. `frontend/ui-screens.md` về hành vi màn hình; `frontend/design-system.md` về hình thức;
   `frontend/frontend-conventions.md` và `frontend/frontend-architecture.md` về cách viết code.
6. Mô tả thẻ Trello, chú thích trong code, code hiện có.

Gặp mâu thuẫn thì báo Lead, không tự chọn một bên rồi code theo.

Tài liệu mô tả **thiết kế đích**; không phải mọi thứ tài liệu nhắc tới đã có trong code. Phần đã
có trên `develop` ghi ở `api/da-trien-khai.md`. Kiểm tra code trước khi coi là đã có. Thanh toán
không có cổng thẻ/ví; hóa đơn sang `paid` qua ba đường của D21 (Kế toán ghi nhận, webhook ngân hàng
tự đối soát theo mã thanh toán, Kế toán gán giao dịch chưa khớp), ngân hàng giả lập chỉ ở
Development (D57).

Một thay đổi nghiệp vụ thường phải sửa đồng bộ nhiều file (FR, BR, use case, user-roles, acceptance
criteria, database design, trello-board). File nghiệp vụ chỉ Lead cập nhật.

## Quy tắc repo

- Repo `nvvinh-dev/Project-SE310` **chỉ chứa mã nguồn**. Không bao giờ `git add` vào repo này (kể
  cả `-f`): `docs/`, `*.docx`, `.postman/`, `postman/`, `.codegraph/`, `.claude/`, `CLAUDE.md`.
  README chỉ nói về phần mềm.
- File này nằm ở `docs/CLAUDE.md`; `CLAUDE.md` ở gốc dự án chỉ có dòng `@docs/CLAUDE.md` và bị bỏ
  qua qua `.git/info/exclude`. Sửa hướng dẫn thì sửa `docs/CLAUDE.md`.
- Sửa tài liệu thì commit thẳng lên `main` của repo tài liệu, không tạo nhánh, không mở PR; chỉ
  push khi người dùng đồng ý. Phiên chạy trong `git worktree` không ghi được vào `docs/` của thư
  mục chính: `git -C <thư mục chính>/docs worktree add --detach <thư mục tạm> origin/main`, sửa và
  commit ở đó, `git push origin HEAD:main`, rồi `git -C <thư mục chính>/docs pull --ff-only` và gỡ
  worktree tạm.
- Không commit thẳng lên `develop`; làm trên nhánh của module rồi mở PR vào `develop`. Không ai mở
  PR vào `main`: thầy chấm trên `main`, chỉ Lead merge `develop` vào `main` theo mốc ở
  `onboarding/team-workflow.md` §3.5, và chỉ khi người dùng xác nhận. Mỗi nhánh chỉ một người làm; không sửa file thuộc module của người khác.
- Commit theo Conventional Commits, mô tả tiếng Việt: `feat(scope): ...`. Không thêm trailer
  `Co-Authored-By` hay bất kỳ dấu vết AI nào trong file lẫn commit.
- Không thêm package mới khi chưa hỏi Lead (D35).

## Trello và GitHub

- Board Trello: `ari:cloud:trello::board/workspace/6aa3d2ce9e49c234b450c061/6ab686b61dd3681ff85c4992`.
  Cột: Backlog, Chờ quyết định, Đang làm, Chờ Review (PR), Done. Thẻ code có checklist
  **Definition of Done**.
- `gh` đã đăng nhập bằng `nvvinh-dev`. Nếu không có trong PATH, gọi qua Bash bằng
  `"/c/Program Files/GitHub CLI/gh.exe"`. Không dùng `--jq` trong PowerShell 5.1 (hỏng dấu nháy).
- Repo chỉ cho merge commit: `gh pr merge <n> --merge`. Không squash, không rebase, không xóa
  nhánh sau khi merge.
- `develop` cần approve của code owner (`.github/CODEOWNERS`), không ai tự approve PR của mình:
  `frontend/` → `@QuangGiang06` (Giang) hoặc `@Ender-Via` (Kiệt); `backend/` → `@nvvinh-dev` hoặc
  `@broccoli2609` (Đức); file ở gốc repo → chỉ lead, nên merge bằng `--admin`, và chỉ khi người
  dùng xác nhận.
- Review PR của thành viên thì làm trong `git worktree` riêng, không checkout trên thư mục chính
  (người dùng có thể đang làm dở thẻ ở đó). Tài liệu vẫn đọc từ `docs/` của thư mục chính.

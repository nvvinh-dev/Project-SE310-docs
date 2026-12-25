# Hướng dẫn Onboarding — Backend & Frontend Dev

### Thử xác thực email trên localhost (FR-AUTH-04)

Sau khi backend hỗ trợ D20, dùng Gmail dành cho hệ thống, bật xác minh hai bước và tạo mật khẩu ứng dụng nếu được hỗ trợ. Cấu hình SMTP Gmail qua TLS và khóa HMAC riêng bằng User Secrets của API. Không đưa bí mật vào frontend, repo, collection hay ảnh chụp. Backend cần Internet. Đọc mã trong thư rồi nhập trên máy chạy frontend, không cần mở liên kết localhost từ điện thoại.

Dùng hộp thư thử nghiệm có thể nhận thư. Địa chỉ `@nhatre.local` trong collection không nhận được Gmail. Không chuyển tài khoản dùng chung sang trạng thái chờ để thử. Xem SCR-AUTH-02 và AC-AUTH-09..13.

Đọc hết tài liệu này trước khi code dòng đầu tiên. Mọi thứ mô tả từ mục 2 trở đi đều đã chạy
thật trên máy Lead (build sạch 0 warning, login trả token thật), không phải kế hoạch.

> **Quy ước đọc tài liệu này**
> - ✅ = đã có sẵn trong repo, dùng ngay.
> - ⚠️ = có sẵn nhưng có bẫy, đọc kỹ ghi chú.
> - ⛔ = **chưa có**, đừng đi tìm — mục 8 ghi rõ ai làm / khi nào.

---

## 0. Trước khi bạn bắt đầu — checklist của Lead

Nếu bất kỳ dòng nào dưới đây chưa được tick, **báo Lead trước khi setup**, vì làm tiếp sẽ
lãng phí thời gian:

- [x] ~~Toàn bộ `backend/` và `frontend/` đã push lên nhánh `develop` của repo nhóm~~ — **đã xong**.
- [x] Mọi thành viên đã được mời vào repo tài liệu private `Project-SE310-docs` (thư mục `docs/`, gồm cả `DECISIONS.md`) — tài liệu **không** nằm trong repo mã nguồn.
- [x] ~~CORS đã bật trong `Program.cs`~~ — **đã xong**, xem 4.1.
- [x] ~~Rate limit `/api/auth/login`~~ — **đã xong**, xem 5.6.
- [x] ~~Viết `docs/api/api-conventions.md`~~ — **đã xong**.
- [x] ~~Dọn rác `dotnet new`~~ — **đã xong**, xem 2.1.
- [x] Dự án `frontend/` đã được khởi tạo và push (xem 4.0).
- [x] Database đã chạy đủ migration hiện có (mục 6).
- [x] Connection string + JWT Key đã gửi riêng cho từng thành viên qua chat cá nhân
      (**không nằm trong file này, không commit vào repo**).

---

## 1. Yêu cầu máy — cài trước khi clone

| Công cụ | Phiên bản | Cần cho | Ghi chú |
| :---- | :---- | :---- | :---- |
| **.NET SDK 10** | 10.0.4xx trở lên | Backend | Dự án target `net10.0`. SDK 8/9 sẽ **build fail** ngay. Kiểm tra bằng `dotnet --list-sdks` |
| dotnet-ef | 10.x | Backend | `dotnet tool install --global dotnet-ef` (đã có rồi thì `dotnet tool update --global dotnet-ef`) |
| IDE | VS 2022 17.14+ / VS 2026 / Rider 2025.2+ / VS Code | Backend | Solution dùng định dạng mới `NhaTreManagement.slnx`. IDE cũ **không mở được** — dùng CLI `dotnet build` hoặc mở từng `.csproj` |
| Node.js | 20.9 trở lên | Frontend | Next.js 16 không chạy trên bản cũ hơn |
| Git | bất kỳ | Cả hai | |
| Postman | bản mới | Cả hai | D30 — công cụ test API chính thức của nhóm |

Kiểm tra nhanh:

```bash
dotnet --list-sdks
```

Phải thấy một dòng bắt đầu bằng `10.`. Không có thì cài .NET 10 SDK rồi mới đi tiếp.

---

## 2. Những gì đã có sẵn — bạn KHÔNG cần tự làm lại

| Thành phần | Vị trí | Trạng thái |
| :---- | :---- | :---- |
| 4 project (Domain / Application / Infrastructure / API) | `backend/` | ✅ Đã dựng, build sạch 0 warning |
| 20 Entity class + `AppDbContext` + Fluent API config | `NhaTre.Domain/Entities/`, `NhaTre.Infrastructure/Persistence/` | ✅ Schema ban đầu. Bảng và cột còn thiếu so với `database-design.md` được thêm qua các thẻ migration — xem mục 6 |
| Database thật trên Supabase | — | ⚠️ Đã migrate + seed roles + 1 tài khoản Admin. **Cả nhóm dùng chung 1 database** — đọc kỹ mục 6 |
| Đăng nhập (JWT) | `NhaTre.API/Controllers/AuthController.cs` | ✅ Chạy thật — dùng làm **mẫu chuẩn** cho mọi Controller khác |
| `ApiResponse<T>` | `NhaTre.Application/common/ApiResponse.cs` (namespace `NhaTre.Application.Common`) | ✅ Mọi endpoint **do nhóm viết** phải trả đúng khuôn này — xem 5.4 |
| Validate (FluentValidation) | `NhaTre.Application/Validators/` | ✅ Gọi tường minh trong Controller, xem mẫu `LoginRequestValidator` |
| Global Exception Handler | `NhaTre.API/Middleware/GlobalExceptionHandler.cs` | ✅ Tự bắt lỗi ngoài dự đoán → 500 + `ApiResponse`. Không cần try-catch phòng thủ |
| Kiểm tra tài khoản còn hiệu lực mỗi request | `NhaTre.API/Middleware/ActiveUserMiddleware.cs` | ✅ Chạy tự động, trả 401 đúng khuôn `ApiResponse` |
| Khuôn response thống nhất cho **mọi** mã lỗi (401/403/404/405/415/500) | `Program.cs` | ✅ Đã gom về `ApiResponse<T>` — xem D38 và mục 4.4 |
| Serilog | cấu hình trong `Program.cs` | ✅ Ghi log ra `NhaTre.API/Logs/`, giữ 14 ngày, đã gitignore |
| Swagger UI | http://localhost:5015/swagger | ✅ Chạy được, **đã tự đính token** sau khi bấm Authorize — xem D9 và mục 3.5 |
| CORS | `Program.cs` + `appsettings.json` | ✅ Đã bật cho `http://localhost:3000`, đã test thật — xem 4.1 |
| Rate limit `/api/auth/login` | `Program.cs` + `AuthController` | ✅ Đã bật: 5 lần thử / 1 phút / 1 IP, vượt ngưỡng trả 429 — xem 5.6. Đây là giới hạn tần suất duy nhất của hệ thống (D54); endpoint khác không gắn rate limit |
| Quy ước API (route / status code / DTO / phân quyền) | `docs/api/api-conventions.md` | ✅ Đã có — **đọc kỹ trước khi viết Controller mới** |

**Đừng tự tạo `DbContext` mới, đừng tự nghĩ ra format response khác, đừng tự chọn thư viện
validate khác.** Những thứ này đã chốt trong `DECISIONS.md`; làm khác sẽ phải sửa lại sau.

### 2.1 Repo đã được dọn sạch code mẫu

Rác do template `dotnet new` sinh ra (`/weatherforecast`, 3 file `Class1.cs`, file `.http` mẫu)
**đã bị xóa**. Mọi thứ còn lại trong `backend/` đều là code thật của dự án — cứ yên tâm dùng
làm mẫu. `NhaTre.API.http` nay chứa sẵn 2 request thật (login + me), mở bằng VS/VS Code là
bấm gửi được ngay.

---

## 3. Setup môi trường lần đầu — mỗi người tự làm 1 lần

### 3.1 Clone repo

```bash
git clone https://github.com/nvvinh-dev/Project-SE310.git
```

```bash
cd Project-SE310
```

```bash
git checkout develop
```

```bash
git pull
```

Tài liệu (thư mục `docs/`, gồm cả `DECISIONS.md`) nằm ở repo private riêng `Project-SE310-docs`.
Clone nó vào thư mục `docs/` ngay trong thư mục dự án:

```bash
git clone https://github.com/nvvinh-dev/Project-SE310-docs.git docs
```

Repo mã nguồn đã bỏ qua thư mục `docs/`, nên hai repo không ảnh hưởng nhau. Khi Lead báo có cập
nhật tài liệu, chạy `git -C docs pull` ở thư mục dự án. Repo tài liệu chỉ Lead sửa: bạn chỉ pull,
không commit hay push vào đó.

Sau bước này, `ls backend` phải thấy 4 thư mục `NhaTre.*`. **Nếu `backend` trống hoặc không
tồn tại → dừng lại, báo Lead** (mục 0).

### 3.2 Nhận secrets từ Lead

Lead gửi riêng cho bạn 2 giá trị qua chat cá nhân:

1. Connection string Supabase (copy nguyên chuỗi, **không tự ghép từng phần**).
2. `Jwt:Key` (chuỗi ≥ 32 byte).

> **Không dán 2 giá trị này vào bất kỳ file nào trong repo, không gửi lên group public,
> không commit.** Cả nhóm dùng chung 1 database — lộ chuỗi này là lộ toàn bộ dữ liệu.

Khóa thứ ba, `BankWebhook:SecretKey` (khóa ký webhook ngân hàng, D21 mục 2), Lead không gửi: mỗi
máy tự tạo một chuỗi ngẫu nhiên riêng ở 3.3. Request gửi vào webhook trên máy bạn (Postman, ngân
hàng giả lập D57) ký bằng chính khóa đó.

### 3.3 Lưu vào user-secrets của riêng máy bạn

`UserSecretsId` đã nằm sẵn trong `NhaTre.API.csproj`, nên chỉ cần set giá trị. ID này là của riêng
repo này: máy đã có secret của dự án khác vẫn phải set hai giá trị dưới đây.

```bash
cd backend && dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<chuỗi Lead gửi>" --project NhaTre.API
```

```bash
cd backend && dotnet user-secrets set "Jwt:Key" "<chuỗi Lead gửi>" --project NhaTre.API
```

Tạo khóa webhook bằng Git Bash (`openssl rand -hex 32` ra chuỗi 64 ký tự) và lưu luôn:

```bash
cd backend && dotnet user-secrets set "BankWebhook:SecretKey" "$(openssl rand -hex 32)" --project NhaTre.API
```

Kiểm tra lại:

```bash
cd backend && dotnet user-secrets list --project NhaTre.API
```

Phải thấy đủ 3 key trên. Cần xem lại khóa webhook để ký request trong Postman thì chạy lại lệnh
`list` này. user-secrets nằm ngoài thư mục dự án nên không bao giờ bị commit nhầm.

### 3.4 Build và chạy

```bash
cd backend && dotnet build
```

```bash
cd backend && dotnet run --project NhaTre.API
```

`dotnet run` mặc định chạy profile `http` → **http://localhost:5015**. Mở
http://localhost:5015/swagger, thấy `AuthController` liệt kê sẵn là setup đúng.

### 3.5 Test đăng nhập

Tài khoản Admin bootstrap (chỉ để kiểm tra setup — Lead sẽ đổi mật khẩu ngay khi có chức năng
quản lý user, đừng dùng làm tài khoản demo cuối cùng):

PowerShell:

```bash
Invoke-RestMethod -Uri "http://localhost:5015/api/auth/login" -Method Post -ContentType "application/json" -Body '{"email":"admin@nhatre.local","password":"Admin@123456"}'
```

Trả về `success: true` kèm `token` là bạn đã sẵn sàng code.

**Test endpoint cần đăng nhập:** mở http://localhost:5015/swagger → bấm nút **Authorize** ở góc
phải → dán token vừa lấy được vào (**không** gõ chữ `Bearer` phía trước, Swagger tự thêm) →
bấm Authorize → Close. Từ đó mọi lần "Try it out" đều tự đính token.

Postman vẫn là công cụ test chính thức của nhóm (D30). Collection dùng chung nằm ở
`docs/testing/NhaTre.postman_collection.json` — mở Postman, chọn **Import** rồi chọn file này,
rồi chạy cả collection bằng **Run collection** (Collection Runner), giữ nguyên thứ tự. Không mở
Postman thì chạy bằng dòng lệnh khi backend đang chạy:

```bash
npx newman run docs/testing/NhaTre.postman_collection.json
```

Một lần chạy mất khoảng 1–2 phút: đăng nhập chỉ cho 5 lần/phút (mục 3.6), collection tự chờ cho
rate limit hồi lượt. Muốn chạy riêng một nhóm thì chạy nhóm **0** trước để lấy token.

Collection đăng nhập bằng Admin seed và 4 tài khoản demo có sẵn trong database dùng chung (email
và mật khẩu nằm trong biến của collection; cùng danh sách tài khoản ở `Kich-ban-demo-SE310.docx`
mục 3.1):

| Vai trò | Họ tên | Email | Mật khẩu |
| :---- | :---- | :---- | :---- |
| Admin | Quản trị viên (seed) | `admin@nhatre.local` | `Admin@123456` |
| Giáo viên | Nguyễn Thị Lan | `lan.gv@demo.nhatre.local` | `Demo@123456` |
| Kế toán | Lê Thị Mai | `mai.ketoan@demo.nhatre.local` | `Demo@123456` |
| Y tế | Phạm Văn Minh | `minh.yte@demo.nhatre.local` | `Demo@123456` |
| Phụ huynh | Võ Thị Thu | `thu.ph@demo.nhatre.local` | `Demo@123456` |

Cả nhóm và buổi demo dùng chung các tài khoản này: đừng vô hiệu hóa, đổi vai trò hay đặt lại mật
khẩu của chúng. Cần tài khoản để thử các thao tác đó thì tạo tài khoản riêng, tên bắt đầu bằng
`[TEST]` (màn Tài khoản và vai trò ẩn tài khoản `[TEST]`, nên thử bằng Postman hoặc Swagger). Hai nhóm request
có tác dụng phụ, không chạy trong ngày demo:

- **W** ghi dữ liệu thật: trẻ `[TEST] Bé Postman`, hóa đơn của trẻ đó, và biểu phí nếu trường
  chưa có. Chạy lại thì dùng lại các bản ghi đã có, không tạo thêm.
- **F** đăng xuất tài khoản Phụ huynh Võ Thị Thu, nên mọi token của tài khoản này (kể cả token
  người khác đang dùng) hết hiệu lực. Đăng nhập lại là có token mới.

### 3.6 Lỗi hay gặp ngày đầu

| Triệu chứng | Nguyên nhân | Cách sửa |
| :---- | :---- | :---- |
| Lỗi `NETSDK1045 ... net10.0` khi build | Máy chỉ có SDK 8/9 | Cài .NET 10 SDK (mục 1) |
| `Thiếu cấu hình Jwt:Key trong user-secrets` lúc chạy | Chưa set secret, hoặc set nhầm project | Làm lại 3.3, nhớ `--project NhaTre.API` |
| `Thiếu cấu hình BankWebhook:SecretKey trong user-secrets (tối thiểu 32 byte)` lúc chạy | Chưa tạo khóa webhook, hoặc khóa ngắn hơn 32 ký tự | Chạy lệnh tạo khóa webhook ở 3.3 |
| Không mở được `NhaTreManagement.slnx` | IDE cũ chưa hỗ trợ `.slnx` | Nâng IDE, hoặc dùng `dotnet build` + mở từng `.csproj` |
| Timeout khi kết nối DB | Sai connection string, hoặc mạng chặn cổng 5432 | Đối chiếu lại chuỗi Lead gửi; thử mạng khác / 4G |
| Gọi API trả 401 dù token vừa lấy | Header thiếu chữ `Bearer `, hoặc tài khoản bị khóa | Xem lại header; đọc `message` trong body 401 |
| Login trả 429 dù mật khẩu đúng | Đã thử quá 5 lần trong 1 phút từ cùng 1 IP (tính chung cả nhóm nếu dùng chung Wi-Fi) | Đợi 1 phút — xem 5.6 |
| Frontend gọi API bị chặn, console báo CORS | Next.js đang chạy ở cổng khác 3000 (cổng 3000 bận nên tự nhảy 3001) | Giải phóng cổng 3000, hoặc báo Lead thêm origin vào `Cors:AllowedOrigins` — xem 4.1 |

---

## 4. Dành cho Frontend Dev

### 4.0 ✅ Khung dự án đã dựng sẵn — chỉ cần clone và chạy tiếp

`frontend/` đã có khung dựng sẵn: Next.js + TypeScript + Tailwind, Axios instance dùng chung,
và `AuthProvider` — đã test thật, gọi được API backend, đăng nhập thành công. Các bạn làm
frontend chỉ cần clone về, **không ai tự chạy `create-next-app`**.

```bash
git clone https://github.com/nvvinh-dev/Project-SE310.git
```

```bash
cd Project-SE310/frontend
```

```bash
npm install
```

```bash
npm run dev
```

Mở `http://localhost:3000` — trang chủ **tự chuyển sang `/login`**, đó là dấu hiệu cài đặt đúng.
Đăng nhập bằng tài khoản Admin bootstrap (`admin@nhatre.local` / `Admin@123456`) — nếu được
chuyển sang `/admin/dashboard` (Cổng Quản Trị, đầu trang có họ tên và nút Đăng xuất), nghĩa là toàn
bộ chuỗi Axios + AuthProvider + CORS + backend đã thông, sẵn sàng code tiếp.

Thử luôn một lần **cố tình gõ sai mật khẩu**: phải thấy khung đỏ ghi
*"Email hoặc mật khẩu không đúng."*, form giữ nguyên chữ đã gõ, trang **không** tải lại. Nếu
trang bị reload và mất sạch chữ thì môi trường của bạn chưa đúng, báo Lead.

> ⚠️ Phải chạy **cả backend lẫn frontend cùng lúc** (2 cửa sổ terminal riêng) thì trang login
> mới gọi được API thật. Xem lại mục 3.4 để chạy backend.

Tạo file `.env.local` ở gốc `frontend/` — chép từ `.env.example` có sẵn trong repo
(`.env.local` đã gitignore, mỗi người tự tạo trên máy mình):

```bash
NEXT_PUBLIC_API_BASE_URL=http://localhost:5015
```

Stack đã chốt, không thay thế:

| Hạng mục | Công nghệ | Quyết định |
| :---- | :---- | :---- |
| Framework | Next.js (App Router) + TypeScript | D10 |
| Styling | Tailwind CSS | D11 |
| Form | React Hook Form | D12 |
| Server state | TanStack Query | D13 |
| HTTP client | Axios | D14 |
| Auth | React Context tự viết (**không dùng NextAuth**) | D20 |

**Font, icon, màu (D11):** cả app dùng một font là Be Vietnam Pro, nạp bằng `next/font/google`
trong `app/layout.tsx` (font được tải về lúc build, không phải package mới). Icon là SVG viết thẳng
trong `src/components/`. **Không nạp gì từ CDN** — không `<link>` tới Google Fonts, Material
Symbols hay thư viện nào khác — để app không phụ thuộc host ngoài lúc chạy. Ngoại lệ duy nhất là
ảnh QR chuyển khoản lấy từ `img.vietqr.io` theo URL backend trả về (D21 mục 1). Màu dùng chung khai
báo một chỗ trong `@theme` của `app/globals.css`, chỉ thêm token khi đã có chỗ dùng.
`app/layout.tsx` và `app/globals.css` là file khung chung của mọi vai trò: muốn sửa thì hỏi Lead
trước và ghi trong mô tả PR là Lead đã đồng ý.

### 4.0.1 Cấu trúc thư mục đã có sẵn

```text
frontend/
├── .env.example           ← mẫu biến môi trường, chép thành .env.local
└── src/
    ├── app/
    │   ├── (auth)/login/page.tsx  ← trang đăng nhập (SCR-AUTH-01), React Hook Form, xem 4.0.4
    │   ├── (admin)/ (teacher)/ (medical)/ (accountant)/ (parent)/
    │   │                          ← mỗi vai trò: layout.tsx (menu + RoleGuard) và một page.tsx cho mỗi mục menu
    │   ├── layout.tsx             ← đã bọc sẵn <Providers>, ĐỪNG bỏ ra
    │   ├── providers.tsx          ← QueryClientProvider + AuthProvider, xem 4.0.4
    │   ├── page.tsx               ← trang chủ: chuyển sang /login hoặc trang đầu của vai trò (xem dưới)
    │   └── globals.css
    ├── components/                ← component dùng chung, xuất qua index.ts
    ├── lib/
    │   └── axios.ts               ← Axios instance + ApiError dùng chung, xem 4.0.2
    ├── context/
    │   └── AuthContext.tsx        ← AuthProvider + hook useAuth(), xem 4.0.3
    └── types/
        ├── auth.ts                ← type Role, LoginResponseData, ApiResponse<T>
        └── user.ts                ← type tài khoản của màn hình Admin
```

**Thư mục theo vai trò đã có sẵn.** Mỗi vai trò có Route Group, thư mục tiền tố, `layout.tsx` gắn
menu và `RoleGuard`, và một `page.tsx` cho mỗi mục menu. Trang chưa làm chỉ hiện component
`UnderConstruction`. Danh sách màn hình, mã SCR và hành vi từng màn hình ở
`docs/frontend/ui-screens.md`. Làm một màn hình thì thay nội dung `page.tsx` đã có, không tạo route
mới; cần thêm hay đổi màn hình thì báo Lead sửa `ui-screens.md` trước. Quy ước tên thư mục:

| Thư mục | Của ai | Trang đầu của vai trò | Ví dụ trang |
| :---- | :---- | :---- | :---- |
| `(teacher)/teacher/` | Kiệt | `/teacher` → chuyển tiếp sang `/teacher/attendance` | `(teacher)/teacher/attendance/page.tsx` → `/teacher/attendance` |
| `(accountant)/accountant/` | Lead | `/accountant` — trang tổng quan | `(accountant)/accountant/menu/page.tsx` → `/accountant/menu` |
| `(medical)/medical/` | Kiệt | `/medical` → chuyển tiếp sang `/medical/health` | `(medical)/medical/health/page.tsx` → `/medical/health` |
| `(parent)/parent/` | Kiệt | `/parent` — trang tổng quan | `(parent)/parent/menu/page.tsx` → `/parent/menu` |
| `(admin)/admin/` | Giang | `/admin` → chuyển tiếp sang `/admin/dashboard` | `(admin)/admin/dashboard/page.tsx`, `(admin)/admin/users/page.tsx`, `(admin)/admin/classes/page.tsx` |

Component dùng chung cho nhiều vai trò nằm trong `src/components/`: khung trang
(`DashboardLayout`, `RoleGuard`), `Button`, ô nhập trong `Form`, `Table`, `Pagination`, `Modal`,
`ConfirmDialog`, ba trạng thái tải/lỗi/rỗng trong `StateFeedback`, `Icons`. Component mới dùng cho
nhiều vai trò cũng đặt ở đây và xuất qua `src/components/index.ts`. Props, màu và cách dùng từng
component ở `docs/frontend/design-system.md`; thư mục một màn hình, đặt tên và cách gọi API ở
`docs/frontend/frontend-conventions.md`.

Tên trong dấu ngoặc đơn `(teacher)`, `(accountant)`... là **Route Group** của Next.js — không
xuất hiện trong URL, chỉ dùng để nhóm route và gắn `layout.tsx` riêng theo vai trò (VD: menu
điều hướng khác nhau cho Giáo viên và Kế toán). Thư mục con ngay bên dưới (`teacher/`,
`accountant/`...) mới tạo **tiền tố vai trò** trong URL: route thật của
`(teacher)/teacher/attendance/page.tsx` là `/teacher/attendance`. Tiền tố là bắt buộc vì nhiều
vai trò có trang cùng tên — Kế toán và Phụ huynh đều có trang thực đơn, học phí, thông báo. Bỏ
tiền tố thì `(accountant)/menu/page.tsx` và `(parent)/menu/page.tsx` cùng thành `/menu` và
Next.js báo lỗi build.

Tiền tố là claim `role` viết thường: `Admin` → `/admin`, `Teacher` → `/teacher`, `Accountant` →
`/accountant`, `Medical` → `/medical`, `Parent` → `/parent`. Mỗi vai trò có trang đầu là
`page.tsx` ở gốc thư mục tiền tố; vai trò chưa có trang tổng quan thì trang này chỉ chuyển tiếp
sang trang chính như bảng trên. Chuyển hướng theo vai trò chỉ nằm ở trang chủ `src/app/page.tsx`:
chưa đăng nhập thì sang `/login`, đã đăng nhập thì đổi vai trò sang tiền tố rồi chuyển tới đó.
Trang chủ phải chờ khôi phục phiên xong (`isLoading` = `false`, xem 4.0.3) rồi mới chuyển; nếu
không, người đã đăng nhập bị đẩy sang `/login` trước khi phiên kịp khôi phục. Trang đăng nhập, sau
khi đăng nhập thành công, chỉ gọi `router.replace("/")` chứ không tự chọn trang theo vai trò.
Layout của một vai trò gặp người dùng sai vai trò cũng chỉ `router.replace("/")`.

Cả ba phần trên đã có trong code: trang chủ `src/app/page.tsx`, và `src/components/RoleGuard.tsx`
mà layout của mỗi vai trò bọc ngoài. Sơ đồ điều hướng đầy đủ ở `docs/frontend/ui-screens.md` §2.

### 4.0.2 `src/lib/axios.ts` — dùng thế nào

File này export `apiClient` (đã cấu hình `baseURL` + 2 interceptor), lớp lỗi `ApiError` kèm hàm
`toApiError()`, và vài hàm phụ trợ về token. **Không tự tạo `axios.create()` mới ở nơi khác** —
mọi lời gọi API phải qua `apiClient` này để tự động có token và tự động xử lý 401.

```ts
import { apiClient } from "@/lib/axios";

// GET danh sách
const res = await apiClient.get("/api/children");

// POST tạo mới
const res = await apiClient.post("/api/attendances", { childId, ... });
```

Không cần tự thêm header `Authorization` — request interceptor trong file này đã tự đính token
vào **mọi** request đi qua `apiClient`. Không cần tự bắt lỗi 401 ở từng nơi gọi — response
interceptor đã tự xóa token và redirect về `/login` khi gặp 401.

> Ngoại lệ có chủ đích: 401 đến từ chính `POST /api/auth/login` **không** bị redirect, vì backend
> dùng 401 cho cả trường hợp "sai mật khẩu". Nếu không loại trừ, người dùng gõ sai mật khẩu sẽ bị
> reload trang và không bao giờ thấy được thông báo lỗi — lỗi này đã từng xảy ra thật và đã sửa.

#### Đọc lỗi: luôn dùng `toApiError()`

Backend trả lỗi theo khuôn `ApiResponse<T>` (mục 4.4), nhưng Axios thì ném ra `AxiosError` với
`message` tiếng Anh vô nghĩa kiểu `"Request failed with status code 401"`. **Đừng bao giờ hiển
thị `err.message` của Axios cho người dùng.** Dùng `toApiError()` để lấy đúng câu tiếng Việt:

```ts
import { apiClient, toApiError, ApiError } from "@/lib/axios";

try {
  const res = await apiClient.post("/api/attendances", payload);
} catch (err) {
  const apiErr = toApiError(err);
  // apiErr.message → câu tiếng Việt từ backend
  // apiErr.errors  → string[] | null, danh sách lỗi validate từng trường
  // apiErr.status  → 400 | 403 | 404 | 409 | 429 | ...
}
```

Cách hiển thị thống nhất cho cả nhóm: có `errors` thì liệt kê từng dòng dưới ô nhập tương ứng,
không có thì hiện một thông báo duy nhất từ `message`. Xem mẫu trong `(auth)/login/page.tsx`.

Vì `toApiError()` đọc thẳng `message` do backend trả, **một hàm này xử lý được mọi mã lỗi** —
403 sai vai trò, 429 gõ sai mật khẩu quá 5 lần, 409 vi phạm nghiệp vụ — mà không cần `if/else`
theo từng status ở nơi gọi.

#### Các hàm token

`setAuthToken(token, expiresAtUtc?)`, `getStoredToken()`, `getStoredExpiresAt()` — **chỉ
`AuthContext.tsx` được gọi trực tiếp**. Component khác đọc token qua `useAuth()` (xem 4.0.3),
không đọc thẳng `localStorage`.

### 4.0.3 `src/context/AuthContext.tsx` — dùng thế nào

Export 2 thứ: `AuthProvider` (đã bọc sẵn qua `providers.tsx`, không đụng vào) và hook `useAuth()`
— đây là thứ 2 bạn sẽ gọi thường xuyên nhất trong mọi component cần biết "user hiện tại là ai".

```ts
"use client";
import { useAuth } from "@/context/AuthContext";

export default function SomePage() {
  const { user, token, isLoading, login, logout } = useAuth();

  if (isLoading) return <p>Đang tải...</p>;
  if (!user) return <p>Chưa đăng nhập</p>;

  return <p>Xin chào {user.fullName}, vai trò: {user.role}</p>;
}
```

| Giá trị | Kiểu | Ghi chú |
| :---- | :---- | :---- |
| `user` | `{ userId, fullName, role } \| null` | `null` nếu chưa đăng nhập |
| `token` | `string \| null` | Ít khi cần đọc trực tiếp — `apiClient` đã tự đính rồi |
| `isLoading` | `boolean` | `true` trong lúc đang khôi phục phiên từ `localStorage` lúc reload trang — **dùng để tránh flash màn hình "chưa đăng nhập" 1 nhịp trước khi biết thật sự** |
| `login(email, password)` | `Promise<void>` | Ném **`ApiError`** nếu sai — bọc `try/catch`, đọc `.message` và `.errors` (xem 4.0.2) |
| `logout()` | `Promise<void>` | **Chỉ nút Đăng xuất gọi hàm này.** Gọi `POST /api/auth/logout` **trước**, rồi mới xóa phiên ở máy (state, `localStorage`, timer). Gọi API trước là bắt buộc — đó mới là thứ làm token cũ mất hiệu lực ở backend (D48) |

`AuthProvider` cũng tự đặt **timer xóa phiên đúng lúc token hết hạn**, và timer này sống sót qua
reload nhờ hạn dùng được lưu kèm trong `localStorage` — bạn không phải tự làm gì cho việc này.

Timer chỉ xóa phiên ở máy (hủy timer, xóa state và `localStorage`), **không** gọi
`POST /api/auth/logout`. Token hết hạn thì tự mất hiệu lực, không còn gì để thu hồi; còn gọi API
sẽ tăng `token_version`, làm mọi máy khác của người đó bị đăng xuất theo và ghi một dòng `logout`
vào `security_events` mà người dùng không hề bấm (D48, D50). Khôi phục phiên mà không thấy hạn dùng
lưu kèm thì cũng chỉ xóa phiên ở máy. Trong `AuthContext.tsx`, phần xóa phiên ở máy tách thành một
hàm riêng (`clearSession()`): timer và lúc khôi phục phiên gọi hàm này, còn `logout()` gọi API
rồi gọi lại nó.

### 4.0.4 `src/app/providers.tsx` — nơi gắn provider toàn cục

Gói `QueryClientProvider` (TanStack Query — D13) bọc ngoài `AuthProvider`, và `layout.tsx` chỉ
bọc đúng một thẻ `<Providers>`. `QueryClient` được khởi tạo trong `useState(() => new
QueryClient())` — **giữ nguyên cách này**, đừng tạo `new QueryClient()` ở ngoài component, vì
như vậy mọi người dùng trên server sẽ dùng chung một cache.

Cần thêm provider toàn cục mới (theme, toast...) thì thêm vào **file này**, không sửa `layout.tsx`.

`(auth)/login/page.tsx` dùng React Hook Form (D12): kiểm tra ô ngay ở client, gọi `login()` từ
`useAuth()`, gặp 429 thì khóa form và đếm ngược 60 giây (D54). Hành vi đầy đủ ở SCR-AUTH-01 trong
`docs/frontend/ui-screens.md`.

### 4.1 CORS — ✅ đã bật, bạn không cần làm gì

Backend đã cấu hình CORS theo đúng D20: **chỉ mở cho origin cụ thể** (không `AllowAnyOrigin`),
cho phép header `Authorization`, tự xử lý preflight `OPTIONS`, không dùng `AllowCredentials`
(vì token đi trong header chứ không phải cookie).

Danh sách origin nằm trong `backend/NhaTre.API/appsettings.json`:

```json
"Cors": {
  "AllowedOrigins": [ "http://localhost:3000" ]
}
```

Nên **Next.js phải chạy đúng cổng 3000**. Nếu cổng 3000 bận và Next tự nhảy sang 3001, trình
duyệt sẽ chặn request — lúc đó hoặc giải phóng cổng 3000, hoặc báo Lead thêm origin mới vào
`appsettings.json` (chỉ sửa file cấu hình, không phải sửa code).

Đã test thật, cả 3 trường hợp đều đúng:

| Request | Kết quả |
| :---- | :---- |
| Preflight `OPTIONS` từ `http://localhost:3000` | `204` + `Access-Control-Allow-Origin: http://localhost:3000`, `Allow-Headers: content-type,authorization` |
| `POST /api/auth/login` từ `http://localhost:3000` | `200` + header CORS đầy đủ, trả token bình thường |
| Request từ origin lạ | **không** có header `Access-Control-Allow-Origin` → trình duyệt chặn, đúng như mong muốn |

### 4.2 Luồng đăng nhập

```text
POST http://localhost:5015/api/auth/login
Body: { "email": "...", "password": "..." }
```

Response (`ApiResponse<LoginResponse>`):

```json
{
  "success": true,
  "data": {
    "token": "...",
    "expiresAtUtc": "2026-09-12T20:15:00Z",
    "userId": "guid",
    "fullName": "...",
    "role": "Admin"
  },
  "message": null,
  "errors": null
}
```

`role` là 1 trong 5 giá trị cố định: `Admin` | `Teacher` | `Accountant` | `Medical` | `Parent`
— trùng hằng số `NhaTre.Domain.Constants.Roles` phía backend, **không bao giờ là tiếng Việt**.
Dùng `role` để quyết định hiển thị route/menu nào. Đã có sẵn type `Role` trong `types/auth.ts`
— import type này, đừng tự gõ tay 5 chuỗi.

Lưu token: React Context (in-memory) là nguồn chính, kèm 1 bản trong `localStorage` chỉ để
khôi phục phiên khi reload trang (D20 — rủi ro XSS đã được chấp nhận có chủ đích cho quy mô đồ
án). Toàn bộ cơ chế này đã code sẵn trong `AuthContext.tsx` — dùng qua `useAuth()`, không tự
viết lại.

### 4.3 Gọi các API khác — luôn đính token

Đã có sẵn `apiClient` (xem 4.0.2) tự gắn header cho mọi request, không cần tự viết interceptor.

Endpoint kiểm tra token còn sống: `GET /api/auth/me` → trả `{ userId, fullName, role }` trong `data`.

### 4.4 Xử lý response — chỉ có MỘT khuôn duy nhất

**Mọi** response từ backend, không trừ mã lỗi nào, đều đúng khuôn này (D38), đã có type
`ApiResponse<T>` sẵn trong `types/auth.ts`:

```ts
{ success: boolean, data: T | null, message: string | null, errors: string[] | null }
```

Nghĩa là bạn chỉ cần viết **một** hàm đọc lỗi dùng chung, không phải đoán kiểu response:

```ts
const msg = res?.data?.message ?? 'Đã xảy ra lỗi, vui lòng thử lại.';
const chiTiet = res?.data?.errors ?? [];   // luôn là string[] hoặc null
```

Cách phân biệt 2 kiểu lỗi để hiển thị:

- `success: false` + `errors` có giá trị → hiển thị **danh sách** lỗi validate dưới từng ô nhập
  (VD: `["Email không đúng định dạng.", "Mật khẩu không được để trống."]`).
- `success: false` + chỉ có `message` → hiển thị **1 thông báo** đơn (VD: sai mật khẩu).

Bảng dưới đây là kết quả **test thật bằng curl**, không phải mô tả lý thuyết — cứ tin và code theo:

| Tình huống | HTTP | `message` trả về |
| :---- | :---- | :---- |
| Thiếu token / token sai | 401 | `Chưa đăng nhập hoặc token không hợp lệ.` |
| **Token hết hạn** | 401 | `Phiên đăng nhập đã hết hạn, vui lòng đăng nhập lại.` |
| Tài khoản bị khóa / bị đổi vai trò | 401 | `Tài khoản đã bị vô hiệu hóa.` / `Vai trò tài khoản đã thay đổi...` |
| Sai vai trò | 403 | `Bạn không có quyền thực hiện hành động này.` |
| Sai email/mật khẩu | 401 | `Email hoặc mật khẩu không đúng.` |
| Validate thất bại | 400 | `Dữ liệu không hợp lệ.` + mảng `errors` |
| JSON sai kiểu / thiếu field | 400 | `Dữ liệu không hợp lệ.` + `errors` dạng `Trường 'email' bị thiếu hoặc sai kiểu dữ liệu.` |
| Gọi sai đường dẫn | 404 | `Không tìm thấy đường dẫn yêu cầu.` |
| Sai HTTP method | 405 | `Phương thức HTTP không được hỗ trợ cho đường dẫn này.` |
| Quên `Content-Type: application/json` | 415 | `Định dạng dữ liệu không được hỗ trợ...` |
| Thử đăng nhập quá 5 lần / phút | 429 | `Bạn đã thử đăng nhập quá nhiều lần. Vui lòng đợi 1 phút rồi thử lại.` |
| Lỗi hệ thống | 500 | `Đã xảy ra lỗi hệ thống. Vui lòng thử lại sau...` |

Response interceptor trong `lib/axios.ts` **đã tự xử lý sẵn** trường hợp 401 (xóa token, redirect
`/login`) — trừ 401 đến từ chính trang đăng nhập, xem giải thích ở 4.0.2.

Các mã còn lại (400 / 403 / 404 / 405 / 409 / 415 / 429) thì bắt tại nơi gọi bằng `try/catch`
quanh `apiClient`, rồi dùng `toApiError(err)` để lấy `message` và `errors` — **không cần viết
`if/else` theo từng status**, vì backend đã trả sẵn câu tiếng Việt đúng ngữ cảnh cho từng mã.
Riêng 403 thì **không** logout, chỉ hiện thông báo.

### 4.5 Thời hạn token

Token sống **10 giờ** (khớp giờ hoạt động 7h–17h, D20). **Không có refresh token** — hết hạn
là phải đăng nhập lại.

Nhưng token **thu hồi được trước hạn**: backend giữ `users.token_version` và so với claim `tv`
trong token ở mỗi request. Đăng xuất, đổi email, đổi hoặc khôi phục mật khẩu, Admin đặt lại mật khẩu nhân sự, Admin đổi vai trò và Admin vô hiệu
hóa tài khoản đều làm token cũ chết ngay (D48). Vì vậy `logout()` **phải** gọi API, không được
chỉ xóa state ở client.

`AuthProvider` **đã tự đặt timer** dựa trên `expiresAtUtc` trả về lúc login, nên phiên ở máy được
xóa đúng lúc thay vì người dùng gặp 401 giữa chừng khi đang nhập dở form. Hạn dùng được lưu kèm
trong `localStorage`, nên timer được đặt lại cả sau khi reload trang. Timer **không** gọi API đăng
xuất — chỉ người dùng bấm Đăng xuất mới gọi (lý do ở 4.0.3). Bạn không phải viết thêm gì — chỉ cần
đừng gọi thẳng `localStorage.removeItem()` ở nơi khác, hãy dùng `logout()` từ `useAuth()` cho nút
Đăng xuất để timer được hủy đúng cách.
---

## 5. Dành cho Backend Dev — viết module mới đúng mẫu

### 5.1 Luôn theo đúng 4 lớp

```text
Controller (API)      → nhận request, validate, gọi Service, trả ApiResponse<T>
Service (Application) → business logic, gọi Repository interface
Repository interface  → định nghĩa ở Application (VD: IChildRepository)
Repository impl       → viết ở Infrastructure (VD: ChildRepository)
                        ĐÂY LÀ NƠI DUY NHẤT được gọi DbContext
```

Mở 4 file mẫu này ra đọc trước khi viết dòng đầu tiên, copy y hệt cấu trúc:

- `NhaTre.API/Controllers/AuthController.cs`
- `NhaTre.Application/Interfaces/IAuthService.cs` + `NhaTre.Application/Services/AuthService.cs`
- `NhaTre.Application/Interfaces/IAuthRepository.cs` + `NhaTre.Infrastructure/Persistence/Repositories/AuthRepository.cs`
- `NhaTre.Application/Validators/Auth/LoginRequestValidator.cs`

### 5.2 Checklist tạo 1 Controller mới (VD: `AttendanceController`)

1. DTO request/response trong `NhaTre.Application/DTOs/{Module}/` — dùng `record`, **không dùng Entity làm DTO**.
2. Validator trong `NhaTre.Application/Validators/{Module}/`, kế thừa `AbstractValidator<T>`, message **tiếng Việt**.
3. Interface Repository trong `NhaTre.Application/Interfaces/` — **chỉ khai báo đúng method cần dùng**, không làm generic repository cho mọi entity (D35).
4. Implement Repository trong `NhaTre.Infrastructure/Persistence/Repositories/`.
5. Interface Service + implement Service trong `NhaTre.Application/`.
6. Controller trong `NhaTre.API/Controllers/`, gắn `[Authorize(Roles = Roles.Xxx)]` (hằng số ở `NhaTre.Domain.Constants.Roles`, **không gõ chuỗi tay**).
7. Đăng ký DI trong `Program.cs` — **3 dòng, dòng thứ 3 hay bị quên**:
   ```csharp
   builder.Services.AddScoped<IAttendanceRepository, AttendanceRepository>();
   builder.Services.AddScoped<IAttendanceService, AttendanceService>();
   builder.Services.AddScoped<IValidator<CheckInRequest>, CheckInRequestValidator>();
   ```
   Thiếu dòng validator → app **crash lúc gọi endpoint**, không phải lúc build.
8. Build, test bằng Postman, đối chiếu response đúng khuôn `ApiResponse<T>`.

### 5.3 Quy ước route & status code

👉 **Bản đầy đủ nằm ở [`docs/api/api-conventions.md`](../api/api-conventions.md)** — có Controller
mẫu hoàn chỉnh, quy tắc đặt tên DTO, phân quyền theo dữ liệu, ranh giới 400 / 409 / 403 / 404,
và checklist trước khi mở PR. **Đọc file đó trước khi viết Controller đầu tiên.**

Dưới đây chỉ là bản rút gọn để tra nhanh:

| Hạng mục | Quy ước | Ví dụ |
| :---- | :---- | :---- |
| Route gốc | `[Route("api/{tài-nguyên-số-nhiều}")]`, chữ thường, gạch nối | `api/attendances`, `api/registered-pickup-persons` |
| Lấy danh sách | `GET api/attendances?classId=..&date=..` | |
| Lấy 1 bản ghi | `GET api/attendances/{id}` | |
| Tạo mới | `POST api/attendances` | |
| Cập nhật | `PUT api/attendances/{id}` | |
| Xóa | `DELETE api/attendances/{id}` | |
| Hành động không CRUD | động từ đặt cuối | `POST api/attendances/{id}/check-out` |

| Tình huống | Status | Trả về |
| :---- | :---- | :---- |
| Thành công, có dữ liệu | 200 | `Ok(ApiResponse<T>.Ok(data))` |
| Tạo mới thành công | 201 | `CreatedAtAction(..., ApiResponse<T>.Ok(data))` |
| Validate thất bại | 400 | `BadRequest(ApiResponse<T>.Fail(errors))` |
| Vi phạm nghiệp vụ (VD: điểm danh 2 lần trong ngày) | 409 | `Conflict(ApiResponse<T>.Fail("..."))` |
| Chưa đăng nhập / token hỏng | 401 | để middleware tự xử lý, **không tự viết** |
| Sai vai trò | 403 | để `[Authorize(Roles = ...)]` tự xử lý |
| Không tìm thấy bản ghi | 404 | `NotFound(ApiResponse<T>.Fail("Không tìm thấy ..."))` |
| Lỗi ngoài dự đoán | 500 | **không bắt**, để `GlobalExceptionHandler` lo |

Message trả cho client viết **tiếng Việt, có dấu, đủ nghĩa cho người dùng cuối** — không lộ
tên bảng, tên cột, hay nội dung exception (NFR-SEC-03).

### 5.4 `ApiResponse<T>` — đã phủ toàn bộ, bạn không phải làm gì thêm

`ApiResponse<T>` bắt buộc cho mọi thứ đi ra từ Controller. Phần **401 / 403 / 404 / 405 / 415 /
500** đã được xử lý tập trung một lần trong `Program.cs` (D38) — **không tự viết lại trong
Controller**, không tự bắt `UnauthorizedAccessException`, không tự trả `ProblemDetails`.

Cụ thể, 4 cơ chế đang chạy sẵn cho bạn:

| Cơ chế trong `Program.cs` | Lo giùm bạn việc gì |
| :---- | :---- |
| `JwtBearerEvents.OnChallenge` / `OnForbidden` | 401 (kể cả token hết hạn) và 403 |
| `InvalidModelStateResponseFactory` | 400 khi JSON sai kiểu / thiếu field |
| `SuppressMapClientErrors` + `UseStatusCodePages` | 404 / 405 / 415 |
| `GlobalExceptionHandler` | 500 |

> ⚠️ Khi viết validator hoặc message lỗi, **không để lộ tên class/bảng/cột hay nội dung
> exception** ra ngoài (NFR-SEC-03). Đây là lỗi thật đã từng xảy ra: mặc định .NET nhét cả
> `NhaTre.Application.DTOs.Auth.LoginRequest` vào message lỗi parse JSON — đã chặn ở D38.

### 5.5 Lưu ý đã học được — đừng lặp lại

- Foreign key kiểu "người ghi nhận" (`recorded_by_...`) dùng `OnDelete(DeleteBehavior.Restrict)`,
  không dùng Cascade mặc định — xem D37.
- `options.MapInboundClaims = false` đã bật sẵn trong `Program.cs`. Nếu thiếu, .NET đổi tên
  claim `sub`/`role` thành URI dài và mọi `User.FindFirst("sub")` thất bại **âm thầm** với 401
  rất khó chẩn đoán. Thêm claim mới → phải sửa đồng bộ cả nơi phát hành (`TokenService`) lẫn
  nơi đọc (`Controller` / `ActiveUserMiddleware`).
- Mọi request đã đăng nhập đều tốn thêm 1 query nhẹ theo khóa chính (`ActiveUserMiddleware`
  kiểm tra `is_active` + `role_id`). Đó là chủ ý (D20) — đừng "tối ưu" bỏ đi.
- Chuẩn hóa email `Trim().ToLowerInvariant()` ở tầng Application trước khi lưu **và** trước khi
  so sánh — áp dụng cho mọi chỗ đụng tới `login_identifier` (D20).

### 5.6 Rate limit (D20, D54)

Đã bật sẵn: **5 lần thử / 1 phút / 1 địa chỉ IP**. Vượt ngưỡng, backend trả `429` kèm
`ApiResponse` với message *"Bạn đã thử đăng nhập quá nhiều lần. Vui lòng đợi 1 phút rồi thử lại."*

Hai điều cần biết:

- Đếm **theo IP**, nên khi cả nhóm test chung một mạng Wi-Fi, 5 lượt thử đó là **dùng chung**.
  Đang demo mà gặp 429 bất ngờ thì thường là bạn ngồi cạnh vừa gõ sai mật khẩu.
- **Frontend phải xử lý 429**: hiện thẳng `message` trả về và tạm khóa nút đăng nhập, đừng để
  user bấm dồn thêm.

Muốn sửa ngưỡng → `Program.cs`, phần `AddRateLimiter` (`PermitLimit` / `Window`). Đổi thì báo
Lead, vì đây là con số đã chốt ở D20 và D54.

---

## 6. Database dùng chung — quy tắc bắt buộc

Cả nhóm **kết nối vào đúng 1 database Supabase duy nhất**. Không có DB riêng cho từng máy.
Hệ quả:

- Chỉ Đức được tạo migration cho #218 trên `feature/be-auth-otp`. Đức gửi SQL và phương án xử lý tài khoản cũ cho Lead duyệt trước khi merge. Lead chạy trên Project-SE310 khi code vào `develop` (xem `team-workflow.md` mục 3.4). Không tự chạy trên database chung.
  Database đã có 23 trong 30 bảng của `database-design.md` (còn chờ migration `bank_transactions`,
  `grade_levels` và migration thành phần gây dị ứng, vắng không phép); các migration khác trong danh sách đã duyệt ở `trello-board.md` §7 đều đã chạy.
  Thấy thiếu cột ngoài danh sách đó là dấu hiệu cần bàn lại thiết kế, không phải tự thêm.
- ⛔ **Tuyệt đối không** chạy `dotnet ef database drop`, không `database update` về migration
  cũ, không xóa bảng bằng tay trên Supabase Studio. Một lệnh sai làm mất dữ liệu của cả 3
  người còn lại.
- ⚠️ Dữ liệu test bạn tạo ra, người khác **cũng nhìn thấy**. Đặt tên dễ nhận biết
  (VD: `Bé Test Đức 01`) và tự dọn khi xong.
- Ứng dụng **không** tự chạy migration lúc khởi động; nó chỉ seed tài khoản Admin khi bảng
  `users` hoàn toàn trống. Chạy app lần đầu không làm hỏng gì.
- Mọi bảng bật RLS để chặn truy cập qua Data API của Supabase; backend không bị ảnh hưởng.
  Migration tạo bảng mới (ví dụ `security_events`) thì sau khi chạy, Lead bật RLS cho bảng đó.

---

## 7. Git workflow

Quy trình đầy đủ từng bước, từ lúc nhận thẻ Trello tới khi PR được merge, nằm ở
`team-workflow.md`. Mục này chỉ tóm tắt các quy tắc.

- `develop` là nhánh tích hợp — **không code trực tiếp trên `develop`**.
- `main` chỉ nhận merge từ `develop` khi có bản ổn định, **do Lead quyết định thời điểm**.
  Không ai tự mở PR vào `main`.
- Mỗi nhóm thẻ làm trên một nhánh riêng, **mỗi nhánh chỉ một người làm**. Bảng ghép từng thẻ
  vào nhánh nằm ở `team-workflow.md` mục 3.1. Các nhánh tính năng xuất phát từ `develop`.
  - Frontend, chia theo vai trò: `feature/fe-teacher`, `feature/fe-medical`,
    `feature/fe-accounting`, `feature/fe-parent`, `feature/fe-admin`.
  - Dashboard (cả backend lẫn giao diện): `feature/dashboard`.
  - Backend xác thực OTP (#218–#220) do Đức làm trên `feature/be-auth-otp`. Xem cách tạo nhánh ở `team-workflow.md` mục 3.1.
- Các phần backend ngoài dashboard và ba thẻ OTP do Lead cập nhật theo mục 3.4.

Vòng làm việc chuẩn cho mỗi module:

```bash
git checkout develop && git pull
```

```bash
git checkout feature/fe-teacher && git merge develop
```

```bash
git push origin feature/fe-teacher
```

Sau đó mở Pull Request vào `develop`. GitHub tự gán người review theo `.github/CODEOWNERS`:
PR backend do `@nvvinh-dev` hoặc `@broccoli2609` duyệt, PR frontend do `@QuangGiang06` hoặc
`@Ender-Via` duyệt; không ai tự duyệt PR của mình (`team-workflow.md` §6.3).
PR backend #218–#220 của Đức do `@nvvinh-dev` duyệt.

**Commit message:** `<loại>: <mô tả ngắn tiếng Việt>` — loại gồm `feat` / `fix` / `refactor` /
`docs` / `chore`. Ví dụ: `feat: thêm API điểm danh buổi sáng cho giáo viên`.

### 7.1 Definition of Done — PR chỉ được review khi đủ các mục này

- [ ] `dotnet build` sạch, **0 warning** (backend) / `npm run build` sạch (frontend).
- [ ] Đã tự test bằng Postman: 1 case thành công + 1 case validate lỗi + 1 case sai role.
- [ ] Response đúng khuôn `ApiResponse<T>` và đúng bảng status code ở 5.3.
- [ ] Đã đăng ký đủ DI (repository + service + validator).
- [ ] Không hard-code secret, không commit connection string / token.
- [ ] Không thêm package mới (D35 — muốn thêm phải hỏi Lead trước).
- [ ] Chỉ sửa file thuộc phạm vi thẻ. Trong `Program.cs` chỉ thêm DI, riêng #219–#220 được đăng ký cấu hình và hạn mức OTP theo `team-workflow.md` mục 4.
- [ ] Mô tả PR ghi rõ: làm gì, endpoint nào, mã FR tương ứng, đã test ra sao.

### 7.2 Repo của nhóm — chỉ chứa mã nguồn

- Repo là `github.com/nvvinh-dev/Project-SE310`, nhánh làm việc chung là `develop`.
- Repo **chỉ chứa mã nguồn**. Tài liệu nằm ở repo private riêng `Project-SE310-docs`, clone vào
  thư mục `docs/` (mục 3.1); `.gitignore` của repo mã nguồn đã chặn `docs/`, file `.docx` và thư
  mục làm việc của Postman — đừng `git add` chúng bằng `-f`. Repo tài liệu chỉ Lead sửa, thành
  viên chỉ `git -C docs pull`.
- Tài liệu duy nhất ghi quyết định kỹ thuật là `docs/DECISIONS.md`; quản lý task ở Trello.

**Quy tắc git cho cả nhóm:** không bao giờ chạy `git reset --hard`, `git push --force` hay bất kỳ
script git hàng loạt nào trên repo chung. Không chắc lệnh git sẽ làm gì → **hỏi trước khi Enter**.
Push sớm và push thường xuyên: code chỉ thực sự an toàn khi đã nằm trên GitHub.

---

## 8. Phân công

### 8.1 Backend

Phân công riêng cho FR-AUTH-04 được ưu tiên trong phạm vi ba thẻ dưới đây. Backend ngoài ba thẻ này và dashboard do Lead cập nhật theo `team-workflow.md` mục 3.4.

- **Đức** — sửa trực tiếp backend Project-SE310 trên `feature/be-auth-otp` cho #218 (migration, trạng thái tài khoản), #219 (OTP và Gmail SMTP), #220 (API, quyền Admin, liên kết trẻ, thu hồi phiên, sự kiện bảo mật). Chỉ #218 được tạo migration. Lead duyệt và chạy SQL.

- **Lead** — xác thực và bảo mật nền: `users.token_version`, `security_events`, header bảo mật,
  migration bảo mật gộp, migration thành phần gây dị ứng và vắng không phép, `absence_follow_ups` (FR-ATT-04), route
  điểm danh và sức khỏe nhanh hàng loạt
- **Đức** — Giáo viên + Y tế: `attendances`, `pickups`, `registered_pickup_persons`,
  `quick_health_statuses`, `growth_measurements`, `incidents`, `incident_photos`, `activity_photos`,
  API đọc/ghi `children.health_notes` (cột do Giang thêm vào entity `Child`), `grade_levels` và
  các cột khối, sĩ số, lưu trữ của `classes` (FR-CLASS-03, FR-CLASS-04), `allergens`, `child_allergens`,
  `allergy_acknowledgements` (FR-HEALTH-08, FR-HEALTH-09)
- **Giang** — Kế toán/Văn phòng + Phụ huynh + Admin (trừ dashboard): `children`, `child_guardians`, `classes`,
  `teachers`, `tuition_fees`, `invoices`, `payments`, `weekly_menus`, `menu_entries`, `menu_entry_allergens`,
  `notifications`, `users` (quản lý)

### 8.2 Frontend

- **Kiệt** — Giao diện Giáo viên + Y tế + Phụ huynh; layout và menu của Kế toán/Phụ huynh; trang
  đăng nhập ngoài phạm vi #217, khôi phục phiên và bộ component dùng chung.
- **Lead** — Giao diện Kế toán/Văn phòng: hồ sơ trẻ, liên kết phụ huynh, hồ sơ giáo viên, học phí,
  xem và xuất Excel/PDF báo cáo doanh thu (FR-TUITION-03, FR-TUITION-04), thực đơn, thông báo nghỉ
  học
- **Giang** — Giao diện Admin: layout và menu, quản lý tài khoản, đổi vai trò, quản lý lớp theo khối, xếp lớp (xem 8.3)
- **Giang** — #217 trên `feature/fe-admin`, gồm SCR-AUTH-01, SCR-AUTH-02 và SCR-ADM-02 trong phạm vi OTP. Tích hợp với API #220 của Đức.

### 8.3 Dashboard và kiểm thử

- **Giang** — **Admin Dashboard & thống kê** (FR-DASH-01 → FR-DASH-04), cả backend lẫn frontend,
  làm trên nhánh `feature/dashboard` của repo này.
- **Đức** — #221 kiểm thử tích hợp OTP theo AC-AUTH-09 đến AC-AUTH-13 và AC-SEC-15. Kiểm API sau #220, kiểm giao diện sau #217. Thẻ này tách riêng với kiểm thử độc lập theo vai trò bên dưới.
- **Kiểm thử theo kịch bản người dùng** (D31), đối chiếu với
  `docs/requirements/acceptance-criteria.md`. Người chạy kịch bản không làm giao diện hay backend
  của vai trò đó:

  | Kịch bản | Người chạy | Giao diện | Backend |
  | :---- | :---- | :---- | :---- |
  | Giáo viên | Giang | Kiệt | Đức |
  | Kế toán/Văn phòng | Đức | Lead | Giang |
  | Y tế / Phụ huynh | Lead | Kiệt | Đức, Giang |
  | Admin | Đức | Giang | Giang |

- **Đức** — kiểm thử 5 tiêu chí phi chức năng và tiêu chí bảo mật.
- **Lead** — dựng và duy trì **Postman Collection dùng chung** (D30) ở
  `docs/testing/NhaTre.postman_collection.json`, để cả nhóm không phải mỗi người tự gõ lại request.

Dashboard đọc dữ liệu tổng hợp từ **cả hai** phần backend của Đức và Giang, nên phần này chỉ
bắt đầu được khi các module nguồn đã có endpoint trong repo này. Trong lúc chờ, Giang làm giao
diện Admin trước.

### 8.4 Năm quyết định ảnh hưởng trực tiếp tới việc code

Năm quyết định dưới đây quyết định hình dạng dữ liệu của 5 nhóm bảng — đọc trước khi bắt đầu
module tương ứng:

| Quyết định | Chốt là gì | Ảnh hưởng tới | Của ai |
| :---- | :---- | :---- | :---- |
| **D23** — Trạng thái điểm danh | Đúng 3 giá trị: `Present`, `AbsentExcused`, `AbsentUnexcused`. Chỉ điểm danh cho hôm nay, ngày và giờ do server đặt | `attendances` | Đức |
| **D24** — Dữ liệu người đón trẻ | **1 người đón chính + tối đa 1 người dự phòng**, mỗi người đủ họ tên, mối liên hệ, SĐT, CCCD, ảnh khuôn mặt. Không khớp thì giáo viên gọi xác minh theo thứ tự ưu tiên | `pickups`, `registered_pickup_persons` | Đức |
| **D22** — Nơi lưu ảnh | **Supabase Storage**, chỉ ảnh, **không video** | `incident_photos`, `activity_photos`, `registered_pickup_persons.face_photo_reference` | Đức |
| **D21** — Thanh toán | Ba đường sang `paid`: **Kế toán ghi nhận** tiền mặt/chuyển khoản; **webhook ngân hàng** tự khớp chuyển khoản theo mã thanh toán; **Kế toán gán** giao dịch chưa khớp. Không cổng thanh toán thẻ/ví; ngân hàng giả lập chỉ ở Development (D57) | `payments`, `bank_transactions`, `invoices.payment_code` | Giang (đường 1), Lead (đường 2, 3) |
| **D25** — Thông báo | Chỉ **in-app**, email xác thực thuộc D20, không SMS, không cột `is_read` | `notifications` | Giang |

Năm điểm dễ làm sai, đọc kỹ trước khi code:

- **D23** — lưu chuỗi tiếng Anh, hiển thị tiếng Việt, dùng hằng số trong
  `NhaTre.Domain.Constants` chứ đừng gõ chuỗi tay. Cột `check_in_time` được hiểu là *"thời điểm
  giáo viên ghi nhận"*, không riêng giờ trẻ đến — nên khi tính "giờ đến trung bình" phải lọc
  `status = 'Present'` trước.
- **D22** — `file_reference` lưu **khóa file trong bucket**, không lưu URL đầy đủ. Đi qua
  `IFileStorageService` (`architecture.md` §10), không gọi thẳng SDK Supabase trong Controller.
  Service key của Storage là secret, để trong user-secrets như `Jwt:Key`.
- **D24** — `pickups` **không** có khóa ngoại tới người đón: lúc ghi nhận đón về, nạp người
  đón theo id client gửi, so `child_id` với bản điểm danh, rồi **chép họ tên** vào
  `picker_full_name` / `confirmed_by_name`. Số CCCD và số điện thoại người đón không bao giờ
  được ghi vào log; thay ảnh khuôn mặt thì xóa file cũ trên Storage. Mỗi lần lưu người đón phải có
  `consentConfirmed = true` (thiếu → 400); thời điểm và người xác nhận lấy từ giờ server và `sub`.
- **D21** — ghi nhận thanh toán phải dùng cập nhật có điều kiện `WHERE status = 'unpaid'` và tạo
  bản ghi `payments` trong cùng một transaction (`architecture.md` §11), nếu không Kế toán bấm
  hai lần sẽ tạo hai bản ghi thanh toán cho cùng một hóa đơn. Số tiền ghi vào `payments` lấy
  bằng `RETURNING amount` của chính câu cập nhật đó, không lấy từ lần đọc hóa đơn trước, vì
  hóa đơn có thể được sửa số tiền ở giữa (D44 mục 4). Webhook và gán giao dịch dùng cùng khuôn,
  thêm điều kiện `amount = <số tiền giao dịch>`. Webhook không có JWT: kiểm chữ ký HMAC trên
  nguyên body trước mọi thứ khác. Giao diện phụ huynh hiện thông tin chuyển khoản nhưng không có
  nút "đã thanh toán".
- **D25** — `message` là câu tiếng Việt hoàn chỉnh do backend sinh sẵn; frontend chỉ hiển thị,
  không ghép chuỗi.

---

## 9. Tài liệu bắt buộc đọc trước khi code

| File | Nội dung |
| :---- | :---- |
| `DECISIONS.md` | Mọi quyết định kỹ thuật của hệ thống — đặc biệt **D20/D48** (xác thực), **D35** (không tự thêm công nghệ), **D37** (delete behavior của khóa ngoại), **D38** (khuôn response), **D43/D44** (phân quyền và dữ liệu từ client) |
| `docs/api/api-conventions.md` | **Quy ước viết API — bắt buộc đọc trước khi viết Controller đầu tiên** |
| `docs/api/openapi.json`, `docs/api/api-notes.md` | Hợp đồng API xuất từ Swagger: đường dẫn, tham số, schema request và response; ghi chú kèm vai trò, status thành công, mã lỗi của từng endpoint |
| `docs/database/database-design.md` | Toàn bộ 30 bảng (database hiện có 23, chờ migration `bank_transactions`, `grade_levels` và migration thành phần gây dị ứng, vắng không phép), traceability về Business Rules |
| `docs/architecture/architecture.md` | Kiến trúc 4 lớp, error handling, logging, ranh giới media/payment |
| `docs/business/business-rules.md` | Nghiệp vụ chi tiết từng module |
| `docs/business/user-roles.md` | Ma trận vai trò – quyền, dùng để quyết định `[Authorize(Roles = ...)]` |
| `docs/requirements/functional-requirements.md` | Mã FR của từng chức năng, dùng để đặt tên task và mô tả PR |
| `docs/frontend/ui-screens.md` | **Frontend:** mã màn hình SCR, điều hướng theo vai trò, bố cục, API, trạng thái và hành vi từng màn hình — đọc trước khi làm một màn hình |
| `docs/frontend/design-system.md` | **Frontend:** màu, tông trạng thái, chữ, khoảng cách, component dùng chung, responsive, truy cập |
| `docs/frontend/frontend-conventions.md` | **Frontend:** thư mục, đặt tên, gọi API và query key, form, lỗi, ngày giờ, từ ngữ, danh sách cấm; module mẫu SCR-ADM-02 |
| `docs/frontend/frontend-architecture.md` | **Frontend:** công nghệ và phiên bản, thư mục, routing và `RoleGuard`, state, xác thực, biến môi trường, cách chạy |
| `docs/testing/testing-strategy.md` | Cách kiểm thử: gắn ca kiểm với mã AC, dữ liệu test trên DB dùng chung, Postman, dữ liệu giả và checklist kiểm tay một màn hình |

Quản lý task trên **Trello**. Mọi PR nên ghi mã FR tương ứng.

---

## 10. Nguyên tắc chung

1. Không chắc chắn thì **hỏi Lead trước khi tự quyết định** thêm công nghệ, pattern hay package mới (D35).
2. Ưu tiên code đơn giản, đúng quy mô đồ án. Không tạo abstraction chỉ để "trông chuyên nghiệp" (D35).
3. Muốn đổi một quyết định đã chốt → nêu lý do, đánh giá ảnh hưởng, thống
   nhất, cập nhật `DECISIONS.md`, **rồi mới code**.
4. Không bao giờ commit secret. Không log password / token (NFR-LOG-02).
5. Kẹt quá 30 phút ở cùng 1 lỗi → hỏi trong group, đừng ngồi im.

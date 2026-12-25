# Kiến trúc Frontend — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Frontend được tổ chức thế nào: công nghệ, thư mục, routing và chặn quyền, cách lấy dữ liệu, state,
xác thực, biến môi trường và cách chạy. Nội dung lấy theo code trên nhánh `develop` ngày
17/10/2026, gom từ `architecture/architecture.md` §3, `onboarding/onboarding-guide.md` §4.0,
`CLAUDE.md` và `frontend/ui-screens.md` §2.1.

| Tài liệu | Trả lời câu hỏi |
| :---- | :---- |
| File này | Frontend được dựng thế nào, dữ liệu và phiên đăng nhập đi qua đâu |
| `frontend/ui-screens.md` | Màn hình hiện gì, gọi API nào, bấm nút thì làm gì |
| `frontend/design-system.md` | Hiện bằng component nào, màu gì, cỡ nào |
| `frontend/frontend-conventions.md` | Viết code thế nào: thư mục một màn hình, tên, query key, form, danh sách cấm |
| `onboarding/onboarding-guide.md` §4.0 | Ví dụ code dùng `apiClient`, `toApiError`, `useAuth`, `providers.tsx` |

---

## 1. Công nghệ

| Thành phần | Phiên bản | Ghi chú |
| :---- | :---- | :---- |
| Next.js | 16.3.5 | App Router. Build bằng Turbopack, mặc định của Next.js 16 |
| React | 19.2.8 | |
| TypeScript | 5 | `strict: true`; alias `@/*` → `src/*` |
| Tailwind CSS | 4 | Qua `@tailwindcss/postcss`; token màu trong `app/globals.css` (`design-system.md` §3) |
| TanStack Query | 5 | Mọi đọc và ghi dữ liệu (D13) |
| React Hook Form | 7 | Mọi form (D12) |
| Axios | 1 | Một instance duy nhất `apiClient` (§5) |
| ESLint | 9 | `eslint-config-next` (core-web-vitals và typescript) |
| Node.js | 20.9 trở lên | Next.js 16 không chạy trên bản cũ hơn |

Font Be Vietnam Pro nạp qua `next/font/google`; biểu tượng là SVG viết thẳng trong `Icons.tsx`;
không nạp gì từ CDN (D11); ngoại lệ duy nhất là ảnh QR chuyển khoản từ `img.vietqr.io` theo URL
backend trả về (D21 mục 1). Không thêm package khi chưa hỏi Lead (D35): dự án không có thư viện UI,
thư viện ngày giờ, store toàn cục hay thư viện test.

---

## 2. Thư mục

```text
frontend/
├── .env.example                  ← mẫu biến môi trường, chép thành .env.local (§7)
└── src/
    ├── app/
    │   ├── layout.tsx            ← khung HTML, font, bọc <Providers>; sửa phải được Lead đồng ý
    │   ├── providers.tsx         ← QueryClientProvider + AuthProvider
    │   ├── globals.css           ← Tailwind và token màu; sửa phải được Lead đồng ý
    │   ├── page.tsx              ← trang chủ: chuyển hướng theo vai trò (§3)
    │   ├── (auth)/login/         ← SCR-AUTH-01
    │   ├── (auth)/activate/      ← SCR-AUTH-02
    │   ├── (auth)/forgot-password/
    │   └── (<nhóm>)/             ← (admin) (teacher) (medical) (accountant) (parent)
    │       ├── layout.tsx        ← menu của vai trò, bọc DashboardLayout và RoleGuard
    │       └── <vai-trò>/<màn-hình>/
    │           ├── page.tsx
    │           ├── _components/  ← component chỉ màn hình này dùng
    │           └── _lib/         ← hook TanStack Query, quy tắc kiểm tra ô nhập
    ├── components/               ← component dùng chung, xuất qua index.ts (design-system.md §5)
    ├── context/AuthContext.tsx   ← phiên đăng nhập (§6)
    ├── lib/
    │   └── axios.ts              ← apiClient, ApiError, toApiError (§5)
    └── types/                    ← kiểu phản chiếu DTO của backend
```

Tổ chức theo vai trò rồi theo màn hình: mỗi màn hình tự chứa component và hook của nó. Code dùng từ
hai vai trò trở lên mới đưa lên `src/components/`, `src/lib/`, `src/types/`
(`frontend-conventions.md` §1). Ai phụ trách thư mục nào: `onboarding-guide.md` §4.0.1 và §8.2.

---

## 3. Routing và chặn quyền

- **Route group theo vai trò.** Tên trong ngoặc như `(teacher)` không vào URL, chỉ để mỗi vai trò có
  `layout.tsx` riêng. Thư mục con ngay dưới tạo tiền tố URL bằng claim `role` viết thường:
  `(teacher)/teacher/attendance/page.tsx` → `/teacher/attendance`. Tiền tố là bắt buộc vì nhiều vai
  trò có trang cùng tên.
- **Trang chủ `src/app/page.tsx`** là nơi duy nhất chọn trang theo vai trò: chờ khôi phục phiên xong
  (`isLoading` = `false`), chưa đăng nhập thì sang `/login`, đã đăng nhập thì sang
  `/<role viết thường>`. Trang đăng nhập sau khi thành công và layout gặp sai vai trò đều chỉ
  `router.replace("/")`.
- **`RoleGuard`** bọc nội dung trong `layout.tsx` của mỗi vai trò, nhận `allowedRole`. Đang khôi
  phục phiên thì hiện vòng quay; không có phiên thì sang `/login`; sai vai trò thì về `/`. Không có
  trang "Không có quyền" riêng.
- Chặn ở giao diện chỉ để điều hướng. Quyền thật do backend kiểm tra ở mọi request (`[Authorize]`,
  `ActiveUserMiddleware`, phạm vi dữ liệu trả 404).
- Bản đồ màn hình, menu và hành vi điều hướng: `ui-screens.md` §2.

---

## 4. Render và lấy dữ liệu

- Trang có gọi API hay dùng hook là Client Component (`"use client"`). Trang khung chỉ hiện
  `UnderConstruction` không cần.
- Dữ liệu chỉ lấy ở trình duyệt, qua `apiClient` bọc trong TanStack Query. Không lấy dữ liệu trong
  Server Component, không có Route Handler (`route.ts`) hay Server Action, không nói chuyện thẳng
  với PostgreSQL hay Supabase (D17). Ngoại lệ duy nhất: thẻ ảnh QR tải từ `img.vietqr.io` theo
  `qrImageUrl` của API, khai báo host này trong `remotePatterns` của `next.config.ts`.
- Next.js dựng sẵn khung trang tĩnh lúc build (`○ (Static)` trong kết quả `npm run build`); dữ liệu
  điền vào sau khi trang chạy ở trình duyệt.

---

## 5. Gọi API

- **`apiClient`** trong `src/lib/axios.ts` là Axios instance duy nhất: `baseURL` lấy từ
  `NEXT_PUBLIC_API_BASE_URL` (mặc định `http://localhost:5015`), header JSON.
  - Interceptor request gắn `Authorization: Bearer <token>` từ biến token trong bộ nhớ.
  - Interceptor response: gặp 401 (trừ request đăng nhập) thì xóa token và tải lại hẳn trang
    `/login` bằng `window.location.replace`; tải lại hẳn để xóa sạch cache dữ liệu của phiên cũ.
- **Khuôn response** của backend là `ApiResponse<T>` `{ success, data, message, errors }`, kể cả khi
  lỗi (D38); kiểu này ở `src/types/auth.ts`.
- **Lỗi** đọc qua `toApiError(err)` → `ApiError { message, errors, status }`. Cách hiện từng mã:
  `ui-screens.md` §4.2.
- **Kiểu dữ liệu** viết tay trong `src/types/`, phản chiếu record DTO của backend, giữ nguyên tên
  trường camelCase của JSON. Khi viết kiểu, đối chiếu schema trùng tên DTO trong
  `api/openapi.json`; trường `nullable` và giá trị liệt kê thì xem thêm `api/api-notes.md` §1, vì
  Swagger ghi chưa đúng. Không sinh kiểu từ OpenAPI (cần thêm package, D35).
- **Vai trò được gọi** từng endpoint và status thành công: `api/api-notes.md` §3.
- **Hook gọi API** đặt trong `_lib/*-api.ts` của màn hình; query key, làm mới sau khi ghi và mặc định
  của QueryClient ở `frontend-conventions.md` §3.
- **Ảnh** luôn xin URL ký hạn 60 phút qua API, URL hết hạn thì xin lại (D53); frontend không gọi
  Supabase Storage.

---

## 6. State và xác thực

### 6.1 State

| Loại | Giữ ở đâu | Ghi chú |
| :---- | :---- | :---- |
| Dữ liệu từ server | Cache của TanStack Query | `QueryClient` tạo một lần trong `providers.tsx`, dùng mặc định (`frontend-conventions.md` §3.3). Mất khi tải lại trang |
| Phiên đăng nhập | `AuthContext` | `user` (`userId`, `fullName`, `role`), `token`, `isLoading`, `login()`, `logout()` qua `useAuth()` |
| State của một màn hình | `useState` trong `page.tsx` | Bộ lọc, trang, hộp thoại đang mở; truyền xuống component con qua props |

Không dùng store toàn cục (Redux, Zustand...) và không lưu dữ liệu nghiệp vụ vào `localStorage` hay
`sessionStorage`. Hiện chưa màn hình nào giữ state trên URL. Chưa chốt cách giữ con đang chọn khi
phụ huynh chuyển giữa các màn hình (`ui-screens.md` §10).

### 6.2 Xác thực

| Việc | Cách làm | Quyết định |
| :---- | :---- | :---- |
| Đăng nhập | `login()` gọi `POST /api/auth/login`, nhận `token`, `expiresAtUtc`, `userId`, `fullName`, `role` | D20 |
| Giữ token | Biến trong bộ nhớ là nguồn chính; `localStorage` (`nhatre_token`, `nhatre_token_expiry`) chỉ để khôi phục phiên khi tải lại trang | D20 |
| Khôi phục phiên | Lúc mở app, `AuthProvider` đọc token đã lưu rồi gọi `GET /api/auth/me`; xong mới đặt `isLoading` = `false` | |
| Hết hạn | JWT hạn 10 giờ. Timer theo `expiresAtUtc` chỉ xóa phiên ở máy, không gọi API; `RoleGuard` thấy mất phiên thì sang `/login` | D48 |
| Đăng xuất | Chỉ nút Đăng xuất gọi `logout()`: `POST /api/auth/logout` (thu hồi phiên trên mọi máy), rồi xóa phiên ở máy | D48 |
| Bị thu hồi | Bị vô hiệu hóa, đổi vai trò, đặt lại mật khẩu, đăng xuất ở máy khác → request kế tiếp nhận 401 → interceptor đưa về `/login` | D48 |
| Làm mới token | Không có refresh token; hết 10 giờ thì đăng nhập lại | D20 |

SCR-AUTH-02 lấy `selfManaged` từ phiên để hiện tùy chọn đổi mật khẩu và email. Khi thành công, xóa phiên và cache, về `/login` mà không gọi API đăng xuất. Biểu mẫu công khai không qua RoleGuard, dùng React Hook Form và mutation, không lưu OTP hoặc mật khẩu vào storage.

Claim `role` là chuỗi tiếng Anh (`Admin`, `Teacher`, `Medical`, `Accountant`, `Parent`); nhãn tiếng
Việt lấy từ `ROLE_VIETNAMESE_LABELS` trong `DashboardLayout.tsx`.

---

## 7. Biến môi trường, chạy và kiểm tra

- Chép `frontend/.env.example` thành `frontend/.env.local`. Biến duy nhất là
  `NEXT_PUBLIC_API_BASE_URL` (địa chỉ backend). `.env.local` không commit.
- Frontend chạy ở cổng 3000. Đổi cổng thì phải thêm origin vào `Cors:AllowedOrigins` trong
  `appsettings.json` của backend.

```bash
cd frontend
npm install
npm run dev      # http://localhost:3000
npm run build    # Definition of Done: build sạch
npm run lint
```

- Chưa có công cụ test tự động cho frontend. Trước khi mở PR kiểm tay theo checklist ở
  `testing/testing-strategy.md` §3.3.
- Màn hình đang chờ API thì dựng với dữ liệu giả trước; cách làm ở `testing/testing-strategy.md`
  §3.2.

---

## 8. Quyết định liên quan

D11 (font, biểu tượng), D12 (React Hook Form), D13 (TanStack Query), D17 (frontend chỉ đi qua API),
D20 (xác thực, lưu token), D35 (không thêm công nghệ), D38 (khuôn response), D48 (thu hồi token,
đăng xuất), D53 (ảnh qua URL ký).

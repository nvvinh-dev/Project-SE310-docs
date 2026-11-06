# Hướng dẫn Test — các chức năng hiện có

Các kết quả đã chạy được ghi theo môi trường kiểm thử. Phần nào còn thiếu tài khoản hoặc
dữ liệu để kiểm qua HTTP sẽ được nêu rõ, không coi kiểm tra service/repository thay thế
hoàn toàn cho kiểm thử end-to-end.

---

## 0. Hiện tại có gì để test

| Phần | Trạng thái |
| :---- | :---- |
| `POST /api/auth/login` | ✅ chạy thật |
| `GET /api/auth/me` | ✅ chạy thật |
| `POST /api/auth/logout` — token cũ hết hiệu lực ngay (D48) | ✅ chạy thật |
| Khuôn `ApiResponse<T>` cho mọi mã lỗi (D38) | ✅ test được đủ 400/401/403/404/405/415/429 |
| CORS (D20) | ✅ test được |
| Rate limit login 5 lần/phút (D20) | ✅ test được |
| Trang đăng nhập + khôi phục phiên (frontend) | ✅ chạy thật |
| Database trên Supabase | ✅ đã migrate mọi bảng; cột mới thêm dần qua các thẻ migration |
| Quản lý tài khoản, đổi vai trò (`/api/users` — chỉ Admin) | ✅ có API, chưa có bài test trong tài liệu này |
| Hồ sơ trẻ, biểu phí, hóa đơn, báo cáo doanh thu (`/api/children`, `/api/tuition-fees`, `/api/invoices`, `/api/revenue-reports/current` — chỉ Kế toán) | ✅ có API, chưa có bài test trong tài liệu này |
| Phụ huynh xem danh sách con của mình (`/api/children/mine` — chỉ Phụ huynh) | ✅ có API, chưa có bài test trong tài liệu này |
| Liên kết phụ huynh–trẻ (`/api/parent-accounts`, `/api/children/{childId}/guardians` — chỉ Kế toán) | ✅ có API, chưa có bài test trong tài liệu này |
| Hồ sơ giáo viên (`/api/teachers`, `/api/teacher-accounts` — chỉ Kế toán) | ✅ có API, chưa có bài test trong tài liệu này |
| Xếp lớp, gán giáo viên chủ nhiệm (`/api/classes`, `/api/class-placements` — chỉ Admin) | ✅ có API, chưa có bài test trong tài liệu này |
| Điểm danh vào lớp, xem lịch sử điểm danh (`/api/attendances` — chỉ Giáo viên) | ✅ có API, chưa có bài test trong tài liệu này |
| Phụ huynh xem lịch sử điểm danh của con (`/api/children/{childId}/attendances` — chỉ Phụ huynh) | ✅ có API, chưa có bài test trong tài liệu này |
| Ghi nhận sức khỏe nhanh (`/api/quick-health-statuses` — chỉ Giáo viên) | ✅ có API, chưa có bài test trong tài liệu này |
| Số đo chiều cao, cân nặng (`/api/children/{childId}/growth-measurements`, `/api/growth-measurements/{id}` — chỉ Y tế) | ✅ có API, chưa có bài test trong tài liệu này |
| Điểm danh đón về, giáo viên xem người đón đã đăng ký (`/api/pickups`, `/api/homeroom-children/{childId}/pickup-persons` — chỉ Giáo viên) | ✅ có API, chưa có bài test trong tài liệu này |
| Giáo viên xem lưu ý sức khỏe trẻ lớp mình (`/api/homeroom-children` — chỉ Giáo viên) | ✅ có API, chưa có bài test trong tài liệu này |
| Phụ huynh xem sức khỏe của con (`GET /api/children/{childId}/health` — chỉ Phụ huynh, FR-HEALTH-05) | ✅ đã merge PR #58; kết quả và giới hạn kiểm thử ở §6.1, [hợp đồng API](../api/parent-health.md) |
| Y tế chọn trẻ toàn trường (`/api/school-children` — chỉ Y tế) | ✅ có API, chưa có bài test trong tài liệu này |
| Y tế xem lịch sử gộp sức khỏe, sự cố của trẻ (`GET /api/school-children/{childId}/health-history` — chỉ Y tế, FR-HEALTH-04) | ✅ có API, chưa có bài test trong tài liệu này |
| Y tế ghi lưu ý sức khỏe của trẻ (`PUT /api/children/{childId}/health-notes` — chỉ Y tế, FR-HEALTH-06) | ✅ đã merge PR #59; kết quả và giới hạn kiểm thử ở §6.2 |
| Xem thông báo của chính mình (`/api/notifications` — Phụ huynh, Y tế) | ✅ có API, chưa có bài test trong tài liệu này |
| Ghi nhận sự cố (`/api/incidents` — Giáo viên; riêng `GET /api/incidents/{id}` mở thêm cho Y tế để xem ảnh, PR #60) | ✅ có API, chưa có bài test trong tài liệu này |
| Phụ huynh quản lý người đón (`/api/children/{childId}/pickup-persons` — chỉ Phụ huynh) | ✅ có API, chưa có bài test trong tài liệu này |
| Phụ huynh xem sự cố của con (`/api/children/{childId}/incidents` — chỉ Phụ huynh) | ✅ có API, chưa có bài test trong tài liệu này |
| Thực đơn tuần (`/api/weekly-menus` — Kế toán tạo, sửa; Kế toán và Phụ huynh xem) | ✅ có API, chưa có bài test trong tài liệu này |
| Giáo viên chia sẻ ảnh hoạt động (`POST /api/classes/{classId}/activity-photos` — chỉ Giáo viên) | ✅ có API, chưa có bài test trong tài liệu này |
| Kế toán phát thông báo nghỉ học (`POST /api/notifications/school-closures` — chỉ Kế toán) | ✅ có API, chưa có bài test trong tài liệu này. Gọi thành công là gửi thông báo thật cho mọi phụ huynh đang hoạt động trên DB dùng chung |
| Phụ huynh xem ảnh hoạt động, phản ánh… | ⛔ **chưa có API** — không có gì để test |

**403 (sai vai trò):** đăng nhập bằng một tài khoản không phải Kế toán ở §1.3 (ví dụ Y tế), rồi
gọi `GET /api/children` kèm token đó → mong đợi `403` +
`"message":"Bạn không có quyền thực hiện hành động này."` đúng khuôn `ApiResponse`.

---

## 1. Chuẩn bị

### 1.1 ⚠️ Gõ lệnh `curl` ở đâu — ĐỌC TRƯỚC

Cần **3 cửa sổ terminal**: 2 cửa sổ chạy server (để nguyên, không gõ gì thêm vào đó), và **1
cửa sổ thứ ba** để gõ các lệnh test.

**Cửa sổ thứ ba phải là Git Bash, không phải PowerShell.** Lý do: trong PowerShell, `curl`
**không phải** curl thật — nó là bí danh (alias) của `Invoke-WebRequest`, không hiểu các tham
số `-s`, `-w`, `-X`, `-H`, `-d`. Gõ vào sẽ báo lỗi:

```
A positional parameter cannot be found that accepts argument 'http://localhost:5015/...'
```

**Mở Git Bash:** chuột phải vào thư mục dự án (thư mục `Project-SE347` bạn đã clone) trong
File Explorer → chọn **"Open Git Bash here"**. (Git Bash đi kèm khi cài Git, mà Git thì ai
cũng phải cài rồi — xem `onboarding-guide.md` §1.)

Kiểm tra đang đứng đúng chỗ:

```bash
curl --version
```

Thấy dòng bắt đầu bằng `curl 8.x.x` là đúng. Báo lỗi "positional parameter" là bạn đang ở
PowerShell — mở Git Bash rồi làm lại.

> Nếu bắt buộc phải dùng PowerShell, xem **Phụ lục A** ở cuối tài liệu. Nhưng Git Bash đơn
> giản hơn nhiều: mọi lệnh trong tài liệu này copy dán được thẳng vào, không phải sửa gì.

### 1.2 Chạy 2 server

Cần **2 cửa sổ terminal riêng**, để nguyên trong suốt quá trình test.

Cửa sổ 1 — backend:

```bash
cd backend && dotnet run --project NhaTre.API
```

Cửa sổ 2 — frontend:

```bash
cd frontend && npm run dev
```

Chờ tới khi backend in ra dòng lắng nghe cổng 5015 và frontend in `Ready`. Kiểm tra nhanh:

```bash
curl -s -o /dev/null -w "backend %{http_code}\n" http://localhost:5015/swagger/index.html && curl -s -o /dev/null -w "frontend %{http_code}\n" http://localhost:3000/login
```

Mong đợi: `backend 200` và `frontend 200`.

### 1.3 Tài khoản test

Cả nhóm dùng chung một database nên cũng dùng chung các tài khoản này. Khi test chức năng quản
lý tài khoản, đừng vô hiệu hóa, đổi vai trò hay đặt lại mật khẩu của chúng — người khác sẽ không
đăng nhập được nữa. Cần tài khoản để thử các thao tác đó thì tạo tài khoản riêng, đặt tên dễ
nhận ra.

| Vai trò | Email | Mật khẩu | Ghi chú |
| :---- | :---- | :---- | :---- |
| Admin | `admin@nhatre.local` | `Admin@123456` | Tài khoản bootstrap |
| Giáo viên | `giaovien.test@nhatre.local` | `GiaoVien@123456` | Có hồ sơ giáo viên (`teachers`), là giáo viên chủ nhiệm Lớp Chồi; lớp có trẻ test `PR27 Test Bé A` (sinh 01/08/2022). Đừng bỏ GVCN hay gỡ trẻ này khỏi lớp — API theo lớp của giáo viên cần cả hai |
| Kế toán | `ketoan.test@nhatre.local` | `KeToan@123456` | |
| Y tế | `yte.test@nhatre.local` | `YTe@123456` | |
| Phụ huynh | `phuhuynh.test@nhatre.local` | `PhuHuynh@123456` | Đã liên kết với trẻ test `PR27 Test Bé A` (`child_guardians`), trẻ thuộc lớp của `giaovien.test`: API xem dữ liệu của con dùng trẻ này. Đừng gỡ liên kết này |

---

**Ghi nhận khi review PR #58 ngày 27/10/2026 và PR #59 ngày 30/10/2026:** tài khoản
`giaovien.test@nhatre.local` với mật khẩu trong bảng trên trả 401 "Email hoặc mật khẩu không
đúng.". `GET /api/users` (Admin) cho thấy tài khoản vẫn hoạt động, đúng vai trò `Teacher`,
nên mật khẩu hiện tại đã khác bảng trên. Không thể dùng kết quả này để kết luận các ca
"Giáo viên gọi API → 403" đã đạt. Không tự đổi mật khẩu, vai trò hay trạng thái của tài
khoản dùng chung; Lead xác minh tài khoản rồi cập nhật bảng trên.

## 2. ⚠️ Bẫy lớn nhất khi test: rate limit

`/api/auth/login` bị giới hạn **5 request / 1 phút / 1 địa chỉ IP** (D20). Ba điều dễ làm hỏng
cả buổi test:

1. **Mọi request tới `/login` đều bị tính**, kể cả request sai định dạng, sai Content-Type, hay
   validate lỗi. Không chỉ riêng lần nhập sai mật khẩu.
2. Chạy hết bộ test dưới đây sẽ **vượt ngưỡng ở khoảng bài T11–T12**. Lúc đó bạn sẽ thấy `429`
   ở chỗ đáng lẽ phải là `415` — **không phải bug**, chỉ là hết lượt.
3. Đếm **theo IP**, nên cả nhóm ngồi chung Wi-Fi thì 5 lượt đó là **dùng chung**.

**Cách xử lý:** làm theo đúng thứ tự trong tài liệu (đã sắp để tránh dồn), và khi gặp `429` bất
ngờ thì chạy lệnh này chờ hết cửa sổ rồi làm tiếp:

```bash
for i in $(seq 1 40); do c=$(curl -s -o /dev/null -w "%{http_code}" -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d '{"email":"x@y.z","password":"a"}'); [ "$c" != "429" ] && { echo "hết chặn"; break; }; sleep 2; done
```

---

## 2B. Test trực quan — không cần gõ lệnh

Nếu bạn ngại dòng lệnh, có **3 cách bấm chuột** dưới đây. Chọn 1 trong 3, không cần làm cả ba.

### Cách 1 — Swagger UI (nhanh nhất, không cài gì thêm)

Chỉ cần backend đang chạy. Mở trình duyệt vào **http://localhost:5015/swagger**

**Bước 1 — Lấy token**
Bấm vào `POST /api/auth/login` → **Try it out** → sửa phần Request body thành:

```json
{
  "email": "admin@nhatre.local",
  "password": "Admin@123456"
}
```

→ bấm **Execute**. Kéo xuống phần *Response body*, copy giá trị `token` (chuỗi dài bắt đầu
bằng `eyJ...`), **không lấy dấu nháy kép**.

**Bước 2 — Đăng nhập vào Swagger**
Bấm nút **Authorize** (góc phải, có hình ổ khóa) → dán token vào ô *Value* → bấm
**Authorize** → **Close**.

> Dán **token trần**, đừng gõ chữ `Bearer` phía trước — Swagger tự thêm.
> Bấm đúng thì hộp thoại hiện chữ **"Authorized"**.

**Bước 3 — Gọi endpoint cần đăng nhập**
Bấm `GET /api/auth/me` → **Try it out** → **Execute**.
Mong đợi **Code 200** và body có `userId`, `"fullName": "Quản trị hệ thống"` và `"role": "Admin"`.

Nhìn phần *Curl* mà Swagger hiện ra, phải thấy dòng
`-H 'Authorization: Bearer eyJ...'` — đó là bằng chứng token đã được đính tự động.

**Gợi ý test lỗi ngay trên Swagger:** sửa `password` thành chuỗi sai → Execute → phải thấy
**Code 401** kèm `"message": "Email hoặc mật khẩu không đúng."`. Đổi `"email"` thành số `123`
→ phải thấy **400** và thông báo **không** chứa tên class `LoginRequest`.

### Cách 2 — Postman (công cụ chính thức của nhóm, D30)

Repo tài liệu không chứa file collection; collection dùng chung của nhóm nằm ngoài repo (thẻ
`[Test] Dựng Postman Collection dùng chung`). Muốn tự dựng bộ test cho các ca ở mục 3, tạo một
collection mới, mỗi nhóm A/B/C/D/E một thư mục:

1. Thêm biến collection `baseUrl` = `http://localhost:5015` và `token` để trống. Sau này deploy
   thì chỉ cần đổi `baseUrl` một chỗ trong tab *Variables*.
2. Request **A1 — đăng nhập đúng** lưu token vào biến, đặt ở tab *Scripts → Post-response*
   (bản Postman cũ là tab *Tests*):

   ```js
   pm.collectionVariables.set("token", pm.response.json().data.token);
   ```

   Các request cần đăng nhập đặt *Authorization → Bearer Token* là `{{token}}`, nên không phải
   copy dán token thủ công.
3. Mỗi request thêm `pm.test(...)` kiểm mã trạng thái và `message` ở cùng tab đó. Tab
   **Test Results** sẽ hiện rõ mục nào Pass, mục nào Fail — không phải tự đọc JSON đối chiếu
   bằng mắt.
4. Chạy A1 **trước tiên**, rồi lần lượt A → B → C → D. Nhóm **E (rate limit) chạy cuối cùng**,
   bằng **Collection Runner**, vì nó dùng hết 5 lượt.

**Chạy cả bộ một lượt:** bấm dấu **···** cạnh tên collection → **Run collection** → **Run**.
Postman chạy tuần tự và tổng kết bao nhiêu Pass / Fail.

### Cách 3 — File `.http` ngay trong IDE

Nếu dùng Visual Studio hoặc VS Code (có extension REST Client), mở file
`backend/NhaTre.API/NhaTre.API.http` — có sẵn 2 request thật, bấm **Send Request** ngay trên
dòng đó. Request `/me` tự lấy token từ kết quả của request login phía trên, không phải copy dán.

Cách này tiện nhất khi đang code: không phải rời IDE.

### So sánh 3 cách

| | Swagger UI | Postman | File `.http` |
| :---- | :---- | :---- | :---- |
| Cần cài thêm | Không | Có (Postman) | Không (nếu đã có IDE) |
| Kiểm tra tự động Pass/Fail | ❌ tự đọc bằng mắt | ✅ qua script `pm.test` | ❌ tự đọc |
| Lưu lại thành bộ test dùng chung | ❌ | ✅ | ⚠️ được, nhưng thô sơ |
| Test được CORS / preflight | ❌ | ✅ | ❌ |
| Phù hợp nhất cho | thử nhanh 1 endpoint | **kiểm thử chính thức** | lúc đang code |

**Khuyến nghị:** Tiên dùng **Postman** (đúng D30, và có kiểm tra tự động). Đức và Giang
dùng **Swagger UI** hoặc **file `.http`** để thử nhanh trong lúc code.

---

## 3. Test Backend bằng dòng lệnh

Mỗi lệnh chạy độc lập, copy dán được ngay. Cột "mong đợi" là kết quả thật đã chạy.

### Nhóm A — Đăng nhập (dùng 4 lượt rate limit)

**A1. Đăng nhập đúng → 200 + token**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"admin@nhatre.local\",\"password\":\"Admin@123456\"}"
```

Mong đợi `200`, `"success":true`, có `token`, `expiresAtUtc`, `fullName":"Quản trị hệ thống"`,
`"role":"Admin"`.

**A2. Sai mật khẩu → 401**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"admin@nhatre.local\",\"password\":\"SaiRoi@1\"}"
```

Mong đợi `401` + `"message":"Email hoặc mật khẩu không đúng."`
**Chú ý:** phải là `message`, **không** được có `errors` — đây là lỗi đơn, không phải lỗi validate.

**A3. Validate sai → 400 + danh sách lỗi**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"khong-phai-email\",\"password\":\"\"}"
```

Mong đợi `400` + `errors` là **mảng 2 phần tử**: `"Email không đúng định dạng."` và
`"Mật khẩu không được để trống."`

**A4. JSON sai kiểu dữ liệu → 400**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":123,\"password\":true}"
```

Mong đợi `400` + `errors` dạng `"Trường 'email' bị thiếu hoặc sai kiểu dữ liệu."`
**Điểm cần soi:** thông báo **không được** chứa tên class (`LoginRequest`), namespace, hay vị
trí byte. Lộ ra là vi phạm NFR-SEC-03.

### Nhóm B — Token (không tốn lượt rate limit)

Lấy token một lần rồi dùng lại:

```bash
curl -s -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"admin@nhatre.local\",\"password\":\"Admin@123456\"}"
```

Chép giá trị `token` ra, thay vào `<TOKEN>` bên dưới.

**B1. Có token hợp lệ → 200**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" http://localhost:5015/api/auth/me -H "Authorization: Bearer <TOKEN>"
```

Mong đợi `200` + `"data":{"userId":"...","fullName":"Quản trị hệ thống","role":"Admin"}`.

**B2. Không gửi token → 401**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" http://localhost:5015/api/auth/me
```

Mong đợi `401` + `"Chưa đăng nhập hoặc token không hợp lệ."`
**Điểm cần soi:** phải có **body JSON đúng khuôn** `ApiResponse`, không được rỗng.

**B3. Token rác → 401**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" http://localhost:5015/api/auth/me -H "Authorization: Bearer abc.def.ghi"
```

Mong đợi `401` + cùng thông báo như B2.

**B4. Đăng xuất → 200** (làm sau B1–B3: token bị thu hồi luôn)

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X POST http://localhost:5015/api/auth/logout -H "Authorization: Bearer <TOKEN>"
```

Mong đợi `200` + `"message":"Đăng xuất thành công."`, `data` là `null`. Backend tăng
`users.token_version` và ghi một dòng `logout` vào `security_events` (D48, D50).

**B5. Dùng lại token đã đăng xuất → 401**

Chạy lại đúng lệnh B1 với token vừa đăng xuất ở B4.

Mong đợi `401` + `"Phiên đăng nhập đã kết thúc, vui lòng đăng nhập lại."` (AC-AUTH-08). Đăng
nhập lại sẽ được token mới dùng bình thường. Đăng xuất làm **mọi** token của tài khoản đó hết
hiệu lực, kể cả token người khác trong nhóm đang dùng cho cùng tài khoản test.

### Nhóm C — Các mã lỗi còn lại

**C1. Sai đường dẫn → 404**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" http://localhost:5015/api/khong-ton-tai
```

Mong đợi `404` + `"Không tìm thấy đường dẫn yêu cầu."`

**C2. Sai HTTP method → 405**

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X DELETE http://localhost:5015/api/auth/login
```

Mong đợi `405` + `"Phương thức HTTP không được hỗ trợ cho đường dẫn này."`

**C3. Sai Content-Type → 415** (tốn 1 lượt rate limit)

```bash
curl -s -w "\n[HTTP %{http_code}]\n" -X POST http://localhost:5015/api/auth/login -H "Content-Type: text/plain" -d "abc"
```

Mong đợi `415` + `"Định dạng dữ liệu không được hỗ trợ (cần Content-Type: application/json)."`

> Ba bài C1–C3 là điểm mấu chốt của D38: **framework tự sinh các lỗi này**, nhưng chúng vẫn
> phải theo đúng khuôn `ApiResponse`. Nếu bất kỳ bài nào trả body rỗng hoặc `ProblemDetails`
> thì cấu hình ở `Program.cs` đã hỏng.

### Nhóm D — CORS

**D1. Origin hợp lệ → 204 kèm header CORS**

```bash
curl -s -o /dev/null -D - -X OPTIONS http://localhost:5015/api/auth/login -H "Origin: http://localhost:3000" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: content-type,authorization"
```

Mong đợi `204` và có đủ 3 header: `Access-Control-Allow-Origin: http://localhost:3000`,
`Access-Control-Allow-Methods: POST`, `Access-Control-Allow-Headers: content-type,authorization`.

**D2. Origin lạ → KHÔNG có header CORS**

```bash
curl -s -o /dev/null -D - -X OPTIONS http://localhost:5015/api/auth/login -H "Origin: http://ke-la.com" -H "Access-Control-Request-Method: POST"
```

Mong đợi `204` nhưng **không có dòng `Access-Control-Allow-Origin` nào**. Đây mới là bài test
đúng — nếu có header đó nghĩa là CORS đang mở cho mọi origin, sai D20.

### Nhóm E — Rate limit (làm CUỐI CÙNG)

```bash
for i in 1 2 3 4 5 6 7; do printf "lần %s: " $i; curl -s -o /dev/null -w "HTTP %{http_code}\n" -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"admin@nhatre.local\",\"password\":\"Sai@123\"}"; done
```

Mong đợi: **5 lần đầu `401`, từ lần 6 trở đi `429`** kèm
`"Bạn đã thử đăng nhập quá nhiều lần. Vui lòng đợi 1 phút rồi thử lại."`

Nếu `429` xuất hiện sớm hơn lần 6, là do các bài trước đã dùng mất lượt — chờ 1 phút rồi chạy
lại riêng bài này.

---

## 4. Test Frontend trên trình duyệt

Mở `http://localhost:3000`. Cần **cả backend lẫn frontend** đang chạy.

**F1. Trang chủ tự chuyển hướng**
Vào `http://localhost:3000` → phải tự sang `/login`, tiêu đề tab là
**"Hệ thống quản lý nhà trẻ"** (không còn "Create Next App").

**F2. Sai mật khẩu — bài quan trọng nhất**
Nhập `admin@nhatre.local` + mật khẩu sai → bấm Đăng nhập.

Mong đợi: hiện khung đỏ **"Email hoặc mật khẩu không đúng."**, **email và mật khẩu vừa gõ vẫn
còn nguyên trong ô**, trang **không** tải lại.

> Đây từng là bug thật: interceptor 401 bắn ngược về `/login` làm reload trang, form trắng
> trơn, người dùng không thấy lỗi gì. Nếu bạn thấy form bị xóa sạch thì lỗi đã tái phát.

**F3. Đăng nhập đúng**
Nhập đúng `Admin@123456` → hiện hộp thoại `alert("Đăng nhập thành công!")`.

> `alert` là bản khung tạm. Thẻ "chuyển trang login sang React Hook Form" của Tiền sẽ thay
> bằng điều hướng theo vai trò.

**F4. Phiên sống sót qua F5**
Sau khi đăng nhập thành công, nhấn **F5**. Mở DevTools → Console, chạy:

```js
JSON.stringify({ token: !!localStorage.getItem('nhatre_token'), expiry: localStorage.getItem('nhatre_token_expiry') })
```

Mong đợi `token: true` và `expiry` là một mốc thời gian **khoảng 10 giờ sau** lúc đăng nhập.
Cả hai còn nguyên nghĩa là phiên đã khôi phục đúng và timer tự đăng xuất đã được đặt lại.

**F5. Token hỏng thì tự dọn**
Trong Console chạy:

```js
localStorage.setItem('nhatre_token', 'rac.rac.rac'); location.reload();
```

Sau khi tải lại, chạy `localStorage.getItem('nhatre_token')` → mong đợi **`null`**. Hệ thống
gọi `/api/auth/me`, nhận 401, và tự xóa token hỏng.

**F6. CORS thật trong trình duyệt**
Mở tab Network của DevTools rồi đăng nhập. Phải thấy 2 request tới `localhost:5015`: một
`OPTIONS` trả `204` và một `POST` trả `200`. **Không được** có lỗi CORS đỏ trong Console.

---

## 5. Kiểm tra Database

```bash
cd backend && dotnet ef migrations list --project NhaTre.Infrastructure --startup-project NhaTre.API
```

Mong đợi đúng **9 migration**, không cái nào ghi `(Pending)`:

```
20260912071710_InitialCreate
20260912075758_ChangeRecordedByForeignKeysToRestrict
20260912091423_SeedRoles
20260915110427_AddHealthMoodAndTemperature_RestrictPickupPerson
20260924153841_AddChildHealthNotes
20260927170412_AddTokenVersionSecurityEventsAndConstraints
20260930015848_UpdatePickupsAndRegisteredPickupPersons
20261001085141_AddInvoiceDescriptionAndStatusIndex
20261006121650_SeedClasses
```

Thấy `(Pending)` nghĩa là máy bạn có file migration mà database chưa được áp — **báo Lead**,
đừng tự chạy `database update` trên database dùng chung.

---

## 6. Bảng tổng hợp — dùng để đánh dấu khi test

| Mã | Nội dung | Mong đợi | Đạt? |
| :---- | :---- | :---- | :---- |
| A1 | Đăng nhập đúng | 200 + token | ☐ |
| A2 | Sai mật khẩu | 401, chỉ có `message` | ☐ |
| A3 | Validate sai | 400 + mảng `errors` 2 phần tử | ☐ |
| A4 | JSON sai kiểu | 400, **không lộ tên class** | ☐ |
| B1 | `/me` có token | 200 + userId, fullName, role | ☐ |
| B2 | `/me` không token | 401 **có body JSON** | ☐ |
| B3 | Token rác | 401 | ☐ |
| B4 | Đăng xuất | 200 | ☐ |
| B5 | Token đã đăng xuất | 401 "Phiên đăng nhập đã kết thúc" | ☐ |
| C1 | Sai route | 404 đúng khuôn ApiResponse | ☐ |
| C2 | Sai method | 405 đúng khuôn ApiResponse | ☐ |
| C3 | Sai Content-Type | 415 đúng khuôn ApiResponse | ☐ |
| D1 | CORS origin hợp lệ | 204 + 3 header | ☐ |
| D2 | CORS origin lạ | **không** có Allow-Origin | ☐ |
| E | Rate limit | 5 lần 401, lần 6 trở đi 429 | ☐ |
| F1 | `/` chuyển hướng | sang `/login` | ☐ |
| F2 | FE sai mật khẩu | báo lỗi, **giữ nguyên form** | ☐ |
| F3 | FE đăng nhập đúng | alert thành công | ☐ |
| F4 | Phiên qua F5 | token + expiry còn nguyên | ☐ |
| F5 | Token hỏng | tự xóa về `null` | ☐ |
| F6 | CORS trình duyệt | OPTIONS 204 + POST 200 | ☐ |
| DB | 9 migration | không cái nào Pending | ☐ |

---

### 6.1 FR-HEALTH-05 — kết quả review PR #58 ngày 27/10/2026

Hợp đồng cần kiểm: [GET sức khỏe của con](../api/parent-health.md). Lấy `childId` từ
`GET /api/children/mine`, gọi bằng token Phụ huynh; toàn bộ phản hồi theo `ApiResponse<T>`.

| Ca kiểm tra | Kết quả đã xác minh |
| :---- | :---- |
| Con mình chưa có bản ghi | HTTP 200; `healthNotes: null`, hai danh sách rỗng; gọi lại và thêm `?page=2&pageSize=1` vẫn trả cùng nội dung |
| Không token / token sai | HTTP 401 |
| Admin, Kế toán, Y tế gọi route phụ huynh | HTTP 403 |
| Trẻ không tồn tại / Guid rỗng / id sai dạng | HTTP 404; hai ca Guid hợp lệ có cùng nội dung lỗi |
| Phụ huynh tạo sức khỏe nhanh hoặc số đo; gọi route đọc của Giáo viên/Y tế | HTTP 403 |
| `POST`/`PUT`/`DELETE` vào route `/api/children/{childId}/health` | HTTP 405 |
| Ánh xạ bản ghi đầy đủ, nullable và UTC | Đạt ở service với repository giả; chưa có dữ liệu đầy đủ để xác minh qua HTTP |
| Liên kết phụ huynh và thứ tự lịch sử | Repository thật sinh SQL lọc `child_guardians` trong cả ba truy vấn, không lọc lớp; hai danh sách sắp thời điểm giảm dần rồi id tăng dần, không phân trang |
| Trẻ có thật nhưng guardian ID không liên kết | Repository/service thật từ chối; kết nối DB bắt buộc read-only. Chưa kiểm toàn luồng HTTP bằng hai phụ huynh vì DB chung chưa có trẻ ngoài liên kết của tài khoản test |
| Giáo viên gọi route phụ huynh | Chưa kiểm HTTP 403 vì đăng nhập giáo viên trả 401 (ghi chú §1.3) |

Tổng kết lần review: 50/50 kiểm tra smoke API và 33/33 kiểm tra service/repository đạt;
backend build 0 warning, frontend build thành công. Đây là số phép kiểm, không phải số AC
đã nghiệm thu toàn bộ. Không tạo dữ liệu nghiệp vụ; đăng nhập ghi 4 sự kiện thành công và
1 sự kiện thất bại theo cơ chế thông thường.

Để nghiệm thu đầy đủ AC-HEALTH-10/11, cần bộ dữ liệu riêng gồm phụ huynh P liên kết trẻ A,
trẻ B có thật không liên kết P, và bản ghi sức khỏe/số đo cho A; thêm ca chỉ một loại danh
sách có dữ liệu. Thống nhất với Lead trước khi tạo dữ liệu trên DB chung. Ca phụ huynh sửa
lưu ý sức khỏe của AC-HEALTH-12 đã kiểm ở §6.2; số đo đã tạo không có route sửa.

### 6.2 FR-HEALTH-06 — kết quả review PR #59 ngày 30/10/2026

Gọi `PUT /api/children/{childId}/health-notes` bằng token Y tế, body `{ "healthNotes": ... }`;
lấy `childId` từ `GET /api/school-children`. Trẻ test duy nhất trên DB chung là
`PR27 Test Bé A`, lưu ý ban đầu `null`. Ca ghi phải trả lưu ý về `null` khi xong và so lại
danh sách `school-children` với ảnh chụp trước khi chạy.

| Ca kiểm tra | Kết quả đã xác minh |
| :---- | :---- |
| Ghi lưu ý kèm họ tên, ngày sinh, lớp trong body | HTTP 200, `data` gồm `id`, `fullName`, `dateOfBirth`, `healthNotes`; chỉ lưu ý đổi; bỏ khoảng trắng hai đầu, giữ xuống dòng ở giữa |
| Lưu ý mới hiện ở các màn hình đọc | Y tế chọn trẻ, lịch sử gộp của Y tế (FR-HEALTH-04) và phụ huynh (FR-HEALTH-05) thấy ngay ở request kế tiếp; hồ sơ trẻ phía Kế toán vẫn không có `healthNotes` |
| Đúng 1000 ký tự tiếng Việt có dấu | HTTP 200 |
| 1001 ký tự, kể cả khi thêm khoảng trắng hai đầu | HTTP 400 "Lưu ý sức khỏe không được dài quá 1000 ký tự."; lưu ý cũ giữ nguyên |
| Xóa trắng bằng `""`, chỉ khoảng trắng hoặc `null` | HTTP 200, `healthNotes: null` ở Y tế và phụ huynh |
| Thiếu trường (`{}`), sai tên trường, sai kiểu, JSON hỏng, body rỗng | HTTP 400 |
| Không token / token sai | HTTP 401 |
| Admin, Kế toán, phụ huynh của trẻ | HTTP 403; lưu ý không đổi |
| Trẻ không tồn tại / id sai dạng | HTTP 404 |
| `Content-Type: text/plain` | HTTP 415 |
| `GET`/`DELETE` vào route ghi; `PUT` vào route đọc `/api/children/{childId}/health` | HTTP 405 |
| Giáo viên chủ nhiệm ghi lưu ý (AC-HEALTH-15); giáo viên thấy lưu ý mới (FR-HEALTH-07) | Chưa kiểm qua HTTP vì đăng nhập giáo viên trả 401 (ghi chú §1.3) |

Khi gõ lệnh `curl` trong Git Bash, chữ tiếng Việt trong tham số `-d` có thể bị đổi mã và
trả 400 dù request đúng. Đặt body có dấu vào file UTF-8 rồi gửi bằng `--data-binary @file.json`.

---

## 7. Gợi ý cho Tiên (người phụ trách kiểm thử)

- Bộ A/B/C/D ở trên chính là **xương sống cho Postman Collection dùng chung** — mỗi nhóm một
  folder, dùng biến `{{token}}` lấy từ A1 để các bài nhóm B khỏi phải chép tay.
- **A4, B2, C1, C2, C3 kiểm chứng trực tiếp AC-NFR-02** (không lộ chi tiết lỗi nội bộ) và D38.
  Đây là 5 bài test giá trị nhất hiện nay, làm được ngay mà không chờ ai.
- **D2** là bài dễ bị làm sai nhất: nhiều người chỉ test origin hợp lệ rồi kết luận "CORS
  chạy". Phải test cả origin lạ mới biết nó có thực sự chặn hay không.
- Khi module mới xong, thêm đúng 3 bài cho mỗi endpoint theo Definition of Done ở
  `onboarding-guide.md` §7.1: 1 case thành công, 1 case validate lỗi, 1 case sai vai trò.

---

## Phụ lục A — Nếu bắt buộc dùng PowerShell

Cách khuyến nghị vẫn là Git Bash (§1.1). Nhưng nếu phải dùng PowerShell thì đây là hai cách
chạy được, **đã test thật trên Windows PowerShell 5.1**:

### A.1 Dùng `curl.exe` kèm `--%`

Ba điểm bắt buộc, thiếu một là hỏng:

1. Gõ **`curl.exe`**, không gõ `curl` (gõ `curl` là trúng alias `Invoke-WebRequest`).
2. Thêm **`--%`** ngay sau `curl.exe`. Đây là "stop-parsing token" — bảo PowerShell đừng đụng
   vào phần còn lại của dòng lệnh.
3. Trong JSON, escape dấu nháy kép bằng **`\"`**.

```powershell
curl.exe --% -s -X POST http://localhost:5015/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"admin@nhatre.local\",\"password\":\"Admin@123456\"}"
```

> Nếu thiếu `--%`, PowerShell 5.1 sẽ **phá cấu trúc JSON** khi truyền sang chương trình ngoài.
> Kết quả là backend trả `400 "Dữ liệu gửi lên không đọc được (JSON không hợp lệ)"` — trông
> như bug của backend nhưng thật ra là lỗi gõ lệnh. Bọc JSON bằng nháy đơn cũng **không** cứu
> được, đã thử.
>
> Hạn chế: sau `--%` thì không dùng được `-w "[HTTP %{http_code}]"` để in mã trạng thái.
> Muốn xem mã trạng thái thì dùng cách A.2.

### A.2 Dùng `Invoke-RestMethod` thuần PowerShell

Cú pháp gốc của PowerShell, không cần `--%`, không cần escape:

```powershell
Invoke-RestMethod -Uri "http://localhost:5015/api/auth/login" -Method Post -ContentType "application/json" -Body '{"email":"admin@nhatre.local","password":"Admin@123456"}'
```

**Bẫy:** với response lỗi (4xx/5xx), `Invoke-RestMethod` **ném exception** thay vì in body ra.
Muốn xem cả mã lỗi lẫn nội dung thì phải bọc `try/catch`:

```powershell
try { Invoke-RestMethod -Uri "http://localhost:5015/api/auth/login" -Method Post -ContentType "application/json" -Body '{"email":"admin@nhatre.local","password":"SaiRoi@1"}' } catch { "HTTP $([int]$_.Exception.Response.StatusCode)"; $_.ErrorDetails.Message }
```

Vì phần lớn bài test trong tài liệu này **cố tình gây lỗi** để kiểm tra khuôn `ApiResponse`,
dùng PowerShell nghĩa là bài nào cũng phải bọc `try/catch` như trên. Đó là lý do Git Bash
tiện hơn hẳn.

### A.3 Bảng đối chiếu nhanh

| Việc cần làm | Git Bash | PowerShell |
| :---- | :---- | :---- |
| Gọi API | `curl ...` | `curl.exe --% ...` |
| Gửi JSON | `-d '{"a":"b"}'` | `-d "{\"a\":\"b\"}"` (sau `--%`) |
| Xem mã trạng thái | `-w "[HTTP %{http_code}]"` | phải dùng `Invoke-RestMethod` + `try/catch` |
| Xem body khi lỗi 4xx | tự in ra | `$_.ErrorDetails.Message` trong `catch` |

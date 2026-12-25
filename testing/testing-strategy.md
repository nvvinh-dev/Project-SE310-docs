# Chiến lược kiểm thử — Hệ thống Quản lý Nhà trẻ

### Kiểm thử tài khoản tự quản (FR-AUTH-04)

- Dùng dữ liệu thử riêng được phép ghi và hai hộp thư do người kiểm thử kiểm soát. Không ghi mã hoặc mật khẩu vào bằng chứng. Kiểm tra qua API và SCR-ADM-02, SCR-AUTH-01, SCR-AUTH-02.
- Chạy AC-AUTH-09..13. Đối chiếu đăng nhập trên hai trình duyệt, thử lại JWT cũ sau từng lần đổi. Kiểm tra hồi quy nhân sự, tài khoản đã từng là Phụ huynh, liên kết trẻ và trạng thái khóa.
- Mô phỏng SMTP lỗi, gửi lại và xác nhận chỉ mã mới dùng được. Kiểm tra mã có số 0 đầu, mốc 10 phút, lần thử thứ 5, giới hạn IP và email theo D54. So phản hồi khôi phục của email lạ và email thật.
- Kiểm tra DTO, log, lịch sử trình duyệt, cache và sự kiện D50 không chứa bí mật. Kiểm tra đồng thời hai yêu cầu xác nhận, hai tài khoản cùng đổi tới một email. Mỗi trường hợp chỉ một giao dịch được phép thành công.

## 0. Về tài liệu này

Cách nhóm kiểm thử backend và frontend: kiểm loại gì, bằng công cụ gì, ca kiểm bám vào mã nào, dữ
liệu test lấy ở đâu, và phải kiểm những gì trước khi mở PR hay duyệt PR. Phần frontend (§3) viết
đầy đủ; phần backend (§2) tóm tắt cách đang làm với Postman. Nội dung theo hiện trạng ngày
17/10/2026.

Quyết định gốc: Postman là công cụ kiểm thử API chính thức, Swagger để thử nhanh (D30); kiểm thử dựa
trên kịch bản sử dụng thực tế của từng vai trò (D31).

### 0.1 Các loại kiểm thử

| Loại | Hiện có | Phạm vi |
| :---- | :---- | :---- |
| Unit test | Chưa có | Chưa có project test (`tests/` rỗng), frontend chưa có thư viện test |
| Kiểm thử API | Postman Collection, chạy bằng Collection Runner hoặc `newman` | Từng endpoint: ca thành công, dữ liệu sai, sai vai trò, ngoài phạm vi |
| Kiểm thử giao diện | Kiểm tay trên trình duyệt theo checklist §3.3 | Từng màn hình SCR: bố cục, hành vi, ba trạng thái, lỗi, điện thoại, truy cập |
| Nghiệm thu | Tiêu chí `AC-*` trong `requirements/acceptance-criteria.md` | Mỗi AC là một kịch bản Cho trước / Khi / Thì để kiểm bằng Postman hoặc kiểm tay |

Thêm công cụ test tự động (ví dụ Vitest, Playwright, xUnit) là thêm package, phải được Lead đồng ý
trước (D35). Đến khi đó, mọi kiểm thử là Postman và kiểm tay.

### 0.2 Gắn ca kiểm với mã

- Mỗi thẻ có danh sách AC (dòng "Yêu cầu" của màn hình trong `frontend/ui-screens.md`, hoặc mô tả
  thẻ backend). Trước khi merge, **mỗi AC của thẻ có ít nhất một ca kiểm**, bằng Postman hoặc kiểm
  tay.
- Mục "Đã test thế nào" trong mô tả PR (`onboarding/team-workflow.md` §6.2) liệt kê theo mã AC: mỗi
  dòng là mã AC, đã làm gì, ra kết quả gì. AC nào không kiểm được thì ghi rõ lý do.
- Postman: tên nhóm có mã FR, tên request có mã ca và status mong đợi (§2).

### 0.3 Dữ liệu test trên database dùng chung

Cả nhóm dùng chung một database (`CLAUDE.md`), nên:

- Dùng Admin seed và 4 tài khoản demo trong biến của Postman Collection (`adminEmail`,
  `teacherEmail`, `accountantEmail`, `medicalEmail`, `parentEmail` và mật khẩu đi kèm; danh sách ở
  `onboarding/onboarding-guide.md` §3.5). Không vô hiệu hóa, đổi vai trò hay đặt lại mật khẩu các
  tài khoản này. Các tài khoản này cũng dùng cho buổi demo: không ghi dữ liệu trong ngày demo.
- Ưu tiên ca không ghi dữ liệu: xem danh sách, 400, 401, 403, 404.
- Ca ghi dữ liệu chỉ làm trên bản ghi có tên bắt đầu bằng `[TEST]`, ví dụ trẻ `[TEST] Bé Postman`.
  Cần tạo tài khoản để thử vô hiệu hóa hay đổi vai trò thì tạo tài khoản riêng, họ tên bắt đầu bằng
  `[TEST]`. Bốn màn SCR-ADM-02, SCR-ADM-03, SCR-ACC-04, SCR-ACC-05 ẩn tài khoản, giáo viên và trẻ
  có tên bắt đầu bằng `[TEST]`; thao tác trên các bản ghi đó ở bốn màn này thì làm bằng Postman hoặc
  Swagger.
- Thao tác không hoàn tác được (điểm danh, giao trẻ, ghi nhận thanh toán, phát thông báo nghỉ học)
  chỉ làm trên dữ liệu `[TEST]`, và hỏi Lead trước nếu thao tác gửi thông báo tới phụ huynh thật.
- `POST /api/auth/login` giới hạn 5 lần một phút theo IP; gặp 429 thì chờ hết phút.

---

## 1. Lệnh

```bash
# Backend phải đang chạy ở http://localhost:5015
npx newman run docs/testing/NhaTre.postman_collection.json

# Frontend
cd frontend
npm run build    # Definition of Done: build sạch
npm run lint     # file mình sửa không thêm cảnh báo
npm run dev      # rồi kiểm tay theo §3.3
```

---

## 2. Backend: Postman

- Collection dùng chung: `testing/NhaTre.postman_collection.json`. Chạy cả bộ đúng thứ tự (nhóm 0
  đăng nhập 5 vai trò và lưu token trước), khoảng 1–2 phút vì phải chờ rate limit đăng nhập.
- Nhóm theo chủ đề, tên nhóm có mã FR (ví dụ `S — Hồ sơ trẻ (FR-STU-01, không ghi DB)`). Request
  đặt tên `<mã ca> - <mô tả> (<status mong đợi>)`, ví dụ `A3 - Validate sai (400 + mảng errors)`.
- Nhóm không ghi dữ liệu tách khỏi nhóm W (ghi dữ liệu thật vào DB dùng chung, dùng lại bản ghi đã
  có) và nhóm F (đăng xuất tài khoản Phụ huynh test). Nhóm E (rate limit) chạy cuối cùng.
- Thêm endpoint mới thì thêm request vào collection. Definition of Done của thẻ backend: ít nhất một
  ca thành công, một ca dữ liệu sai, một ca sai vai trò (`onboarding/onboarding-guide.md` §7.1); đụng
  một trẻ hay một lớp cụ thể thì thêm ca ngoài phạm vi trả 404.
- Hiện collection có đủ ca cho Auth, hồ sơ trẻ, biểu phí, hóa đơn, thống kê của dashboard Admin. 67
  endpoint còn lại nằm ở nhóm R: mỗi endpoint một ca không token (401) và một ca sai vai trò (403),
  endpoint GET thêm một ca đúng vai trò (200, 404 ngoài phạm vi hoặc 400 thiếu tham số); không ca
  nào ghi DB. Endpoint không nhận tham số (như dashboard) không có ca dữ liệu sai,
  thay bằng ca sai method (405).
- Nhóm G chạy kịch bản Giáo viên (D31) trên trẻ `[TEST]` của lớp chủ nhiệm Giáo viên test: điểm
  danh, sức khỏe nhanh, sự cố, đón về. Điểm danh và đón về một lần một ngày nên chạy lại trong ngày
  nhận 409 thay cho 201; ca tạo thêm bản ghi mỗi lần chạy (sức khỏe nhanh, sự cố) chỉ chạy khi đặt
  biến `gvWritesEnabled = true`. Ca người đón cần backend có `Supabase:Url` và `Supabase:ServiceKey`.

---

## 3. Frontend

### 3.1 Công cụ

Không cần cài thêm gì: trình duyệt Chrome hoặc Edge và DevTools có sẵn.

| Cần kiểm | Dùng |
| :---- | :---- |
| Cỡ màn hình | Device toolbar (Ctrl+Shift+M): 375×812, 768, 1280, 1366 trở lên |
| Đang tải | Network → Throttling → Slow 3G |
| Lỗi mạng | Network → Offline, hoặc tắt backend |
| Cuộn ngang | Console: `document.documentElement.scrollWidth > document.documentElement.clientWidth` phải ra `false` |
| Truy cập | Lighthouse → Accessibility; bấm Tab đi qua mọi nút và ô |
| Request đã gửi | Network: xem đúng endpoint, đúng tham số, body |

### 3.2 Dữ liệu giả khi API chưa có

Màn hình đang chờ API (`ui-screens.md` ghi "Chờ") thì dựng giao diện với dữ liệu giả trước
(`onboarding/team-workflow.md` §10):

- Kiểu dữ liệu viết trước trong `src/types/`, theo DTO dự kiến ghi trong `ui-screens.md` và thẻ
  backend; có API rồi thì đối chiếu lại với DTO thật.
- Dữ liệu giả đặt trong `_lib/<tài-nguyên>-mock.ts` của màn hình. Hook trong `_lib/*-api.ts` giữ
  đúng tên và kiểu trả về như khi có API, chỉ có `queryFn` trả dữ liệu giả, kèm chú thích
  `// DỮ LIỆU GIẢ: thay bằng apiClient khi có <endpoint>`. Nối API sau chỉ phải sửa `queryFn`.
- Để thử trạng thái rỗng và lỗi, cho `queryFn` giả trả `[]` hoặc `throw` tạm thời.
- Không mở PR để merge khi còn dữ liệu giả: Definition of Done đòi gọi API qua `apiClient`. Muốn xin
  góp ý giao diện sớm thì mở PR ở chế độ Draft, ghi rõ phần nào còn dữ liệu giả.
- Cần thử lỗi 404, 409, 500 khó tạo trên database dùng chung thì có thể dựng một API giả tạm bằng
  module `http` có sẵn của Node (không thêm package), chạy ở cổng khác và trỏ
  `NEXT_PUBLIC_API_BASE_URL` trong `.env.local` tới đó. Không commit script và `.env.local` này.

### 3.3 Checklist kiểm một màn hình

Người làm chạy hết checklist trước khi mở PR; người review chạy lại trên bản đã merge thử
`develop`. Mục nào không kiểm được thì ghi lý do vào PR.

**A. Build**
- [ ] `npm run build` sạch; `npm run lint` không thêm cảnh báo ở file mình sửa.

**B. Đúng đặc tả**
- [ ] Đủ các vùng trong khối Bố cục và bảng Vùng của mục SCR.
- [ ] Từng dòng trong Hành vi: bấm thử, xem Network gửi đúng endpoint, tham số, body.
- [ ] Câu rỗng, câu lỗi, nhãn đúng như `ui-screens.md`; giá trị liệt kê dùng nhãn tiếng Việt (§4.4).
- [ ] Ngày giờ theo giờ Việt Nam, đúng định dạng §4.4.
- [ ] Màu, nút, nhãn trạng thái theo `frontend/design-system.md`; không có mã FR, BR hay id kỹ thuật
  trên giao diện.

**C. Ba trạng thái (AC-NFR-04)**
- [ ] Đang tải: Slow 3G, tải lại trang, thấy vòng quay hoặc hàng chờ.
- [ ] Lỗi lần đầu: Offline rồi tải lại trang, thấy thông báo lỗi kèm nút "Thử lại"; bật mạng, bấm
  "Thử lại" thì có dữ liệu.
- [ ] Lỗi khi tải lại: đang có dữ liệu, chuyển Offline, bấm "Làm mới" hoặc chuyển tab rồi quay lại;
  dữ liệu cũ vẫn còn, có cảnh báo phía trên.
- [ ] Rỗng: dùng tài khoản hoặc bộ lọc không có bản ghi, thấy đúng câu rỗng.

**D. Lỗi từ backend**
- [ ] Ít nhất một lỗi 4xx thật hiện đúng `message` của backend (ví dụ 409: làm cùng thao tác ở hai
  tab).
- [ ] Thao tác ghi thành công: dải thông báo thành công, dữ liệu trên màn hình đổi theo.
- [ ] 401: đăng xuất ở tab khác rồi thao tác ở tab này, phải về `/login`.

**E. Điện thoại (AC-NFR-03)**
- [ ] 375px: không cuộn ngang; bảng nhiều cột đã thành thẻ; nút thao tác chính cao ít nhất 44px.
- [ ] 1280px trở lên: bố cục desktop đúng như wireframe.

**F. Truy cập**
- [ ] Tab qua mọi nút và ô, thấy viền focus; hộp thoại đóng được bằng Esc.
- [ ] Mọi ô nhập có nhãn; Lighthouse Accessibility không báo thiếu nhãn.

**G. Phân quyền**
- [ ] Đăng nhập vai trò khác rồi mở thẳng URL của màn hình, phải bị đưa về trang của vai trò đó.

### 3.4 Review PR frontend

- Review trong `git worktree` riêng, merge thử `develop` vào nhánh PR, `npm run build`
  (`CLAUDE.md`, mục Trello và GitHub).
- Đọc mục SCR trong `ui-screens.md` trước khi chạy, rồi đi checklist §3.3. Ghi lỗi theo dạng
  "file:dòng — đặc tả nói gì — code làm gì".
- Chia góp ý thành "cần sửa trước khi merge" (lệch đặc tả, lỗi hành vi, thiếu trạng thái) và "nên
  sửa" (hình thức, gọn code).

---

## 4. Còn mở

- Có thêm test tự động không, và dùng công cụ gì (cần Lead đồng ý theo D35).
- Các module ở nhóm R của Postman Collection chưa có ca thành công khi ghi dữ liệu và ca dữ liệu sai
  (400, 409).

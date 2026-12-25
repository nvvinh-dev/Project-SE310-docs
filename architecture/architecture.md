# Kiến trúc Hệ thống — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Kiến trúc của hệ thống: phân lớp backend, ranh giới giữa các tầng, luồng một request đi qua
hệ thống, và các interface mà tầng Application định nghĩa.

Stack công nghệ đã chốt ở `DECISIONS.md` và không được quyết lại ở đây: ASP.NET Core Web API,
Entity Framework Core, PostgreSQL/Supabase, React/Next.js + TypeScript, Tailwind CSS, React
Hook Form, TanStack Query, Axios, Swagger/OpenAPI, Serilog, FluentValidation.

---

## 1. Tổng quan kiến trúc

Hệ thống là một **monolith phân lớp**, không phải hệ phân tán: một backend ASP.NET Core Web API, một frontend Next.js, một database PostgreSQL (host trên Supabase). Frontend không bao giờ chạm thẳng vào database (D17).

**Các thành phần chính:**

| Thành phần | Trách nhiệm |
|---|---|
| **Frontend (Next.js/React/TypeScript)** | Dựng giao diện cho 5 vai trò, nhận dữ liệu nhập, gọi REST API của backend, quản lý state phía client/server, không bao giờ truy cập database. |
| **Backend API (ASP.NET Core Web API)** | Xác thực/phân quyền request, validate dữ liệu vào, thực thi quy tắc nghiệp vụ, là thành phần **duy nhất** nói chuyện với database, trả về JSON. |
| **Database (PostgreSQL / Supabase)** | Lưu trữ 30 bảng định nghĩa trong `docs/database/database-design.md`; chỉ được truy cập qua EF Core từ backend. |
| **Tích hợp bên ngoài (lưu trữ)** | Cô lập sau một interface phía backend: lưu ảnh dùng Supabase Storage (`DECISIONS.md` D22), interface giữ nguyên để sau này thay nhà cung cấp mà không phải đụng vào logic nghiệp vụ. Hệ thống không tích hợp dịch vụ thanh toán bên ngoài nào (D21). |

Không microservice, không message broker, không CQRS/event sourcing, không EAV. Một solution backend duy nhất với các tầng nội bộ rõ ràng (§2) là đủ cho phạm vi trong `docs/business/use-cases.md` (45 use case) và giữ hệ thống dễ giải thích, dễ demo.

---

## 2. Kiến trúc Backend

### 2.1 Các tầng

Một solution ASP.NET Core Web API duy nhất, chia nội bộ thành bốn tầng khái niệm (dưới dạng thư mục, hoặc một vài project — cách nào cũng chấp nhận được; dự án này đã chọn tách thành 4 project):

```
Api            → Controller, DTO (request/response), middleware, cấu hình Swagger
Application    → Service (logic nghiệp vụ), validator, interface cho các mối quan tâm bên ngoài
Domain         → Lớp entity/model, enum, hằng số nghiệp vụ
Infrastructure → DbContext của EF Core, cấu hình EF, hiện thực lưu trữ file, thiết lập Serilog
```

### 2.2 Trách nhiệm và chiều phụ thuộc

- **Api (Controller/DTO):** Nhận HTTP request, ánh xạ sang DTO, gọi Service ở tầng Application, ánh xạ kết quả về DTO response, đặt HTTP status code. **Không chứa logic nghiệp vụ và không gọi EF Core/database trực tiếp.**
- **Application (Service):** Chứa các quy tắc nghiệp vụ từ `docs/business/business-rules.md` (ví dụ BR-ATTENDANCE-02 "phải có hồ sơ nhập học + được phân lớp trước khi điểm danh", BR-PICKUP-04 "người đón hoặc người xác nhận phải là người đã đăng ký của đúng trẻ đó"). Service phụ thuộc vào tầng Domain và vào các interface nhỏ, có mục đích cụ thể (ví dụ `IFileStorageService` — xem §10), chứ không phụ thuộc trực tiếp vào Infrastructure.
- **Domain:** Các lớp model thuần, phản chiếu entity trong `docs/database/database-design.md` (ví dụ `Child`, `Class`, `Attendance`, `Invoice`). Không phụ thuộc framework nào.
- **Infrastructure:** Hiện thực các interface mà tầng Application phụ thuộc: `DbContext` của EF Core (truy cập dữ liệu), và phần tích hợp lưu trữ file. Cũng là nơi đặt cấu hình Serilog.

**Chiều phụ thuộc:** `Api → Application → Domain`, và `Infrastructure → Application (interface) + Domain`. Không thứ gì trong Domain hay Application phụ thuộc vào Infrastructure hoặc Api. Đây là hình dạng "đảo ngược phụ thuộc ở các rìa" tiêu chuẩn — đủ đơn giản cho một đồ án sinh viên, nhưng vẫn giữ vùng thật sự dễ thay đổi — lưu trữ file — tháo lắp được mà không đụng vào logic nghiệp vụ.

**Không đưa vào tầng repository/unit-of-work tổng quát.** `DbContext` của EF Core đã đảm nhiệm vai trò đó; thêm một lớp trừu tượng repository chồng lên nó cho CRUD đơn thuần chính là kiểu abstraction thừa mà dự án này chủ động tránh. Tuy vậy, dự án vẫn dùng **repository theo từng tính năng** (ví dụ `IAuthRepository`) để giữ đúng nguyên tắc "chỉ Infrastructure gọi `DbContext`" — điểm khác biệt là mỗi interface chỉ khai báo đúng method cần dùng, không tổng quát hóa cho mọi entity.

### 2.3 Thứ gì nằm ở đâu

- **Validate:** Kiểm tra hình dạng/trường dữ liệu (bắt buộc, định dạng) diễn ra ở tầng Api thông qua validator FluentValidation gắn với DTO request, trước khi request tới được Service — nhất quán với NFR-SEC-02 ("backend luôn validate bất kể frontend"). Kiểm tra **quy tắc nghiệp vụ** liên quan nhiều entity (ví dụ "hóa đơn phải còn `unpaid` thì mới ghi nhận thanh toán được", BR-TUITION-05) diễn ra ở Service thuộc tầng Application, vì nó cần đọc dữ liệu liên quan chứ không chỉ nhìn hình dạng của một request.
- **Phân quyền:** Kiểm tra vai trò diễn ra ở tầng Api, trên Controller/endpoint (qua `[Authorize(Roles =...)]` của ASP.NET Core), ánh xạ tới 5 vai trò trong `docs/business/user-roles.md`.
- **Truy cập database:** Chỉ ở Infrastructure, chỉ qua `DbContext` của EF Core. Không tầng nào khác mở kết nối database.

### 2.4 Ghi chú đặt tên EF Core / PostgreSQL

`docs/database/database-design.md` dùng tên bảng/cột kiểu `snake_case` (đúng thói quen PostgreSQL). Lớp entity EF Core dùng thuộc tính `PascalCase` bình thường của C#; một quy ước đặt tên (dự án dùng package `EFCore.NamingConventions`) được cấu hình ở Infrastructure để hai bên khớp nhau mà không phải đổi tên bên nào. Đây là chi tiết ánh xạ kỹ thuật, không phải thay đổi schema.

---

## 3. Kiến trúc Frontend

Mục này tóm tắt; chi tiết về công nghệ, thư mục, routing, state, xác thực và cách chạy ở
`docs/frontend/frontend-architecture.md`.

### 3.1 Cấu trúc

```
src/app/              → route, nhóm theo vai trò: (auth) (admin) (teacher) (medical) (accountant) (parent);
                        mỗi màn hình có page.tsx, _components/ và _lib/ của riêng nó
src/components/       → component dùng chung cho nhiều vai trò (form, bảng, hộp thoại, khung trang)
src/lib/              → Axios instance và hàm dùng chung cho nhiều vai trò
src/context/          → AuthProvider (React Context) giữ phiên đăng nhập
src/types/            → kiểu TypeScript phản chiếu DTO của backend
```

Nhóm route theo vai trò giúp điều hướng khớp với ma trận Vai trò → Use Case trong `docs/business/user-roles.md`, và dễ chặn cả một nhóm route sau một lần kiểm tra vai trò.

### 3.2 Giao tiếp với API

- Mọi giao tiếp với server đi qua **một Axios instance** đã cấu hình sẵn (base URL, header JSON, và điểm đính token xác thực).
- **TanStack Query** bọc mọi lời gọi Axios: `useQuery` cho các thao tác đọc (lịch sử điểm danh, hóa đơn, thống kê dashboard…), `useMutation` cho các thao tác ghi (điểm danh, ghi nhận sự cố, đăng ký người đón, ghi nhận thanh toán…), kèm việc làm mới cache theo query key liên quan sau mỗi mutation, kể cả khi lỗi (`docs/frontend/frontend-conventions.md` §3).
- **React Hook Form** quản lý state của form và validate phía client chỉ để trải nghiệm mượt hơn (ví dụ nhắc trường bắt buộc trước khi submit); nó **không bao giờ thay thế** validate ở backend (NFR-SEC-02) — backend validate lại và là nơi có tiếng nói cuối cùng.

### 3.3 Trách nhiệm client/server

- Frontend dựng giao diện và điều phối lời gọi tới backend API; nó không giữ thông tin kết nối database và không dùng khả năng truy cập database phía client của Supabase, dù Supabase có SDK JS cho việc đó — dự án này chủ động không dùng, để giữ đúng quy tắc frontend chỉ đi qua API (D17).
- Next.js có thể render khung trang ban đầu ở phía server để tăng hiệu năng, nhưng mọi **dữ liệu** vẫn đi qua cùng một REST API — không có đường code phía server nào của Next.js nói chuyện thẳng với PostgreSQL.

### 3.4 Trạng thái đang tải / lỗi / rỗng

Mọi nơi dùng TanStack Query đều theo cùng một khuôn ba trạng thái (đang tải lần đầu, lỗi, dữ liệu rỗng) trước khi hiển thị nội dung thật, nhất quán với NFR-USE-02. Trạng thái lỗi hiển thị `message` tiếng Việt mà backend trả về, đọc qua `toApiError`; backend đã bảo đảm message này không chứa nội dung exception thô (§8), nên frontend không thay nó bằng câu viết cứng. Đã có dữ liệu mà lần tải lại bị lỗi thì giữ dữ liệu cũ và cảnh báo phía trên. Cách hiện từng mã lỗi: `docs/frontend/ui-screens.md` §4.2.

---

## 4. Luồng xử lý một request

```
Component React
  → Hook TanStack Query (useMutation/useQuery)
    → Lời gọi Axios
      → ASP.NET Core Web API
        → [Giới hạn tần suất theo policy của endpoint]
        → [Kiểm tra xác thực: chữ ký, iss/aud, hạn]
        → [Đọc lại is_active + role_id + token_version từ database]
        → Controller
        → [Kiểm tra phân quyền theo vai trò] → [Kiểm tra phạm vi dữ liệu]
        → Model binding + FluentValidation (DTO request)
        → Service tầng Application (quy tắc nghiệp vụ từ business-rules.md)
          → Repository → DbContext (EF Core)
            → PostgreSQL / Supabase
          ← kết quả truy vấn/lệnh
        ← Service trả kết quả hoặc ném lỗi nghiệp vụ/validate
      ← Controller ánh xạ kết quả sang DTO response + HTTP status
    ← Axios nhận JSON
  ← TanStack Query cập nhật cache
← React render lại với dữ liệu / lỗi / trạng thái tải mới
```

Đây là luồng chung cho mọi nhóm chức năng (điểm danh, đón trả trẻ, sức khỏe, sự cố, ảnh hoạt động, học phí, thực đơn, thông báo, dashboard) — chỉ khác nhau ở Controller/Service/bảng cụ thể (xem bảng truy vết §16).

---

## 5. Ranh giới Xác thực và Phân quyền

**Phương án xác thực đã được chốt tại `DECISIONS.md` D20:** backend tự phát hành và xác thực JWT (HS256, hạn 10 giờ), không dùng NextAuth, không dùng BFF proxy. Kiến trúc dưới đây cố định *chỗ* xác thực và phân quyền diễn ra, nên nếu sau này đổi cơ chế thì Controller, Service và tầng dữ liệu của frontend không phải sửa, ngoài điểm đính token trong Axios instance.

- **Xác thực** diễn ra ở rìa pipeline request của backend (middleware authentication của ASP.NET Core), trước khi request tới bất kỳ action nào của Controller. Nhiệm vụ của nó chỉ là xác định *ai* đang gọi và *vai trò nào* (`FR-AUTH-01`).
- **Phân quyền** diễn ra ngay sau đó, ở mức Controller/endpoint, kiểm tra theo 5 vai trò (`FR-AUTH-02`, `BR-AUTH-02`). Vì dựa trên vai trò chứ không gắn với một công nghệ xác thực cụ thể, phần này không phải đổi khi cơ chế xác thực thay đổi.
- Ngoài ra còn một middleware đọc lại `is_active`, `role_id` và `token_version` theo khóa chính ở **mỗi request** (D20, D48), để việc Admin khóa tài khoản, đổi vai trò, đặt lại mật khẩu nhân sự, chủ tài khoản đổi email hay mật khẩu, hoặc người dùng tự đăng xuất đều có hiệu lực ngay ở request kế tiếp thay vì phải chờ token hết hạn.
- Quyền chỉ gắn theo 5 vai trò cố định, không có quyền tùy biến theo từng người (D40). Nếu sau này phạm vi mở rộng, cơ chế policy-based authorization của ASP.NET Core diễn đạt được điều đó mà không phải dựng lại ranh giới này — nó là phần cộng thêm, không phải thiết kế lại.
- Trách nhiệm của frontend liên quan tới xác thực là đính token vào request Axios đi ra và chuyển hướng người dùng chưa đăng nhập/không đủ quyền; nó **không bao giờ tự quyết** người dùng được làm gì — điều đó luôn được backend kiểm tra lại.

**Chấm dứt phiên.** Hệ thống không lưu token trong database, nên việc thu hồi được làm qua một số phiên bản trên bản ghi người dùng: `users.token_version`. Token mang theo số phiên bản lúc được phát hành; middleware so số đó với giá trị hiện tại trong database ở mỗi request, trong cùng truy vấn đã đọc `is_active` và `role_id` — không thêm một lượt gọi database nào. Các thao tác làm tăng số phiên bản và do đó vô hiệu hóa **mọi** token đang phát hành của người đó: chính người dùng đăng xuất, chủ tài khoản đổi hoặc khôi phục mật khẩu, đổi email, Admin đặt lại mật khẩu nhân sự, Admin đổi vai trò, Admin vô hiệu hóa tài khoản (D48). Không vai trò nào có chức năng "ép đăng xuất người khác" riêng.

**Chống dò mật khẩu.** Giới hạn tần suất theo địa chỉ IP đặt ở rìa request: tối đa 5 lần thử đăng nhập mỗi phút trên mỗi IP (D54). Kích hoạt, khôi phục và webhook có giới hạn riêng (D54). Hệ thống cố ý không khóa tài khoản sau nhiều lần sai, vì khóa theo tài khoản cho phép người ngoài vô hiệu hóa tài khoản của nhân sự chỉ bằng cách biết email.

**Xác minh email (D20).** Application kiểm tra chế độ tự quản, trạng thái khóa, mục đích và hạn mã. Infrastructure gửi OTP qua Gmail SMTP với TLS. Thư chỉ nêu mục đích, mã và thời hạn, không có thông tin trẻ. Backend xử lý gửi khôi phục ngoài đường trả phản hồi để tránh lộ email tồn tại. Lỗi SMTP không kích hoạt tài khoản, không đổi mật khẩu. Chỉ ghi loại lỗi, không ghi thư hoặc thông tin xác thực.

---

## 6. Truy cập Database

- **Backend là thành phần duy nhất kết nối tới PostgreSQL/Supabase.** Frontend không bao giờ nhận connection string hay service/anon key của Supabase cho phép truy cập bảng trực tiếp.
- **`DbContext` của EF Core** (ở Infrastructure) là điểm truy cập database duy nhất của toàn bộ backend. Nó phơi bày `DbSet<T>` cho từng entity, khớp 30 bảng trong `docs/database/database-design.md`, và đóng gói mọi truy vấn/lệnh mà Service tầng Application dùng.
- **Database là lớp phòng thủ cuối, không phải lớp duy nhất.** Ràng buộc CHECK cho các trường có miền giá trị cố định, UNIQUE cho các quy tắc "một bản ghi mỗi trẻ mỗi ngày", và `ON DELETE RESTRICT` khai báo tường minh cho mọi khóa ngoại bắt buộc (D51, D37) tồn tại song song với FluentValidation chứ không thay thế nó — validator vẫn là nơi sinh thông báo lỗi tiếng Việt theo `ApiResponse<T>`.
- Thiết kế database hiện có được tôn trọng nguyên vẹn: tài liệu kiến trúc này không thêm bảng, cột hay ràng buộc nào. (Xem §15 cho một ghi chú thiết kế phát sinh trong giai đoạn này — không phải mâu thuẫn.)

---

## 7. Ranh giới API

- **Endpoint REST** là cách duy nhất frontend chạm tới chức năng backend — mỗi nhóm chức năng một Controller (Auth, Attendance, Pickup, Health, Incidents, Media, Tuition, Menu, Notifications, Users/Classes/Teachers, Dashboard, BankWebhooks và BankTransactions cho thanh toán chuyển khoản; MockBank chỉ ở Development), khớp với các module đã xác lập trong `docs/requirements/functional-requirements.md`.
- **AuthController** (`POST /api/auth/login`, `GET /api/auth/me`) đã được triển khai — xem `DECISIONS.md` D20 cho chiến lược xác thực đầy đủ.
- **DTO** (request và response) tách biệt với entity Domain và với schema database. Nhiệm vụ của chúng là chỉ phơi bày đúng những gì một vai trò/hành động cần (ví dụ màn hình hóa đơn của phụ huynh không bao giờ trả về dữ liệu của trẻ khác) và cách ly hợp đồng API khỏi các thay đổi schema nội bộ.
- **Danh mục endpoint đầy đủ, route chính xác và danh sách trường của DTO** nằm ở `docs/api/api-conventions.md`. Tài liệu này chỉ cố định ranh giới và trách nhiệm, không liệt kê danh mục.

---

## 8. Xử lý lỗi

- Một **middleware xử lý exception toàn cục** duy nhất ở tầng Api bắt các exception chưa xử lý, ghi log đầy đủ qua Serilog (§9), và trả về JSON lỗi an toàn, chung chung với HTTP `500` — không bao giờ trả stack trace hay nội dung exception nội bộ ra client (NFR-SEC-03).
- **Lỗi validate** (FluentValidation thất bại trên DTO request) trả về HTTP `400` kèm thông báo theo từng trường sinh ra từ validator.
- **Vi phạm quy tắc nghiệp vụ** (ví dụ điểm danh khi trẻ chưa có hồ sơ nhập học/chưa được phân lớp — BR-ATTENDANCE-02) được Service ném ra dưới một kiểu lỗi phân biệt được và tầng Api dịch sang status phù hợp cho client (`400` hoặc `409`, xem quy tắc phân biệt ở `docs/api/api-conventions.md` §4.1) kèm thông báo đọc được theo nghiệp vụ — không bao giờ là nội dung exception thô.
- **Lỗi ngoài dự đoán** luôn rơi xuống handler toàn cục ở trên; không Controller hay Service nào được trả exception thô ra client trong bất kỳ tình huống nào.
- **Khuôn response đã được chốt ở `DECISIONS.md` D38:** mọi response, kể cả 401/403/404/405/415/429/500, đều theo đúng một khuôn `ApiResponse<T>` — `{ success, data, message, errors }`.

---

## 9. Ghi log

- **Serilog** được cấu hình một lần, lúc khởi động host Api, và được dùng từ middleware Api cùng Service tầng Application — không rải rác tùy tiện khắp codebase.
- **Được ghi log:** tóm tắt request/response (route, status code, thời lượng), các lần xác thực/phân quyền thất bại, các lần từ chối theo quy tắc nghiệp vụ, và exception chưa xử lý (chi tiết đầy đủ, chỉ ở phía server).
- **Không bao giờ ghi log:** mật khẩu, token, secret, API key — và theo cùng nguyên tắc đó, **không ghi nguyên nội dung request/response của các endpoint sức khỏe, sự cố và dữ liệu cá nhân**; chỉ ghi rằng một hành động đã xảy ra (ai, khi nào, mã trẻ nào) chứ không ghi nội dung sức khỏe/sự cố, để tránh vô tình tích tụ dữ liệu cá nhân nhạy cảm trong kho log.
- Hệ thống ghi log ra file theo ngày qua Serilog. Công cụ lưu trữ và giám sát log tập trung được mô tả định tính, không đặt con số mục tiêu (D41).
- Riêng 9 sự kiện về tài khoản, liên kết phụ huynh–trẻ và tài chính được ghi vào bảng `security_events` trong database, tách khỏi log ứng dụng; bảng này chỉ ghi, không sửa, không xóa, không có endpoint đọc (D50).

---

## 10. Xử lý File/Ảnh

Ảnh sự cố (`FR-INCIDENT-02`), ảnh hoạt động (`FR-MEDIA-01`) và ảnh khuôn mặt người đón (`FR-PICKUP-03`) được lưu trên **Supabase Storage**, và **chỉ ảnh — video nằm ngoài phạm vi** (`DECISIONS.md` D22). Kiến trúc cô lập phần này sau một interface duy nhất ở tầng Application, `IFileStorageService` (upload → trả về một chuỗi tham chiếu; lấy/phục vụ file theo tham chiếu), hiện thực một lần ở Infrastructure. Service key của Supabase Storage là secret và nằm trong user-secrets, không bao giờ trong source control.

- Controller/Service chỉ làm việc với chuỗi tham chiếu độc lập nhà cung cấp đã được mô hình hóa sẵn trong database (`incident_photos.file_reference`, `activity_photos.file_reference`, `registered_pickup_persons.face_photo_reference` — `docs/database/database-design.md` §4). Chúng không bao giờ tự dựng URL riêng của nhà cung cấp hay gọi SDK trực tiếp.
- Đổi nhà cung cấp sau này (ví dụ Cloudinary, S3) chỉ là viết một hiện thực Infrastructure mới của `IFileStorageService` — không đụng Controller, Service, DTO hay schema database.
- Các mối quan tâm lúc upload (kiểm tra loại file/dung lượng) thuộc tầng Api, trước khi file tới interface lưu trữ (xem §13).
- Giới hạn upload đã chốt: tối đa 5 ảnh mỗi lần (ảnh khuôn mặt người đón: đúng 1 ảnh), mỗi ảnh tối đa 5 MB, chỉ JPEG/PNG, kiểm tra ở tầng Api **trước** khi file đi tới Storage (D39 mục 5, NFR-SEC-14).
- Ảnh khuôn mặt người đón bị xóa khỏi Storage khi phụ huynh thay ảnh, thay người hoặc xóa người dự phòng (D24), nên `IFileStorageService` cần thêm thao tác xóa file.
- Bucket Storage `photos` đặt **private** (D22): frontend không gọi SDK Storage, chỉ backend giữ service key. Mỗi lượt xem ảnh đi qua API, backend kiểm tra phạm vi rồi mới cấp URL ký hạn 60 phút; database chỉ lưu khóa đối tượng, không lưu URL (D53).

---

## 11. Thanh toán

Hệ thống không giữ tiền và không tích hợp cổng thanh toán thẻ hay ví (`DECISIONS.md` D21). Phụ huynh nộp tiền mặt, hoặc chuyển khoản vào tài khoản của trường với nội dung là mã thanh toán của hóa đơn. Hóa đơn sang `paid` qua ba đường: Kế toán ghi nhận (FR-TUITION-06), webhook ngân hàng tự đối soát (FR-TUITION-08), Kế toán gán giao dịch chưa khớp (FR-TUITION-09).

- **Webhook ngân hàng** (`POST /api/bank-webhooks/transactions`) là một controller không dùng JWT. Bộ lọc kiểm chữ ký HMAC-SHA256 trên nguyên body (đọc body có bật buffering) trước khi tới action; sai chữ ký thì dừng ở đó. Logic đối soát nằm ở tầng Application, ghi `bank_transactions`, `invoices`, `payments` trong một transaction qua repository như module khác. Đây là ranh giới tin cậy TB-4 (`non-functional-requirements.md`).
- **Ngân hàng giả lập** (D57) là module riêng ở tầng Api/Infrastructure, chỉ đăng ký ở Development khi bật cờ: nó ký body bằng cùng khóa rồi gọi webhook qua `HttpClient`, không gọi thẳng service đối soát, để luồng demo đi đúng đường của ngân hàng thật. Bỏ module này thì webhook không đổi.
- **Ảnh QR** do backend dựng URL `img.vietqr.io` từ cấu hình `PaymentAccount` và hóa đơn; frontend chỉ hiển thị ảnh (ngoại lệ D11, D17).

- Logic học phí/hóa đơn (`BR-TUITION-01` tới `BR-TUITION-16`) — biểu phí, tạo hóa đơn, ghi nhận thanh toán, đối soát giao dịch, chuyển trạng thái `unpaid`/`paid` — nằm ở tầng Application và ba bảng `invoices`/`payments`/`bank_transactions`.
- Cả ba đường dùng cập nhật có điều kiện `WHERE status = 'unpaid'` và tạo bản ghi `payments` trong cùng một transaction, nên hai đường chạy cùng lúc cho một hóa đơn chỉ tạo một bản ghi; hóa đơn đã `paid` → 409 (giao dịch ngân hàng tới sau thì lưu `Unmatched`). Số tiền ghi vào `payments` lấy bằng `RETURNING amount` của chính câu cập nhật đó, nên một lần sửa hóa đơn chen vào giữa không làm số tiền đã thu lệch với hóa đơn (D21, D44 mục 4).
- `payments.payment_method` là `Cash` hoặc `BankTransfer`; `payments.external_reference` lưu mã giao dịch ngân hàng khi chuyển khoản. Mã do Kế toán nhập ở đường 1 không được đối soát; ở đường 2, 3 nó là `transaction_id` của giao dịch đã lưu.
- Giao diện phụ huynh hiển thị hóa đơn, trạng thái và thông tin chuyển khoản; không có nút tự đánh dấu đã thanh toán.

---

## 12. Cấu hình và Môi trường

- Mọi giá trị phụ thuộc môi trường — connection string PostgreSQL/Supabase, khóa ký JWT, thông tin đăng nhập Supabase Storage — đều được đọc từ hệ thống cấu hình của ASP.NET Core (`appsettings.{Environment}.json` cho giá trị mặc định không nhạy cảm; biến môi trường / user-secrets cho mọi thứ nhạy cảm). **Không thứ gì nhạy cảm bị hard-code hay commit vào source control**, nhất quán với NFR-DEPLOY-02 và NFR-SEC-20. Secret đã lộ thì phải đổi, không chỉ gỡ khỏi lịch sử.
- Frontend đọc giá trị môi trường của riêng nó (ví dụ base URL của API) theo quy ước biến môi trường của Next.js, giữ ranh giới rõ ràng giữa thứ an toàn để lộ ra trình duyệt và thứ không.

---

## 13. Cân nhắc Bảo mật

- **Xác thực:** JWT do backend phát hành (§5), luôn bắt buộc trước mọi hành động riêng của vai trò (FR-AUTH-01).
- **Phân quyền:** Mọi endpoint dùng JWT khai báo vai trò tường minh. Ngoại lệ không dùng JWT theo D20 và D21.
- **Validate dữ liệu vào:** luôn validate lại ở phía server (NFR-SEC-02), bất kể frontend đã kiểm tra hay chưa.
- **Xử lý dữ liệu nhạy cảm:** dữ liệu sức khỏe/sự cố/cá nhân của trẻ chỉ được trả về cho những vai trò được phép theo `docs/business/user-roles.md`; log loại trừ nội dung nhạy cảm (§9).
- **Bảo mật API:** response lỗi nhất quán và an toàn (§8); không chi tiết nội bộ nào tới được client.
- **Cân nhắc khi upload file:** validate loại file và dung lượng trước khi đưa cho `IFileStorageService`; không bao giờ tin hay dùng lại tên file do client gửi làm tên lưu trữ; không bao giờ cho phép file đã upload được thực thi.
- **Quản lý secret:** chỉ qua môi trường (§12); không secret nào xuất hiện trong file được Git theo dõi.
- **Giới hạn tần suất:** các policy — đăng nhập 5 lần/phút theo IP, gửi và thử OTP theo D54, webhook ngân hàng 60 lần/phút theo IP (D54). Response 429 vẫn theo khuôn `ApiResponse<T>` như mọi status khác. Mọi endpoint khác đều đòi token hợp lệ nên không mở cho người lạ; hệ thống không chống DDoS ở tầng hạ tầng.
- **Header bảo mật:** một middleware gắn `X-Content-Type-Options: nosniff` và `X-Frame-Options: DENY` cho mọi response của API (D55). Hệ thống không khai báo Content-Security-Policy và không bật HSTS; `UseHttpsRedirection` vẫn bật (D56).
- **Truy vết sự kiện nhạy cảm:** chín sự kiện về tài khoản, liên kết phụ huynh–trẻ và tài chính được ghi vào bảng `security_events` qua một service dùng chung (D50). Ghi thất bại thì log lại và đi tiếp, **không** chặn nghiệp vụ — một sự cố ghi vết không được phép làm hỏng việc điểm danh hay thanh toán.
- **Cô lập bề mặt tấn công:** Swagger UI chỉ bật ở Development; không có endpoint debug/test/seed ở môi trường khác; CORS chỉ mở cho đúng origin của frontend; không có đăng ký công khai, khôi phục yêu cầu OTP; bảng `security_events` không có endpoint đọc.

---

## 14. Tổng quan Triển khai

Nền tảng hosting và quy trình triển khai được mô tả định tính, không chốt một nhà cung cấp cụ thể (D41). Hình dạng triển khai dự kiến:

```
Frontend (Next.js)             → bất kỳ hosting tương thích Node (PaaS hoặc host static/SSR)
Backend (ASP.NET Core Web API) → bất kỳ host.NET dạng container hoặc PaaS
Database                       → PostgreSQL host trên Supabase (đã chốt, D16)
```

Không load balancer, không đa vùng, không nền tảng điều phối container — một instance frontend và một instance backend, cả hai trỏ vào cùng một database Supabase, là đủ để xây và trình diễn dự án này trong thời hạn.

---

## 15. Quyết định Kiến trúc và Đánh đổi

**Vì sao hình dạng này phù hợp dự án:**

- Monolith phân lớp dễ xây, dễ hiểu, dễ debug và dễ trình bày hơn hẳn mọi phương án phân tán đối với một nhóm sinh viên nhỏ — và không có gì trong yêu cầu (45 use case, quy mô một nhà trẻ, NFR-SCALE-01) đòi hỏi hơn thế.
- Bỏ qua tầng repository tổng quát chồng lên EF Core giúp giảm code lặp mà không mất khả năng test — Service vẫn test được với `DbContext` dạng in-memory/test.
- Chỉ cô lập phần tích hợp thật sự dễ thay đổi (lưu trữ file) sau interface — thay vì bọc mọi thứ vào interface "cho linh hoạt" — giữ codebase đơn giản mà vẫn bảo vệ đúng vùng phụ thuộc vào nhà cung cấp bên ngoài.

**Các quyết định đã chốt:**
- Một ASP.NET Core Web API + một frontend Next.js, không microservice.
- Backend tổ chức bốn tầng (Api / Application / Domain / Infrastructure), không dựng abstraction repository/unit-of-work tổng quát chồng lên EF Core.
- Phân quyền theo vai trò ở mức Controller, độc lập với cơ chế xác thực.
- Lưu trữ file cô lập sau interface có mục đích cụ thể; không thứ gì khác bị trừu tượng hóa "phòng khi cần".
- Middleware xử lý exception toàn cục là nơi duy nhất biến lỗi chưa xử lý thành response an toàn.
- Xác thực: JWT do backend phát hành (D20). Khuôn response: một `ApiResponse<T>` duy nhất (D38). Lưu ảnh: Supabase Storage (D22). Thanh toán: tiền mặt do Kế toán ghi nhận, chuyển khoản theo mã được đối soát qua webhook có chữ ký, không có cổng thanh toán thẻ/ví (D21); ngân hàng giả lập chỉ ở Development (D57). Thông báo: chỉ in-app (D25).
- Thu hồi phiên bằng `users.token_version` thay vì lưu token trong database (D48).
- Ghi vết bằng bảng `security_events` cho chín sự kiện tài khoản/liên kết phụ huynh/tài chính, không dựng audit log tổng quát (D50).
- Bucket Storage private, mỗi lượt xem ảnh đi qua API và nhận URL ký hạn 60 phút (D53).
- Giới hạn tần suất cho endpoint đăng nhập và webhook ngân hàng (D54); middleware gắn hai header bảo mật (D55); không bật HSTS (D56).

**Các hạng mục mô tả định tính, không chốt con số hay nhà cung cấp (D41):**
- Nền tảng hosting, quy trình triển khai và CI/CD.
- Công cụ lưu trữ và giám sát log tập trung.

---

## 16. Truy vết tới các nhóm chức năng

| Nhóm chức năng | Đường đi trong kiến trúc |
|---|---|
| Xác thực | `AuthController` → `AuthService` + `ITokenService` + `IPasswordHasher` → `IAuthRepository` → `AppDbContext` → `users`, `roles` (D20) |
| Quản lý trẻ | `ChildrenController` → `ChildService` (BR-STUDENT-01–03) → `DbContext` → `children`, `child_guardians` |
| Quản lý lớp | `ClassesController` → `ClassService` (BR-CLASS-01–06) → `DbContext` → `grade_levels`, `classes`, `class_teachers`, `children.class_id` |
| Điểm danh | `AttendanceController` → `AttendanceService` (BR-ATTENDANCE-01–08) → `DbContext` + `INotificationService` → `attendances`, `absence_follow_ups` |
| Đón trả trẻ | `PickupController` → `PickupService` (BR-PICKUP-01–09) → `DbContext` + `IFileStorageService` → `pickups`, `registered_pickup_persons` |
| Sức khỏe | `HealthController` → `HealthService` (BR-HEALTH-01–10) → `DbContext` + `INotificationService` → `quick_health_statuses`, `growth_measurements`, `children.health_notes`, `child_allergens`, `allergy_acknowledgements` |
| Sự cố | `IncidentsController` → `IncidentService` (BR-INCIDENT-01–07) → `DbContext` + `IFileStorageService` + `INotificationService` → `incidents`, `incident_photos` |
| Ảnh hoạt động | `MediaController` → `MediaService` (BR-MEDIA-01/02) → `DbContext` + `IFileStorageService` + `INotificationService` → `activity_photos` |
| Học phí | `TuitionController` → `TuitionService` (BR-TUITION-01–03/07/08/12/17) → `DbContext` + `INotificationService` → `tuition_fees`, `invoices` |
| Thanh toán | `PaymentsController` → `PaymentService` (BR-TUITION-05/06/10/11/13) → `DbContext` → `payments`, `invoices` |
| Thực đơn tuần | `MenuController` → `MenuService` (BR-MENU-01–03) → `DbContext` + `INotificationService` → `weekly_menus`, `menu_entries`, `menu_entry_allergens`, `allergens` |
| Thông báo | `NotificationsController` → `NotificationService` (BR-NOTIFICATION-01–03) → `DbContext` → `notifications`. `NotificationService` hiện thực `INotificationService`, service duy nhất ghi `notifications`; các module khác gọi qua interface này (D39 mục 6) |
| Dashboard | `DashboardController` → `DashboardService` (BR-DASHBOARD-01/02) → `DbContext` (tính toán trên `children`/`attendances`/`invoices`/`payments`) |

---

## 17. Sơ đồ Kiến trúc

Xem `docs/architecture/architecture.puml` (PlantUML, nhất quán với lựa chọn PlantUML cho sơ đồ dự án ở `DECISIONS.md` D32).

---

## 18. Kiểm tra nhất quán với Thiết kế Database

Không có mâu thuẫn nào với `docs/database/database-design.md` hay `docs/database/erd.puml`. Trường text chung `file_reference` (ảnh) lưu khóa đối tượng độc lập nhà cung cấp, nên phần lưu trữ tháo lắp được mà không đổi schema; `payments.external_reference` lưu mã giao dịch ngân hàng khi Kế toán ghi nhận chuyển khoản.

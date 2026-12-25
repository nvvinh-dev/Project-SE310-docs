# Ghi chú backend — Hệ thống Quản lý Nhà trẻ

Những điều cần biết khi đọc, review hay viết code backend: kiến trúc 4 lớp, khuôn thêm module, khuôn
response, xác thực, pipeline, EF Core, ảnh. Route, status code và checklist PR ở `api/api-conventions.md`;
phần đã triển khai của từng tính năng ở `api/da-trien-khai.md`. Giang sửa backend dashboard trên
`feature/dashboard`. Đức sửa backend OTP trên `feature/be-auth-otp` cho #218–#220, chỉ tạo migration
ở #218 và gửi SQL cho Lead duyệt, áp dụng. Các thay đổi khác do Lead cập nhật theo
`onboarding/team-workflow.md` mục 3.4.

## 1. Kiến trúc

Chiều phụ thuộc: `Domain ← Application ← Infrastructure`, `API → Application + Infrastructure`.
Application khai báo interface (`IAuthRepository`, `ITokenService`, `IPasswordHasher`),
Infrastructure hiện thực. **Chỉ Repository ở Infrastructure được gọi `AppDbContext`** (ngoại lệ
duy nhất: `ActiveUserMiddleware`). Repository viết theo từng tính năng, chỉ khai báo đúng method
cần dùng — không làm generic repository hay unit-of-work (D35). Phạm vi giáo viên (lớp mình là GVCN
hoặc giáo viên phụ, D40 mục 2) chỉ lấy từ `Persistence/TeacherScope.cs`: extension `internal` trên
`AppDbContext`, chỉ Repository gọi; `ClassIdsInScope(teacherUserId)` trả truy vấn chưa chạy, lọc bằng
`scope.Contains(x.ClassId)` thành `class_id IN (subquery)`; `FindTeacherIdAsync` lấy hồ sơ `teachers`
của `sub` làm người ghi nhận (D44 mục 2), không lấy GVCN của lớp. Module mới lọc theo lớp của giáo
viên thì dùng lại hai hàm này, không tự so `homeroom_teacher_id`.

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
- Action cần JWT dùng `[Authorize(Roles = Roles.X)]` bằng hằng số. Đăng nhập, kích hoạt và khôi phục theo D20 không cần phiên. Webhook dùng chữ ký riêng (D21).
- `ActiveUserMiddleware` đọc lại `is_active` và `role_id` ở **mỗi** request đã đăng nhập, lệch với
  token thì trả 401. Query thêm này là chủ ý — không "tối ưu" bỏ đi.
- Email (`login_identifier`) chuẩn hóa `Trim().ToLowerInvariant()` ở tầng Application, cả trước
  khi lưu lẫn trước khi so sánh.

**Thứ tự pipeline** trong `Program.cs`: `SecurityHeadersMiddleware` → ExceptionHandler →
StatusCodePages → HttpsRedirection → CORS → RateLimiter → Authentication → `ActiveUserMiddleware` →
Authorization. `SecurityHeadersMiddleware` (D55) đứng đầu và gắn header trong `Response.OnStarting`,
vì `UseExceptionHandler` xóa header trước khi ghi lỗi 500. CORS phải đứng trước
Authentication để preflight không bị 401. Tra D54 về giới hạn đăng nhập, webhook và OTP. Phân biệt hợp đồng thiết kế ở `api-conventions.md` với API thực tế trong `da-trien-khai.md`.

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

## 2. Dịch vụ dùng chung

Ba dịch vụ dùng chung, module khác chỉ gọi qua interface: `INotificationService` (D39 mục 6, không tự
ghi `notifications`), `ISecurityEventService` (D50, gọi sau khi đã commit, không gọi trong transaction)
và `IFileStorageService` (mục **Ảnh** ở trên).

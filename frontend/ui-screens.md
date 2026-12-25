# Màn hình và Điều hướng — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Danh sách màn hình của frontend, mỗi màn hình có một mã `SCR-*`; cách điều hướng theo vai trò; và
hành vi của từng màn hình: hiển thị gì, gọi API nào, có những trạng thái nào, bấm nút thì làm gì.
File này gộp ba tài liệu thiết kế frontend thường viết tách riêng: luồng người dùng (§2),
wireframe dạng chữ (khối **Bố cục** của từng màn hình) và mô tả màn hình (§5–§10).

File này không quyết nghiệp vụ. Quy tắc, phân quyền và giới hạn dữ liệu nằm ở
`requirements/functional-requirements.md` (FR), `business/business-rules.md` (BR),
`business/use-cases.md` (UC), `requirements/acceptance-criteria.md` (AC) và `DECISIONS.md` (D);
file này chỉ ghi chúng hiện ra trên giao diện như thế nào. Khi file này lệch với FR, BR hay D thì
FR, BR, D đúng, file này phải sửa theo. Muốn đổi hành vi một màn hình thì sửa file này trước, rồi
mới sửa code.

Hành vi giao diện trước đây ghi trong mô tả các thẻ `[FE]` ở `onboarding/trello-board.md` §4. Nội
dung đó đã được chuyển vào đây; thẻ chỉ cần ghi mã SCR.

Ba tài liệu frontend đi cùng: `frontend/design-system.md` (màu, chữ, component dùng chung,
responsive, truy cập), `frontend/frontend-conventions.md` (thư mục, đặt tên, gọi API, form, danh
sách cấm) và `frontend/frontend-architecture.md` (công nghệ, routing, state, xác thực, cách chạy).
File này nói màn hình làm gì; ba file kia nói hiện ra bằng gì, viết code thế nào và frontend được
dựng ra sao.

Route, menu và tên màn hình khớp với `frontend/src/app/` trên nhánh `develop` ngày 16/10/2026;
màn hình chưa có trang (cột Code ở §3 ghi "Chưa có") thì route và tên là thiết kế. Sơ
đồ viết bằng chữ trong khối `text` để đọc được ngay trên GitHub. Sơ đồ chính thức của dự án dùng
PlantUML (D32).

---

## 1. Mã màn hình và khuôn mô tả

### 1.1 Mã màn hình

Mã có dạng `SCR-<NHÓM>-<số>`. Nhóm đặt theo route group của Next.js:

| Nhóm | Route group | Tiền tố URL | Vai trò (claim `role`) |
| :---- | :---- | :---- | :---- |
| `AUTH` | `(auth)` | — | Kích hoạt và khôi phục không cần phiên, đổi thông tin cần phiên |
| `ADM` | `(admin)` | `/admin` | `Admin` |
| `TCH` | `(teacher)` | `/teacher` | `Teacher` |
| `MED` | `(medical)` | `/medical` | `Medical` |
| `ACC` | `(accountant)` | `/accountant` | `Accountant` |
| `PAR` | `(parent)` | `/parent` | `Parent` |

Số thứ tự đi theo thứ tự trên menu. Trang gốc `/<vai-trò>` mà là màn hình thật (không chuyển tiếp)
mang số `01`. Mã đã cấp không đổi; màn hình bị bỏ thì mã của nó không dùng lại.

Route chỉ chuyển tiếp (`/`, `/admin`, `/teacher`, `/medical`) không phải màn hình nên không có mã;
chúng nằm ở §2.

### 1.2 Khuôn mô tả một màn hình

Mỗi màn hình ở §5–§10 viết theo đúng khuôn sau:

```markdown
### SCR-XXX-NN — Tên màn hình

- **Mục đích:** một câu: ai dùng màn hình này để làm gì
- **Route:** `/...` · **Vai trò:** ...
- **Yêu cầu:** FR-... · UC-... · AC-...
- **Hiện trạng:** code đã làm, hoặc chỉ có khung `UnderConstruction` · API có đủ, hoặc còn chờ gì

**Bố cục** — wireframe chữ, các vùng đánh số [1], [2]...

**Vùng** — bảng: # | Thành phần | Dữ liệu | API

**Trạng thái** — đang tải, lỗi, rỗng, ngoài phạm vi. Chỉ ghi chỗ khác với §4.2.

**Hành vi** — từng thao tác: kiểm tra phía client, gọi API nào, thành công hay thất bại thì sao,
chuyển đi đâu.

**Quy tắc liên quan** — BR và D mà giao diện phải thể hiện.
```

"Chờ" nghĩa là endpoint chưa có trên `develop`. Tên endpoint chờ lấy theo thẻ backend và có thể
đổi khi backend làm xong. Màn hình đang chờ API thì dựng giao diện với dữ liệu giả trước
(`onboarding/team-workflow.md` §10).

Wireframe chỉ cho biết các vùng nằm đâu và chứa gì, không quyết màu, cỡ chữ hay khoảng cách. Chữ
mẫu trong wireframe (họ tên, số tiền, ngày) là ví dụ.

---

## 2. Điều hướng

### 2.1 Vào app, đăng nhập, đăng xuất

```text
Mở một URL bất kỳ
        │
        ▼
Đang khôi phục phiên (isLoading)? ── có ──▶ hiện vòng quay, chưa chuyển đi đâu
        │ không
        ▼
Có phiên? ── không ──▶ /login (SCR-AUTH-01) ── đăng nhập thành công ──▶ "/"
        │ có
        ▼
"/" chuyển tới /<role viết thường> ──▶ trang đầu của vai trò (bảng 2.2)
```

- Chỉ trang chủ `src/app/page.tsx` quyết định đi đâu theo vai trò. Đăng nhập xong, và layout gặp
  người dùng sai vai trò, đều chỉ gọi `router.replace("/")`.
- Mở `/login` khi đã có phiên → chuyển về `/`.
- Layout của mỗi vai trò bọc `RoleGuard`. Đang khôi phục phiên → vòng quay. Không có phiên →
  `/login`. Sai vai trò → `/`, rồi trang chủ đưa về trang đầu của vai trò đúng. Không có trang
  "Không có quyền" riêng.
- **Đăng xuất:** nút ở đầu trang (§4.1) gọi `logout()`. Hàm này gọi `POST /api/auth/logout` rồi
  xóa phiên ở máy; `RoleGuard` thấy mất phiên thì chuyển `/login`. Đăng xuất có hiệu lực trên mọi
  thiết bị của người đó (D48).
- **Hết hạn phiên:** timer theo `expiresAtUtc` chỉ xóa phiên ở máy rồi về `/login`, không gọi API
  đăng xuất (D48).
- **Bị thu hồi phiên:** bất kỳ API nào trả 401 (bị vô hiệu hóa, bị đổi vai trò, bị đặt lại mật
  khẩu, đã đăng xuất ở máy khác) thì interceptor của `apiClient` xóa phiên và chuyển `/login`. Dữ
  liệu đang nhập dở trong form bị mất.

### 2.2 Bản đồ màn hình theo vai trò

| Vai trò | Nhãn hiển thị | Tên cổng | `/<vai-trò>` | Menu, theo thứ tự hiển thị |
| :---- | :---- | :---- | :---- | :---- |
| `Admin` | Quản trị viên | Cổng Quản Trị | chuyển tới `/admin/dashboard` | SCR-ADM-01 Tổng quan · SCR-ADM-02 Tài khoản và vai trò · SCR-ADM-03 Lớp và giáo viên · SCR-ADM-04 Phản ánh của phụ huynh · SCR-ADM-06 Vắng không phép cần xử lý · SCR-ADM-05 Thông báo |
| `Teacher` | Giáo viên | Cổng Giáo Viên | chuyển tới `/teacher/attendance` | SCR-TCH-01 Điểm danh vào lớp · SCR-TCH-07 Vắng không phép cần liên hệ · SCR-TCH-02 Lịch sử điểm danh lớp · SCR-TCH-03 Sức khỏe nhanh và sự cố · SCR-TCH-04 Đón về · SCR-TCH-05 Lưu ý sức khỏe của lớp · SCR-TCH-06 Ảnh hoạt động |
| `Medical` | Nhân viên Y tế | Cổng Y Tế | chuyển tới `/medical/health` | SCR-MED-01 Chiều cao, cân nặng · SCR-MED-02 Lịch sử sức khỏe và sự cố · SCR-MED-03 Lưu ý sức khỏe · SCR-MED-05 Cảnh báo dị ứng trong tuần · SCR-MED-04 Thông báo sự cố |
| `Accountant` | Kế toán | Cổng Kế Toán | chuyển tới `/accountant/tuition` (SCR-ACC-01) | SCR-ACC-02 Quản lý học phí và hóa đơn · SCR-ACC-03 Báo cáo doanh thu · SCR-ACC-04 Hồ sơ trẻ và phụ huynh · SCR-ACC-05 Hồ sơ giáo viên · SCR-ACC-06 Quản lý thực đơn tuần · SCR-ACC-07 Thông báo nghỉ học · SCR-ACC-08 Đối soát chuyển khoản |
| `Parent` | Phụ huynh | Cổng Phụ Huynh | chuyển tới `/parent/attendance` (SCR-PAR-01) | SCR-PAR-02 Điểm danh của con · SCR-PAR-03 Sức khỏe và sự cố của con · SCR-PAR-04 Đăng ký người đón · SCR-PAR-05 Ảnh hoạt động · SCR-PAR-06 Học phí và hóa đơn · SCR-PAR-07 Thực đơn tuần · SCR-PAR-08 Thông báo · SCR-PAR-09 Phản ánh tới Ban giám hiệu |

Menu, nhãn và tên cổng khai báo trong `src/app/(<nhóm>)/layout.tsx`. Nhãn vai trò lấy từ
`ROLE_VIETNAMESE_LABELS` trong `src/components/DashboardLayout.tsx`.

SCR-PAR-10 (Ngân hàng giả lập) cố ý không có trên menu: nó là công cụ demo, mở từ SCR-PAR-06 (D57).

### 2.3 Thứ tự dữ liệu giữa các màn hình

Nhiều màn hình chỉ có dữ liệu khi một vai trò khác đã làm xong bước trước. Bảng dưới ghi bước cần
có, và màn hình phải hiện gì khi bước đó chưa làm:

| Màn hình | Cần có trước | Chưa có thì hiện |
| :---- | :---- | :---- |
| SCR-ACC-05 lập hồ sơ giáo viên | Admin tạo tài khoản Giáo viên (SCR-ADM-02) | Danh sách chọn rỗng, nhắc nhờ Admin tạo tài khoản |
| SCR-ADM-03 gán giáo viên chủ nhiệm | Kế toán lập hồ sơ giáo viên (SCR-ACC-05) | Message của backend khi gán |
| SCR-ADM-03 sửa giáo viên phụ | Kế toán lập hồ sơ giáo viên (SCR-ACC-05) | Message của backend khi lưu |
| SCR-ADM-03 xếp lớp | Kế toán lập hồ sơ trẻ (SCR-ACC-04) | Trẻ chưa có hồ sơ thì không có trong danh sách |
| Mọi màn hình `TCH` | Admin gán giáo viên làm chủ nhiệm hoặc giáo viên phụ của lớp, và xếp trẻ vào lớp (SCR-ADM-03) | Rỗng: "Chưa có trẻ nào trong lớp bạn phụ trách. Nếu bạn chưa được phân công lớp, liên hệ Ban giám hiệu." |
| SCR-ADM-04 xử lý phản ánh | Phụ huynh gửi phản ánh (SCR-PAR-09) | Rỗng: "Chưa có phản ánh nào của phụ huynh." |
| Mọi màn hình `PAR` cần chọn con | Kế toán liên kết phụ huynh với trẻ (SCR-ACC-04) | Rỗng: "Tài khoản chưa được liên kết với trẻ nào. Liên hệ văn phòng nhà trường." |
| SCR-TCH-04 giao trẻ | Trẻ được điểm danh Có mặt hôm nay (SCR-TCH-01); phụ huynh đã đăng ký người đón chính (SCR-PAR-04) | Không có nút giao trẻ, kèm lý do (§7, SCR-TCH-04) |
| SCR-ACC-02 lập hóa đơn | Đã có biểu phí (cùng màn hình) | Nút lập hóa đơn bị khóa, nhắc tạo biểu phí trước |
| SCR-PAR-06 thấy "Đã thanh toán" | Kế toán ghi nhận thanh toán (SCR-ACC-02), giao dịch chuyển khoản tự khớp (qua SCR-PAR-10 khi demo), hoặc Kế toán gán giao dịch (SCR-ACC-08) | Hóa đơn vẫn "Chưa thanh toán" |
| SCR-ACC-08 có giao dịch | Có chuyển khoản vào tài khoản của trường (SCR-PAR-10 khi demo) | Rỗng: "Không có giao dịch nào cần đối soát." |

Dữ liệu một màn hình ghi ra cũng hiện ở màn hình của vai trò khác:

| Ghi ở | Hiện ở |
| :---- | :---- |
| SCR-MED-03 lưu ý sức khỏe | SCR-TCH-01 (đánh dấu), SCR-TCH-05, SCR-MED-02, SCR-PAR-03 (đầu trang) |
| SCR-TCH-03 sức khỏe nhanh | Thông báo ở SCR-PAR-08; SCR-PAR-03; SCR-MED-02 |
| SCR-TCH-03 sự cố | Thông báo ở SCR-PAR-08 và SCR-MED-04; SCR-PAR-03; SCR-MED-02 |
| SCR-TCH-06 ảnh hoạt động | Thông báo ở SCR-PAR-08; SCR-PAR-05 |
| SCR-ACC-02 hóa đơn mới hoặc hóa đơn chưa thanh toán bị sửa | Thông báo ở SCR-PAR-08; SCR-PAR-06 |
| SCR-ACC-07 thông báo nghỉ học | SCR-PAR-08 |
| SCR-PAR-09 phản ánh mới | Thông báo ở SCR-ADM-05; SCR-ADM-04 |
| SCR-ADM-04 phản ánh đã xử lý xong | Thông báo ở SCR-PAR-08, chỉ cho phụ huynh đã gửi; SCR-PAR-09 |
| SCR-ACC-02 hóa đơn và thanh toán | SCR-ACC-03, SCR-ADM-01 (doanh thu) |
| SCR-PAR-10 chuyển khoản | SCR-ACC-08 (giao dịch); SCR-PAR-06, SCR-ACC-02 khi tự khớp |
| SCR-ACC-08 gán giao dịch | SCR-PAR-06, SCR-ACC-02, SCR-ACC-03, SCR-ADM-01 |

---

## 3. Bảng tổng hợp

Trạng thái code và API của từng màn hình ghi ở dòng "Hiện trạng" của mục màn hình đó, không lặp lại ở
bảng này.

| Mã | Màn hình | Route | FR |
| :---- | :---- | :---- | :---- |
| SCR-AUTH-01 | Đăng nhập | `/login` | FR-AUTH-01, FR-AUTH-02 |
| SCR-AUTH-02 | Kích hoạt, khôi phục và bảo vệ tài khoản | `/activate`, `/forgot-password`, mục Tài khoản | FR-AUTH-04 |
| SCR-ADM-01 | Tổng quan | `/admin/dashboard` | FR-DASH-01..04 |
| SCR-ADM-02 | Tài khoản và vai trò | `/admin/users` | FR-USER-01, FR-USER-02 |
| SCR-ADM-03 | Lớp và giáo viên | `/admin/classes` | FR-CLASS-01 … FR-CLASS-04 |
| SCR-ADM-04 | Phản ánh của phụ huynh | `/admin/complaints` | FR-COMPLAINT-02 |
| SCR-ADM-05 | Thông báo | `/admin/notifications` | FR-NOTI-04 |
| SCR-ADM-06 | Vắng không phép cần xử lý | `/admin/absences` | FR-ATT-04 |
| SCR-TCH-01 | Điểm danh vào lớp | `/teacher/attendance` | FR-ATT-01, FR-HEALTH-07, FR-HEALTH-09 |
| SCR-TCH-02 | Lịch sử điểm danh lớp | `/teacher/attendance-history` | FR-ATT-03 |
| SCR-TCH-03 | Sức khỏe nhanh và sự cố | `/teacher/quick-health` | FR-HEALTH-01, FR-INCIDENT-01, FR-INCIDENT-02 |
| SCR-TCH-04 | Đón về | `/teacher/pickup` | FR-PICKUP-01, FR-PICKUP-02 |
| SCR-TCH-05 | Lưu ý sức khỏe của lớp | `/teacher/class-health-notes` | FR-HEALTH-07, FR-HEALTH-08, FR-HEALTH-09 |
| SCR-TCH-06 | Ảnh hoạt động | `/teacher/class-activities` | FR-MEDIA-01 |
| SCR-TCH-07 | Vắng không phép cần liên hệ | `/teacher/absences` | FR-ATT-04 |
| SCR-MED-01 | Chiều cao, cân nặng | `/medical/health` | FR-HEALTH-02, FR-HEALTH-03 |
| SCR-MED-02 | Lịch sử sức khỏe và sự cố | `/medical/history` | FR-HEALTH-04 |
| SCR-MED-03 | Lưu ý sức khỏe | `/medical/health-notes` | FR-HEALTH-06, FR-HEALTH-08 |
| SCR-MED-04 | Thông báo | `/medical/incidents` | FR-NOTI-02 |
| SCR-MED-05 | Cảnh báo dị ứng trong tuần | `/medical/allergy-warnings` | FR-HEALTH-09 |
| SCR-ACC-01 | Trang đầu (chuyển tới SCR-ACC-02) | `/accountant` | — |
| SCR-ACC-02 | Quản lý học phí và hóa đơn | `/accountant/tuition` | FR-TUITION-01, FR-TUITION-02, FR-TUITION-06, FR-TUITION-10 |
| SCR-ACC-03 | Báo cáo doanh thu | `/accountant/revenue` | FR-TUITION-03, FR-TUITION-04 |
| SCR-ACC-04 | Hồ sơ trẻ và phụ huynh | `/accountant/students` | FR-STU-01, FR-STU-02 |
| SCR-ACC-05 | Hồ sơ giáo viên | `/accountant/teachers` | FR-TEACHER-01 |
| SCR-ACC-06 | Quản lý thực đơn tuần | `/accountant/menu` | FR-MENU-01, FR-MENU-03 |
| SCR-ACC-07 | Thông báo nghỉ học | `/accountant/notifications` | FR-NOTI-03 |
| SCR-ACC-08 | Đối soát chuyển khoản | `/accountant/bank-transactions` | FR-TUITION-09 |
| SCR-PAR-01 | Trang đầu (chuyển tới SCR-PAR-02) | `/parent` | — |
| SCR-PAR-02 | Điểm danh của con | `/parent/attendance` | FR-ATT-02 |
| SCR-PAR-03 | Sức khỏe và sự cố của con | `/parent/health` | FR-HEALTH-05, FR-HEALTH-08, FR-INCIDENT-03 |
| SCR-PAR-04 | Đăng ký người đón | `/parent/pickup` | FR-PICKUP-03 |
| SCR-PAR-05 | Ảnh hoạt động | `/parent/activities` | FR-MEDIA-02 |
| SCR-PAR-06 | Học phí và hóa đơn | `/parent/tuition` | FR-TUITION-05, FR-TUITION-07 |
| SCR-PAR-07 | Thực đơn tuần | `/parent/menu` | FR-MENU-02 |
| SCR-PAR-08 | Thông báo | `/parent/notifications` | FR-NOTI-01 |
| SCR-PAR-09 | Phản ánh tới Ban giám hiệu | `/parent/complaints` | FR-COMPLAINT-01 |
| SCR-PAR-10 | Ngân hàng giả lập | `/parent/mock-bank` | — (công cụ demo, D57) |

Đối chiếu ngược: mọi FR trong `user-roles.md` §7 có mặt ở ít nhất một màn hình, trừ FR-AUTH-03 (nút
Đăng xuất của khung trang, §4.1) và FR-TUITION-08 (webhook không có giao diện; demo qua SCR-PAR-10).
Màn hình duy nhất chưa ứng với FR nào là SCR-PAR-10. SCR-ACC-01 và SCR-PAR-01 chỉ chuyển tiếp, không
có giao diện.

---

## 4. Quy ước chung cho mọi màn hình

### 4.1 Khung trang

Mọi màn hình trừ SCR-AUTH-01 nằm trong `DashboardLayout`, bọc ngoài bằng `RoleGuard`
(`src/components/`).

```text
┌──────────────────┬─────────────────────────────────────────────────────────────┐
│ [1] Hệ thống     │ [3] ☰  Dashboard / Tên cổng / Tên màn hình   [4] Họ tên  [5] │
│     Mầm non      │                                                  Vai trò  ⏻  │
│     Tên cổng     ├─────────────────────────────────────────────────────────────┤
│     Tên nhóm     │                                                             │
│ [2] Menu         │ [6] Nội dung màn hình                                       │
│   ▸ Mục 1        │                                                             │
│     Mục 2        │                                                             │
│     ...          │                                                             │
└──────────────────┴─────────────────────────────────────────────────────────────┘
```

| # | Thành phần | Dữ liệu |
| :---- | :---- | :---- |
| 1 | Thương hiệu, tên cổng, tên nhóm | Bảng 2.2 |
| 2 | Menu | Mục đang mở được tô màu và có `aria-current="page"`. Từ `lg` trở lên menu cố định bên trái; nhỏ hơn thì ẩn, mở bằng [3] thành ngăn kéo có lớp phủ và nút "Đóng menu" |
| 3 | Nút "Mở menu" (chỉ dưới `lg`) và đường dẫn (chỉ từ `sm`) | Tên mục menu đang mở; trang không có trên menu thì ghi "Tổng quan" |
| 4 | Người dùng | `user.fullName` và nhãn vai trò tiếng Việt |
| 5 | Đăng xuất | Dưới `sm` chỉ còn biểu tượng. Hành vi ở §2.1 |
| 6 | Nội dung | Màn hình đang mở |

### 4.2 Trạng thái và lỗi

Mỗi vùng có dữ liệu từ API phải có đủ ba trạng thái (NFR-USE-02, AC-NFR-04). Dùng component trong
`src/components/StateFeedback.tsx` và `src/components/Table.tsx`:

| Trạng thái | Khi nào | Hiển thị | Component |
| :---- | :---- | :---- | :---- |
| Đang tải | Lần tải đầu (`isLoading`) | Vòng quay kèm chữ "Đang tải ..."; bảng thì có hàng chờ | `LoadingSpinner`, `TableLoading` |
| Lỗi | `isError` | `message` lấy qua `toApiError`, kèm nút "Thử lại" | `ErrorAlert` (`onRetry`), `TableError` |
| Rỗng | API trả danh sách rỗng | Một câu nói rõ vì sao rỗng, kèm bước tiếp theo nếu có | `EmptyState`, `TableEmpty` |

Đã có dữ liệu mà lần tải lại bị lỗi thì giữ dữ liệu cũ và hiện cảnh báo phía trên, không xóa trắng
bảng (khuôn của SCR-ADM-02).

Lỗi đọc bằng `toApiError(err)`, hiển thị `message` tiếng Việt của backend, không viết `if/else`
theo từng mã. Mỗi mã có cách hiển thị riêng:

| Mã | Giao diện làm gì |
| :---- | :---- |
| 400 | Có `errors` thì liệt kê từng dòng (trong form: một khung phía trên các ô, như `ApiErrorAlert` của SCR-ADM-02); không có thì hiện một thông báo |
| 401 | Interceptor tự xử lý (§2.1); màn hình không làm gì thêm |
| 403 | Hiện thông báo, không đăng xuất. Bình thường không gặp, vì menu chỉ có màn hình của vai trò mình |
| 404 | Bản ghi không tồn tại hoặc ngoài phạm vi (không phải con mình, không thuộc lớp mình). Hiện message của backend và tải lại danh sách; không ghi "không có quyền" |
| 409 | Vi phạm nghiệp vụ, thường do người khác vừa đổi dữ liệu. Hiện message rồi tải lại dữ liệu liên quan |
| 429 | Chỉ gặp ở SCR-AUTH-01 |
| 502 | Chỉ gặp ở SCR-PAR-10: webhook không nhận giao dịch. Hiện message của backend |
| 500 | Message chung của backend |

Thao tác ghi thành công thì hiện một dải thông báo `role="status"` phía trên nội dung, tự ẩn sau 6
giây và có nút đóng (khuôn của SCR-ADM-02).

Thao tác ghi thất bại thì hiện dải lỗi `role="alert"` ở cùng chỗ, **không tự ẩn**: dải chỉ mất khi
người dùng bấm đóng hoặc bắt đầu một thao tác ghi khác. Dải lỗi báo rằng dữ liệu chưa được lưu,
nên người dùng phải kịp đọc; giáo viên vừa thao tác vừa trông trẻ rất dễ bỏ lỡ một dòng chỉ hiện 6
giây.

### 4.3 Form

- Mọi form dùng React Hook Form (D12); đọc và ghi qua TanStack Query (D13), sau mỗi lần ghi thì làm
  mới query liên quan.
- Kiểm tra phía client lặp lại đúng giới hạn và đúng câu thông báo của validator backend (mẫu:
  `src/app/(admin)/admin/users/_lib/user-rules.ts`). Lỗi hiện ngay dưới ô. Backend vẫn là nơi quyết
  định (AC-NFR-01).
- Họ tên, email, mô tả đo độ dài sau khi bỏ khoảng trắng hai đầu, khớp với backend. Mật khẩu không
  bỏ khoảng trắng.
- Ô chọn giá trị liệt kê (vai trò, tâm trạng, hình thức thanh toán) bắt đầu rỗng, không chọn sẵn.
- Đang gửi thì khóa nút gửi. Chỉ đóng hộp thoại hay xóa form khi gửi thành công.
- Thao tác không hoàn tác được thì luôn đi qua `ConfirmDialog`, nêu rõ đối tượng và hậu quả: ghi
  nhận thanh toán, gán hay đánh dấu giao dịch ngân hàng, chuyển khoản ở ngân hàng giả lập, phát thông báo nghỉ học, gỡ liên kết phụ huynh, vô hiệu hóa tài khoản, đổi vai
  trò, đặt lại mật khẩu, xóa người đón dự phòng, điểm danh vắng, gửi phản ánh, ghi kết quả xử lý
  phản ánh.
- Hai ngoại lệ, vì lặp lại cho cả lớp mỗi ngày (NFR-USE-04): điểm danh "Có mặt" bấm một lần là ghi
  (SCR-TCH-01), và giao trẻ không có hộp thoại riêng vì khung xác minh người đón đã là bước kiểm
  tra (SCR-TCH-04).
- Chuyển phản ánh sang đang xử lý (SCR-ADM-04) cũng bấm một lần là ghi: bước này không báo cho ai,
  và sau đó vẫn ghi kết quả được.

### 4.4 Hiển thị dữ liệu

**Giá trị liệt kê** lưu bằng tiếng Anh, hiển thị bằng tiếng Việt. Mỗi bảng nhãn khai báo một chỗ
trong frontend; hiện mới có bảng nhãn vai trò.

| Loại | Giá trị → nhãn | Nguồn |
| :---- | :---- | :---- |
| Vai trò | `Admin` → Quản trị viên · `Teacher` → Giáo viên · `Accountant` → Kế toán · `Medical` → Nhân viên Y tế · `Parent` → Phụ huynh | `ROLE_VIETNAMESE_LABELS` |
| Trạng thái tài khoản | Ưu tiên Đã vô hiệu hóa khi `isActive = false`. Nếu không khóa, `pendingActivation = true` → Chờ kích hoạt, còn lại → Đang hoạt động | SCR-ADM-02 |
| Điểm danh | `Present` → Có mặt · `AbsentExcused` → Vắng có phép · `AbsentUnexcused` → Vắng không phép | D23 |
| Tâm trạng | `Happy` → Vui vẻ · `Normal` → Bình thường · `Tired` → Mệt · `Fussy` → Quấy khóc | D39 mục 1 |
| Cách đón | `Primary` → Người đón chính · `Backup` → Người dự phòng · `PhoneConfirmed` → Người khác, đã gọi xác nhận | File này |
| Hóa đơn | `unpaid` → Chưa thanh toán · `paid` → Đã thanh toán | `InvoiceStatuses` |
| Hình thức thanh toán | `Cash` → Tiền mặt · `BankTransfer` → Chuyển khoản | D21 |
| Giao dịch ngân hàng | `Matched` → Đã khớp · `Unmatched` → Chưa khớp · `Dismissed` → Đã xử lý ngoài | D21 mục 3 |
| Lý do chưa khớp | `NoInvoiceCode` → Không có mã thanh toán · `AmbiguousInvoiceCode` → Có nhiều mã thanh toán · `AmountMismatch` → Lệch số tiền · `InvoiceAlreadyPaid` → Hóa đơn đã thanh toán | D21 mục 2 |
| Phản ánh | `New` → Mới · `InProgress` → Đang xử lý · `Resolved` → Đã xử lý | `ComplaintStatuses` |

**Ngày giờ.** Trường kết thúc bằng `Utc` (`checkInTimeUtc`, `createdAtUtc`, `issuedAtUtc`...) đổi
sang giờ Việt Nam (`Asia/Ho_Chi_Minh`) khi hiển thị, dạng `dd/MM/yyyy HH:mm`. Trường chỉ có ngày
(`attendanceDate`, `dateOfBirth`, `enrollmentDate`) về dạng `yyyy-MM-dd`, hiển thị `dd/MM/yyyy` và
không đổi múi giờ. Tham số `date` gửi lên dạng `yyyy-MM-dd`. "Hôm nay" tính theo giờ Việt Nam,
không theo giờ của máy đang dùng.

**Tiền.** `amount`, `totalCollected` hiển thị theo định dạng `vi-VN`, đơn vị đồng, ví dụ
`1.500.000 ₫`.

**Sắp theo tên.** Danh sách trẻ ghi "sắp theo tên" được sắp ở client theo tên (chữ cuối của họ
tên) từ A đến Z, trùng tên thì theo cả họ tên, so sánh theo tiếng Việt (`Intl.Collator("vi")`:
A < Ă < Â, D < Đ). Sắp trước khi tìm, lọc và phân trang; đang tìm vẫn giữ thứ tự này. Hàm dùng
chung: `compareVietnameseName`.

**Bản ghi `[TEST]`.** Dữ liệu kiểm thử trên database dùng chung đặt tên bắt đầu bằng `[TEST]`
(`testing/testing-strategy.md` §0.3). SCR-ADM-02, SCR-ADM-03, SCR-ACC-04 và SCR-ACC-05 ẩn tài
khoản, giáo viên và trẻ như vậy ngay sau khi nhận response, trước khi tìm, lọc và phân trang; chỉ
ẩn trên giao diện, không đổi dữ liệu, số đếm do backend tính (sĩ số lớp, dashboard) vẫn gồm cả bản
ghi `[TEST]`. Hàm dùng chung: `isTestName`.

**Văn bản người dùng nhập** (ghi chú, mô tả, lưu ý, thông báo) hiển thị dạng văn bản thuần, giữ
xuống dòng, không render HTML. `message` của thông báo do backend soạn sẵn; frontend hiển thị
nguyên văn, không ghép chuỗi (D25).

**Ảnh.** Luôn hiển thị bằng URL ký do API cấp, hạn 60 phút; không lưu URL lâu dài. Ảnh tải lỗi
(thường do URL hết hạn) thì gọi lại API để lấy URL mới (D53). Khi tải ảnh lên, chặn ngay phía
client: quá 5 ảnh một lần, ảnh lớn hơn 5 MB, ảnh không phải JPEG/PNG (D39 mục 5); backend vẫn kiểm
lại. Chỉ ảnh, không video (D22).

**Dữ liệu nhạy cảm.** Số CCCD và số điện thoại của người đón không ghi ra `console`, không đưa vào
URL (NFR-SEC-04).

### 4.5 Responsive

- Dùng được trên điện thoại và desktop (NFR-USE-01, AC-NFR-03). Breakpoint là mặc định của
  Tailwind (`sm` 640px, `lg` 1024px, `xl` 1280px).
- Bảng nhiều cột thì trên màn hình hẹp đổi thành danh sách thẻ (khuôn SCR-ADM-02: bảng từ `xl`,
  thẻ dưới `xl`).
- Ba màn hình giáo viên dùng hằng ngày (SCR-TCH-01, SCR-TCH-03, SCR-TCH-04) thiết kế cho điện thoại
  trước: mỗi trẻ một dòng, thao tác chính một lần bấm, nút đủ lớn để bấm bằng ngón tay
  (NFR-USE-04).

---

## 5. Đăng nhập và bảo vệ tài khoản

### SCR-AUTH-01 — Đăng nhập

- **Mục đích:** Mọi người dùng đăng nhập bằng email và mật khẩu của mình để vào cổng của vai trò mình.
- **Route:** `/login` · **Vai trò:** chưa đăng nhập
- **Yêu cầu:** FR-AUTH-01, FR-AUTH-02 · UC-AUTH-01 · AC-AUTH-01, AC-AUTH-03, AC-AUTH-04
- **Hiện trạng:** đã làm, dùng React Hook Form · API có: `POST /api/auth/login` (gọi qua
  `login()` của `AuthContext`). Khung hai cột và logo chờ thẻ `[FE] Khung đăng nhập mới và logo`

**Bố cục**

```text
┌──────────────────────────────┬──────────────────────────────────┐
│ [5] Logo                     │ Đăng nhập                        │
│     Hệ thống Quản lý Nhà trẻ │ Dùng tài khoản nhà trường cấp    │
│     Chăm sóc, đón trả và     │ [1] (khung lỗi)                  │
│     học phí trên một nơi     │ [2] Email     [                ] │
│     (hình minh họa nhẹ)      │ [3] Mật khẩu  [            👁 ] │
│                              │ [4] (        Đăng nhập         ) │
│                              │ Kích hoạt tài khoản              │
│                              │ Quên mật khẩu?                   │
└──────────────────────────────┴──────────────────────────────────┘
```

Dưới `md` chỉ còn một cột: logo và tên hệ thống nằm trên form.

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Lỗi từ server | Danh sách `errors`, hoặc một `message` | — |
| 2 | Email | Bỏ khoảng trắng hai đầu; bắt buộc; ≤ 254 ký tự; đúng định dạng | — |
| 3 | Mật khẩu | Bắt buộc; không bỏ khoảng trắng | — |
| 4 | Nút Đăng nhập | "Đang đăng nhập..." khi đang gửi; "Thử lại sau (Ns)" khi bị giới hạn tần suất | `POST /api/auth/login` |
| 5 | Logo và tên hệ thống | Logo SVG của dự án (ngôi nhà nhỏ với mặt trời) đặt ở `public/logo.svg`, dùng lại cho header của mọi cổng và favicon (`app/icon.svg`). Màu lấy từ token của `design-system.md`; không tải hình từ CDN (D35) | — |

**Trạng thái**

- Đang khôi phục phiên, hoặc đã có phiên: chỉ hiện vòng quay, rồi chuyển về `/`.
- Đang gửi: khóa hai ô và nút.

**Hành vi**

1. Kiểm tra khi rời ô: "Vui lòng nhập email", "Email không đúng định dạng", "Email không được
   vượt quá 254 ký tự", "Vui lòng nhập mật khẩu".
2. Đăng nhập thành công → `router.replace("/")`; trang chủ chuyển tới trang đầu của vai trò.
3. Sai email hoặc mật khẩu (401) → một thông báo chung "Email hoặc mật khẩu không đúng.", không
   cho biết sai ô nào (AC-AUTH-03). Chữ đã gõ giữ nguyên, trang không tải lại.
4. 400 có `errors` → liệt kê từng dòng.
5. 429 → hiện message của backend, khóa form, nút đếm ngược 60 giây (D54, AC-AUTH-04).
6. Không có đăng ký công khai. Hai liên kết dưới nút đăng nhập mở SCR-AUTH-02. Nhân sự chưa tự quản liên hệ Admin khi quên mật khẩu.
7. Nút con mắt trong ô mật khẩu bật tắt hiện chữ; mặc định ẩn.

**Quy tắc liên quan** — BR-AUTH-05; D20, D54.

### SCR-AUTH-02 — Kích hoạt, khôi phục và bảo vệ tài khoản

- **Yêu cầu:** FR-AUTH-04 · UC-AUTH-03 · AC-AUTH-09..13 · BR-AUTH-08.
- **Route:** `/activate` và `/forgot-password` mở khi chưa đăng nhập. Mục **Tài khoản** trong menu phiên mở hộp thoại cho chủ tài khoản tự quản.
- **API:** Các POST thuộc `/api/auth` ở bảng xác thực trong `api/api-conventions.md`.

| Thao tác | Các bước | Kết quả |
|---|---|---|
| Kích hoạt | Nhập email nhận lời mời, OTP, mật khẩu mới và nhập lại | Xác nhận thành công rồi về đăng nhập. Chưa nhận thư thì liên hệ Admin gửi lại |
| Quên mật khẩu | Nhập email, chọn Gửi mã. Hiện “Nếu tài khoản đủ điều kiện, bạn sẽ nhận được mã qua email.” Nhập mã, mật khẩu mới và nhập lại | Cho gửi lại sau 60 giây. Hoàn tất thì về đăng nhập |
| Đổi mật khẩu | Mật khẩu hiện tại, mật khẩu mới và nhập lại | Xóa phiên tại máy và về đăng nhập |
| Đổi email | Nhập mật khẩu hiện tại và email mới. Hiện hai ô riêng cho mã gửi về email cũ và mới | Chỉ sau khi cả hai mã hợp lệ mới đăng nhập lại bằng email mới |

OTP là chuỗi 6 chữ số, cho phép dán. Mật khẩu mới 8–128 ký tự, giữ khoảng trắng, phải trùng ô nhập lại. Khóa nút khi đang gửi. Mã sai hoặc hết hạn hiện lỗi chung, không tiết lộ tài khoản. Gửi lại thì xóa mã cũ. Không lưu bí mật vào URL, bộ nhớ trình duyệt hoặc cache truy vấn.

---

## 6. Admin

### SCR-ADM-01 — Tổng quan

- **Mục đích:** Admin xem nhanh số trẻ theo khối, tỷ lệ có mặt và doanh thu của tháng hiện tại, không đi vào từng trẻ.
- **Route:** `/admin/dashboard` (`/admin` chuyển tiếp tới đây) · **Vai trò:** Admin
- **Yêu cầu:** FR-DASH-01..04 · UC-DASH-01 · AC-DASH-01..06
- **Hiện trạng:** vùng 1 và 2 đã làm (FR-DASH-01, FR-DASH-02, FR-DASH-03), vùng 3 chờ thẻ
  FR-DASH-04 · API có: `GET /api/dashboard/child-statistics`, `GET /api/dashboard/attendance-statistics`.
  Các thẻ FR-DASH làm cả backend lẫn giao diện trên nhánh `feature/dashboard`. Vùng 1 và 2 đang
  tách theo lớp; đổi sang tách theo khối ở thẻ `[FR-DASH-02/03] Thống kê theo khối`

**Bố cục**

```text
[1] Số trẻ          [2] Điểm danh tháng 10/2026      [3] Doanh thu tháng 10/2026
    120 trẻ             Có mặt 92% toàn trường           Đã thu 45.000.000 ₫
    Mầm 40              Mầm 90% · Chồi 93%               7 hóa đơn chưa thanh toán
    Chồi 42             Lá 94%                           (tất cả các kỳ)
    Lá 38
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Số trẻ (FR-DASH-02) | Tổng số trẻ, tách theo 3 khối; trẻ tính vào khối của lớp hiện tại, tổng bằng cộng 3 khối, không tính trẻ chưa xếp lớp (D39 mục 12) | `GET /api/dashboard/child-statistics`, mỗi khối một phần tử, đủ 3 khối xếp Mầm, Chồi, Lá kể cả khối chưa có trẻ |
| 2 | Điểm danh (FR-DASH-03) | Tỷ lệ có mặt trong tháng hiện tại, toàn trường và theo 3 khối; chỉ đếm `Present` (D23); khối lấy theo lớp hiện tại của trẻ (D39 mục 12). Tiêu đề lấy tháng từ `year`/`month` của API. Phần trăm cắt bớt tới 1 chữ số thập phân, không làm tròn, để còn một lượt vắng thì không hiện 100% | `GET /api/dashboard/attendance-statistics` → `{ year, month, presentCount, recordCount, presentRate, ... }`, mỗi khối một phần tử `presentCount`, `recordCount`, `presentRate`, đủ 3 khối xếp Mầm, Chồi, Lá; `presentRate` từ 0 tới 1, `null` khi chưa có bản ghi |
| 3 | Doanh thu (FR-DASH-04) | Cùng số liệu với SCR-ACC-03, lấy qua `ITuitionService.GetRevenueReportAsync()` | Chờ |

**Trạng thái** — chưa có dữ liệu thì hiện số 0 và tỷ lệ "—", không dùng `EmptyState`.

**Hành vi**

- Chỉ xem. Không có bộ lọc khoảng ngày, không có nút xuất file (xuất file chỉ có ở SCR-ACC-03).
- Kỳ hiển thị bằng `year`/`month`; không dùng `periodEndUtc` làm "đến ngày", vì đó là 00:00 ngày 01
  của tháng sau.
- Không có danh sách trẻ hay bản ghi chi tiết, không có liên kết đi vào từng trẻ (AC-DASH-06).

**Quy tắc liên quan** — D39 mục 12, D40 mục 3, D45.

### SCR-ADM-02 — Tài khoản và vai trò

- **Mục đích:** Admin tạo, sửa, đổi vai trò, gửi lại lời mời hoặc đặt lại mật khẩu nhân sự, vô hiệu hóa hay mở lại tài khoản của mọi người dùng.
- **Route:** `/admin/users` · **Vai trò:** Admin
- **Yêu cầu:** FR-USER-01, FR-USER-02 · UC-USER-01, UC-USER-02 · AC-USER-01..08, AC-AUTH-07
- **Hiện trạng:** đã làm · API có: `GET /api/users`, `POST /api/users`, `PUT /api/users/{id}`,
  `POST /api/users/{id}/change-role`, `POST /api/users/{id}/reset-password`,
  `POST /api/users/{id}/resend-invitation`,
  `POST /api/users/{id}/deactivate`, `POST /api/users/{id}/activate`

Đây là màn hình hoàn chỉnh nhất hiện có, chia thành `page.tsx` → `_components/` →
`_lib/users-api.ts` (hook TanStack Query) → `src/types/user.ts`.

**Bố cục**

```text
Tài khoản và vai trò                                         [1] ( + Thêm tài khoản )
[2] ✓ Đã đổi vai trò của Trần Thị B.                                              ✕
[3] [ Tìm theo họ tên hoặc email        ] [ Tất cả vai trò ▾ ] [ Tất cả trạng thái ▾ ]
[4] Họ tên                  | Vai trò       | Trạng thái     | Thao tác
    Nguyễn Văn A (bạn)      | Quản trị viên | Đang hoạt động | Sửa · Đặt lại mật khẩu
    Trần Thị B              | Giáo viên     | Đang hoạt động | Sửa · Đổi vai trò · Đặt lại mật khẩu · Vô hiệu hóa
    Lê Văn C                | Phụ huynh     | Chờ kích hoạt  | Sửa · Gửi lại lời mời · Vô hiệu hóa
[5] ‹ 1 2 3 ›
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Thêm tài khoản | Mở hộp thoại tạo | `POST /api/users` |
| 2 | Thông báo thành công | Câu mô tả thao tác vừa xong | — |
| 3 | Bộ lọc | Tìm theo họ tên/email, không phân biệt hoa thường và dấu ("nguyen" ra "Nguyễn"); lọc theo vai trò, theo trạng thái. Lọc ở client; đổi bộ lọc thì về trang 1 | — |
| 4 | Danh sách | `id`, `fullName`, `email`, `role`, `isActive`, `selfManaged`, `pendingActivation`; tài khoản mới tạo ở đầu. Từ `xl` là bảng, email thành cột riêng từ `2xl`; dưới `xl` là thẻ. Không bao giờ có mật khẩu (D45) | `GET /api/users` |
| 5 | Phân trang | 10 tài khoản một trang, phân trang ở client | — |

**Trạng thái**

- Rỗng khi không lọc: "Bấm “Thêm tài khoản” để tạo tài khoản đầu tiên."
- Rỗng do bộ lọc: "Không có tài khoản nào khớp với bộ lọc đang chọn.", kèm nút "Xóa bộ lọc".
- Lỗi khi tải lại mà đã có danh sách: cảnh báo "Không tải lại được danh sách", vẫn giữ danh sách
  cũ.

**Hành vi**

1. **Thêm tài khoản:** Họ tên (bắt buộc, ≤ 100 ký tự), Email đăng nhập (bắt buộc, đúng định dạng,
   ≤ 254 ký tự), Vai trò bắt buộc, ban đầu rỗng. Chọn Phụ huynh thì xóa cả giá trị mật khẩu đã nhập và chỉ hiện **Gửi lời mời**. Nhân sự nhập mật khẩu hai lần (8–128 ký tự). Email trùng → 409.
2. **Sửa:** chỉ họ tên với tài khoản tự quản. Nhân sự chưa tự quản cho sửa thêm email.
3. **Đổi vai trò**, hai bước: chọn vai trò mới (vai trò đang có ghi "(hiện tại)") → hộp thoại xác
   nhận → gửi. Người bị đổi vai trò bị đăng xuất khỏi mọi thiết bị (D48).
4. **Chờ kích hoạt:** cho gửi lại lời mời nếu chưa khóa. Không cho đổi vai trò khi chờ. Mở lại chỉ gỡ khóa. **Đặt lại mật khẩu** chỉ hiện cho nhân sự chưa tự quản, nhập hai lần rồi xác nhận, thu hồi mọi phiên (D48).
5. **Vô hiệu hóa / Mở lại:** hộp thoại xác nhận → gửi. Không xóa tài khoản (D39 mục 7).
6. Trên chính tài khoản đang đăng nhập: không có nút Đổi vai trò và Vô hiệu hóa. Backend vẫn chặn
   (409). Thao tác làm hệ thống không còn Admin đang hoạt động → 409, hiện message.
7. Sau mọi thao tác ghi, kể cả khi lỗi, tải lại danh sách: 404 hay 409 lúc này thường do một Admin
   khác vừa đổi chính tài khoản đó.

**Quy tắc liên quan** — BR-USER-*; D20, D39 mục 7, D40 mục 1, D43 mục 5, D45, D48.

### SCR-ADM-03 — Lớp và giáo viên

- **Mục đích:** Admin tạo, sửa, lưu trữ lớp trong 3 khối, đặt sĩ số, gán giáo viên chủ nhiệm và giáo viên phụ, và xếp, chuyển, gỡ trẻ khỏi lớp theo nhóm tuổi.
- **Route:** `/admin/classes` · **Vai trò:** Admin
- **Yêu cầu:** FR-CLASS-01 … FR-CLASS-04 · UC-CLASS-01 … UC-CLASS-03 · AC-CLASS-01..05, AC-CLASS-07..12
- **Hiện trạng:** đã làm phần giáo viên chủ nhiệm và xếp lớp; phần giáo viên phụ chưa làm · API
  có: `GET /api/classes`, `PUT /api/classes/{id}/homeroom-teacher`, `GET /api/class-placements`,
  `PUT /api/class-placements/{childId}`, `PUT /api/classes/{id}/assistant-teachers` và trường
  `assistantTeachers` của `GET /api/classes`. Danh sách giáo viên để chọn lấy từ
  `GET /api/users`. Phần khối, tạo, sửa, lưu trữ lớp và sĩ số chờ thẻ `[FE][FR-CLASS-03]`,
  `[FE][FR-CLASS-04]` · API sắp có: `GET /api/grade-levels`, `POST /api/classes`,
  `PUT /api/classes/{id}`, `POST /api/classes/{id}/archive`

**Bố cục**

```text
[1] Lớp                                                         [4] ( + Tạo lớp )
    Khối Mầm · 36–48 tháng
      Mầm 1 · 18 trẻ · sĩ số 15–25                 ( Sửa lớp ) ( Lưu trữ )
        GVCN: Nguyễn Văn A                         ( Đổi GVCN ) ( Bỏ GVCN )
        Giáo viên phụ: Lê Văn C · Phạm Thị D       ( Sửa giáo viên phụ )
      Mầm 2 · 3 trẻ · sĩ số 10–25  ⚠ Dưới sĩ số tối thiểu
        GVCN: chưa có                              ( Gán GVCN )
        Giáo viên phụ: chưa có                     ( Sửa giáo viên phụ )
    Khối Chồi · 48–60 tháng
      Chồi 1 · 20 trẻ · tối đa 20 (đã đủ)          ( Sửa lớp ) ( Lưu trữ )
        ...
    Khối Lá · 60–72 tháng
      Lá 1 · 0 trẻ · không giới hạn sĩ số          ( Sửa lớp ) ( Lưu trữ )
        ...
[2] Xếp lớp   [ Tìm theo họ tên ] [ Tất cả | Chưa xếp lớp | Mầm 1 | Mầm 2 | Chồi 1 | Lá 1 ▾ ]
    Họ tên         | Ngày sinh  | Lớp hiện tại | Thao tác
    Nguyễn Văn D   | 12/03/2022 | Chưa xếp     | ( Xếp lớp ▾ )
    Lê Thị E       | 01/01/2021 | Chồi 1       | ( Chuyển lớp ▾ ) ( Gỡ lớp )
[3] Hộp thoại "Giáo viên phụ lớp Mầm 1"
    [ Tìm theo họ tên ]
    ☑ Lê Văn C
    ☑ Phạm Thị D
    ☐ Trần Thị B
    ☐ Nguyễn Văn A   (giáo viên chủ nhiệm của lớp này)
                                                   ( Hủy ) ( Lưu )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Lớp theo khối | 3 khối xếp Mầm, Chồi, Lá với khoảng tuổi của khối, kể cả khối chưa có lớp. Mỗi lớp đang hoạt động: `name`, số trẻ, sĩ số tối thiểu và tối đa (trống là không giới hạn), cảnh báo khi số trẻ dưới sĩ số tối thiểu, `homeroomTeacher.fullName` hoặc "Chưa có", `assistantTeachers[].fullName` theo thứ tự backend trả hoặc "Chưa có". Lớp đã lưu trữ không hiện. Không có nút xóa lớp hay sửa khối (D39 mục 3) | `GET /api/grade-levels`, `GET /api/classes` |
| 2 | Danh sách trẻ | Chỉ `fullName`, `dateOfBirth`, `className` (D45, AC-CLASS-04). Sắp theo tên, ẩn trẻ `[TEST]` (§4.4). Tìm và lọc ở client | `GET /api/class-placements` |
| 3 | Hộp thoại giáo viên phụ | Tài khoản vai trò Giáo viên đang hoạt động, lọc từ `GET /api/users`, tìm ở client. Giáo viên phụ hiện tại đánh dấu sẵn. Giáo viên chủ nhiệm của chính lớp đó có trong danh sách nhưng không chọn được | `PUT /api/classes/{id}/assistant-teachers` (chờ) |
| 4 | Tạo lớp, sửa lớp | Khối (bắt buộc, chọn 1 trong 3; khi sửa thì khóa nếu lớp còn trẻ), Tên lớp (bắt buộc, ≤ 100 ký tự), Sĩ số tối thiểu và tối đa (tùy chọn, số nguyên từ 1, tối thiểu không lớn hơn tối đa) | `POST /api/classes`, `PUT /api/classes/{id}` |

**Hành vi**

1. **Gán hoặc đổi GVCN:** chọn một tài khoản vai trò Giáo viên đang hoạt động (lọc từ
   `GET /api/users`) → `PUT /api/classes/{id}/homeroom-teacher` gửi `{ teacherUserId }`. Giáo viên
   phụ của chính lớp đó có trong danh sách nhưng không chọn được, ghi "(giáo viên phụ của lớp
   này)"; muốn đưa người đó lên làm GVCN thì gỡ khỏi giáo viên phụ trước. Tài khoản chưa có hồ sơ
   giáo viên (chưa qua SCR-ACC-05), không phải Giáo viên, đã bị vô hiệu hóa, đã là GVCN của chính
   lớp đó, hoặc vừa được một Admin khác thêm làm giáo viên phụ của lớp → hiện message của backend.
2. **Bỏ GVCN:** hộp thoại xác nhận → gửi `{ teacherUserId: null }`. Trường này bắt buộc có mặt
   trong body (`[JsonRequired]`); `null` nghĩa là bỏ.
3. **Sửa giáo viên phụ:** đánh dấu hoặc bỏ đánh dấu trong hộp thoại [3] → Lưu → hộp thoại xác
   nhận nêu tên người được thêm và người bị gỡ → `PUT /api/classes/{id}/assistant-teachers` gửi
   `{ teacherUserIds }`. Đây là **toàn bộ** danh sách sau khi sửa, không phải phần thay đổi; bỏ
   hết thì gửi `[]`. Chưa đổi gì thì nút Lưu bị khóa. Một giáo viên được làm giáo viên phụ của
   nhiều lớp, và giáo viên chủ nhiệm lớp này vẫn làm giáo viên phụ được ở lớp khác; hai trường hợp
   này không khóa.
4. Lưu giáo viên phụ thành công → thay lớp đó bằng lớp trong response, báo "Đã cập nhật giáo viên
   phụ lớp Mầm 1.". 409 (tài khoản chưa có hồ sơ giáo viên, đã bị vô hiệu hóa, hoặc vừa được gán làm
   GVCN của lớp) → hiện message của backend, tải lại `GET /api/classes`; danh sách giáo viên phụ cũ
   giữ nguyên. 404 → tải lại.
5. **Xếp hoặc chuyển lớp:** chọn lớp, danh sách lớp nhóm theo khối → `PUT /api/class-placements/{childId}`
   gửi `{ classId }`. Hộp thoại hiện tuổi của trẻ cạnh ngày sinh ("Ngày sinh 05/04/2022 · 56 tháng
   tuổi"), tính ở client từ `dateOfBirth` và ngày hôm nay theo giờ Việt Nam, cùng cách tính với
   backend (số tháng tròn; sinh ngày 31 hay 29/2 thì đủ tháng vào ngày cuối tháng). Mỗi nhóm khối
   ghi "hợp tuổi" hoặc "không hợp tuổi" theo khoảng nửa mở của BR-CLASS-03; lớp thuộc khối không hợp
   tuổi và lớp hiện tại của trẻ bị khóa. Không khối nào hợp tuổi thì hiện cảnh báo "Chưa có lớp nào
   thuộc khối hợp với tuổi của trẻ (N tháng). Hãy tạo lớp ở khối phù hợp, hoặc nhờ Kế toán kiểm tra
   lại ngày sinh trong hồ sơ trẻ." Tuổi ở client chỉ để gợi ý; backend vẫn tự tính từ ngày sinh đã
   lưu. Sai nhóm tuổi → 400, hiện nguyên message của backend (AC-CLASS-03). Ngày sinh của trẻ vừa bị
   Kế toán sửa, lớp vừa đủ sĩ số tối đa hoặc vừa bị lưu trữ → 409, hiện message và tải lại danh
   sách.
6. **Gỡ lớp:** hộp thoại xác nhận → gửi `{ classId: null }`. Lớp dưới sĩ số tối thiểu không chặn
   xếp, chuyển hay gỡ trẻ (AC-CLASS-12).
7. Hộp thoại xác nhận nói rõ hậu quả. Gán hay bỏ GVCN, thêm hay gỡ giáo viên phụ quyết định giáo
   viên đó thấy những trẻ nào: người được thêm thao tác với trẻ lớp đó như GVCN, người bị gỡ mất
   quyền ngay ở thao tác kế tiếp, bản ghi đã tạo vẫn giữ người ghi nhận. Xếp, chuyển hay gỡ lớp
   làm trẻ hiện hoặc mất ngay ở màn hình của giáo viên lớp đó, cả GVCN lẫn giáo viên phụ
   (AUTH-RULE-06).
8. **Tạo lớp:** nút [4] mở form → `POST /api/classes`. Tên trùng lớp khác, kể cả lớp đã lưu trữ →
   409, hiện message (AC-CLASS-07). Thành công → tải lại `GET /api/classes`.
9. **Sửa lớp:** cùng form, điền sẵn → `PUT /api/classes/{id}`. Hạ sĩ số tối đa dưới số trẻ đang
   có, đổi khối khi lớp còn trẻ → 409, hiện message, giá trị cũ giữ nguyên (AC-CLASS-11).
10. **Lưu trữ lớp:** chỉ bật khi lớp không còn trẻ; hộp thoại xác nhận "Lớp sẽ không còn ở danh sách
    xếp lớp và phân công. Giáo viên của lớp bị gỡ. Ảnh hoạt động của lớp vẫn được giữ. Không mở lại
    được." → `POST /api/classes/{id}/archive`. Lớp vừa có trẻ được xếp vào → 409, hiện message, tải
    lại (AC-CLASS-08).

**Xếp nhiều trẻ vào một lớp**

- Danh sách trẻ [2] có ô chọn ở mỗi dòng; chọn nhiều trẻ thì hiện thanh "Đã chọn 5 trẻ · Xếp vào lớp
  ▾". Chọn lớp → hộp thoại xác nhận → `PUT /api/class-placements/batch` gửi `{ classId, childIds }`,
  tối đa 50.
- Hộp thoại hiện tuổi (tháng) dưới tên từng trẻ đã chọn, tính như hành vi 5. Mỗi nhóm khối ghi "hợp
  tuổi cả nhóm" hoặc "N trẻ không hợp tuổi"; khối có trẻ không hợp tuổi thì khóa các lớp của khối đó,
  vì backend sẽ từ chối cả lô. Không khối nào nhận được cả nhóm thì hiện "Không có khối nào chứa
  tuổi của tất cả trẻ đã chọn. Hãy bỏ bớt trẻ khác khối tuổi rồi xếp từng nhóm."
- Tất cả hoặc không: 400 (một trẻ sai tuổi) hay 409 (không đủ chỗ, lớp vừa lưu trữ) → hiện nguyên
  message, không trẻ nào được xếp, giữ lựa chọn để sửa.

**Quy tắc liên quan** — BR-CLASS-03 … BR-CLASS-06; D39 mục 3, D40 mục 1, D45.

### SCR-ADM-04 — Phản ánh của phụ huynh

- **Mục đích:** Ban giám hiệu (Admin) xem phản ánh của phụ huynh, chuyển sang đang xử lý và ghi kết quả.
- **Route:** `/admin/complaints` · **Vai trò:** Admin
- **Yêu cầu:** FR-COMPLAINT-02 · UC-COMPLAINT-02 · AC-COMPLAINT-03, AC-COMPLAINT-04
- **Hiện trạng:** chưa có trang · API có:
  `GET /api/complaints?status=&page=&pageSize=`, `PUT /api/complaints/{id}/handling`

**Bố cục**

```text
Phản ánh của phụ huynh
[1] [ Tất cả ] [ Mới ] [ Đang xử lý ] [ Đã xử lý ]
[2] 16/10/2026 10:20 · Mới
    Trẻ: Nguyễn Văn A · Chồi · Phụ huynh gửi: Trần Thị B
    <nội dung phản ánh>
                          ( Chuyển sang đang xử lý ) ( Ghi kết quả )
    12/10/2026 08:05 · Đã xử lý lúc 14/10/2026 16:30
    Trẻ: Lê Thị E · Chưa xếp lớp · Phụ huynh gửi: Lê Văn F
    <nội dung phản ánh>
    Kết quả: <kết quả xử lý>
[3] ‹ 1 2 3 ›
[4] Hộp thoại "Ghi kết quả xử lý"
    Phản ánh về Nguyễn Văn A, gửi lúc 16/10/2026 10:20
    Kết quả  [                                                 ]  0/2000
    Phụ huynh đọc được nguyên văn kết quả này.
                                     ( Hủy ) ( Đánh dấu đã xử lý )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Lọc trạng thái | Tất cả · Mới · Đang xử lý · Đã xử lý, mặc định Tất cả. Lọc ở server: gửi `status`, bỏ trống khi chọn Tất cả. Đổi bộ lọc thì về trang 1 | `GET /api/complaints` |
| 2 | Danh sách | `createdAtUtc`, `status`, `childFullName`, `className` (`null` → "Chưa xếp lớp"), `submittedByFullName`, `content`; phản ánh đã xử lý thêm `resolvedAtUtc`, `resolution`. Mới nhất trước. Mỗi phản ánh là một thẻ ở mọi cỡ màn hình, vì nội dung dài. Không có id trẻ, người xử lý, hay điểm danh, sức khỏe, sự cố, học phí của trẻ (D40 mục 3, D45) | như trên |
| 3 | Phân trang | `page`, `pageSize` (mặc định 20, tối đa 100), `totalCount` | như trên |
| 4 | Hộp thoại ghi kết quả | Họ tên trẻ, thời điểm gửi. Kết quả bắt buộc, ≤ 2000 ký tự sau khi bỏ khoảng trắng hai đầu, có đếm ký tự | `PUT /api/complaints/{id}/handling` |

**Trạng thái**

- Rỗng khi chọn Tất cả: "Chưa có phản ánh nào của phụ huynh."
- Rỗng do bộ lọc: "Không có phản ánh nào ở trạng thái này."

**Hành vi**

1. **Chuyển sang đang xử lý** chỉ có ở phản ánh Mới: bấm một lần là gửi
   `{ status: "InProgress", resolution: null }`, không qua hộp thoại xác nhận (§4.3).
2. **Ghi kết quả** có ở phản ánh Mới và Đang xử lý: mở hộp thoại [4]. Kiểm tra phía client: "Vui
   lòng nhập kết quả xử lý", "Kết quả xử lý không được vượt quá 2000 ký tự". Bấm "Đánh dấu đã xử
   lý" → hộp thoại xác nhận "<họ tên phụ huynh gửi> sẽ nhận thông báo. Phản ánh đã xử lý không đổi
   được nữa." → gửi `{ status: "Resolved", resolution }`.
3. Thành công → báo đã cập nhật, tải lại danh sách (phản ánh có thể rời khỏi bộ lọc đang chọn).
   409 (một Admin khác vừa xử lý xong phản ánh này) → hiện message, tải lại danh sách. 404 → tải
   lại danh sách. 400 → liệt kê `errors` trong hộp thoại.
4. Phản ánh đã xử lý chỉ để xem, không có nút. Không xóa phản ánh, không có liên kết sang hồ sơ
   hay dữ liệu khác của trẻ.
5. Việc xử lý thật (gặp phụ huynh, làm rõ với giáo viên) làm ngoài hệ thống (BR-COMPLAINT-04). Ô
   Kết quả ghi lại kết quả đó; phụ huynh của trẻ đọc nguyên văn ở SCR-PAR-09.

**Quy tắc liên quan** — BR-COMPLAINT-02, BR-COMPLAINT-03, BR-COMPLAINT-04; D39 mục 18; D40 mục 3, D45.

### SCR-ADM-05 — Thông báo

- **Mục đích:** Ban giám hiệu (Admin) xem thông báo có phản ánh mới của phụ huynh.
- **Route:** `/admin/notifications` · **Vai trò:** Admin
- **Yêu cầu:** FR-NOTI-04 · UC-NOTI-01 · AC-COMPLAINT-01
- **Hiện trạng:** chưa có trang · API có: `GET /api/notifications?page=&pageSize=` (Phụ huynh, Y tế
  và Admin dùng chung)

**Bố cục**

```text
[1] 16/10/2026 10:20  <message do backend soạn: họ tên phụ huynh, họ tên trẻ>
    15/10/2026 14:02  <message>
    ...
[2] ‹ 1 2 3 ›                                    ( Mở danh sách phản ánh › )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Danh sách thông báo | `message` nguyên văn, `createdAtUtc`; mới nhất trước | `GET /api/notifications` |
| 2 | Phân trang | `page`, `pageSize` (mặc định 20, tối đa 100), `totalCount` | như trên |

**Trạng thái** — rỗng: "Chưa có thông báo nào."

**Hành vi**

- Admin chỉ nhận thông báo phản ánh mới. Nội dung ghi họ tên phụ huynh và họ tên trẻ, không chép
  nội dung phản ánh (D39 mục 6).
- Không có đã đọc hay chưa đọc, không xóa thông báo (D25).
- Thông báo không có id phản ánh, nên chưa mở thẳng được phản ánh đó; nút "Mở danh sách phản ánh"
  chỉ sang SCR-ADM-04 (§11 mục 2).

**Quy tắc liên quan** — D25, D39 mục 6, 18.


### SCR-ADM-06 — Vắng không phép cần xử lý

- **Mục đích:** Ban giám hiệu thấy ngay trong ngày trẻ vắng không phép mà giáo viên không liên lạc được với người đón, hoặc chưa liên hệ sau 10:00.
- **Route:** `/admin/absences` · **Vai trò:** Admin
- **Yêu cầu:** FR-ATT-04 · UC-ATT-04 · AC-ATT-13, AC-ATT-14
- **Hiện trạng:** chưa có trang · API sắp có: `GET /api/absence-escalations/today`

**Bố cục**

```text
Vắng không phép cần xử lý · hôm nay 08/12/2026
[1] Nguyễn Văn A · Mầm 1 · Không liên lạc được
      08:15 Không liên lạc được — Trần Thị E
      09:40 Không liên lạc được — Trần Thị E: "Hai số đều không nghe máy"
    Lê Thị B · Chồi 2 · Chưa liên hệ
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Danh sách | Họ tên trẻ, tên lớp, kết quả sau cùng, các lần liên hệ (giờ, kết quả, ghi chú, họ tên giáo viên). Không có id trẻ, người đón hay dữ liệu khác (D40 mục 3, D45) | `GET /api/absence-escalations/today` |

**Trạng thái** — rỗng: "Không có trẻ vắng không phép nào cần xử lý."

**Hành vi** — chỉ xem, không có nút. Việc xử lý tiếp làm ngoài hệ thống (D39 mục 15). Menu SCR-ADM-06
có số đếm; thông báo "không liên lạc được" ở SCR-ADM-05 mở trang này.

**Quy tắc liên quan** — BR-ATTENDANCE-08; D39 mục 20, D40 mục 3.

---

## 7. Giáo viên

Mọi màn hình giáo viên lấy trẻ của lớp từ `GET /api/homeroom-children` (`id`, `fullName`,
`healthNotes`). Backend đã lọc theo lớp giáo viên phụ trách, tức lớp mình chủ nhiệm hoặc làm giáo
viên phụ (BR-CLASS-04), nên giao diện không gửi id lớp. Một giáo viên có thể phụ trách nhiều lớp;
khi đó danh sách gộp trẻ của mọi lớp đó. Giáo viên phụ dùng đúng các màn hình như giáo viên chủ
nhiệm; phạm vi của giáo viên phụ chờ thẻ `[KT] Mở phạm vi giáo viên cho giáo viên phụ`, giao diện
không phải sửa gì. Danh sách rỗng → câu ở §2.3.

### SCR-TCH-01 — Điểm danh vào lớp

- **Mục đích:** Giáo viên ghi trẻ có mặt hay vắng cho cả lớp mình phụ trách mỗi sáng, và thấy ngay trẻ nào có lưu ý sức khỏe.
- **Route:** `/teacher/attendance` (`/teacher` chuyển tiếp tới đây) · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-ATT-01, FR-HEALTH-07 · UC-ATT-01, UC-HEALTH-06 · AC-ATT-01, AC-ATT-02,
  AC-ATT-05, AC-ATT-06, AC-ATT-07, AC-ATT-10, AC-HEALTH-16
- **Hiện trạng:** đã làm · API có: `GET /api/homeroom-children`,
  `GET /api/attendances?date=<hôm nay>`, `POST /api/attendances`

**Bố cục**

```text
Điểm danh vào lớp — Thứ Sáu, 16/10/2026         [1] Đã điểm danh 12/20   ( Làm mới )
[2] ( Tổng sĩ số 20 ) ( Có mặt 10 ) ( Vắng có phép 1 ) ( Vắng không phép 1 ) ( Chưa điểm danh 8 )
[3] [ Tìm theo tên trẻ                     ]
[4] ⚠ Nguyễn Văn A                ( Có mặt ) ( Vắng có phép ) ( Vắng không phép )
      Trần Thị B                  ✓ Có mặt · 07:42
      Lê Văn C                    Vắng có phép · 07:55
    ⚠ Phạm Thị D                  ( Có mặt ) ( Vắng có phép ) ( Vắng không phép )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Ngày và tiến độ | Ngày hôm nay theo giờ Việt Nam; số trẻ đã điểm danh trên tổng số trẻ. Nút "Làm mới" tính lại "hôm nay" rồi tải lại danh sách lớp và điểm danh, cho trường hợp giáo viên khác vừa điểm danh trên máy khác | — |
| 2 | Đếm theo trạng thái | Số trẻ theo từng trạng thái và số trẻ chưa điểm danh. Bấm một ô thì lọc danh sách theo ô đó, "Tổng sĩ số" bỏ lọc. Cuối buổi, lọc "Chưa điểm danh" để chốt sổ những trẻ còn lại. Dưới `sm` thu thành hàng nhãn nhỏ để danh sách trẻ hiện ngay trên điện thoại | — |
| 3 | Tìm trẻ | Theo họ tên, không phân biệt hoa thường và dấu; lọc ở client. Dùng khi trẻ đến lớp và giáo viên cần tìm nhanh tên trong lớp đông | — |
| 4 | Danh sách trẻ | Họ tên. Trẻ có `healthNotes` khác `null` được đánh dấu nổi bật (biểu tượng ⚠ hoặc màu); bấm vào thì mở nội dung lưu ý, chỉ đọc. Trẻ đã có bản ghi hôm nay hiện trạng thái và giờ ghi nhận | `GET /api/homeroom-children`, `GET /api/attendances?date=` |

**Trạng thái** — lọc không ra: "Không có trẻ nào khớp với bộ lọc đang chọn.", kèm nút "Xóa bộ
lọc".

**Hành vi**

1. Mỗi trẻ chưa điểm danh có ba nút trạng thái.
2. **Có mặt** bấm một lần là ghi, không hỏi lại. Đây là thao tác lặp lại cho cả lớp mỗi sáng, lúc
   trẻ lần lượt đến và giáo viên vừa bấm vừa đón trẻ (NFR-USE-04).
3. **Vắng có phép** và **Vắng không phép** mở `ConfirmDialog` ghi tên trẻ, trạng thái sắp ghi và
   hậu quả: bản ghi không sửa được, và trẻ vắng không có nút giao trẻ ở SCR-TCH-04. Trẻ vắng thường
   được ghi một lượt lúc chốt sổ (D23), mỗi ngày vài trẻ, nên thêm một bước không làm chậm buổi
   sáng. Ngược lại, ghi nhầm "vắng" cho một trẻ đang ở lớp thì chiều hôm đó không giao trẻ được
   trên hệ thống.
4. Ghi → `POST /api/attendances` gửi `{ childId, status }`. Không gửi ngày giờ: server tự đặt
   (D23, AC-ATT-10). Đang gửi thì khóa mọi nút điểm danh, nút vừa bấm hiện vòng quay.
5. Thành công → dòng của trẻ chuyển ngay sang đã điểm danh, ba nút biến mất, không chờ tải lại.
6. 409 (trẻ đã được điểm danh, ví dụ ở máy khác) → hiện message, tải lại điểm danh hôm nay. 404
   (trẻ vừa bị chuyển khỏi lớp) → hiện message, tải lại danh sách lớp. Không rẽ nhánh theo mã
   lỗi: lỗi nào cũng tải lại cả hai.
7. Không có nút sửa hay xóa: bản ghi điểm danh không sửa được sau khi tạo (BR-ATTENDANCE-04).
   Không có trạng thái "Đi muộn" (D23).
8. Không có ô lọc theo lưu ý sức khỏe: xem lưu ý của cả lớp ở SCR-TCH-05.

**Điểm danh cả lớp và cảnh báo dị ứng**

- Danh sách mặc định mọi trẻ chưa điểm danh là "Có mặt"; giáo viên chỉ đổi trẻ vắng rồi bấm "Lưu
  điểm danh" một lần → `POST /api/attendances/batch` gửi `{ items: [{ childId, status }] }`. Kết
  quả hiện theo từng trẻ; trẻ đã điểm danh trước đó báo "đã điểm danh", giữ nguyên.
- Lưu có trẻ vắng không phép thì hiện thông báo "Phụ huynh đã được báo. Liên hệ người đón ở mục
  Vắng không phép cần liên hệ." kèm liên kết SCR-TCH-07.
- Trẻ có cảnh báo dị ứng hôm nay chưa xác nhận có nhãn đỏ "Dị ứng: <tên dị nguyên>" cạnh tên, bấm
  vào mở SCR-TCH-05.

**Quy tắc liên quan** — BR-ATTENDANCE-04; D23, D40 mục 2.

### SCR-TCH-02 — Lịch sử điểm danh lớp

- **Mục đích:** Giáo viên xem lại điểm danh của cả lớp trong một ngày, hoặc của một trẻ qua các ngày; chỉ xem.
- **Route:** `/teacher/attendance-history` · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-ATT-03 · UC-ATT-03 · AC-ATT-08, AC-ATT-09
- **Hiện trạng:** đã làm · API có: `GET /api/attendances?childId=&date=&classId=`,
  `GET /api/homeroom-children`

**Bố cục**

```text
[1] Xem theo:  (•) Ngày [ 16/10/2026 ] ( Hôm nay ) ( Hôm qua )    ( ) Trẻ [ Chọn trẻ ▾ ]
[2] ( Tổng 20 ) ( Có mặt 18 ) ( Vắng có phép 1 ) ( Vắng không phép 1 )
[3] [ Tìm theo tên trẻ                ]                           chỉ khi xem theo ngày
[4] Ngày        | Trẻ           | Trạng thái     | Giờ ghi nhận
    16/10/2026  | Nguyễn Văn A  | Có mặt         | 07:42
    16/10/2026  | Trần Thị B    | Vắng có phép   | 07:55
[5] ‹ 1 2 3 ›                                                     chỉ khi xem theo trẻ
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn cách xem | Một ngày (mặc định hôm nay, có nút "Hôm nay", "Hôm qua", không chọn được ngày sau hôm nay) hoặc một trẻ trong lớp. Đổi ô ngày hay ô trẻ thì tự chuyển sang cách xem đó | `GET /api/homeroom-children` |
| 2 | Đếm theo trạng thái | Số bản ghi theo từng trạng thái trong kết quả; bấm một ô thì lọc bảng theo trạng thái đó, "Tổng" bỏ lọc. Xem theo trẻ thì đây là số buổi có mặt, vắng có phép, vắng không phép của trẻ, dùng khi trao đổi với phụ huynh. Không có tỷ lệ có mặt (Hành vi 5) | — |
| 3 | Tìm trẻ | Chỉ khi xem theo ngày. Theo họ tên, không phân biệt hoa thường và dấu; lọc ở client | — |
| 4 | Kết quả | `attendanceDate`, `childFullName`, `status`, `checkInTimeUtc`; ngày mới nhất trước (thứ tự của backend) | `GET /api/attendances` |
| 5 | Phân trang | Chỉ khi xem theo trẻ: 20 bản ghi một trang, khoảng một tháng đi học. Xem theo ngày thì cả lớp nằm trên một trang để giáo viên nhìn hết lớp một lượt | — |

**Trạng thái**

- Xem theo trẻ mà chưa chọn trẻ: "Chọn một trẻ trong lớp để xem lịch sử điểm danh của trẻ đó.";
  chưa gọi API.
- Rỗng: "Không có bản ghi điểm danh nào cho lựa chọn này."
- Lọc không ra: "Không có bản ghi nào khớp với bộ lọc đang chọn.", kèm nút "Xóa bộ lọc".

**Hành vi**

1. Luôn gửi đúng một trong hai tham số `date` hoặc `childId`; thiếu cả hai thì backend trả 400.
2. Không có ô chọn lớp và không gửi `classId`, vì chưa có API trả danh sách lớp của giáo viên.
3. Trẻ ngoài lớp (ví dụ vừa bị chuyển lớp) → 404, hiện message.
4. Chỉ xem, không sửa, không xóa (BR-ATTENDANCE-04).
5. Không hiện tỷ lệ có mặt. Xem theo ngày mà lớp chưa điểm danh hết thì chia cho số bản ghi sẽ ra
   số sai (5/20 trẻ đã điểm danh, cả 5 có mặt → 100%). Tỷ lệ có mặt là chỉ số của SCR-ADM-01
   (FR-DASH-03), chỉ đếm `Present` (D23).

**Quy tắc liên quan** — BR-ATTENDANCE-04; D40 mục 2.

### SCR-TCH-03 — Sức khỏe nhanh và sự cố

- **Mục đích:** Giáo viên ghi tình trạng sức khỏe trong ngày và ghi sự cố xảy ra với một trẻ trong lớp, để phụ huynh (và Y tế khi có sự cố) được báo.
- **Route:** `/teacher/quick-health` · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-HEALTH-01, FR-INCIDENT-01, FR-INCIDENT-02 · UC-HEALTH-01, UC-INCIDENT-01 ·
  AC-HEALTH-01, AC-HEALTH-05, AC-HEALTH-06, AC-INCIDENT-01, AC-INCIDENT-02, AC-INCIDENT-03,
  AC-INCIDENT-05, AC-INCIDENT-06, AC-NOTI-04
- **Hiện trạng:** đã làm · API có: `GET /api/homeroom-children`, `POST /api/quick-health-statuses`,
  `POST /api/incidents`, `POST /api/incidents/{id}/photos`

**Bố cục**

```text
[1] ( Sức khỏe nhanh ) ( Ghi sự cố )
[2] Trẻ [ Chọn trẻ trong lớp ▾ ]   ⚠ Có lưu ý sức khỏe — xem
──── thẻ Sức khỏe nhanh ────
[3] Tâm trạng [ Chọn ▾ ]    Nhiệt độ [      ] °C (không bắt buộc)
    Ghi chú   [                                        ]  0/1000
                                                           ( Lưu )
──── thẻ Ghi sự cố ────
[4] Thời điểm xảy ra [ 16/10/2026 10:15 ]
    Mô tả [                                            ]
    Ảnh (không bắt buộc) [ Chọn ảnh ]  tối đa 5 ảnh, mỗi ảnh ≤ 5 MB, JPEG/PNG
    Sơ cứu, gọi cấp cứu và gọi phụ huynh làm theo quy trình của trường trước khi ghi.
                                                           ( Lưu sự cố )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Hai thẻ | Sức khỏe nhanh, Ghi sự cố | — |
| 2 | Chọn trẻ | Trẻ của lớp; nhắc lưu ý sức khỏe như SCR-TCH-01 | `GET /api/homeroom-children` |
| 3 | Form sức khỏe nhanh | Tâm trạng: 4 giá trị (nhãn ở §4.4), không chọn sẵn. Nhiệt độ: không bắt buộc, 30–45 °C, tối đa 1 chữ số thập phân. Ghi chú: bắt buộc, ≤ 1000 ký tự, có đếm ký tự | `POST /api/quick-health-statuses` |
| 4 | Form sự cố | Thời điểm xảy ra: bắt buộc, ngày và giờ theo giờ Việt Nam, không được sau thời điểm hiện tại, không giới hạn phía quá khứ. Mô tả: bắt buộc, ≤ 1000 ký tự sau khi bỏ khoảng trắng hai đầu, có đếm ký tự. Ảnh: theo §4.4 | `POST /api/incidents`, rồi `POST /api/incidents/{id}/photos` |

**Hành vi**

1. **Lưu sức khỏe nhanh** → gửi `{ childId, mood, temperatureCelsius, notes }`; không nhập nhiệt độ
   thì gửi `null`. Thành công → xóa form, giữ trẻ đang chọn, báo đã lưu. Phụ huynh của trẻ nhận
   thông báo; Y tế không nhận (AC-NOTI-04).
2. **Lưu sự cố** → gửi `{ childId, occurredAtUtc, description }`. `occurredAtUtc` là thời điểm giáo
   viên chọn theo giờ Việt Nam, gửi dạng chuỗi có múi giờ (`2026-10-16T10:15:00+07:00`, hoặc bản UTC
   có `Z`); chuỗi không có múi giờ hay thời điểm sau hiện tại quá 5 phút thì backend trả 400 (D39
   mục 17). Chặn thời điểm trong tương lai ngay ở client. Thành công (201) → gửi ảnh nếu có (bước
   3), rồi xóa form, giữ trẻ đang chọn, báo đã lưu. Trẻ không còn thuộc lớp mình → 404, hiện message.
   Phụ huynh của trẻ và mọi tài khoản Y tế đang hoạt động nhận cùng một thông báo: họ tên trẻ, thời
   điểm xảy ra theo giờ Việt Nam và mô tả, không ghi lớp (D39 mục 6). Một sự việc ảnh hưởng nhiều trẻ
   thì ghi mỗi trẻ một sự cố (D39 mục 15).
3. **Ảnh sự cố** không bắt buộc (AC-INCIDENT-03). Lưu sự cố xong mới gửi ảnh:
   `POST /api/incidents/{id}/photos` với `id` vừa nhận, dạng `multipart/form-data`, 1–5 ảnh ở
   trường `photos`; đặt `Content-Type` như SCR-PAR-04 hành vi 3. Thành công (201) trả sự cố kèm mọi
   ảnh đã đính. Gửi ảnh lỗi thì sự cố vẫn đã lưu: cho gửi lại ảnh vào đúng sự cố đó, không tạo sự
   cố mới. Đính thêm vào sự cố đã lưu từ trước còn mở (§11 mục 3). Kiểm tra phía client theo §4.4;
   vi phạm thì không gửi và báo lỗi ngay ở ô ảnh. Backend từ chối thì không lưu file nào
   (AC-INCIDENT-06).
4. Không sửa, không xóa sau khi lưu. Màn hình không có danh sách bản ghi cũ: giáo viên không xem
   lịch sử sức khỏe gộp (FR-HEALTH-04 chỉ dành cho Y tế).

**Ghi sức khỏe nhanh cho cả lớp**

- Nút "Ghi cho cả lớp" mở bảng: mỗi trẻ một dòng với tâm trạng, nhiệt độ, ghi chú (bắt buộc). Chỉ
  gửi những dòng đã nhập → `POST /api/quick-health-statuses/batch`, tối đa 50 dòng.
- 400 → đánh dấu đỏ đúng dòng theo `errors` (`items[3].notes`); không dòng nào được lưu cho tới khi
  sửa hết. Thành công → báo số bản ghi đã lưu.

**Quy tắc liên quan** — BR-HEALTH-*, BR-INCIDENT-*; D39 mục 1, 5, 6, 15, 17; D22, D53.

### SCR-TCH-04 — Đón về

- **Mục đích:** Giáo viên xác minh người đến đón với người phụ huynh đã đăng ký, rồi ghi nhận giao trẻ cuối ngày.
- **Route:** `/teacher/pickup` · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-PICKUP-01, FR-PICKUP-02 · UC-PICKUP-01 · AC-PICKUP-01, AC-PICKUP-02,
  AC-PICKUP-04, AC-PICKUP-05, AC-PICKUP-06, AC-PICKUP-09, AC-PICKUP-14, AC-PICKUP-16
- **Hiện trạng:** đã làm · API có: `GET /api/homeroom-children`, `GET /api/attendances?date=`,
  `GET /api/pickups?date=`, `GET /api/homeroom-children/{childId}/pickup-persons`,
  `POST /api/pickups`

**Bố cục**

```text
Đón về — 16/10/2026                                  [1] Đã đón 8/18 trẻ có mặt
[2] Nguyễn Văn A   Có mặt           ( Xác minh người đón › )
    Trần Thị B     Đã đón 16:35 · Nguyễn Thị C · Người đón chính
    Lê Văn D       Vắng có phép     — không giao trẻ
    Phạm Văn E     Chưa điểm danh   — không giao trẻ
──── Khi mở "Xác minh người đón" của Nguyễn Văn A ────
[3] Người đón chính                         [4] Người dự phòng
    [ ảnh khuôn mặt ]                           [ ảnh khuôn mặt ]
    Nguyễn Thị C · Mẹ                           Nguyễn Văn F · Bác
    SĐT 0901234567                              SĐT 0912345678
    CCCD 079123456789                           CCCD 079987654321
    ( Giao cho người này )                      ( Giao cho người này )
[5] ( Người khác đến đón — đã gọi xác nhận )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Ngày và tiến độ | Hôm nay; số trẻ đã đón trên số trẻ có mặt | — |
| 2 | Danh sách trẻ hôm nay | Ghép danh sách lớp với điểm danh hôm nay và lượt đón hôm nay theo `childId`; `date` là hôm nay theo giờ Việt Nam (thiếu `date` → 400). Trẻ đã đón hiện giờ đón (`pickupTimeUtc`), `pickerFullName`, cách đón (`pickupMethod`) | `GET /api/homeroom-children`, `GET /api/attendances?date=`, `GET /api/pickups?date=` |
| 3, 4 | Người đón chính, người dự phòng | Người chính (`priority` 1) trước, dự phòng (`priority` 2) sau; mỗi người `id`, `fullName`, `relationship`, `phoneNumber`, `citizenIdNumber`, `facePhotoUrl` (URL ký 60 phút). Gọi khi mở khung xác minh của một trẻ | `GET /api/homeroom-children/{childId}/pickup-persons` |
| 5 | Người khác đến đón | Mở form xác nhận qua điện thoại | `POST /api/pickups` |

**Hành vi**

1. Chỉ trẻ Có mặt và chưa được đón mới có nút "Xác minh người đón". Trẻ đã đón không giao lần nữa
   (BR-PICKUP-06). Trẻ vắng hoặc chưa điểm danh không có nút (backend trả 409 nếu bị gọi thẳng —
   AC-PICKUP-16).
2. Khung xác minh luôn hiện người đón chính trước, người dự phòng sau; giao diện là nơi bảo đảm thứ
   tự ưu tiên (D39 mục 11). Giáo viên so mặt người đến đón với ảnh bằng mắt; hệ thống không nhận
   diện khuôn mặt (D24).
3. **Khớp một người** → "Giao cho người này" → `POST /api/pickups` gửi
   `{ childId, pickupMethod, pickupPersonId }`, trong đó `pickupMethod` là `Primary` hoặc `Backup`
   theo `priority` của người đó. Không gửi `pickerFullName`: backend chép họ tên từ người đã đăng
   ký. Không có `ConfirmDialog` sau nút này: mở khung xác minh, so mặt rồi chọn đúng người đã là
   bước kiểm tra (§4.3).
4. **Không khớp ai** → giáo viên tự gọi người đón chính bằng điện thoại của mình; người chính không
   nghe máy thì gọi người dự phòng. Hệ thống không gọi điện, chỉ hiện số (D24).
   - Một trong hai người xác nhận → bấm [5], nhập họ tên người đến đón (bắt buộc, ≤ 100 ký tự), chọn
     ai đã đồng ý (người chính hoặc người dự phòng) → gửi `{ childId, pickupMethod:
     "PhoneConfirmed", pickupPersonId: <người đã xác nhận>, pickerFullName }`.
   - Không ai xác nhận → không giao trẻ, không tạo bản ghi (D39 mục 11).
5. Không có nút "Phụ huynh trực tiếp đón". Phụ huynh muốn tự đón thì đăng ký chính mình làm người
   đón ở SCR-PAR-04.
6. Trẻ chưa có người đón chính (API người đón trả danh sách rỗng) → khung xác minh ghi "Phụ huynh
   chưa đăng ký người đón chính", không có nút giao trẻ (backend trả 409 — AC-PICKUP-14).
7. Ghi thành công → dòng của trẻ chuyển sang đã đón. 409 (đã được đón ở máy khác, trẻ vắng, cách
   đón không khớp người được chọn) → hiện message, tải lại. 404 (người đón không thuộc trẻ này, hoặc
   trẻ không còn thuộc lớp mình) → hiện message.
8. Ảnh tải lỗi (URL hết hạn) thì gọi lại `GET /api/homeroom-children/{childId}/pickup-persons` để
   nhận URL mới; không có endpoint xin URL riêng cho từng ảnh (D53). Số CCCD và số điện thoại không
   ghi ra `console`.

**Quy tắc liên quan** — BR-PICKUP-04..07; D24, D39 mục 11, D53.

### SCR-TCH-05 — Lưu ý sức khỏe của lớp

- **Mục đích:** Giáo viên đọc lưu ý sức khỏe của cả lớp (dị ứng, bệnh nền) trước giờ ăn hay giờ hoạt động.
- **Route:** `/teacher/class-health-notes` · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-HEALTH-07 · UC-HEALTH-06 · AC-HEALTH-16, AC-HEALTH-17
- **Hiện trạng:** khung · API có: `GET /api/homeroom-children`,
  `GET /api/homeroom-children/{childId}`

**Bố cục**

```text
[1] ⚠ Nguyễn Văn A
      Dị ứng hải sản và sữa bò.
      Không dùng thuốc có ibuprofen.
    ⚠ Phạm Thị D
      Hen suyễn, mang theo bình xịt.
      Trần Thị B — Không có lưu ý
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Danh sách trẻ và lưu ý | `fullName`, `healthNotes`; trẻ có lưu ý được đánh dấu nổi bật; `null` → "Không có lưu ý" | `GET /api/homeroom-children` |

**Hành vi**

- Chỉ xem, không sửa; Y tế sửa ở SCR-MED-03. Lưu ý hiển thị dạng văn bản thuần, giữ xuống dòng.
- Cùng dữ liệu với phần đánh dấu ở SCR-TCH-01. Màn hình này để giáo viên đọc trước giờ ăn hay giờ
  hoạt động (FR-HEALTH-07).

**Cảnh báo dị ứng hôm nay (FR-HEALTH-09)**

```text
Cảnh báo dị ứng hôm nay · Thứ Ba 08/12/2026
Thực đơn: Cháo sữa, trứng hấp
  ● Nguyễn Văn A   Sữa bò, Trứng      Chưa xác nhận   ( Đã kiểm tra phần ăn )
  ✓ Lê Thị B       Trứng              Đã xác nhận · Trần Thị C · 10:42
```

- Dữ liệu: `GET /api/homeroom-allergy-warnings`. Trẻ chưa xác nhận xếp trước, nền đỏ nhạt; không có
  cảnh báo thì hiện "Hôm nay không có trẻ nào trùng dị nguyên với thực đơn."
- Nút "Đã kiểm tra phần ăn" → hộp thoại xác nhận "Bạn xác nhận đã kiểm tra phần ăn của <họ tên>,
  không có <dị nguyên>?" → `POST /api/allergy-acknowledgements` gửi `{ childId }`. 409 (thực đơn vừa
  đổi, trẻ không còn cảnh báo) → hiện message, tải lại.
- Thực đơn bị sửa sau khi đã xác nhận thì trẻ về "Chưa xác nhận" ở lần tải tiếp; trang tự tải lại
  mỗi 5 phút khi đang mở.
- Mỗi trẻ trong danh sách lưu ý có thêm dòng dị nguyên (`GET /api/children/{childId}/allergens`)
  cạnh lưu ý văn bản.

**Quy tắc liên quan** — BR-HEALTH-*; D39 mục 14, D45.

### SCR-TCH-06 — Ảnh hoạt động

- **Mục đích:** Giáo viên chia sẻ ảnh hoạt động của lớp mình phụ trách cho phụ huynh.
- **Route:** `/teacher/class-activities` · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-MEDIA-01 · UC-MEDIA-01 · AC-MEDIA-01, AC-MEDIA-03, AC-MEDIA-05
- **Hiện trạng:** khung · API có: `GET /api/homeroom-classes`, `POST /api/classes/{classId}/activity-photos`

**Bố cục**

```text
Chia sẻ ảnh hoạt động cho lớp
[1] Lớp [ Chồi ▾ ]
[2] ( Chọn ảnh )   tối đa 5 ảnh một lần, mỗi ảnh ≤ 5 MB, JPEG/PNG
[3] [ảnh ✕] [ảnh ✕] [ảnh ✕]
                                                           ( Chia sẻ )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn lớp | `id`, `name` các lớp mình phụ trách (chủ nhiệm hoặc giáo viên phụ), theo thứ tự API trả; chỉ có một lớp thì chọn sẵn | `GET /api/homeroom-classes` |
| 2 | Chọn ảnh | `accept="image/jpeg,image/png"`, chọn được nhiều ảnh | — |
| 3 | Xem trước | Ảnh đã chọn, bỏ được từng ảnh | — |

**Trạng thái** — rỗng (chưa phụ trách lớp nào): câu rỗng của mọi màn hình `TCH` ở §2.3, ẩn vùng 2
và 3.

**Hành vi**

1. Kiểm tra phía client theo §4.4 trước khi bật nút Chia sẻ; chưa chọn lớp hoặc chưa có ảnh thì nút
   tắt.
2. Chia sẻ → `POST /api/classes/{classId}/activity-photos`, multipart, các ảnh ở trường `photos`.
   201 → xóa ảnh đã chọn, giữ lớp đang chọn, báo đã chia sẻ; phụ huynh của các trẻ trong lớp nhận
   thông báo. 400 → hiện message của backend, giữ ảnh đã chọn. 404 (lớp không còn thuộc phạm vi)
   → hiện message và tải lại danh sách lớp. 413 → báo ảnh vượt dung lượng cho phép.
3. Không có thư viện ảnh đã chia sẻ: giáo viên chỉ có quyền Tạo (`user-roles.md` §7), response 201
   không dùng để hiện lại ảnh.

**Quy tắc liên quan** — BR-MEDIA-*; D22, D39 mục 5, 6.


### SCR-TCH-07 — Vắng không phép cần liên hệ

- **Mục đích:** Giáo viên gọi người đón của trẻ vắng không phép hôm nay và ghi kết quả từng lần gọi.
- **Route:** `/teacher/absences` · **Vai trò:** Giáo viên
- **Yêu cầu:** FR-ATT-04 · UC-ATT-04 · AC-ATT-12 … AC-ATT-15
- **Hiện trạng:** chưa có trang · API sắp có: `GET /api/absence-follow-ups/today`,
  `POST /api/attendances/{id}/follow-ups`

**Bố cục**

```text
Vắng không phép hôm nay · 2 trẻ
[1] Nguyễn Văn A · Chưa liên hệ
    Người đón chính: Trần Thị B (Mẹ) · 0901 234 567
    Người dự phòng:  Nguyễn Văn C (Bố) · 0912 345 678
    ( Đã liên lạc được ) ( Không liên lạc được )
    Lê Thị D · Không liên lạc được · 08:15 bởi Trần Thị E
    ...
[2] Hộp thoại "Đã liên lạc được"
    Ghi chú [                              ] 0/500  (bắt buộc)
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Danh sách trẻ | Họ tên trẻ, kết quả sau cùng, người đón chính rồi dự phòng (họ tên, mối liên hệ, số điện thoại bấm được để gọi), các lần liên hệ (kết quả, ghi chú, giáo viên, giờ). Không có CCCD, ảnh khuôn mặt (D45) | `GET /api/absence-follow-ups/today` |
| 2 | Ghi kết quả | `Reached` cần ghi chú ≤ 500 ký tự; `Unreachable` ghi chú tùy chọn | `POST /api/attendances/{id}/follow-ups` |

**Trạng thái** — rỗng: "Hôm nay không có trẻ nào vắng không phép."

**Hành vi**

1. Trẻ chưa liên hệ xếp trước; menu SCR-TCH-07 có số đếm trẻ chưa liên hệ.
2. "Không liên lạc được" → hộp thoại xác nhận "Ban giám hiệu sẽ nhận thông báo." → gửi. Gọi lại
   được thì ghi thêm "Đã liên lạc được"; kết quả theo lần sau cùng.
3. 409 (bản điểm danh không còn là vắng không phép của hôm nay) → hiện message, tải lại. Lần đã ghi
   không sửa, không xóa.

**Quy tắc liên quan** — BR-ATTENDANCE-07, BR-ATTENDANCE-08; D24, D39 mục 20, D45.

---

## 8. Y tế

Y tế xem trẻ toàn trường, không bị giới hạn theo lớp (D43 mục 2), nhưng không thấy lớp hay điểm
danh của trẻ (D40 mục 3, D45). SCR-MED-01, SCR-MED-02 và SCR-MED-03 cùng cần một ô chọn trẻ toàn
trường, tìm theo họ tên. Danh sách lấy từ `GET /api/school-children`: trẻ toàn trường kể cả trẻ chưa
xếp lớp, xếp theo họ tên, không phân trang; mỗi trẻ có `id`, `fullName`, `dateOfBirth`,
`healthNotes` (`null` khi không có lưu ý), không kèm lớp. Ô chọn sắp lại theo tên (§4.4), lọc theo
họ tên ở client và hiện ngày sinh cạnh họ tên để phân biệt trẻ trùng tên.

### SCR-MED-01 — Chiều cao, cân nặng

- **Mục đích:** Y tế ghi chiều cao, cân nặng của một trẻ và xem các lần đo trước.
- **Route:** `/medical/health` (`/medical` chuyển tiếp tới đây) · **Vai trò:** Y tế
- **Yêu cầu:** FR-HEALTH-02, FR-HEALTH-03 · UC-HEALTH-02 · AC-HEALTH-02, AC-HEALTH-03,
  AC-HEALTH-07, AC-HEALTH-09
- **Hiện trạng:** đã làm · API có: `GET /api/school-children`,
  `GET`/`POST /api/children/{childId}/growth-measurements`

**Bố cục**

```text
[1] Trẻ [ Tìm theo họ tên ▾ ]
[2] Số đo mới   Chiều cao [      ] cm    Cân nặng [      ] kg     ( Lưu )
[3] Lịch sử số đo
    Thời điểm đo      | Chiều cao | Cân nặng
    16/10/2026 09:10  | 102,5 cm  | 16,2 kg
    15/09/2026 09:05  | —         | 15,8 kg
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn trẻ | Toàn trường (mở đầu §8) | `GET /api/school-children` |
| 2 | Form số đo | Chiều cao lớn hơn 0 và ≤ 200 cm, cân nặng lớn hơn 0 và ≤ 100 kg, mỗi số tối đa 2 chữ số thập phân (D51); phải có ít nhất một trong hai, ô để trống gửi `null`. Không có ô thời điểm | `POST /api/children/{childId}/growth-measurements` |
| 3 | Lịch sử số đo của trẻ | `measuredAtUtc`, `heightCm`, `weightKg` (`null` hiện "—"); mới nhất trước | `GET /api/children/{childId}/growth-measurements` |

**Hành vi**

1. Cả hai ô trống → báo lỗi ngay ở client, không gửi (AC-HEALTH-07).
2. Lưu → gửi `{ heightCm, weightKg }`. Thành công (201) → làm mới lịch sử, xóa form. Thời điểm đo
   là giờ server lúc lưu, không nhập bù số đo của ngày trước (D40 mục 4); người ghi nhận do server
   lấy từ phiên (AC-HEALTH-09). Trẻ không còn tồn tại → 404, tải lại danh sách trẻ.
3. Không có lịch đo, không nhắc hạn (D40 mục 4). Số đo không sinh thông báo. Không sửa, không xóa.

**Quy tắc liên quan** — BR-HEALTH-02, BR-HEALTH-03, BR-HEALTH-05; D40 mục 4, D44 mục 2, D51.

### SCR-MED-02 — Lịch sử sức khỏe và sự cố

- **Mục đích:** Y tế xem sự cố, sức khỏe nhanh và số đo của một trẻ trên cùng một dòng thời gian.
- **Route:** `/medical/history` · **Vai trò:** Y tế
- **Yêu cầu:** FR-HEALTH-04 · UC-HEALTH-03 · AC-HEALTH-04, AC-HEALTH-08, AC-HEALTH-18, AC-INCIDENT-04
- **Hiện trạng:** đã làm · API có: `GET /api/school-children` (chọn trẻ, lưu ý),
  `GET /api/school-children/{childId}/health-history` (dòng thời gian), `GET /api/incidents/{id}`
  (ảnh của một sự cố)

**Bố cục**

```text
[1] Trẻ [ Tìm theo họ tên ▾ ]
[2] Lưu ý sức khỏe: Dị ứng hải sản và sữa bò.                ( Sửa lưu ý › )
[3] Dòng thời gian (mới nhất trước)
    [Sự cố]          16/10/2026 10:15  Ngã ở sân chơi, trầy đầu gối...   ( Xem ảnh (2) )
    [Sức khỏe nhanh] 16/10/2026 08:00  Mệt · 37,8 °C · Ho nhẹ buổi sáng
    [Số đo]          01/10/2026 09:00  102,5 cm · 16,2 kg
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn trẻ | Toàn trường (mở đầu §8) | `GET /api/school-children` |
| 2 | Lưu ý sức khỏe | `healthNotes` của trẻ đang chọn, hoặc "Không có lưu ý" khi `null`; nút sang SCR-MED-03 | `GET /api/school-children` |
| 3 | Dòng thời gian | `items` gộp sự cố, sức khỏe nhanh và số đo, mới nhất trước, mỗi mục có nhãn loại theo `type`: `Incident` → `description`; `QuickHealthStatus` → `mood` (nhãn ở §4.4), `temperatureCelsius`, `notes`; `GrowthMeasurement` → `heightCm`, `weightKg`. Thời điểm là `occurredAtUtc`. Sự cố có `photoCount` > 0 thì có nút xem ảnh | `GET /api/school-children/{childId}/health-history` |
| 4 | Ảnh của sự cố | Mở khi bấm nút xem ảnh: `photos` của sự cố, mỗi ảnh `id`, `url` ký 60 phút | `GET /api/incidents/{id}` |

**Hành vi**

- Chỉ xem.
- Không có thông tin lớp hay điểm danh của trẻ (D40 mục 3).
- Lịch sử không có URL ảnh, chỉ có `photoCount`. Bấm "Xem ảnh" thì gọi `GET /api/incidents/{id}`
  của sự cố đó rồi hiện ảnh; Y tế mở được sự cố của mọi trẻ, chỉ sự cố không tồn tại mới 404.
  Ảnh tải lỗi (URL hết hạn) thì gọi lại route đó để nhận URL mới (D53). Y tế chỉ xem, không đính
  ảnh.
- Nhiệt độ, chiều cao, cân nặng có thể `null`: để trống, không hiện 0.

**Quy tắc liên quan** — D39 mục 9, D40 mục 3, D45, D53.

### SCR-MED-03 — Lưu ý sức khỏe

- **Mục đích:** Y tế ghi và cập nhật lưu ý sức khỏe của trẻ theo thông tin phụ huynh cung cấp.
- **Route:** `/medical/health-notes` · **Vai trò:** Y tế
- **Yêu cầu:** FR-HEALTH-06 · UC-HEALTH-05 · AC-HEALTH-13, AC-HEALTH-14, AC-HEALTH-15
- **Hiện trạng:** đã làm · API có: `GET /api/school-children` (chọn trẻ, lưu ý hiện tại),
  `PUT /api/children/{childId}/health-notes` (ghi lưu ý)

**Bố cục**

```text
[1] Trẻ [ Tìm theo họ tên ▾ ]
[2] Lưu ý sức khỏe — dị ứng (thức ăn, thuốc), bệnh nền, điều cần chú ý khi chăm sóc
    [                                                            ]
    [                                                            ]   245/1000
                                                                   ( Lưu )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn trẻ | Toàn trường (mở đầu §8) | `GET /api/school-children` |
| 2 | Ô lưu ý | Văn bản tự do, ≤ 1000 ký tự sau khi bỏ khoảng trắng hai đầu, có đếm ký tự; được để trống. Nội dung ban đầu là `healthNotes` của trẻ đang chọn | Đọc: `GET /api/school-children`; lưu: `PUT /api/children/{childId}/health-notes` |

**Hành vi**

1. Lưu → gửi `{ healthNotes }`, luôn có trường này (thiếu → 400); để trống thì gửi `""`. Để trống
   nghĩa là trẻ không còn lưu ý; backend lưu `null`, và các màn hình khác hiện "Không có lưu ý".
   Trẻ không tồn tại → 404.
2. Lưu thành công (200) → response là trẻ đã sửa, cùng dạng một phần tử của
   `GET /api/school-children`: thay vào danh sách đang có để ô chọn và SCR-MED-02 thấy lưu ý mới,
   không tải lại. Lưu ý hiện ngay cho giáo viên của lớp (SCR-TCH-01, SCR-TCH-05) và phụ huynh
   (SCR-PAR-03).
3. Không có danh mục dị nguyên; hệ thống không đối chiếu lưu ý với thực đơn (D39 mục 14).

**Dị nguyên của trẻ (FR-HEALTH-08)**

- Cạnh ô lưu ý có nhóm ô chọn 10 dị nguyên (`GET /api/allergens`), đánh dấu sẵn dị nguyên hiện có.
  Lưu → `PUT /api/children/{childId}/allergens` gửi toàn bộ `{ allergenCodes }`; bỏ hết thì gửi `[]`.
- Câu nhắc dưới nhóm ô: "Chỉ dị nguyên được chọn mới được đối chiếu với thực đơn. Dị ứng thuốc, bệnh
  nền và dị ứng khác ghi ở ô lưu ý." 

**Quy tắc liên quan** — BR-HEALTH-*; D39 mục 14.

### SCR-MED-04 — Thông báo sự cố

- **Mục đích:** Y tế xem các thông báo sự cố do giáo viên ghi.
- **Route:** `/medical/incidents` · **Vai trò:** Y tế
- **Yêu cầu:** FR-NOTI-02 · UC-NOTI-01 · AC-NOTI-03, AC-NOTI-04, AC-NOTI-05
- **Hiện trạng:** đã làm · API có: `GET /api/notifications?page=&pageSize=`

**Bố cục**

```text
[1] 16/10/2026 10:20  <message do backend soạn: họ tên trẻ, thời điểm xảy ra sự cố>
    15/10/2026 14:02  <message>
    ...
[2] ‹ 1 2 3 ›                                       ( Mở lịch sử sức khỏe › )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Danh sách thông báo | `message` nguyên văn, `createdAtUtc`; mới nhất trước | `GET /api/notifications` |
| 2 | Phân trang | `page`, `pageSize` (mặc định 20, tối đa 100), `totalCount` | như trên |

**Trạng thái** — rỗng: "Chưa có thông báo sự cố nào."

**Hành vi**

- Không có đã đọc hay chưa đọc, không xóa thông báo (D25).
- Thông báo chỉ có `id`, `message`, `createdAtUtc`, không có id trẻ hay id sự cố. Vì vậy chưa mở
  thẳng được lịch sử của đúng trẻ; nút "Mở lịch sử sức khỏe" chỉ sang SCR-MED-02 để Y tế tự chọn
  trẻ (§11 mục 2).
- Thông báo không thay thế việc gọi điện báo Y tế khi khẩn cấp (D39 mục 15).

**Quy tắc liên quan** — D25, D39 mục 6, 15; D40 mục 3.


### SCR-MED-05 — Cảnh báo dị ứng trong tuần

- **Mục đích:** Y tế xem trẻ nào trùng dị nguyên với thực đơn theo từng ngày của tuần, và giáo viên đã xác nhận chưa.
- **Route:** `/medical/allergy-warnings` · **Vai trò:** Y tế
- **Yêu cầu:** FR-HEALTH-09 · UC-HEALTH-08 · AC-HEALTH-23
- **Hiện trạng:** đã làm · API có: `GET /api/allergy-warnings?weekStartDate=`

**Bố cục**

```text
[1] ‹ Tuần 07/12 – 13/12/2026 ›
[2] Thứ Hai 07/12 · Không có cảnh báo
    Thứ Ba 08/12 · 2 trẻ
      Nguyễn Văn A   Sữa bò, Trứng   Chưa xác nhận
      Lê Thị B       Trứng           Đã xác nhận
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn tuần | Thứ Hai của tuần, mặc định tuần hiện tại | — |
| 2 | Cảnh báo theo ngày | Họ tên trẻ, dị nguyên trùng, đã xác nhận hay chưa; không có lớp (D40 mục 3) | `GET /api/allergy-warnings` |

**Hành vi** — chỉ xem; Y tế không xác nhận thay giáo viên. Tuần chưa có thực đơn → "Tuần này chưa có
thực đơn."

**Quy tắc liên quan** — BR-HEALTH-10; D39 mục 19, D40 mục 3.

---

## 9. Kế toán

### SCR-ACC-01 — Trang đầu

- **Mục đích:** Trang đầu của Kế toán, không có nội dung riêng; chuyển tới màn đầu menu như Admin,
  Giáo viên, Y tế.
- **Route:** `/accountant` · **Vai trò:** Kế toán
- **Yêu cầu:** không có FR
- **Hiện trạng:** đã làm · API: —

**Hành vi** — mở `/accountant` thì chuyển ngay tới `/accountant/tuition` (SCR-ACC-02). Không có mục
trên menu.

### SCR-ACC-02 — Quản lý học phí và hóa đơn

- **Mục đích:** Kế toán đặt biểu phí chung, lập và sửa hóa đơn cho từng trẻ, và ghi nhận khi phụ huynh đã nộp tiền.
- **Route:** `/accountant/tuition` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-TUITION-01, FR-TUITION-02, FR-TUITION-06, FR-TUITION-10 · UC-TUITION-01, UC-TUITION-02,
  UC-TUITION-05, UC-TUITION-09 · AC-TUITION-01, AC-TUITION-02, AC-TUITION-06, AC-TUITION-08..17,
  AC-TUITION-28..30
- **Hiện trạng:** đã làm · API có: `GET`, `POST`, `PUT /api/tuition-fees`;
  `GET /api/invoices?childId=&status=`, `GET /api/invoices/{id}`, `POST /api/invoices`,
  `PUT /api/invoices/{id}`, `POST /api/invoices/{id}/record-payment`,
  `POST /api/invoices/bulk/preview`, `POST /api/invoices/bulk`; chọn trẻ qua `GET /api/children`. Lập
  hàng loạt (PR #50) chạy được với phạm vi toàn trường; phạm vi lớp và khối chờ backend cho Kế toán gọi
  `GET /api/classes` (AC-TUITION-30), hiện Kế toán nhận 403

**Bố cục**

```text
[1] Biểu phí chung: Học phí tháng · 1.500.000 ₫                            ( Sửa biểu phí )
[2] Hóa đơn   [ Tất cả trẻ ▾ ] [ Tất cả | Chưa thanh toán | Đã thanh toán ▾ ]  ( + Lập hóa đơn )
[3] Ngày lập         | Trẻ          | Mô tả                 | Số tiền     | Trạng thái      | Thao tác
    01/10/2026 08:15 | Nguyễn Văn A | Học phí tháng 10/2026 | 1.500.000 ₫ | Chưa thanh toán | Sửa · Ghi nhận đã thu
    01/09/2026 08:02 | Nguyễn Văn A | Học phí tháng 9/2026  | 1.500.000 ₫ | Đã thanh toán   | —
──── Hộp thoại "Ghi nhận đã thu", bước 1 ────
[4] Hình thức  ( ) Tiền mặt  ( ) Chuyển khoản      Mã giao dịch [            ]
──── Bước 2 ────
[5] Xác nhận ghi nhận: Nguyễn Văn A · Học phí tháng 10/2026 · 1.500.000 ₫ · Tiền mặt
    Ghi nhận không sửa và không hủy được.                   ( Quay lại ) ( Ghi nhận )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Biểu phí | Một mức chung toàn trường: `description`, `amount`. Chưa có → nút "Tạo biểu phí"; đã có → chỉ có "Sửa" | `GET`, `POST`, `PUT /api/tuition-fees` |
| 2 | Bộ lọc | Trẻ, trạng thái; gửi lên server dưới dạng `childId`, `status` | — |
| 3 | Danh sách hóa đơn | `issuedAtUtc` (ngày giờ lập theo giờ Việt Nam), `childFullName`, `description`, `amount`, `status`, `paymentCode` (mã thanh toán, chờ backend thêm vào response) | `GET /api/invoices` |
| 4, 5 | Ghi nhận đã thu | Hình thức, mã giao dịch; bước xác nhận lại | `POST /api/invoices/{id}/record-payment` |

**Hành vi**

1. **Biểu phí:** mô tả bắt buộc, ≤ 500 ký tự; số tiền > 0, tối đa 10 chữ số phần nguyên và 2 chữ
   số phần thập phân. Tạo thêm khi đã có → 409. Hộp thoại sửa ghi rõ: sửa biểu phí không làm đổi
   hóa đơn đã lập.
2. **Lập hóa đơn:** chọn trẻ; số tiền và mô tả điền sẵn từ biểu phí, Kế toán sửa mô tả để ghi kỳ
   thu (ví dụ "Học phí tháng 10/2026"). Mô tả bắt buộc, ≤ 1000 ký tự; số tiền như biểu phí. Không
   có ô trạng thái: hóa đơn mới luôn "Chưa thanh toán" (BR-TUITION-09). Chưa có biểu phí → nút lập
   hóa đơn bị khóa, kèm nhắc tạo biểu phí trước (backend trả 409, khi đó tải lại biểu phí). Lập
   hoặc sửa với trẻ không tồn tại → 404 "Không tìm thấy trẻ.", tải lại danh sách trẻ. Lưu xong →
   phụ huynh của trẻ nhận thông báo.
3. **Sửa hóa đơn:** chỉ hóa đơn "Chưa thanh toán"; hóa đơn "Đã thanh toán" không có nút sửa
   (BR-TUITION-12). Hóa đơn được ghi nhận thanh toán đúng lúc đang sửa → 409, tải lại. Đổi sang trẻ
   khác thì phụ huynh của trẻ cũ nhận thông báo không cần thanh toán; hộp thoại sửa ghi rõ điều
   này.
4. **Ghi nhận đã thu** (chỉ hóa đơn "Chưa thanh toán"), hai bước:
   1. Chọn Tiền mặt hoặc Chuyển khoản; không chọn sẵn, chưa chọn thì báo lỗi và không sang bước 2.
      Chuyển khoản thì nhập mã giao dịch (bắt buộc, ≤ 100 ký tự); tiền mặt thì không có ô này.
   2. Hộp thoại xác nhận lại trẻ, mô tả, số tiền hóa đơn, hình thức và mã giao dịch, kèm câu "Ghi
      nhận không sửa và không hủy được."

   Chọn Chuyển khoản thì bước 1 nhắc: "Nếu phụ huynh chuyển vào tài khoản của trường, giao dịch sẽ
   tự khớp hoặc nằm ở Đối soát chuyển khoản (SCR-ACC-08); kiểm tra ở đó trước để không ghi trùng."

   Gửi `{ paymentMethod, externalReference }`: `paymentMethod` là `Cash` hoặc `BankTransfer` (nhãn
   ở §4.4); tiền mặt gửi `externalReference: null`, gửi kèm mã thì backend trả 400. Không gửi số
   tiền: server lấy số tiền của hóa đơn, thu đủ, không thu một phần. Hóa đơn không tồn tại → 404.
   Bấm hai lần hoặc ghi nhận ở hai máy → lần sau trả 409 (AC-TUITION-11), tải lại. Thành công (200)
   → hóa đơn chuyển "Đã thanh toán" và mất hai nút.
5. Không xóa biểu phí, không xóa hóa đơn (D40 mục 1).

**Lập hóa đơn hàng loạt (FR-TUITION-10)**

- Nút "Lập hàng loạt" mở hộp thoại: biểu phí (bắt buộc), mô tả kỳ thu (ví dụ "Học phí tháng
  12/2026"), số tiền (mặc định của biểu phí), phạm vi: một lớp, một khối hoặc toàn trường.
- Lớp chọn từ `GET /api/classes` (Kế toán xem được danh sách lớp đang hoạt động, AC-TUITION-30); khối
  suy từ các lớp đó, vì khối không có lớp đang hoạt động thì không có trẻ để lập. Chỉ tải danh sách lớp
  khi chọn phạm vi lớp hoặc khối; tải lỗi thì hiện lỗi kèm "Thử lại" và khóa "Xem trước". Lập hay xem
  trước gặp 404 (biểu phí, lớp hoặc khối không còn) thì tải lại biểu phí và danh sách lớp.
- "Xem trước" → `POST /api/invoices/bulk/preview`: "Sẽ lập 28 hóa đơn. Bỏ qua 2 trẻ đã có hóa đơn
  cùng mô tả:" kèm danh sách họ tên. Chưa xem trước thì nút "Lập hóa đơn" bị khóa; đổi bất kỳ ô nào
  thì phải xem trước lại.
- "Lập hóa đơn" → hộp thoại xác nhận "Phụ huynh của 28 trẻ sẽ nhận thông báo." →
  `POST /api/invoices/bulk`. 409 (không còn trẻ nào để lập) → hiện message. Thành công → tải lại danh
  sách hóa đơn, báo số đã lập.

**Quy tắc liên quan** — BR-TUITION-09, BR-TUITION-11, BR-TUITION-12, BR-TUITION-14; D21, D39 mục 4, 6; D44 mục 4.

### SCR-ACC-03 — Báo cáo doanh thu

- **Mục đích:** Kế toán xem tổng thu và số hóa đơn chưa thanh toán của tháng hiện tại, và xuất ra file.
- **Route:** `/accountant/revenue` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-TUITION-03, FR-TUITION-04 · UC-TUITION-03 · AC-TUITION-03, AC-TUITION-04
- **Hiện trạng:** đã làm, xuất file không dùng thư viện (D35) · API có:
  `GET /api/revenue-reports/current`

**Bố cục**

```text
Báo cáo doanh thu tháng 10/2026                   ( Làm mới ) ( Xuất Excel ) ( Xuất PDF )
[1] Tổng thu trong tháng          [2] Hóa đơn chưa thanh toán
    45.000.000 ₫                      7 hóa đơn (tất cả các kỳ)
[3] Lập lúc 16/10/2026 14:05
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Tổng thu | `totalCollected` của tháng hiện tại theo giờ Việt Nam | `GET /api/revenue-reports/current` |
| 2 | Hóa đơn chưa thanh toán | `unpaidInvoiceCount`, đếm mọi hóa đơn còn chưa thanh toán, không lọc theo tháng; nhãn phải nói rõ "tất cả các kỳ" | như trên |
| 3 | Thời điểm lập | `generatedAtUtc` | như trên |

**Hành vi**

1. Tiêu đề kỳ lấy từ `month`/`year`. Không dùng `periodEndUtc` làm "đến ngày", vì đó là 00:00 ngày
   01 của tháng sau.
2. Không có bộ lọc khoảng ngày; kỳ luôn là tháng hiện tại (D39 mục 12).
3. "Làm mới" gọi lại API.
4. Xuất Excel/PDF tạo file từ đúng dữ liệu đang hiển thị, không gọi thêm API. Chỉ màn hình này có
   nút xuất (D39 mục 8).
5. "Xuất Excel" tải về file `.csv` UTF-16LE có BOM, ngăn cột bằng tab, để Excel mở đúng cột và đúng
   tiếng Việt ở mọi cài đặt vùng; tổng thu ghi số thô, đơn vị ở nhãn. "Xuất PDF" dựng trang báo cáo
   trong `iframe` ẩn rồi mở hộp thoại in, người dùng chọn "Lưu dưới dạng PDF". Hai nút khóa khi chưa
   có dữ liệu; đang tải lại thì vẫn xuất bản đang hiển thị.

**Quy tắc liên quan** — D35, D39 mục 8, 12.

### SCR-ACC-04 — Hồ sơ trẻ và phụ huynh

- **Mục đích:** Kế toán lập, sửa hồ sơ nhập học của trẻ và liên kết hay gỡ liên kết tài khoản phụ huynh với trẻ.
- **Route:** `/accountant/students` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-STU-01, FR-STU-02 · UC-STU-01, UC-STU-02 · AC-STU-01..06
- **Hiện trạng:** đã làm · API có: `GET /api/children`, `GET /api/children/{id}`,
  `POST /api/children`, `PUT /api/children/{id}`, `GET /api/parent-accounts?search=`,
  `GET /api/children/{childId}/guardians`, `POST /api/children/{childId}/guardians`,
  `DELETE /api/children/{childId}/guardians/{guardianUserId}`

**Bố cục**

```text
[1] [ Tìm theo họ tên ]                                         ( + Thêm hồ sơ trẻ )
[2] Họ tên        | Ngày sinh  | Ngày nhập học | Thao tác
    Nguyễn Văn A  | 12/03/2022 | 05/09/2025    | Sửa · Phụ huynh
──── Khi mở "Phụ huynh" của Nguyễn Văn A ────
[3] Phụ huynh đã liên kết
    Trần Thị B · tranthib@email.com                              ( Gỡ liên kết )
[4] Thêm phụ huynh  [ Tìm tài khoản Phụ huynh theo họ tên hoặc email ]
    Lê Văn C · levanc@email.com                                  ( Liên kết )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Tìm, thêm | Tìm theo họ tên ở client, không phân biệt dấu như SCR-ADM-02 | — |
| 2 | Danh sách trẻ | Chỉ `fullName`, `dateOfBirth`, `enrollmentDate`. Không có lớp (Admin xếp ở SCR-ADM-03), không có lưu ý sức khỏe (của Y tế — D45, AC-STU-02) | `GET /api/children` |
| 3 | Phụ huynh đã liên kết | `userId`, `fullName`, `email`; gồm cả tài khoản đã bị vô hiệu hóa hay đổi vai trò, để gỡ được liên kết sai | `GET /api/children/{childId}/guardians` |
| 4 | Tìm phụ huynh | Chỉ tài khoản vai trò Phụ huynh đã kích hoạt và đang hoạt động; `userId`, `fullName`, `email` (D45) | `GET /api/parent-accounts?search=` |

**Hành vi**

1. **Thêm hoặc sửa hồ sơ trẻ:** họ tên bắt buộc, ≤ 100 ký tự; ngày sinh bắt buộc, không sau hôm
   nay; ngày nhập học bắt buộc, không trước ngày sinh. Không có ô lưu ý sức khỏe, ô lớp hay ô trạng
   thái. Không xóa hồ sơ (D40 mục 1).
2. **Liên kết phụ huynh:** gõ để tìm → kết quả hiện họ tên và email để đối chiếu → "Liên kết" →
   `POST .../guardians` gửi `{ guardianUserId }`. Tài khoản không hợp lệ → 400 với một câu chung;
   đã liên kết → 409. Phụ huynh thấy dữ liệu của trẻ ngay từ request kế tiếp.
3. Không tìm thấy tài khoản → nhắc "Nhờ Admin tạo tài khoản Phụ huynh trước". Kế toán không tạo hay
   sửa tài khoản.
4. **Gỡ liên kết:** hộp thoại xác nhận nêu tên phụ huynh, tên trẻ và hậu quả "phụ huynh mất quyền
   xem dữ liệu của trẻ ngay" → `DELETE .../guardians/{guardianUserId}`. Đây là một trong hai
   endpoint `DELETE` của hệ thống.

**Quy tắc liên quan** — D39 mục 2, 16; D40 mục 1, D45, D50.

### SCR-ACC-05 — Hồ sơ giáo viên

- **Mục đích:** Kế toán lập hồ sơ giáo viên cho tài khoản Giáo viên, để Admin gán làm chủ nhiệm được.
- **Route:** `/accountant/teachers` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-TEACHER-01 · UC-TEACHER-01 · AC-TEACHER-01
- **Hiện trạng:** đã làm · API có: `GET /api/teachers`, `GET /api/teachers/{id}`,
  `GET /api/teacher-accounts`, `POST /api/teachers`

**Bố cục**

```text
                                                        [1] ( + Lập hồ sơ giáo viên )
[2] Họ tên        | Email               | Ngày lập
    Nguyễn Văn A  | a@email.com         | 01/09/2026
──── Hộp thoại lập hồ sơ ────
[3] Tài khoản Giáo viên chưa có hồ sơ [ Họ tên — email ▾ ]       ( Lập hồ sơ )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Lập hồ sơ | Mở hộp thoại | — |
| 2 | Danh sách hồ sơ | `fullName`, `email`, `createdAtUtc`; gồm cả hồ sơ của tài khoản đã bị vô hiệu hóa hay đổi vai trò | `GET /api/teachers` |
| 3 | Chọn tài khoản | Tài khoản Giáo viên đang hoạt động, chưa có hồ sơ: `userId`, `fullName`, `email` | `GET /api/teacher-accounts` |

**Hành vi**

1. Chọn tài khoản → `POST /api/teachers` gửi `{ userId }`. 400 hoặc 409 → hiện message.
2. Danh sách chọn rỗng → "Không còn tài khoản Giáo viên nào chưa có hồ sơ. Tài khoản mới do Admin
   tạo."
3. Chỉ Tạo và Xem, không sửa, không xóa (D40 mục 1).
4. Hồ sơ phải có trước khi Admin gán giáo viên làm chủ nhiệm ở SCR-ADM-03.

**Quy tắc liên quan** — D40 mục 1, D45.

### SCR-ACC-06 — Quản lý thực đơn tuần

- **Mục đích:** Kế toán nhập thực đơn từng ngày của một tuần để phụ huynh xem.
- **Route:** `/accountant/menu` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-MENU-01, FR-MENU-03 · UC-MENU-01 · AC-MENU-01, AC-MENU-04
- **Hiện trạng:** đã làm, kể cả dị nguyên từng ngày (PR #50) · API có:
  `GET /api/weekly-menus?weekStartDate=`, `POST /api/weekly-menus`, `PUT /api/weekly-menus/{id}`,
  `GET /api/allergens`

**Bố cục**

```text
[1] Tuần bắt đầu  ‹  12/10/2026  ›                                       ( Lưu )
[2] Thứ 2  [ Cháo thịt bằm; sữa chua                              ]
    Thứ 3  [                                                      ]
    ...
    Chủ nhật [                                                    ]
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn tuần | `weekStartDate` là ngày thứ Hai của tuần; mỗi tuần có tối đa một thực đơn | `GET /api/weekly-menus?weekStartDate=` |
| 2 | Mô tả từng ngày | 7 ô, thứ Hai tới Chủ nhật; `entries` gồm `dayOfWeek` (1 = thứ Hai … 7 = Chủ nhật) và `description`, ≤ 1000 ký tự sau khi bỏ khoảng trắng hai đầu, có đếm ký tự | `POST /api/weekly-menus`, `PUT /api/weekly-menus/{id}` |

**Hành vi**

1. **Chọn tuần** → client tự tính ngày thứ Hai của tuần, gọi `GET /api/weekly-menus?weekStartDate=`
   dạng `yyyy-MM-dd`; ngày không phải thứ Hai thì backend trả 400. Tuần đã có thực đơn (200) → điền
   các ô theo `entries`, giữ `id` để sửa; ngày không có trong `entries` để ô trống. Tuần chưa có
   (404 "Chưa có thực đơn cho tuần này.") → không báo lỗi, các ô trống, Lưu sẽ tạo mới. Gõ ngày bằng
   bàn phím thì ô giữ phần đang gõ, chỉ đổi tuần khi ngừng gõ chừng 0,6 giây, bấm Enter hay rời ô, và
   năm đủ 4 chữ số; chọn trên lịch bật lên cũng chờ chừng đó.
2. **Lưu tuần chưa có thực đơn** → `POST /api/weekly-menus` gửi `{ weekStartDate, entries }`, `entries`
   chỉ gồm những ngày có mô tả → 201. Tuần vừa được tạo ở nơi khác → 409, hiện message rồi tải lại
   thực đơn của tuần.
3. **Lưu tuần đã có thực đơn** → `PUT /api/weekly-menus/{id}` gửi `{ entries }` là **toàn bộ** các
   ngày còn mô tả: ô để trống là gỡ ngày đó khỏi thực đơn. Không đổi được tuần của thực đơn. Hai Kế
   toán sửa cùng lúc thì lần sau ghi đè lần trước (D39 mục 13). Trả thực đơn sau khi sửa.
4. Thực đơn có 1–7 ngày: chặn Lưu khi mọi ô đều trống, vì không có cách xóa trắng thực đơn. Kiểm
   tra phía client dùng đúng câu của validator, báo theo tên ngày ("Thực đơn thứ Ba không được dài quá
   1000 ký tự.") và hiện dưới ô. Lỗi 400 từ API hiện trong một khung phía trên form như mọi form
   khác (§4.2); câu lỗi có tên ngày nên Kế toán biết sửa ô nào.
5. Không xóa thực đơn (D40 mục 1).
6. **Đổi tuần khi còn thay đổi chưa lưu** → `ConfirmDialog` "Bỏ thay đổi chưa lưu của tuần …?";
   đồng ý thì chuyển tuần và bỏ phần đang gõ, hủy thì ở lại tuần đang sửa. Không có thay đổi thì
   chuyển ngay. Đổi tuần thì ẩn dải thông báo lưu thành công hay thất bại của tuần vừa rời: ngoại lệ
   của quy tắc dải lỗi ở §4.2, vì lỗi đó không còn đúng với tuần đang xem.
7. **Tải lại được bản mới của tuần đang xem** (Kế toán khác vừa sửa, hay vừa tạo thực đơn cho tuần
   đang trống; trang tự tải lại khi quay về tab, quay lại tuần đã xem hay sau 409) → ô chưa sửa nhận
   nội dung mới, ô đang sửa giữ phần đang gõ, để lần Lưu sau không gửi lại bản cũ của những ngày mình
   không sửa. Tuần trống vừa có thực đơn thì Lưu lần sau gửi `PUT`. Chỉ đổi tuần mới xóa form.

**Dị nguyên của từng ngày (FR-MENU-03)**

- Mỗi ngày trong form có nhóm ô chọn dị nguyên (`GET /api/allergens`) dưới ô mô tả; gửi cùng body
  thực đơn ở `allergenCodes`.
- Câu nhắc trên form: "Chọn đủ dị nguyên có trong món. Trẻ dị ứng sẽ được cảnh báo và phụ huynh được
  báo khi lưu." Danh sách thực đơn hiện tên dị nguyên của từng ngày.
- Chỉ hiện form khi đã tải xong danh mục dị nguyên (đang tải; lỗi kèm "Thử lại", bấm thì hiện lại đang
  tải): thiếu danh mục mà vẫn Lưu thì `PUT` gửi rỗng và xóa dị nguyên đã lưu.
- **Ngày có dị nguyên phải có món** (quy tắc chỉ ở client): ngày không có món thì không gửi lên nên dị
  nguyên của ngày đó sẽ mất. Chặn Lưu, báo dưới nhóm ô "Thực đơn thứ 3 đã chọn dị nguyên nhưng chưa có
  món: nhập món hoặc bỏ chọn dị nguyên."; nhập món hay bỏ chọn thì lỗi mất. Vì vậy muốn gỡ một ngày đã
  có dị nguyên thì xóa món **và** bỏ chọn hết dị nguyên; câu nhắc ở thực đơn đã có ghi rõ điều này.

**Quy tắc liên quan** — BR-MENU-01.

### SCR-ACC-07 — Thông báo nghỉ học

- **Mục đích:** Kế toán gửi thông báo nghỉ học tới mọi phụ huynh.
- **Route:** `/accountant/notifications` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-NOTI-03 · UC-NOTI-02 · AC-NOTI-06, AC-NOTI-07
- **Hiện trạng:** đã làm · API có: `POST /api/notifications/school-closures` gửi `{ content }`, trả
  `{ recipientCount }`

**Bố cục**

```text
[1] Nội dung (ví dụ ngày nghỉ và lý do)
    [                                                            ]   120/500
[2] Phụ huynh sẽ nhận: "Nhà trường thông báo nghỉ học: <nội dung>"
                                                     ( Gửi tới mọi phụ huynh )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Nội dung | Bắt buộc, ≤ 500 ký tự sau khi bỏ khoảng trắng hai đầu, không tính tiền tố; có đếm ký tự | `POST /api/notifications/school-closures` |
| 2 | Xem trước | Câu đầy đủ có tiền tố cố định. Backend mới là nơi ghép tiền tố; frontend chỉ hiện để xem trước | — |

**Hành vi**

1. Gửi → hộp thoại xác nhận "Gửi tới mọi phụ huynh đang hoạt động; thông báo không sửa và không thu
   hồi được" → API.
2. Thành công (200) → xóa ô nội dung, báo đã gửi kèm số phụ huynh nhận (`recipientCount`).
3. Không có danh sách thông báo đã gửi; Kế toán không nhận thông báo (FR-NOTI-03).

**Quy tắc liên quan** — D25, D39 mục 6.

### SCR-ACC-08 — Đối soát chuyển khoản

- **Mục đích:** Kế toán xem giao dịch ngân hàng vào tài khoản của trường và xử lý giao dịch chưa tự khớp với hóa đơn.
- **Route:** `/accountant/bank-transactions` · **Vai trò:** Kế toán
- **Yêu cầu:** FR-TUITION-09 · UC-TUITION-08 · AC-TUITION-24..26
- **Hiện trạng:** chưa làm · API chờ: `GET /api/bank-transactions?status=`,
  `POST /api/bank-transactions/{id}/match` gửi `{ invoiceId }`,
  `POST /api/bank-transactions/{id}/dismiss` gửi `{ note }`; chọn hóa đơn qua
  `GET /api/invoices?status=unpaid`

**Bố cục**

```text
[1] Giao dịch  [ Chưa khớp | Đã khớp | Đã xử lý ngoài | Tất cả ▾ ]
[2] Thời điểm        | Mã giao dịch      | Số tiền     | Nội dung              | Trạng thái | Lý do / Hóa đơn            | Thao tác
    14/11/2026 09:12 | MOCK2026111409... | 1.000.000 ₫ | HPK7M2Q9XA            | Chưa khớp  | Lệch số tiền               | Gán · Đánh dấu
    14/11/2026 08:40 | MOCK2026111408... | 1.500.000 ₫ | hoc phi be An         | Chưa khớp  | Không có mã thanh toán     | Gán · Đánh dấu
    13/11/2026 16:05 | MOCK2026111316... | 1.500.000 ₫ | HPQ3X8MZ2C            | Đã khớp    | Học phí tháng 11 · Trần B  | —
──── Hộp thoại "Gán vào hóa đơn" ────
[3] Giao dịch: 1.500.000 ₫ · "hoc phi be An" · 14/11/2026 08:40
    Hóa đơn chưa thanh toán cùng số tiền: [ Nguyễn Văn An · Học phí tháng 11/2026 · HPK7M2Q9XA ▾ ]
──── Bước xác nhận ────
[4] Gán giao dịch MOCK... (1.500.000 ₫) vào hóa đơn "Học phí tháng 11/2026" của Nguyễn Văn An.
    Hóa đơn sẽ chuyển "Đã thanh toán". Không hoàn tác được.          ( Quay lại ) ( Gán )
──── Hộp thoại "Đánh dấu đã xử lý ngoài hệ thống" ────
[5] Ghi chú (bắt buộc)  [ Đã hoàn lại 500.000 đ chuyển thừa cho phụ huynh      ]   36/500
    Giao dịch sẽ không gán được vào hóa đơn nào nữa.             ( Hủy ) ( Đánh dấu )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Bộ lọc trạng thái | Mặc định "Chưa khớp"; gửi `status` lên server | — |
| 2 | Danh sách giao dịch | `transactionAtUtc`, `transactionId`, `amount`, `content`, `status`, `unmatchedReason` hoặc hóa đơn đã khớp (mô tả, họ tên trẻ), `resolutionNote`; mới nhất trước | `GET /api/bank-transactions` |
| 3, 4 | Gán vào hóa đơn | Danh sách hóa đơn `unpaid` lọc phía client theo **đúng số tiền giao dịch**; hiện họ tên trẻ, mô tả, mã thanh toán | `GET /api/invoices?status=unpaid`, `POST .../{id}/match` |
| 5 | Đánh dấu | Ghi chú bắt buộc, ≤ 500 ký tự sau khi bỏ khoảng trắng hai đầu | `POST .../{id}/dismiss` |

**Trạng thái** — rỗng với bộ lọc "Chưa khớp": "Không có giao dịch nào cần đối soát." Rỗng ở hộp thoại
gán: "Không có hóa đơn chưa thanh toán nào có số tiền <số tiền>. Nếu đây là tiền chuyển thừa hay
thiếu, hãy hoàn lại cho phụ huynh rồi đánh dấu đã xử lý."

**Hành vi**

1. Chỉ giao dịch "Chưa khớp" có nút "Gán" và "Đánh dấu"; giao dịch khác không có thao tác.
2. **Gán:** chọn hóa đơn (không chọn sẵn) → bước xác nhận → gửi `{ invoiceId }`. Thành công → dải
   thông báo, tải lại danh sách giao dịch và danh sách hóa đơn. 409 (giao dịch vừa được xử lý, hóa
   đơn vừa được thanh toán, hoặc hóa đơn vừa bị sửa số tiền) → message của backend, tải lại.
3. **Đánh dấu:** kiểm tra phía client "Vui lòng nhập ghi chú", "Ghi chú không được vượt quá 500 ký
   tự" → hộp thoại xác nhận → gửi `{ note }`. 409 → như trên.
4. Không gửi người hay thời điểm xử lý; backend lấy từ phiên (D44).
5. Không có thao tác hoàn tác, sửa hay xóa giao dịch (BR-TUITION-16).

**Quy tắc liên quan** — BR-TUITION-15, BR-TUITION-16; D21 mục 2, 3; D44 mục 4.

---

## 10. Phụ huynh

Các màn hình cần chọn con lấy danh sách từ `GET /api/children/mine` (`id`, `fullName`, xếp theo họ
tên). Một con thì chọn sẵn và không cần ô chọn; nhiều con thì ô chọn ở đầu màn hình. Nên giữ con
đang chọn khi chuyển giữa các màn hình phụ huynh. Chưa có con nào → câu ở §2.3. API trả 404 cho một
trẻ (ví dụ vừa bị gỡ liên kết) → hiện message và tải lại danh sách con.

### SCR-PAR-01 — Trang đầu

- **Mục đích:** Trang đầu của Phụ huynh, không có nội dung riêng; chuyển tới màn đầu menu như Admin,
  Giáo viên, Y tế.
- **Route:** `/parent` · **Vai trò:** Phụ huynh
- **Yêu cầu:** không có FR
- **Hiện trạng:** đã làm · API: —

**Hành vi** — mở `/parent` thì chuyển ngay tới `/parent/attendance` (SCR-PAR-02). Không có mục trên
menu.

### SCR-PAR-02 — Điểm danh của con

- **Mục đích:** Phụ huynh xem con có mặt hay vắng ở trường qua các ngày.
- **Route:** `/parent/attendance` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-ATT-02 · UC-ATT-02 · AC-ATT-03, AC-ATT-04
- **Hiện trạng:** đã làm · API có: `GET /api/children/mine`,
  `GET /api/children/{childId}/attendances`

**Bố cục**

```text
[1] Con [ Nguyễn Văn A ▾ ]
[2] Ngày        | Trạng thái       | Giờ ghi nhận
    16/10/2026  | Có mặt           | 07:42
    15/10/2026  | Vắng có phép     | —
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn con | Danh sách con | `GET /api/children/mine` |
| 2 | Lịch sử | `attendanceDate`, `status`, `checkInTimeUtc`; ngày mới nhất trước | `GET /api/children/{childId}/attendances` |

**Trạng thái** — rỗng: "Chưa có bản ghi điểm danh nào của con."

**Hành vi**

- Chỉ xem.
- Cột ghi "Giờ ghi nhận", không ghi "Giờ đến": đó là lúc giáo viên ghi nhận, không hẳn là giờ trẻ
  đến (D23). Dòng vắng hiện "—" thay vì giờ.

**Quy tắc liên quan** — BR-SCOPE-01; D23, D39 mục 10.

### SCR-PAR-03 — Sức khỏe và sự cố của con

- **Mục đích:** Phụ huynh xem lưu ý sức khỏe, tình trạng hằng ngày, số đo và sự cố của con.
- **Route:** `/parent/health` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-HEALTH-05, FR-INCIDENT-03 · UC-HEALTH-04, UC-INCIDENT-02 · AC-HEALTH-10,
  AC-HEALTH-11, AC-HEALTH-12, AC-INCIDENT-07, AC-INCIDENT-08
- **Hiện trạng:** đã làm · API có: `GET /api/children/mine`, `GET /api/children/{childId}/health`
  (lưu ý, sức khỏe nhanh, số đo; hợp đồng ở `api/parent-health.md`); `GET /api/children/{childId}/incidents`,
  `GET /api/children/{childId}/incidents/{incidentId}` (sự cố và ảnh sự cố)

**Bố cục**

```text
[1] Con [ Nguyễn Văn A ▾ ]
[2] Lưu ý sức khỏe: Dị ứng hải sản và sữa bò.
    Lưu ý sai hoặc còn thiếu? Báo bộ phận Y tế của trường để cập nhật.
[3] ( Sức khỏe hằng ngày ) ( Chiều cao, cân nặng ) ( Sự cố )
    16/10/2026 08:00  Mệt · 37,8 °C · Ho nhẹ buổi sáng
    15/10/2026 08:10  Vui vẻ · Ăn hết suất
──── thẻ Sự cố ────
    16/10/2026 10:15  Ngã ở sân chơi, trầy đầu gối, đã sát trùng.   [ảnh][ảnh]
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn con | Danh sách con | `GET /api/children/mine` |
| 2 | Lưu ý sức khỏe | `healthNotes`, ở đầu trang; `null` → "Chưa có lưu ý sức khỏe"; kèm dòng nhắc báo Y tế | `GET /api/children/{childId}/health` |
| 3 | Bản ghi | Sức khỏe hằng ngày: `quickHealthStatuses` (`recordedAtUtc`, `mood`, `temperatureCelsius`, `notes`); chiều cao, cân nặng: `growthMeasurements` (`measuredAtUtc`, `heightCm`, `weightKg`); sự cố. Mỗi loại mới nhất trước. Ảnh sự cố qua URL ký 60 phút | Sức khỏe, số đo: `GET /api/children/{childId}/health`; sự cố: chờ (FR-INCIDENT-03) |

**Hành vi**

- Chỉ xem: không tạo, không sửa (AC-HEALTH-12).
- Con chưa có bản ghi nào → hai danh sách rỗng. Nhiệt độ, chiều cao, cân nặng có thể `null`: để
  trống, không hiện 0.
- Sự cố không có trong response sức khỏe; thẻ Sự cố gọi API riêng của FR-INCIDENT-03.
- Ảnh tải lỗi thì xin URL mới (D53).

**Dị nguyên của con (FR-HEALTH-08)**

- Dưới lưu ý sức khỏe hiện danh sách dị nguyên Y tế đã ghi (`GET /api/children/{childId}/allergens`);
  rỗng thì "Chưa có dị nguyên nào được ghi." Câu nhắc: "Thông tin chưa đúng? Báo Y tế của trường
  để sửa." 

**Quy tắc liên quan** — BR-SCOPE-01; D39 mục 10, D45, D53.

### SCR-PAR-04 — Đăng ký người đón

- **Mục đích:** Phụ huynh đăng ký người đón chính và người dự phòng của con, kèm ảnh khuôn mặt để giáo viên xác minh khi đón.
- **Route:** `/parent/pickup` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-PICKUP-03 · UC-PICKUP-02 · AC-PICKUP-03, AC-PICKUP-07, AC-PICKUP-08,
  AC-PICKUP-10, AC-PICKUP-11, AC-PICKUP-15
- **Hiện trạng:** đã làm · API có: `GET /api/children/mine`,
  `GET`/`POST /api/children/{childId}/pickup-persons`,
  `PUT`/`DELETE /api/children/{childId}/pickup-persons/{id}`

**Bố cục**

```text
[1] Con [ Nguyễn Văn A ▾ ]
[2] Người đón chính (bắt buộc)               [3] Người đón dự phòng (không bắt buộc)
    [ ảnh ] Nguyễn Thị C · Mẹ                    Chưa có
    SĐT 0901234567 · CCCD 079123456789           ( + Thêm người dự phòng )
    ( Sửa )                                      (chỉ bấm được khi đã có người đón chính)
──── Form thêm hoặc sửa ────
[4] Họ tên [            ]  Mối liên hệ với trẻ [         ]
    Số điện thoại [          ]  Số CCCD [            ]
    Ảnh khuôn mặt [ Chọn ảnh ]  1 ảnh JPEG/PNG, ≤ 5 MB
    [ ] Tôi xác nhận người được đăng ký (hoặc chính tôi, nếu tôi tự đăng ký) đồng ý ...
                                                    ( Hủy ) ( Lưu )
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn con | Danh sách con | `GET /api/children/mine` |
| 2 | Người đón chính | Người có `priority` 1: `facePhotoUrl` (URL ký 60 phút), `fullName`, `relationship`, `phoneNumber`, `citizenIdNumber`. Danh sách rỗng nghĩa là chưa đăng ký ai | `GET /api/children/{childId}/pickup-persons` |
| 3 | Người đón dự phòng | Người có `priority` 2, hoặc "Chưa có" | `GET /api/children/{childId}/pickup-persons` |
| 4 | Form | Năm thông tin bắt buộc và ô xác nhận đồng ý | Thêm: `POST /api/children/{childId}/pickup-persons`; sửa: `PUT .../pickup-persons/{id}`; xóa người dự phòng: `DELETE .../pickup-persons/{id}` |

**Hành vi**

1. Kiểm tra phía client: họ tên ≤ 100 ký tự; mối liên hệ ≤ 50 ký tự; số điện thoại đúng 10 chữ số,
   bắt đầu bằng 0; số CCCD đúng 12 chữ số; đúng 1 ảnh JPEG/PNG ≤ 5 MB. Ảnh bắt buộc khi thêm; khi
   sửa thì không chọn ảnh mới nghĩa là giữ ảnh cũ.
2. **Ô xác nhận đồng ý** chưa đánh dấu sẵn, dùng nguyên câu chữ ở D24:

   > Tôi xác nhận người được đăng ký (hoặc chính tôi, nếu tôi tự đăng ký) đồng ý cung cấp họ tên,
   > số điện thoại, số CCCD và ảnh khuôn mặt để nhà trường xác minh khi đón trẻ. Thông tin chỉ phụ
   > huynh của trẻ và giáo viên phụ trách lớp của trẻ xem được, và bị xóa khi người này không còn
   > được đăng ký.

   Mỗi lần thêm hay sửa đều phải đánh dấu lại; nút Lưu chỉ bấm được khi đã đánh dấu; gửi
   `consentConfirmed: true`.
3. **Gửi form** dạng `multipart/form-data`: `fullName`, `relationship`, `phoneNumber`,
   `citizenIdNumber`, `consentConfirmed` và ảnh ở trường `facePhoto`. Thêm mới gửi thêm `priority`
   (1 người đón chính, 2 người dự phòng); sửa không đổi được `priority`. Gọi qua `apiClient` thì
   đặt `headers: { "Content-Type": "multipart/form-data" }` cho request đó: `apiClient` mặc định
   `application/json`, khi đó Axios đổi `FormData` thành JSON và ảnh bị mất. Cả request quá 10 MB
   thì backend trả 413.
4. Thêm thành công (201) hay sửa thành công → làm mới danh sách người đón. Người dự phòng chỉ thêm
   được khi đã có người đón chính, và không được trùng số CCCD với người chính; thêm người chính
   khi đã có, thêm dự phòng khi đã có, hay người đón vừa bị đổi ở máy khác → 409, hiện message của
   backend rồi tải lại. Con không thuộc mình hoặc người đón không thuộc con đang chọn → 404.
5. Người đón chính không có nút xóa, chỉ sửa hoặc thay người (backend trả 409 nếu bị gọi xóa).
   Người dự phòng có nút xóa, qua hộp thoại xác nhận, không cần ô đồng ý.
6. Phụ huynh muốn tự đón con thì đăng ký chính mình làm một trong hai người.
7. Thay ảnh, thay người hay xóa người dự phòng thì ảnh cũ bị xóa khỏi hệ thống; lịch sử đón đã có
   không đổi (AC-PICKUP-12). Ảnh tải lỗi (URL hết hạn) thì gọi lại API danh sách người đón (D53).
8. Số CCCD và số điện thoại không ghi ra `console`, không đưa vào URL.

**Quy tắc liên quan** — BR-PICKUP-03, BR-PICKUP-07, BR-PICKUP-08; D24, D39 mục 5, D53.

### SCR-PAR-05 — Ảnh hoạt động

- **Mục đích:** Phụ huynh xem ảnh hoạt động của lớp con đang học.
- **Route:** `/parent/activities` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-MEDIA-02 · UC-MEDIA-02 · AC-MEDIA-02, AC-MEDIA-04, AC-SEC-12
- **Hiện trạng:** đã làm · API có: `GET /api/children/mine`,
  `GET /api/children/{childId}/activity-photos?page=&pageSize=`

**Bố cục**

```text
[1] Con [ Nguyễn Văn A ▾ ]   Ảnh của lớp con đang học
[2] 16/10/2026   [ảnh] [ảnh] [ảnh]
    15/10/2026   [ảnh]
[3] ‹ 1 2 3 ›
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn con | Danh sách con | `GET /api/children/mine` |
| 2 | Ảnh theo ngày | `items`: `id`, `uploadedAtUtc`, `url` ký 60 phút; mới nhất trước, gom theo ngày của `uploadedAtUtc` theo giờ Việt Nam; bấm ảnh để xem lớn | `GET /api/children/{childId}/activity-photos?page=&pageSize=` |
| 3 | Phân trang | `page`, `pageSize` (mặc định 20), `totalCount` | như trên |

**Trạng thái** — rỗng: "Chưa có ảnh hoạt động nào." Con chưa được xếp lớp cũng nhận trang rỗng và
hiện cùng câu này.

**Hành vi**

- Chỉ ảnh của lớp hiện tại của con đang chọn; phụ huynh không chọn lớp. Đổi con thì về trang 1.
- URL ảnh không lưu lâu dài; ảnh tải lỗi (URL hết hạn) thì gọi lại API của trang đang xem để nhận
  URL mới (D53).

**Quy tắc liên quan** — BR-MEDIA-*; D22, D39 mục 10, D53.

### SCR-PAR-06 — Học phí và hóa đơn

- **Mục đích:** Phụ huynh xem hóa đơn học phí của con, biết hóa đơn nào đã nộp, và lấy thông tin chuyển khoản cho hóa đơn chưa nộp.
- **Route:** `/parent/tuition` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-TUITION-05, FR-TUITION-07 · UC-TUITION-04, UC-TUITION-06 · AC-TUITION-05..07,
  AC-TUITION-18, AC-TUITION-19
- **Hiện trạng:** đã làm · API có: `GET /api/children/mine`, `GET /api/children/{childId}/invoices`,
  `GET /api/children/{childId}/invoices/{invoiceId}/payment-instruction`

**Bố cục**

```text
[1] Con [ Nguyễn Văn A ▾ ]
[2] Ngày lập    | Mô tả                  | Số tiền      | Trạng thái      |
    01/10/2026  | Học phí tháng 10/2026  | 1.500.000 ₫  | Chưa thanh toán | ( Chuyển khoản )
    01/09/2026  | Học phí tháng 9/2026   | 1.500.000 ₫  | Đã thanh toán   |
──── Hộp thoại "Chuyển khoản học phí" ────
[3] ⚠ Môi trường giả lập — không có giao dịch tiền thật. Không quét mã bằng app ngân hàng thật.
[4] ┌──────────┐  Ngân hàng      Ngân hàng Demo
    │  ảnh QR  │  Số tài khoản   0000 1234 5678          ( Sao chép )
    │          │  Chủ tài khoản  TRUONG MAM NON DEMO
    └──────────┘  Số tiền        1.500.000 ₫             ( Sao chép )
                  Nội dung       HPK7M2Q9XA              ( Sao chép )
[5] Ghi đúng nội dung để hệ thống tự xác nhận. Sai nội dung hoặc sai số tiền thì văn phòng sẽ đối
    soát và liên hệ lại.
[6] ( Mở Ngân hàng giả lập )                      ( Đã chuyển — kiểm tra lại trạng thái )
[7] Có thể nộp tiền mặt trực tiếp tại văn phòng nhà trường.
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn con | Danh sách con | `GET /api/children/mine` |
| 2 | Hóa đơn | Ngày lập (`issuedAtUtc`), mô tả (ghi kỳ thu), số tiền (`amount`), trạng thái bằng tiếng Việt (§4.4); mới lập trước, không phân trang. Con chưa có hóa đơn → danh sách rỗng. Nút "Chuyển khoản" chỉ ở hóa đơn "Chưa thanh toán" | `GET /api/children/{childId}/invoices` |
| 3 | Nhãn giả lập | Văn bản cố định (D57); luôn hiện | — |
| 4 | Thông tin chuyển khoản | `bankName`, `accountNumber`, `accountName`, `amount`, `transferContent`, ảnh từ `qrImageUrl` | `GET .../invoices/{invoiceId}/payment-instruction` |
| 5 | Hướng dẫn | Văn bản cố định | — |
| 6 | Thao tác | "Mở Ngân hàng giả lập" chỉ hiện khi `NEXT_PUBLIC_MOCK_BANK_ENABLED=true`; "Kiểm tra lại trạng thái" tải lại vùng 2 | — |
| 7 | Tiền mặt | Văn bản cố định | — |

**Trạng thái** — hộp thoại có trạng thái đang tải và lỗi riêng (§4.2). Ảnh QR tải lỗi thì ẩn khung
ảnh, giữ nguyên thông tin dạng chữ; không gọi lại API vì URL không hết hạn.

**Hành vi**

1. Bấm "Chuyển khoản" → gọi API thông tin chuyển khoản. 409 (hóa đơn vừa được thanh toán) → hiện
   message, đóng hộp thoại, tải lại vùng 2. 404 → như §4.2.
2. Ảnh QR hiển thị bằng `next/image` với `unoptimized` và `remotePatterns` chỉ cho host
   `img.vietqr.io` trong `next.config.ts`; frontend không tự dựng URL ảnh (ngoại lệ D11, D17).
   Văn bản thay thế: "Mã QR chuyển khoản <số tiền> nội dung <mã>".
3. Ba nút sao chép dùng Clipboard API; sao chép số tiền thì chép số không dấu chấm (`1500000`).
   Chép xong đổi nhãn nút thành "Đã chép" trong 2 giây.
4. "Mở Ngân hàng giả lập" mở SCR-PAR-10 ở tab mới với `?amount=<amount>&content=<transferContent>`;
   không đưa id hóa đơn, id hay tên trẻ vào URL.
5. Không có nút "Tôi đã thanh toán": hóa đơn chỉ đổi trạng thái khi ngân hàng báo tiền vào hoặc Kế
   toán ghi nhận (D21). "Kiểm tra lại trạng thái" đóng hộp thoại và tải lại vùng 2; không tự gọi lặp
   (polling).
6. Con không thuộc mình → 404 (§4.2).

**Quy tắc liên quan** — BR-SCOPE-01, BR-TUITION-14; D11, D17, D21 mục 1, D39 mục 10, D57.

### SCR-PAR-07 — Thực đơn tuần

- **Mục đích:** Phụ huynh xem thực đơn từng ngày trong tuần của trường.
- **Route:** `/parent/menu` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-MENU-02 · UC-MENU-02 · AC-MENU-02, AC-MENU-03
- **Hiện trạng:** đã làm · API có: `GET /api/weekly-menus?weekStartDate=`

**Bố cục**

```text
[1] Tuần 12/10 – 18/10/2026     ‹ Tuần trước   Tuần sau ›
[2] Thứ 2   Cháo thịt bằm; sữa chua
    Thứ 3   ...
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn tuần | Tuần bất kỳ, tìm theo `weekStartDate` là ngày thứ Hai của tuần | `GET /api/weekly-menus?weekStartDate=` |
| 2 | Thực đơn | `entries` xếp theo `dayOfWeek` (1 = thứ Hai … 7 = Chủ nhật), chỉ gồm ngày có thực đơn; mô tả là văn bản thuần | như trên |

**Trạng thái** — rỗng: 404 "Chưa có thực đơn cho tuần này." → hiện "Nhà trường chưa đăng thực đơn
cho tuần này.", không phải lỗi. Tuần có thực đơn nhưng thiếu một ngày → ngày đó hiện "Chưa có thực
đơn".

**Hành vi** — chỉ đọc. Client tự tính ngày thứ Hai của tuần đang chọn và gửi dạng `yyyy-MM-dd`; ngày
không phải thứ Hai thì backend trả 400. Không có ô chọn con: thực đơn áp dụng cho toàn trường, không
phụ thuộc trẻ nào phụ huynh liên kết.

**Ngày trùng dị ứng của con (FR-MENU-02)**

- Có con được chọn thì gọi `GET /api/weekly-menus?weekStartDate=&childId=`; ngày trùng dị nguyên
  của con có viền đỏ và dòng "Có <dị nguyên> — bé <họ tên> dị ứng". Mỗi ngày luôn hiện tên dị nguyên
  của món.

**Quy tắc liên quan** — BR-MENU-02.

### SCR-PAR-08 — Thông báo

- **Mục đích:** Phụ huynh xem thông báo nhà trường gửi: hóa đơn, sự cố, sức khỏe, ảnh hoạt động, nghỉ học, kết quả phản ánh.
- **Route:** `/parent/notifications` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-NOTI-01 · UC-NOTI-01 · AC-NOTI-01, AC-NOTI-02
- **Hiện trạng:** đã làm · API có: `GET /api/notifications?page=&pageSize=`

**Bố cục**

```text
[1] 16/10/2026 10:20  <message do backend soạn>
    16/10/2026 08:05  <message>
    ...
[2] ‹ 1 2 3 ›
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Danh sách thông báo | `message` nguyên văn, `createdAtUtc`; mới nhất trước | `GET /api/notifications` |
| 2 | Phân trang | `page`, `pageSize` (mặc định 20, tối đa 100), `totalCount` | như trên |

**Trạng thái** — rỗng: "Chưa có thông báo nào."

**Hành vi**

- Thông báo của tài khoản, không lọc theo con. Có năm loại sự kiện: hóa đơn mới hoặc hóa đơn chưa
  thanh toán bị sửa; sự cố hoặc sức khỏe nhanh mới; thông báo nghỉ học; ảnh hoạt động mới; phản
  ánh mình gửi đã được xử lý xong (FR-NOTI-01).
- Không có đã đọc hay chưa đọc, không xóa (D25).
- Chưa mở thẳng tới chi tiết được, cùng lý do như SCR-MED-04 (§11 mục 2).

**Quy tắc liên quan** — D25, D39 mục 6.

### SCR-PAR-09 — Phản ánh tới Ban giám hiệu

- **Mục đích:** Phụ huynh gửi phản ánh về con tới Ban giám hiệu mà không qua giáo viên, rồi theo dõi kết quả xử lý.
- **Route:** `/parent/complaints` · **Vai trò:** Phụ huynh
- **Yêu cầu:** FR-COMPLAINT-01 · UC-COMPLAINT-01 · AC-COMPLAINT-01, AC-COMPLAINT-02
- **Hiện trạng:** đã làm · API có: `GET /api/children/mine`, `POST` và
  `GET /api/children/{childId}/complaints` (thẻ FR-COMPLAINT-01, FR-COMPLAINT-02)

**Bố cục**

```text
[1] Con [ Nguyễn Văn A ▾ ]
[2] Gửi phản ánh tới Ban giám hiệu
    Phản ánh gửi thẳng tới Ban giám hiệu, giáo viên không xem được.
    Gửi xong không sửa hay xóa được.
    [                                                         ]  0/2000
                                                    ( Gửi phản ánh )
[3] Phản ánh về Nguyễn Văn A — gồm cả phản ánh do phụ huynh khác của con gửi
    16/10/2026 10:20 · Đang xử lý
    <nội dung phản ánh>
    12/10/2026 08:05 · Đã xử lý lúc 14/10/2026 16:30
    <nội dung phản ánh>
    Kết quả: <kết quả xử lý>
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Chọn con | Danh sách con | `GET /api/children/mine` |
| 2 | Gửi phản ánh | Hai câu cố định: phản ánh gửi thẳng tới Ban giám hiệu, giáo viên không xem được; gửi xong không sửa hay xóa được. Nội dung bắt buộc, ≤ 2000 ký tự sau khi bỏ khoảng trắng hai đầu, có đếm ký tự | `POST /api/children/{childId}/complaints` |
| 3 | Phản ánh của con | `createdAtUtc`, `status`, `content`; phản ánh đã xử lý thêm `resolvedAtUtc`, `resolution`. Mới nhất trước, không phân trang. Tiêu đề ghi rõ danh sách gồm cả phản ánh do phụ huynh khác của con gửi, vì response không cho biết ai gửi; không có người xử lý (D45) | `GET /api/children/{childId}/complaints` |

**Trạng thái** — rỗng: "Chưa có phản ánh nào về con."

**Hành vi**

1. Kiểm tra phía client: "Vui lòng nhập nội dung phản ánh", "Nội dung phản ánh không được vượt
   quá 2000 ký tự".
2. Gửi → hộp thoại xác nhận "Gửi phản ánh về <họ tên con> tới Ban giám hiệu? Phản ánh đã gửi
   không sửa và không xóa được." → gửi `{ content }`. Không gửi trạng thái hay người gửi; backend
   tự đặt (D44).
3. Thành công → xóa ô nội dung, báo "Đã gửi phản ánh. Ban giám hiệu sẽ báo kết quả qua Thông
   báo.", tải lại vùng 3. Thất bại → giữ nguyên chữ đã nhập.
4. Không có nút sửa hay xóa phản ánh đã gửi.
5. Xử lý xong thì chỉ phụ huynh đã gửi nhận thông báo ở SCR-PAR-08; phụ huynh khác của con thấy
   kết quả ở vùng 3.

**Quy tắc liên quan** — BR-COMPLAINT-01, BR-COMPLAINT-03, BR-SCOPE-01; D39 mục 10, 18; D44, D45.

### SCR-PAR-10 — Ngân hàng giả lập

- **Mục đích:** Công cụ demo đóng vai app ngân hàng của phụ huynh: chuyển khoản vào tài khoản của trường để hệ thống nhận giao dịch qua webhook.
- **Route:** `/parent/mock-bank` · **Vai trò:** Phụ huynh · chỉ khi `NEXT_PUBLIC_MOCK_BANK_ENABLED=true`
- **Yêu cầu:** D57 · UC-TUITION-07 · AC-TUITION-27
- **Hiện trạng:** đã làm · API có: `POST /api/mock-bank/transfers` gửi `{ amount, content }`

**Bố cục**

```text
[1] NGÂN HÀNG GIẢ LẬP — Môi trường demo, không có giao dịch tiền thật
[2] Chuyển đến   Tài khoản của trường
    Số tiền      [ 1500000        ] ₫
    Nội dung     [ HPK7M2Q9XA      ]   10/100
                                                    ( Chuyển khoản )
──── Sau khi chuyển ────
[3] Biên lai: MOCK20261114091233A7F2 · 1.500.000 ₫ · "HPK7M2Q9XA" · 14/11/2026 09:12
    Quay lại "Học phí và hóa đơn" và bấm kiểm tra lại trạng thái.
```

**Vùng**

| # | Thành phần | Dữ liệu | API |
| :---- | :---- | :---- | :---- |
| 1 | Nhãn | Văn bản cố định, nổi bật | — |
| 2 | Form chuyển khoản | `amount`, `content` điền sẵn từ query `amount`, `content` (SCR-PAR-06), sửa được; tài khoản nhận là nhãn cố định, backend tự điền số tài khoản của trường | `POST /api/mock-bank/transfers` |
| 3 | Biên lai | `transactionId`, `amount`, `content`, `transactionAtUtc` | — |

**Hành vi**

1. Kiểm tra phía client: số tiền là số nguyên dương, tối đa 10 chữ số; nội dung bắt buộc, ≤ 100 ký
   tự. Không chặn nội dung "sai mã": thử chuyển sai là mục đích của màn hình.
2. Chuyển khoản → hộp thoại xác nhận số tiền và nội dung → gửi. Thành công → hiện biên lai, xóa
   form. Biên lai **không** nói hóa đơn đã thanh toán chưa: ngân hàng không biết hóa đơn (D57).
3. 502 (webhook không nhận) → message của backend; coi như chưa chuyển. 404 (backend không bật ngân
   hàng giả lập) → "Ngân hàng giả lập đang tắt."
4. Màn hình không có trên menu; vào từ SCR-PAR-06.

**Quy tắc liên quan** — D21 mục 2, D46 mục 2, D57.

---

## 11. Điểm còn mở

Các điểm Lead cần chốt. Chốt xong thì sửa màn hình liên quan ở trên và bỏ mục khỏi danh sách này.

1. ~~**SCR-ACC-01 và SCR-PAR-01 làm gì.**~~ Đã chốt: chuyển tới màn đầu menu như ba vai trò còn lại
   (xem SCR-ACC-01, SCR-PAR-01). Giữ số mục để các tham chiếu "§11 mục N" trong code không lệch.
2. **Mở thông báo sang chi tiết.** Thẻ Trello muốn mở thông báo sự cố sang lịch sử của trẻ
   (SCR-MED-04 → SCR-MED-02), FR-INCIDENT-03 nói phụ huynh "mở thông báo sự cố". Nhưng
   `NotificationResponse` chỉ có `id`, `message`, `createdAtUtc`. Cần thêm trường tham chiếu (cân
   nhắc D45), hoặc bỏ yêu cầu mở thẳng. Thông báo phản ánh mới của Admin (SCR-ADM-05 → SCR-ADM-04)
   cũng vướng như vậy.
3. **Đính thêm ảnh vào sự cố đã lưu.** `user-roles.md` §7 cho giáo viên "Tạo / đính thêm" ảnh sự cố,
   nhưng giáo viên không có danh sách sự cố, nên chỉ đính được ngay sau khi tạo. Chốt phạm vi.
4. **Chọn GVCN và giáo viên phụ.** Cả hai hộp thoại của SCR-ADM-03 lọc giáo viên từ
   `GET /api/users`, không biết tài khoản nào đã có hồ sơ giáo viên; chọn nhầm thì backend mới báo
   lỗi. Chốt có cần API trả riêng giáo viên đã có hồ sơ không.
5. **Xuất Excel/PDF (SCR-ACC-03)** cần thư viện mới: chọn thư viện và Lead duyệt (D35).

# Use Case — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Các use case của hệ thống: ai thực hiện, điều kiện tiên quyết, luồng chính, luồng ngoại lệ
và dữ liệu trả về. Mỗi use case ứng với một hoặc vài yêu cầu chức năng trong
`functional-requirements.md`.

---

## 1. Xác thực

### UC-AUTH-01 — Đăng nhập
- **Tác nhân chính:** Mọi vai trò (Admin / Ban giám hiệu, Giáo viên, Kế toán / Văn phòng, Y tế, Phụ huynh)
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Truy cập được các chức năng cho phép với vai trò của tác nhân.
- **Điều kiện tiên quyết:** Tác nhân có tài khoản đã đăng ký, gắn với một vai trò, đang hoạt động.
- **Xác thực:** Không cần phiên trước khi đăng nhập.
- **Kiểm tra dữ liệu:** Email chuẩn hóa chữ thường trước khi so sánh; mật khẩu so với hash đã lưu (D20).
- **Luồng chính:**
  1. Tác nhân gửi thông tin đăng nhập lên hệ thống.
  2. Hệ thống xác thực tác nhân và nhận diện vai trò.
  3. Hệ thống cấp phiên chứa định danh và vai trò của tác nhân.
- **Dữ liệu trả về:** Phiên đăng nhập; phiên không chứa họ tên hay thông tin cá nhân khác (D20).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Sai thông tin đăng nhập:** Hệ thống không cấp phiên. Trả 401 với **cùng một** thông báo "Email hoặc mật khẩu không đúng." cho cả trường hợp email không tồn tại lẫn sai mật khẩu (D20).
  - **E2 — Hành động ngoài vai trò:** Tác nhân đã xác thực cố thực hiện hành động không được phép với vai trò của mình; hệ thống từ chối theo X-403 (FR-AUTH-02).
  - **E3 — Tài khoản đã bị vô hiệu hóa:** Không cấp phiên; phiên cũ (nếu còn) bị từ chối từ request kế tiếp theo X-401 (D20, BR-USER-03).
- **Luồng lạm dụng:**
  - **A1 — Dò mật khẩu từ một máy:** Thử quá 5 lần trong 1 phút từ một IP thì bị chặn tạm, kể cả khi lần thử sau đúng mật khẩu (D20).
  - **A2 — Sửa vai trò trong phiên:** Phiên bị sửa không qua được kiểm tra chữ ký → X-401; vai trò luôn được đọc lại từ DB (D20).
- **Hậu điều kiện:** Tác nhân được hệ thống nhận diện kèm vai trò trong suốt phiên làm việc, cho tới khi hết hạn, tác nhân đăng xuất (UC-AUTH-02), hoặc tài khoản bị vô hiệu hóa/đổi vai trò/đặt lại mật khẩu.
- **Mã FR liên quan:** FR-AUTH-01, FR-AUTH-02

### UC-AUTH-02 — Đăng xuất
- **Tác nhân chính:** Mọi vai trò
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Kết thúc phiên làm việc sao cho phiên đó không dùng lại được.
- **Điều kiện tiên quyết:** Tác nhân đang đăng nhập.
- **Xác thực:** Bắt buộc.
- **Phân quyền:** Mọi vai trò; tác nhân chỉ kết thúc được phiên của **chính mình** — định danh lấy từ phiên, không nhận từ client (D44).
- **Luồng chính:**
  1. Tác nhân yêu cầu đăng xuất.
  2. Hệ thống làm mọi phiên đang có hiệu lực của tác nhân đó ngừng dùng được (tăng `token_version` — D48).
  3. Hệ thống ghi sự kiện `logout` (D50).
  4. Giao diện xóa phiên đang giữ và đưa tác nhân về màn hình đăng nhập.
- **Dữ liệu trả về:** Chỉ xác nhận thành công; không dữ liệu nào khác (D45).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Gọi đăng xuất khi không có phiên hợp lệ:** X-401, không thực hiện gì.
- **Luồng lạm dụng:**
  - **A1 — Dùng lại phiên cũ sau khi đã đăng xuất (ví dụ token đã sao ra Postman):** Bị từ chối theo X-401 ngay ở request kế tiếp (D48).
  - **A2 — Cố đăng xuất người khác:** Không có tham số chỉ định người dùng, nên không thực hiện được. Admin muốn chấm dứt phiên của một người thì vô hiệu hóa tài khoản hoặc đổi vai trò (UC-USER-01, UC-USER-02) — cả hai đều có cùng hiệu lực (D48).
- **Hậu điều kiện:** Mọi phiên của tác nhân trên mọi thiết bị đều không dùng được; đăng nhập lại cấp phiên mới bình thường.
- **Mã FR liên quan:** FR-AUTH-03

### UC-AUTH-03 — Kích hoạt và bảo vệ tài khoản phụ huynh
- **Tác nhân chính:** Mọi vai trò
- **Tác nhân hỗ trợ:** Dịch vụ Gmail SMTP.
- **Mục tiêu:** Tự kiểm soát mật khẩu và email nhận mã.
- **Điều kiện tiên quyết:** Có tài khoản tự quản theo D20 do Admin tạo, không bị vô hiệu hóa.
- **Xác thực:** OTP cho kích hoạt và khôi phục. Đổi thông tin khi có phiên phải xác nhận mật khẩu hiện tại.
- **Kiểm tra dữ liệu:** Email chuẩn hóa, OTP đúng người và mục đích, mật khẩu 8–128 ký tự (D20).
- **Luồng chính:**
  1. Phụ huynh nhận lời mời, mở trang kích hoạt, nhập email, mã và mật khẩu mới hai lần.
  2. Hệ thống kiểm tra, tiêu thụ mã, lưu hash và xác minh email trong cùng giao dịch.
  3. Phụ huynh đăng nhập. Kế toán có thể liên kết trẻ theo UC-STU-02.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Quên mật khẩu:** Nhập email, nhận phản hồi chung. Nếu đủ điều kiện, nhận OTP khôi phục và xác nhận cùng mật khẩu mới.
  - **E2 — Đã đăng nhập:** Xác nhận mật khẩu cũ để đổi mật khẩu. Khi đổi email, xác minh thêm mã gửi riêng tới từng địa chỉ, từ chối nếu email mới đã được dùng.
  - **E3 — Mã sai, hết hạn, đã dùng hoặc bị thay:** Không thay đổi tài khoản. Có thể yêu cầu gửi lại theo D54. Nếu thư mời không đến, liên hệ Admin gửi lại.
- **Luồng lạm dụng:**
  - **A1 — Dùng mã sai mục đích hoặc gửi đồng thời:** Từ chối mã sai mục đích, mỗi mã chỉ cho một lần thành công.
- **Hậu điều kiện:** Thành công thì ghi sự kiện, hủy mã và phiên cũ, yêu cầu đăng nhập. Không tạo thêm tài khoản.
- **Mã FR liên quan:** FR-AUTH-04

---

## 2. Quản lý Người dùng & Phân quyền

### UC-USER-01 — Quản lý tài khoản người dùng
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Duy trì tập hợp tài khoản người dùng của hệ thống.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Admin.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác). Phạm vi: mọi tài khoản.
- **Kiểm tra dữ liệu:** Vai trò bắt buộc và thuộc 5 giá trị (không có vai trò mặc định — D43 mục 5); họ tên bắt buộc, ≤ 100 ký tự; email đúng định dạng, ≤ 254 ký tự, không trùng sau khi chuẩn hóa chữ thường; chỉ nhập mật khẩu cho nhân sự chưa tự quản, 8–128 ký tự khi tạo và khi đặt lại, hash ngay, không lưu thô (D20).
- **Luồng chính:**
  1. Admin mở danh sách tài khoản người dùng.
  2. Admin nhập họ tên, email, vai trò. Với Phụ huynh, gửi lời mời hoặc gửi lại khi còn chờ. Admin có thể sửa họ tên, khóa và mở lại. Chỉ nhân sự chưa tự quản mới cho sửa email hoặc đặt lại mật khẩu.
  3. Hệ thống lưu tài khoản, gắn với vai trò đã chọn.
- **Dữ liệu trả về:** Họ tên, email, vai trò, trạng thái hoạt động. **Không bao giờ** trả mật khẩu hay hash (D45).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Thiếu vai trò hoặc vai trò không hợp lệ:** X-400, không tạo tài khoản.
  - **E2 — Email đã tồn tại:** Từ chối, không tạo tài khoản trùng.
  - **E3 — Vô hiệu hóa:** Đặt `is_active = false`, không xóa cứng (D39 mục 7). Người bị vô hiệu hóa bị X-401 từ request kế tiếp; dữ liệu họ đã ghi nhận được giữ nguyên (D37).
  - **E4 — Vai trò khác gọi chức năng:** X-403.
  - **E5 — Họ tên, email hoặc mật khẩu không hợp lệ:** Trống, sai định dạng hoặc ngoài giới hạn độ dài → X-400, tài khoản giữ nguyên.
  - **E6 — Vô hiệu hóa tài khoản đã bị vô hiệu hóa, hoặc mở lại tài khoản đang hoạt động:** X-409, không ghi `security_events` (D39 mục 7).
- **Luồng lạm dụng:**
  - **A1 — Admin tự vô hiệu hóa chính mình, hoặc vô hiệu hóa Admin đang hoạt động cuối cùng:** X-409; tài khoản giữ nguyên (BR-USER-05, D39 mục 7).
- **Hậu điều kiện:** Tài khoản được mời chờ UC-AUTH-03. Vô hiệu hóa chặn truy cập, mở lại không bỏ qua kích hoạt.
- **Mã FR liên quan:** FR-USER-01

### UC-USER-02 — Quản lý vai trò / phân quyền
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Đổi vai trò của một người dùng trong 5 vai trò cố định.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Admin; tài khoản đích tồn tại.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Vai trò mới thuộc 5 giá trị cố định.
- **Luồng chính:**
  1. Admin chọn một người dùng.
  2. Admin chọn vai trò mới cho người dùng đó trong 5 vai trò cố định.
  3. Hệ thống lưu vai trò mới và giữ cờ khóa. Chuyển sang Phụ huynh lần đầu yêu cầu kích hoạt (D20).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Vai trò không hợp lệ:** X-400.
  - **E2 — Vai trò khác gọi chức năng:** X-403.
  - **E3 — Đổi sang đúng vai trò đang có:** X-409, không ghi `security_events` (D39 mục 7).
  - **E4 — Tài khoản chờ kích hoạt:** X-409, không đổi vai trò.
- **Luồng lạm dụng:**
  - **A1 — Người bị hạ quyền tiếp tục dùng phiên cũ:** Bị X-401 từ request kế tiếp, vì vai trò được đọc lại từ DB (D20).
  - **A2 — Admin tự đổi vai trò của chính mình, hoặc hạ vai trò Admin đang hoạt động cuối cùng:** X-409; vai trò giữ nguyên (BR-USER-05, D39 mục 7).
- **Hậu điều kiện:** Người dùng có vai trò mới; quyền của vai trò cũ mất hiệu lực ngay. Không có cấu hình quyền chi tiết theo vai trò hay theo người (D39, D40).
- **Mã FR liên quan:** FR-USER-02

---

## 3. Quản lý Lớp

### UC-CLASS-01 — Xếp trẻ vào lớp theo nhóm tuổi
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Tổ chức những trẻ đã nhập học vào lớp phù hợp độ tuổi.
- **Điều kiện tiên quyết:** Trẻ có hồ sơ nhập học (FR-STU-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Trẻ và lớp tồn tại; lớp chưa lưu trữ (BR-CLASS-05); tuổi của trẻ (tính từ ngày sinh đã lưu) nằm trong khoảng tuổi của khối chứa lớp (BR-CLASS-03); lớp còn chỗ theo sĩ số tối đa (BR-CLASS-06); giáo viên được gán làm chủ nhiệm không đang là giáo viên phụ của lớp đó (BR-CLASS-04).
- **Luồng chính:**
  1. Admin xem lại những trẻ cần được xếp lớp.
  2. Admin xếp một trẻ vào một lớp đang hoạt động của khối khớp nhóm tuổi.
  3. Hệ thống ghi nhận việc xếp lớp của trẻ.
- **Dữ liệu trả về:** Chỉ thông tin cần để xếp lớp — họ tên, ngày sinh, lớp hiện tại; không có dữ liệu điểm danh, sức khỏe, học phí (D40 mục 3, D45).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Lớp không khớp độ tuổi:** Từ chối, không ghi nhận (X-400).
  - **E2 — Trẻ chưa có hồ sơ nhập học:** Không hoàn tất việc xếp lớp.
  - **E3 — Vai trò khác gọi chức năng:** X-403.
  - **E4 — Gán giáo viên chủ nhiệm cho người đang là giáo viên phụ của lớp:** Từ chối, giáo viên chủ nhiệm giữ nguyên (X-409, BR-CLASS-04).
  - **E5 — Lớp đã lưu trữ:** Từ chối xếp trẻ hay gán giáo viên chủ nhiệm (X-409, BR-CLASS-05).
  - **A1 — Xếp nhiều trẻ:** Admin chọn tối đa 50 trẻ và một lớp; tất cả hoặc không — một trẻ sai tuổi (X-400), lớp không đủ chỗ cho cả lô (X-409) thì không trẻ nào được xếp (D39 mục 21).
  - **E6 — Lớp đã đủ sĩ số tối đa:** Từ chối, trẻ giữ lớp cũ (X-409, BR-CLASS-06). Hai Admin cùng xếp vào chỗ trống cuối cùng thì chỉ một yêu cầu thành công.
- **Hậu điều kiện:** Mỗi trẻ đã xếp gắn với một lớp phù hợp nhóm tuổi. Việc gán giáo viên chủ nhiệm và giáo viên phụ (UC-CLASS-02) cho lớp quyết định phạm vi dữ liệu của giáo viên đó (BR-SCOPE-02).
- **Mã FR liên quan:** FR-CLASS-01, FR-CLASS-04

### UC-CLASS-02 — Phân công giáo viên phụ cho lớp
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Mỗi lớp có đủ giáo viên làm việc trên hệ thống, để ngày giáo viên chủ nhiệm vắng vẫn có người điểm danh, giao trẻ và ghi sức khỏe, sự cố.
- **Điều kiện tiên quyết:** Giáo viên được phân công có tài khoản vai trò Giáo viên đang hoạt động và có hồ sơ giáo viên (FR-TEACHER-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Lớp tồn tại; danh sách không có giáo viên trùng nhau; mỗi tài khoản là giáo viên đang hoạt động có hồ sơ và không phải giáo viên chủ nhiệm của lớp đó (BR-CLASS-04).
- **Luồng chính:**
  1. Admin mở danh sách lớp, thấy giáo viên chủ nhiệm và các giáo viên phụ của từng lớp.
  2. Admin chọn lại toàn bộ danh sách giáo viên phụ của một lớp.
  3. Hệ thống thay danh sách giáo viên phụ của lớp bằng danh sách mới.
- **Dữ liệu trả về:** Lớp kèm giáo viên chủ nhiệm và danh sách giáo viên phụ (id tài khoản, họ tên); không kèm dữ liệu trẻ (D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Gỡ hết giáo viên phụ:** Admin gửi danh sách rỗng; lớp chỉ còn giáo viên chủ nhiệm.
  - **A2 — Giáo viên lớp khác đến trông thay:** Admin thêm giáo viên đó làm giáo viên phụ trong thời gian trông thay, rồi gỡ ra.
  - **E1 — Danh sách có giáo viên trùng nhau:** Từ chối (X-400).
  - **E2 — Lớp không tồn tại:** X-404.
  - **E3 — Tài khoản không phải giáo viên đang hoạt động có hồ sơ, hoặc đang là giáo viên chủ nhiệm của lớp:** Từ chối, danh sách cũ giữ nguyên (X-409).
  - **E4 — Vai trò khác gọi chức năng:** X-403.
  - **E5 — Lớp đã lưu trữ:** Từ chối, không đổi phân công (X-409, BR-CLASS-05).
- **Hậu điều kiện:** Giáo viên phụ thao tác được với trẻ lớp đó từ request kế tiếp, như giáo viên chủ nhiệm (BR-SCOPE-02); giáo viên bị gỡ mất quyền ngay ở request kế tiếp. Bản ghi đã tạo vẫn giữ người ghi nhận là giáo viên đã tạo.
- **Mã FR liên quan:** FR-CLASS-02

### UC-CLASS-03 — Quản lý lớp theo khối
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Mỗi khối có đủ lớp cho số trẻ nhập học, mỗi lớp có sĩ số phù hợp.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Admin. Ba khối Mầm, Chồi, Lá có sẵn (D39 mục 3).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Khối tồn tại; tên lớp không trống, tối đa 100 ký tự, không trùng tên lớp khác kể cả lớp đã lưu trữ, so không phân biệt hoa thường; sĩ số nếu có thì từ 1 trở lên và tối thiểu không lớn hơn tối đa; lớp đang sửa hay lưu trữ chưa bị lưu trữ (BR-CLASS-05, BR-CLASS-06).
- **Luồng chính:**
  1. Admin mở danh sách lớp, nhóm theo khối, mỗi lớp kèm số trẻ hiện có và sĩ số.
  2. Admin tạo lớp: chọn khối, nhập tên và (tùy chọn) sĩ số tối thiểu, tối đa.
  3. Hệ thống tạo lớp đang hoạt động, chưa có trẻ và giáo viên.
- **Dữ liệu trả về:** Lớp kèm khối, khoảng tuổi của khối, sĩ số, số trẻ hiện có và giáo viên; không kèm danh sách hay dữ liệu từng trẻ (D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Sửa lớp:** Admin đổi tên, sĩ số, hoặc khối khi lớp chưa có trẻ.
  - **A2 — Lưu trữ lớp:** Admin lưu trữ lớp đã chuyển hoặc gỡ hết trẻ. Lớp rời khỏi danh sách xếp lớp, phân công và dashboard; giáo viên chủ nhiệm và giáo viên phụ của lớp bị gỡ; ảnh hoạt động của lớp được giữ nguyên.
  - **A3 — Lớp dưới sĩ số tối thiểu:** Danh sách lớp hiện cảnh báo; Admin vẫn xếp, chuyển hay gỡ trẻ bình thường.
  - **E1 — Dữ liệu sai hình dạng** (tên trống hoặc quá dài, sĩ số nhỏ hơn 1, tối thiểu lớn hơn tối đa): X-400.
  - **E2 — Lớp hoặc khối không tồn tại:** X-404.
  - **E3 — Tên trùng lớp khác, kể cả chỉ khác hoa thường:** Từ chối, không tạo hay đổi tên (X-409).
  - **E4 — Đổi khối hoặc lưu trữ lớp còn trẻ:** Từ chối, lớp giữ nguyên (X-409).
  - **E5 — Hạ sĩ số tối đa xuống dưới số trẻ đang có:** Từ chối, sĩ số cũ giữ nguyên (X-409).
  - **E6 — Sửa hoặc lưu trữ lớp đã lưu trữ:** X-409.
  - **E7 — Vai trò khác gọi chức năng:** X-403.
- **Hậu điều kiện:** Lớp mới dùng được ngay cho xếp trẻ (UC-CLASS-01) và phân công giáo viên (UC-CLASS-02). Lớp đã lưu trữ không còn giáo viên nào có phạm vi trên lớp đó (BR-SCOPE-02). Không có lớp nào bị xóa.
- **Mã FR liên quan:** FR-CLASS-03, FR-CLASS-04

---

## 4. Nhập học

### UC-STU-01 — Quản lý hồ sơ nhập học của trẻ
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Thiết lập và duy trì hồ sơ nhập học của trẻ khi trẻ vào trường.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Kế toán.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Họ tên, ngày sinh, ngày nhập học theo D39 mục 2. Kế toán không gửi và không nhận `health_notes` (thuộc Y tế — UC-HEALTH-05).
- **Luồng chính:**
  1. Kế toán tạo hồ sơ nhập học cho trẻ mới vào trường.
  2. Kế toán cập nhật hồ sơ khi cần theo thời gian.
  3. Hệ thống lưu hồ sơ để các module khác dùng (phân lớp, điểm danh, sức khỏe, học phí).
- **Luồng thay thế / ngoại lệ:** X-400 khi thiếu trường bắt buộc; không có thao tác xóa hồ sơ (D40 mục 1).
- **Hậu điều kiện:** Trẻ có một hồ sơ nhập học. Liên kết phụ huynh–trẻ không thuộc use case này.
- **Mã FR liên quan:** FR-STU-01

### UC-STU-02 — Liên kết phụ huynh với trẻ
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Cho phụ huynh xem được dữ liệu của đúng con mình.
- **Điều kiện tiên quyết:** Trẻ đã có hồ sơ nhập học (UC-STU-01); Admin đã tạo tài khoản Phụ huynh (UC-USER-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Tài khoản được chọn có vai trò Phụ huynh, đã kích hoạt và đang hoạt động; liên kết chưa tồn tại (D39 mục 16).
- **Luồng chính:**
  1. Kế toán mở hồ sơ của trẻ.
  2. Kế toán tìm tài khoản Phụ huynh theo họ tên hoặc email; hệ thống chỉ trả id, họ tên và email (D45).
  3. Kế toán đối chiếu họ tên, email với giấy tờ nhập học rồi lưu liên kết.
  4. Hệ thống tạo liên kết và ghi `security_events` loại `guardian_link_changed` (D50); từ request kế tiếp, phụ huynh xem được dữ liệu của trẻ.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Gỡ liên kết gán sai hoặc không còn đúng:** Kế toán chọn phụ huynh trong danh sách đã liên kết với trẻ (gồm cả tài khoản đã bị vô hiệu hóa hoặc đã đổi vai trò). Hệ thống xóa liên kết và ghi `guardian_link_changed`; phụ huynh nhận X-404 khi xem trẻ đó từ request kế tiếp. Dữ liệu của trẻ giữ nguyên (D40 mục 1).
  - **E2 — Tài khoản không tồn tại, không phải Phụ huynh hoặc đang bị vô hiệu hóa:** X-400, cùng một message cho cả ba trường hợp.
  - **E3 — Liên kết đã tồn tại:** X-409.
  - **E4 — Trẻ không tồn tại, hoặc gỡ một liên kết không có:** X-404.
- **Luồng lạm dụng:**
  - **A1 — Phụ huynh tự gọi API liên kết mình với một trẻ khác:** X-403.
  - **A2 — Kế toán dùng danh sách tài khoản để xem vai trò hay trạng thái của tài khoản khác:** Không làm được; API chỉ trả id, họ tên và email của tài khoản Phụ huynh đang hoạt động, và liên kết với tài khoản không hợp lệ trả cùng một message dù tài khoản không tồn tại, sai vai trò hay đã bị vô hiệu hóa.
- **Hậu điều kiện:** Liên kết phụ huynh–trẻ phản ánh thay đổi; phạm vi "con mình" của phụ huynh đổi theo ngay.
- **Mã FR liên quan:** FR-STU-02

---

## 5. Quản lý Giáo viên

### UC-TEACHER-01 — Quản lý hồ sơ giáo viên
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Lập hồ sơ giáo viên để Admin phân công lớp được.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Kế toán; Admin đã tạo tài khoản vai trò Giáo viên (UC-USER-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Tài khoản được chọn có vai trò Giáo viên, đang hoạt động và chưa có hồ sơ.
- **Luồng chính:**
  1. Kế toán mở danh sách tài khoản Giáo viên đang hoạt động chưa có hồ sơ; hệ thống chỉ trả id, họ tên và email (D45).
  2. Kế toán chọn tài khoản rồi lập hồ sơ.
  3. Hệ thống lưu hồ sơ giáo viên để dùng cho việc phân công lớp.
  4. Kế toán xem danh sách và chi tiết các hồ sơ đã lập, gồm cả hồ sơ của tài khoản đã bị vô hiệu hóa hoặc đã đổi vai trò.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Tài khoản không tồn tại, không phải Giáo viên hoặc đang bị vô hiệu hóa:** X-400, cùng một message cho cả ba trường hợp.
  - **E2 — Tài khoản đã có hồ sơ:** X-409.
  - **E3 — Hồ sơ không tồn tại:** X-404.
- **Hậu điều kiện:** Hồ sơ giáo viên tồn tại; không sửa, không xóa được (D40 mục 1). Hồ sơ không cấp thêm quyền; quyền vẫn đến từ vai trò của tài khoản.
- **Mã FR liên quan:** FR-TEACHER-01

---

## 6. Điểm danh

### UC-ATT-01 — Ghi nhận điểm danh vào lớp
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Ghi nhận những trẻ nào có mặt ở lớp trong một ngày.
- **Điều kiện tiên quyết:** Trẻ có hồ sơ nhập học và đã được xếp vào lớp của giáo viên (FR-ATT-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Trẻ thuộc lớp giáo viên phụ trách, tính từ `classes.homeroom_teacher_id` và `class_teachers` (BR-SCOPE-02). Trẻ lớp khác → X-404.
- **Kiểm tra dữ liệu:** Trạng thái thuộc `Present` / `AbsentExcused` / `AbsentUnexcused` (D23). Người ghi nhận **không** nhận từ client mà lấy từ phiên đăng nhập (BR-AUTH-04).
- **Luồng chính:**
  1. Một trẻ đến lớp.
  2. Giáo viên đánh dấu trạng thái điểm danh của trẻ.
  3. Hệ thống kiểm tra trẻ thuộc lớp của giáo viên và chưa có bản điểm danh trong ngày.
  4. Hệ thống tạo bản ghi điểm danh cho trẻ đó trong ngày, ghi người ghi nhận là giáo viên đang đăng nhập.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Trạng thái ngoài 3 giá trị:** X-400.
  - **E2 — Trẻ không thuộc lớp mình / chưa xếp lớp:** X-404, không tạo bản ghi.
  - **E3 — Giáo viên chưa được gán lớp nào:** Không thấy trẻ nào; mọi yêu cầu → X-404 (fail closed — D46).
  - **A4 — Điểm danh cả lớp một lần:** Giáo viên đổi trạng thái của trẻ vắng trên danh sách mặc định có mặt rồi lưu một lần (tối đa 50 trẻ). Trẻ đã điểm danh hôm nay bị bỏ qua; một trẻ ngoài lớp mình làm cả lần gửi bị từ chối (X-404) (D39 mục 21).
  - **A5 — Trẻ vắng không phép:** Lưu xong, phụ huynh của trẻ nhận thông báo và trẻ vào danh sách cần liên hệ (UC-ATT-04).
- **Luồng lạm dụng:**
  - **A1 — Gửi điểm danh lần hai cùng ngày để ghi đè:** Từ chối, bản ghi đầu giữ nguyên (BR-ATTENDANCE-04).
  - **A2 — Gửi kèm mã người ghi nhận của đồng nghiệp:** Bị bỏ qua; bản ghi lưu giáo viên đang đăng nhập (BR-AUTH-04).
  - **A3 — Gửi kèm ngày hoặc giờ khác để ghi cho ngày khác hôm nay:** Bị bỏ qua; ngày điểm danh là hôm nay theo giờ Việt Nam, giờ ghi nhận là giờ server (BR-ATTENDANCE-06, D23).
- **Hậu điều kiện:** Tồn tại đúng một bản ghi điểm danh của trẻ cho ngày hôm đó; bản ghi không sửa được.
- **Mã FR liên quan:** FR-ATT-01

### UC-ATT-02 — Xem lịch sử điểm danh của con
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Xem lại lịch sử điểm danh đã qua của trẻ.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ; đã có bản ghi điểm danh (UC-ATT-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Trẻ có liên kết với phụ huynh trong `child_guardians` (BR-SCOPE-01). Trẻ khác → X-404.
- **Luồng chính:**
  1. Phụ huynh yêu cầu xem lịch sử điểm danh của con mình.
  2. Hệ thống kiểm tra trẻ được yêu cầu có liên kết với phụ huynh.
  3. Hệ thống truy xuất và hiển thị các lần điểm danh trước đó của trẻ.
- **Dữ liệu trả về:** Ngày, trạng thái, thời điểm ghi nhận của các lần điểm danh; không kèm dữ liệu trẻ khác (D45).
- **Luồng thay thế / ngoại lệ:** Không có dữ liệu → danh sách rỗng.
- **Luồng lạm dụng:**
  - **A1 — Đổi id trẻ trên URL sang trẻ khác:** X-404, không lộ việc trẻ đó tồn tại (D39 mục 10).
- **Hậu điều kiện:** Phụ huynh thấy lịch sử điểm danh giới hạn ở con mình.
- **Mã FR liên quan:** FR-ATT-02

### UC-ATT-03 — Xem lịch sử điểm danh của lớp mình
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Xem lại các bản ghi điểm danh đã có của lớp mình phụ trách.
- **Điều kiện tiên quyết:** Giáo viên đã được gán làm chủ nhiệm một lớp; đã có bản ghi điểm danh (UC-ATT-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Trẻ thuộc lớp giáo viên phụ trách, tính từ `classes.homeroom_teacher_id` và `class_teachers` (BR-SCOPE-02). Trẻ lớp khác → X-404.
- **Luồng chính:**
  1. Giáo viên chọn một ngày hoặc một trẻ trong lớp mình.
  2. Hệ thống tính phạm vi lớp của giáo viên từ database.
  3. Hệ thống trả về các bản ghi điểm danh trong phạm vi đó.
- **Dữ liệu trả về:** Ngày, trạng thái, thời điểm ghi nhận; chỉ của trẻ trong lớp mình (D45).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Giáo viên chưa được gán lớp:** Không trả bản ghi nào (fail closed, D46).
  - **E2 — Không có dữ liệu trong ngày được chọn:** Danh sách rỗng.
- **Luồng lạm dụng:**
  - **A1 — Gửi id lớp khác để mở rộng phạm vi:** Phạm vi tính từ database chứ không từ giá trị client gửi → X-404.
  - **A2 — Gửi yêu cầu sửa bản ghi điểm danh đã có:** Từ chối; bản ghi điểm danh không sửa được sau khi tạo (BR-ATTENDANCE-04).
- **Hậu điều kiện:** Không thay đổi dữ liệu.
- **Mã FR liên quan:** FR-ATT-03

### UC-ATT-04 — Theo dõi trẻ vắng không phép
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Admin / Ban giám hiệu (nhận trường hợp không liên lạc được).
- **Mục tiêu:** Mọi trẻ vắng không phép được nhà trường liên hệ trong ngày; trường hợp không liên lạc được tới Ban giám hiệu ngay.
- **Điều kiện tiên quyết:** Trẻ có bản điểm danh `AbsentUnexcused` của hôm nay (UC-ATT-01).
- **Xác thực / Phân quyền:** Bắt buộc / Giáo viên ghi kết quả, Admin xem danh sách cần xử lý (X-403 với vai trò khác).
- **Phạm vi:** Giáo viên: trẻ lớp mình (BR-SCOPE-02), ngoài phạm vi → X-404. Admin: trẻ toàn trường, chỉ họ tên, lớp và các lần liên hệ (D40 mục 3).
- **Kiểm tra dữ liệu:** Kết quả là `Reached` hoặc `Unreachable`; `Reached` bắt buộc ghi chú, ghi chú tối đa 500 ký tự (D39 mục 20). Người ghi và thời điểm lấy từ phiên đăng nhập và giờ server.
- **Luồng chính:**
  1. Giáo viên mở danh sách trẻ vắng không phép hôm nay của lớp, kèm người đón chính, người dự phòng và các lần liên hệ đã ghi.
  2. Giáo viên gọi người đón chính bằng điện thoại của mình, không được thì gọi người dự phòng.
  3. Giáo viên ghi kết quả của lần gọi.
  4. Hệ thống lưu lần liên hệ; kết quả của trẻ là lần ghi sau cùng.
- **Dữ liệu trả về:** Bản điểm danh, họ tên trẻ, họ tên, mối liên hệ, số điện thoại của người đón, các lần liên hệ; không kèm số CCCD hay ảnh khuôn mặt (D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Không liên lạc được:** Giáo viên ghi `Unreachable`; mọi Admin đang hoạt động nhận thông báo; trẻ vào danh sách cần xử lý của Admin.
  - **A2 — Gọi lại sau:** Giáo viên ghi thêm lần liên hệ mới; kết quả cập nhật theo lần sau cùng.
  - **A3 — Đến 10:00 chưa có lần liên hệ nào:** Trẻ hiện trong danh sách cần xử lý của Admin.
  - **E1 — Ghi cho bản điểm danh không phải `AbsentUnexcused` hoặc không phải hôm nay:** X-409.
  - **E2 — `Reached` không kèm ghi chú, ghi chú quá 500 ký tự, kết quả ngoài 2 giá trị:** X-400.
- **Luồng lạm dụng:**
  - **A4 — Sửa trạng thái điểm danh thành có phép qua lần liên hệ:** Không có chức năng này; trạng thái điểm danh giữ nguyên (BR-ATTENDANCE-04), lý do ghi vào ghi chú.
  - **A5 — Sửa hoặc xóa lần liên hệ đã ghi:** Không có chức năng này.
- **Hậu điều kiện:** Mỗi lần liên hệ là một bản ghi chỉ đọc; Ban giám hiệu biết trường hợp không liên lạc được trong ngày.
- **Mã FR liên quan:** FR-ATT-04

---

## 7. Đón trả trẻ

### UC-PICKUP-01 — Ghi nhận điểm danh đón về
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Người đón chính hoặc người dự phòng (nghe điện thoại xác minh, ngoài hệ thống).
- **Mục tiêu:** Chỉ giao trẻ cho người đã đăng ký hoặc người được họ xác nhận, và ghi nhận ai đã đón trẻ.
- **Điều kiện tiên quyết:** Trẻ đã được điểm danh vào lớp trong ngày (UC-ATT-01); phụ huynh đã đăng ký người đón chính (UC-PICKUP-02).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Trẻ thuộc lớp giáo viên phụ trách, tính từ `classes.homeroom_teacher_id` và `class_teachers` (BR-SCOPE-02); thông tin người đón chỉ của trẻ đó.
- **Kiểm tra dữ liệu:** Bản điểm danh thuộc đúng trẻ và đúng ngày; `pickupMethod` thuộc 3 giá trị; người đón hoặc người xác nhận được chọn là người đã đăng ký **cho chính trẻ này** (BR-PICKUP-04); với `PhoneConfirmed` thì họ tên người đến đón bắt buộc, ≤ 100 ký tự; người ghi nhận lấy từ phiên đăng nhập.
- **Luồng chính:**
  1. Một người tới đón trẻ.
  2. Giáo viên mở thông tin người đón của trẻ: người đón chính trước, người dự phòng sau, mỗi người có ảnh khuôn mặt, họ tên, mối liên hệ, số điện thoại, số CCCD (D24). Ảnh mở qua URL ký hạn 60 phút (D53).
  3. Giáo viên so khuôn mặt người đến đón với ảnh; khi cần thì so số CCCD người đó xuất trình.
  4. Người đến đón khớp người chính hoặc người dự phòng: giáo viên giao trẻ và chọn người đó.
  5. Hệ thống kiểm tra, chép họ tên người đón đã đăng ký vào bản ghi và tạo bản ghi đón về với `pickup_method` là `Primary` hoặc `Backup`.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Người đến đón không khớp ai:** Giáo viên gọi người đón chính; không nghe máy thì gọi người dự phòng. Một trong hai xác nhận → giáo viên giao trẻ, nhập họ tên người đến đón, chọn người đã xác nhận; hệ thống tạo bản ghi `PhoneConfirmed`, lưu cả họ tên người xác nhận (D39 mục 11).
  - **E2 — Không ai xác nhận:** Không giao trẻ, không tạo bản ghi đón về. Nhà trường tiếp tục liên hệ ngoài hệ thống (D39 mục 11).
  - **E3 — Trẻ không thuộc lớp mình:** X-404.
  - **E4 — Trẻ chưa có bản điểm danh trong ngày:** Không tạo bản ghi đón về.
  - **E5 — Trẻ chưa có người đón chính:** X-409; không có ai để đối chiếu hay gọi xác minh.
  - **E6 — `PhoneConfirmed` thiếu họ tên người đến đón hoặc họ tên dài quá 100 ký tự:** X-400.
- **Luồng lạm dụng:**
  - **A1 — Chọn người đón hoặc người xác nhận đã đăng ký của trẻ khác:** Từ chối, không tạo bản ghi (BR-PICKUP-04).
  - **A2 — Ghi đón về lần hai cho cùng bản điểm danh:** Từ chối (BR-PICKUP-06).
  - **A3 — Ghi đón về cho trẻ có trạng thái vắng:** X-409, không tạo bản ghi (BR-PICKUP-11).
  - **A4 — Gửi kèm họ tên người đón tự chọn cho cách đón `Primary`/`Backup`:** Bị bỏ qua; họ tên chép từ người đón đã đăng ký (D44 mục 2).
- **Hậu điều kiện:** Tồn tại đúng một bản ghi đón về, gắn với bản điểm danh của ngày và giáo viên ghi nhận, lưu cách đón và họ tên người thực tế đón trẻ.
- **Mã FR liên quan:** FR-PICKUP-01, FR-PICKUP-02

### UC-PICKUP-02 — Quản lý người đón đã đăng ký
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Đăng ký người đón chính và người dự phòng của con mình, đủ thông tin để giáo viên xác minh.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác, kể cả Giáo viên).
- **Phạm vi:** Trẻ có liên kết với phụ huynh (BR-SCOPE-01). Trẻ khác → X-404.
- **Kiểm tra dữ liệu:** Họ tên (≤ 100 ký tự), mối liên hệ với trẻ (≤ 50 ký tự), số điện thoại (10 chữ số, bắt đầu bằng 0), số CCCD (12 chữ số) đều bắt buộc; đúng 1 ảnh khuôn mặt JPEG/PNG ≤ 5 MB, bắt buộc khi thêm, tùy chọn khi sửa (D24, BR-PICKUP-08); `consentConfirmed = true` ở mỗi lần thêm hoặc sửa (BR-PICKUP-10). Kiểm tra ảnh **trước** khi lưu vào Storage; thời điểm và người xác nhận đồng ý lấy từ giờ server và phiên đăng nhập.
- **Luồng chính:**
  1. Phụ huynh mở thông tin người đón của con mình.
  2. Phụ huynh nhập thông tin người đón chính và đánh dấu ô xác nhận người đó đồng ý cung cấp thông tin (D24).
  3. Hệ thống kiểm tra dữ liệu, lưu ảnh vào bucket private, lưu người đón kèm thời điểm và người đã xác nhận đồng ý, sẵn sàng cho việc xác minh lúc đón trẻ (UC-PICKUP-01).
  4. Phụ huynh tùy chọn thêm một người dự phòng theo cùng các bước 2–3.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Thay thông tin người đón chính hoặc dự phòng:** Cho phép; ảnh mới (nếu có) thay ảnh cũ và file ảnh cũ bị xóa khỏi Storage. Lịch sử đón không đổi vì bản ghi đón lưu họ tên tại thời điểm đón (BR-PICKUP-07).
  - **E2 — Xóa người dự phòng:** Cho phép; file ảnh bị xóa khỏi Storage (D40 mục 1).
  - **E3 — Xóa người đón chính:** Từ chối; người đón chính chỉ thay được (BR-PICKUP-07).
  - **E4 — Thêm người đón chính khi đã có, hoặc thêm người dự phòng khi chưa có người chính:** X-409 (BR-PICKUP-03).
  - **E5 — Người dự phòng trùng số CCCD với người đón chính:** X-409 (BR-PICKUP-08).
  - **E6 — Thiếu hoặc sai định dạng một thông tin, ảnh sai định dạng hoặc quá 5 MB:** X-400; không lưu gì, kể cả ảnh.
  - **E7 — Không đánh dấu ô xác nhận đồng ý:** X-400; không lưu gì, kể cả ảnh (BR-PICKUP-10).
- **Luồng lạm dụng:**
  - **A1 — Đổi id trẻ để thêm người đón cho trẻ không phải con mình:** X-404.
  - **A2 — Sửa thông tin người đón để thay đổi lịch sử đón:** Không làm được; bản ghi đón lưu họ tên riêng, không trỏ tới người đón hiện tại (D24).
  - **A3 — Mở ảnh khuôn mặt bằng đường dẫn file đoán được trong Storage:** Không mở được; bucket private, mọi lượt xem phải qua API (D53).
  - **A4 — Gọi thẳng API bỏ qua ô xác nhận, hoặc gửi kèm thời điểm và người xác nhận tự chọn:** Thiếu xác nhận → X-400; thời điểm và người xác nhận do server đặt, giá trị client gửi bị bỏ qua (D44 mục 2).
- **Hậu điều kiện:** Trẻ có đúng một người đón chính và tối đa một người dự phòng với đủ thông tin; lịch sử đón đã có không đổi.
- **Mã FR liên quan:** FR-PICKUP-03

---

## 8. Theo dõi Sức khỏe

### UC-HEALTH-01 — Ghi nhận tình trạng sức khỏe nhanh
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Ghi lại một quan sát ngắn về tình trạng sức khỏe của trẻ trong ngày.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Giáo viên; trẻ thuộc lớp của giáo viên.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Trẻ thuộc lớp giáo viên phụ trách, tính từ `classes.homeroom_teacher_id` và `class_teachers` (BR-SCOPE-02). Trẻ khác → X-404.
- **Kiểm tra dữ liệu:** `mood` thuộc 4 giá trị, `notes` bắt buộc và tối đa 1000 ký tự, nhiệt độ tùy chọn (D39 mục 1); người ghi nhận lấy từ phiên.
- **Luồng chính:**
  1. Giáo viên quan sát thấy điều gì đó đáng ghi nhận về sức khỏe của trẻ.
  2. Giáo viên ghi một bản ghi tình trạng sức khỏe ngắn cho trẻ.
  3. Hệ thống kiểm tra phạm vi, dữ liệu và lưu bản ghi vào hồ sơ của trẻ.
  4. Hệ thống sinh thông báo cho phụ huynh của đúng trẻ đó (D39 mục 6).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Ghi cho nhiều trẻ:** Giáo viên nhập bảng cho cả lớp rồi lưu một lần (tối đa 50 trẻ); một dòng sai (X-400) hoặc một trẻ ngoài lớp mình (X-404) làm cả lần gửi không lưu; mỗi bản ghi một thông báo cho phụ huynh (D39 mục 21).
  - **E1 — `mood` ngoài 4 giá trị, thiếu `notes` hoặc `notes` quá 1000 ký tự:** X-400.
  - **E2 — Trẻ lớp khác:** X-404.
- **Hậu điều kiện:** Một bản ghi sức khỏe nhanh được lưu cho trẻ, gồm `mood`, `temperature_celsius` (tùy chọn) và `notes`; bản ghi không sửa được.
- **Mã FR liên quan:** FR-HEALTH-01

### UC-HEALTH-02 — Ghi nhận số đo tăng trưởng
- **Tác nhân chính:** Y tế
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Theo dõi chiều cao và cân nặng của trẻ theo thời gian.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Y tế; trẻ tồn tại.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Y tế (X-403 với vai trò khác). Phạm vi: trẻ toàn trường (D43 mục 2).
- **Kiểm tra dữ liệu:** Có ít nhất chiều cao hoặc cân nặng (BR-HEALTH-05); người ghi nhận và thời điểm đo do server đặt (D44 mục 2). Miền giá trị hợp lệ: chiều cao 0–200 cm, cân nặng 0–100 kg — validator chặn, database chặn thêm bằng CHECK (D51); mỗi giá trị tối đa 2 chữ số thập phân.
- **Luồng chính:**
  1. Y tế đo chiều cao và/hoặc cân nặng của trẻ.
  2. Y tế ghi nhận số đo cho trẻ.
  3. Hệ thống lưu số đo vào lịch sử tăng trưởng của trẻ.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Cả chiều cao và cân nặng đều trống:** X-400.
- **Hậu điều kiện:** Một số đo chiều cao và/hoặc cân nặng được thêm vào lịch sử của trẻ. Không có lịch đo cố định (D40 mục 4).
- **Mã FR liên quan:** FR-HEALTH-02, FR-HEALTH-03

### UC-HEALTH-03 — Xem lại lịch sử sức khỏe & sự cố
- **Tác nhân chính:** Y tế
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Xem lại lịch sử sự cố và vấn đề sức khỏe của một trẻ trong phạm vi đã duyệt.
- **Điều kiện tiên quyết:** Đã tồn tại bản ghi sự cố và/hoặc sức khỏe của trẻ (UC-INCIDENT-01, UC-HEALTH-01, UC-HEALTH-02).
- **Xác thực / Phân quyền:** Bắt buộc / **chỉ Y tế**; Admin, Kế toán, Giáo viên → X-403 (D40 mục 3). Phụ huynh cũng nhận X-403 ở use case này vì nó xem được mọi trẻ trong trường; phụ huynh dùng UC-HEALTH-04 và UC-INCIDENT-02, giới hạn ở con mình.
- **Luồng chính:**
  1. Y tế chọn một trẻ.
  2. Hệ thống hiển thị lịch sử gộp sự cố, số đo tăng trưởng và sức khỏe nhanh của trẻ đó theo thứ tự thời gian giảm dần (D39 mục 9); mỗi sự cố kèm số ảnh đã đính.
  3. Với sự cố có ảnh, Y tế mở sự cố đó; hệ thống trả mô tả, thời điểm và từng ảnh dưới dạng đường dẫn có chữ ký hạn 60 phút (D53).
- **Dữ liệu trả về:** Dữ liệu sức khỏe và sự cố của trẻ được chọn, kèm ảnh sự cố khi mở từng sự cố; không kèm phân lớp, điểm danh hay người ghi nhận (D40, D45).
- **Luồng thay thế / ngoại lệ:** Trẻ không tồn tại → X-404. Sự cố không tồn tại → X-404. Đường dẫn ảnh hết hạn → Y tế mở lại sự cố để nhận đường dẫn mới.
- **Hậu điều kiện:** Y tế đã xem lịch sử hiện có. Use case này không được mở rộng thêm chức năng sức khỏe ngoài phạm vi đã duyệt.
- **Mã FR liên quan:** FR-HEALTH-04

### UC-HEALTH-04 — Phụ huynh xem sức khỏe của con
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Nắm được tình trạng sức khỏe và chỉ số tăng trưởng của con mình, và kiểm tra nhà trường đã ghi đúng dị ứng, bệnh nền của con.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Trẻ có liên kết với phụ huynh trong `child_guardians` (BR-SCOPE-01). Trẻ khác → X-404.
- **Luồng chính:**
  1. Phụ huynh chọn con mình.
  2. Hệ thống kiểm tra liên kết giữa phụ huynh và trẻ.
  3. Hệ thống trả về lưu ý sức khỏe của trẻ (UC-HEALTH-05), cùng hai danh sách sức khỏe nhanh và số đo chiều cao/cân nặng; mỗi danh sách mới nhất trước, trùng thời điểm theo id tăng dần, không phân trang.
- **Dữ liệu trả về:** `healthNotes`, `quickHealthStatuses`, `growthMeasurements` qua `GET /api/children/{childId}/health`; không kèm trẻ/lớp/người ghi nhận hay sự cố (D45). Chi tiết ở [hợp đồng API](../api/parent-health.md); sự cố có use case riêng UC-INCIDENT-02.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Chưa có bản ghi nào:** Hai danh sách rỗng; nếu chỉ một loại chưa có bản ghi thì chỉ danh sách đó rỗng. Lưu ý rỗng/whitespace trả `null`.
  - **E2 — Lưu ý sức khỏe sai hoặc thiếu:** Phụ huynh báo Y tế ngoài hệ thống để Y tế sửa (UC-HEALTH-05).
- **Luồng lạm dụng:**
  - **A1 — Đổi id trẻ trên URL sang trẻ khác:** X-404, không lộ việc trẻ đó tồn tại (D39 mục 10).
  - **A2 — Gửi yêu cầu tạo hoặc sửa bản ghi sức khỏe hay lưu ý sức khỏe:** X-403; phụ huynh chỉ đọc (BR-HEALTH-06).
- **Hậu điều kiện:** Không thay đổi dữ liệu.
- **Mã FR liên quan:** FR-HEALTH-05

### UC-HEALTH-05 — Ghi lưu ý sức khỏe của trẻ
- **Tác nhân chính:** Y tế
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Ghi lại dị ứng, bệnh nền và những điều cần chú ý khi chăm sóc trẻ, để giáo viên biết trước.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Y tế; trẻ đã có hồ sơ nhập học (UC-STU-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Y tế (X-403 với vai trò khác). Phạm vi: trẻ toàn trường (D43 mục 2).
- **Kiểm tra dữ liệu:** `health_notes` là văn bản tự do, cho phép rỗng, tối đa 1000 ký tự sau khi bỏ khoảng trắng hai đầu (D39 mục 14). Body phải có trường `healthNotes`; thiếu trường → X-400, không bị hiểu thành xóa trắng.
- **Luồng chính:**
  1. Phụ huynh báo cho nhà trường tình trạng dị ứng hoặc bệnh nền của trẻ, khi nhập học hoặc khi có thay đổi.
  2. Y tế chọn trẻ và xem lưu ý hiện có.
  3. Y tế nhập hoặc sửa lưu ý rồi lưu.
  4. Hệ thống lưu lưu ý vào hồ sơ của trẻ; từ request kế tiếp, giáo viên chủ nhiệm (UC-HEALTH-06) và phụ huynh (UC-HEALTH-04) thấy nội dung mới.
- **Dữ liệu trả về:** Trẻ đã sửa gồm `id`, `fullName`, `dateOfBirth`, `healthNotes` qua `PUT /api/children/{childId}/health-notes`, cùng dạng danh sách Y tế chọn trẻ; không kèm lớp (D45).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Nội dung quá 1000 ký tự:** X-400; lưu ý cũ giữ nguyên.
  - **E2 — Trẻ không còn lưu ý:** Y tế xóa trắng nội dung; lưu hợp lệ.
  - **E3 — Trẻ không tồn tại:** X-404.
- **Luồng lạm dụng:**
  - **A1 — Kế toán gửi `health_notes` kèm yêu cầu sửa hồ sơ trẻ:** Trường này bị bỏ qua; API hồ sơ trẻ của Kế toán không nhận và không trả `health_notes` (D45).
  - **A2 — Y tế gửi kèm họ tên, ngày sinh hay lớp:** Bị bỏ qua; endpoint chỉ sửa `health_notes`.
- **Hậu điều kiện:** Hồ sơ trẻ mang lưu ý sức khỏe mới nhất. Hệ thống không lưu lịch sử các lần sửa lưu ý.
- **Mã FR liên quan:** FR-HEALTH-06

### UC-HEALTH-06 — Giáo viên xem lưu ý sức khỏe của trẻ lớp mình
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Biết trước trẻ nào dị ứng gì hoặc có bệnh nền, trước khi cho trẻ ăn hay cho trẻ hoạt động.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Giáo viên và là chủ nhiệm một lớp.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Trẻ thuộc lớp giáo viên phụ trách, tính từ `classes.homeroom_teacher_id` và `class_teachers` (BR-SCOPE-02). Trẻ khác → X-404.
- **Luồng chính:**
  1. Giáo viên mở danh sách trẻ của lớp mình.
  2. Hệ thống trả về danh sách trẻ; trẻ có lưu ý sức khỏe được đánh dấu.
  3. Giáo viên xem nội dung lưu ý của từng trẻ.
- **Dữ liệu trả về:** Id, họ tên và lưu ý sức khỏe của trẻ lớp mình; không kèm lịch sử sức khỏe gộp (D45).
- **Luồng thay thế / ngoại lệ:** Giáo viên chưa được gán lớp → danh sách rỗng.
- **Luồng lạm dụng:**
  - **A1 — Đổi id trẻ trên URL sang trẻ lớp khác:** X-404.
  - **A2 — Gửi yêu cầu sửa lưu ý sức khỏe:** X-403; chỉ Y tế sửa được (BR-HEALTH-07).
- **Hậu điều kiện:** Không thay đổi dữ liệu.
- **Mã FR liên quan:** FR-HEALTH-07

### UC-HEALTH-07 — Ghi thành phần gây dị ứng của trẻ
- **Tác nhân chính:** Y tế
- **Tác nhân hỗ trợ:** Phụ huynh (xem để kiểm lại).
- **Mục tiêu:** Trẻ có danh sách thành phần gây dị ứng đúng theo danh mục để hệ thống đối chiếu với thực đơn tuần.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Y tế; trẻ đã có hồ sơ nhập học (UC-STU-01).
- **Xác thực / Phân quyền:** Bắt buộc / Y tế ghi; Giáo viên (lớp mình), Phụ huynh (con mình) xem (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Mỗi mã thuộc danh mục thành phần gây dị ứng, không trùng nhau, tối đa 30 mã; body phải có `allergenCodes`. Tên mục "Khác" không trống, tối đa 100 ký tự, không trùng tên đã có (D39 mục 19).
- **Luồng chính:**
  1. Phụ huynh báo cho nhà trường các dị ứng thức ăn của trẻ.
  2. Y tế chọn trẻ, chọn các thành phần gây dị ứng tương ứng trong danh mục, lưu toàn bộ danh sách.
  3. Hệ thống thay danh sách thành phần gây dị ứng của trẻ; từ request kế tiếp cảnh báo dị ứng (UC-HEALTH-08) dùng danh sách mới.
  4. Phụ huynh xem danh sách thành phần gây dị ứng của con và báo Y tế nếu sai.
- **Dữ liệu trả về:** Mã và tên thành phần gây dị ứng của trẻ; không kèm lớp (D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Thành phần chưa có trong danh mục:** Y tế nhập tên ở mục "Khác"; hệ thống thêm vào danh mục chung rồi Y tế chọn mục đó cho trẻ. Tên trùng mục đã có (không phân biệt hoa thường) → X-409 kèm mục đã có, Y tế chọn mục đó.
  - **E1 — Mã ngoài danh mục, trùng mã, thiếu trường:** X-400, danh sách cũ giữ nguyên.
  - **E2 — Trẻ không tồn tại, hoặc phụ huynh xem trẻ không liên kết:** X-404.
  - **E3 — Dị ứng không có trong danh mục:** Y tế ghi vào lưu ý sức khỏe (UC-HEALTH-05); phần này không được đối chiếu với thực đơn.
- **Hậu điều kiện:** Trẻ mang danh sách thành phần gây dị ứng mới nhất.
- **Mã FR liên quan:** FR-HEALTH-08

### UC-HEALTH-08 — Xác nhận cảnh báo dị ứng trước bữa ăn
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Y tế (xem cảnh báo toàn trường).
- **Mục tiêu:** Không trẻ nào ăn món trùng thành phần gây dị ứng của mình mà giáo viên chưa biết; nhà trường có bằng chứng ai đã xem cảnh báo, lúc nào.
- **Điều kiện tiên quyết:** Thực đơn tuần có thành phần gây dị ứng (UC-MENU-01) và trẻ có thành phần gây dị ứng (UC-HEALTH-07).
- **Xác thực / Phân quyền:** Bắt buộc / Giáo viên xem và xác nhận; Y tế chỉ xem (X-403 với vai trò khác).
- **Phạm vi:** Giáo viên: trẻ lớp mình (BR-SCOPE-02), ngoài phạm vi → X-404. Y tế: toàn trường, không kèm lớp (D40 mục 3).
- **Luồng chính:**
  1. Trước bữa ăn, giáo viên mở cảnh báo hôm nay của lớp; trẻ chưa xác nhận hiện đỏ, kèm thành phần gây dị ứng trùng và mô tả thực đơn.
  2. Giáo viên kiểm tra phần ăn của từng trẻ và xác nhận từng trẻ.
  3. Hệ thống ghi lần xác nhận với người xác nhận, thời điểm và thành phần gây dị ứng trùng.
- **Dữ liệu trả về:** Mỗi trẻ có cảnh báo: id, họ tên, thành phần gây dị ứng trùng, mô tả thực đơn của ngày, đã xác nhận hay chưa, người và thời điểm xác nhận gần nhất (D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Thực đơn hôm nay bị sửa sau khi đã xác nhận:** Cảnh báo về chưa xác nhận; giáo viên xác nhận lại.
  - **A2 — Y tế xem cảnh báo cả tuần:** Y tế chọn tuần, xem trẻ có cảnh báo theo từng ngày.
  - **A5 — Y tế thêm thành phần gây dị ứng trùng cho trẻ sau khi đã xác nhận:** Thực đơn không đổi nhưng lần xác nhận gần nhất thiếu thành phần gây dị ứng mới, nên cảnh báo về chưa xác nhận; giáo viên xác nhận lại.
  - **E1 — Xác nhận cho trẻ không có cảnh báo hôm nay:** X-409.
- **Luồng lạm dụng:**
  - **A3 — Xác nhận cho ngày khác hôm nay:** Không có tham số ngày; ngày do server đặt (D44 mục 2).
  - **A4 — Sửa hoặc xóa lần xác nhận:** Không có chức năng này.
- **Hậu điều kiện:** Mỗi lần xác nhận là một bản ghi chỉ đọc, làm bằng chứng khi có sự cố (D39 mục 19).
- **Mã FR liên quan:** FR-HEALTH-09

---

## 9. Quản lý Sự cố

### UC-INCIDENT-01 — Ghi nhận sự cố / tai nạn
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Ghi lại một sự cố hoặc tai nạn liên quan tới trẻ.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Giáo viên; trẻ thuộc lớp của giáo viên.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Trẻ thuộc lớp giáo viên phụ trách, tính từ `classes.homeroom_teacher_id` và `class_teachers` (BR-SCOPE-02). Trẻ khác → X-404.
- **Kiểm tra dữ liệu:** Mô tả bắt buộc, tối đa 1000 ký tự. Thời điểm xảy ra bắt buộc, ghi rõ múi giờ, không sau thời điểm hiện tại, không giới hạn phía quá khứ (D39 mục 17). Ảnh (nếu có): ≤ 5 ảnh/lần, ≤ 5 MB/ảnh, chỉ JPEG/PNG, kiểm tra **trước** khi lưu vào Storage (D39 mục 5). Người ghi nhận lấy từ phiên.
- **Luồng chính:**
  1. Xảy ra một sự cố hoặc tai nạn liên quan tới trẻ. Nhà trường xử lý trước theo quy trình riêng — sơ cứu, gọi cấp cứu, gọi điện cho phụ huynh — bên ngoài hệ thống (BR-INCIDENT-07).
  2. Giáo viên tạo bản ghi sự cố mô tả điều đã xảy ra.
  3. Giáo viên có thể tùy chọn đính kèm một hoặc nhiều ảnh vào bản ghi.
  4. Hệ thống lưu bản ghi sự cố, trở thành một phần lịch sử sự cố của trẻ (Y tế xem qua UC-HEALTH-03, phụ huynh của trẻ xem qua UC-INCIDENT-02).
  5. Hệ thống sinh thông báo cho phụ huynh của đúng trẻ đó và cho mọi tài khoản Y tế đang hoạt động (D39 mục 6, UC-NOTI-01).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Ảnh vi phạm giới hạn số lượng, dung lượng hoặc định dạng:** X-400; không file nào của lần upload đó được lưu.
  - **E2 — Trẻ lớp khác:** X-404.
  - **E3 — Không đính ảnh:** Bản ghi vẫn hợp lệ (BR-INCIDENT-03).
  - **E4 — Một sự việc ảnh hưởng nhiều trẻ (ví dụ ngộ độc thực phẩm):** Giáo viên ghi một sự cố cho mỗi trẻ; hệ thống không có sự cố tập thể (D39 mục 15).
  - **E5 — Thiếu mô tả hoặc thời điểm, mô tả quá 1000 ký tự, thời điểm không có múi giờ hoặc ở tương lai:** X-400; không lưu sự cố.
- **Luồng lạm dụng:**
  - **A1 — File đổi đuôi thành `.jpg` nhưng không phải ảnh:** Từ chối (X-400) nếu `Content-Type` không phải JPEG/PNG. Hệ thống không đọc chữ ký nội dung file, nên file khai đúng `Content-Type` vẫn lọt qua.
  - **A2 — Upload lặp nhiều lần làm đầy Storage:** Giới hạn 5 ảnh mỗi lần và 5 MB mỗi ảnh (D39 mục 5). Hệ thống không giới hạn số lượt upload theo thời gian.
  - **A3 — Đính thêm ảnh vào sự cố của lớp khác:** X-404.
- **Hậu điều kiện:** Tồn tại một bản ghi sự cố của trẻ, kèm các ảnh đã đính (nếu có), ghi người ghi nhận; mô tả sự cố không sửa được.
- **Mã FR liên quan:** FR-INCIDENT-01, FR-INCIDENT-02

### UC-INCIDENT-02 — Phụ huynh xem sự cố của con
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Biết điều gì đã xảy ra với con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ; đã có bản ghi sự cố (UC-INCIDENT-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Trẻ có liên kết với phụ huynh trong `child_guardians` (BR-SCOPE-01). Sự cố của trẻ khác → X-404.
- **Luồng chính:**
  1. Phụ huynh mở thông báo sự cố hoặc danh sách sự cố của con mình. Thông báo không kèm id sự cố, nên muốn xem ảnh thì phụ huynh mở sự cố từ danh sách.
  2. Hệ thống kiểm tra liên kết giữa phụ huynh và trẻ, rồi trả danh sách sự cố của trẻ: thời điểm, mô tả và số ảnh của từng sự cố, mới nhất trước.
  3. Phụ huynh mở một sự cố; hệ thống kiểm phạm vi lại rồi trả mô tả, thời điểm xảy ra và từng ảnh đính kèm.
  4. Mỗi ảnh kèm một đường dẫn có chữ ký hạn 60 phút, cấp sau khi kiểm phạm vi (D53). Danh sách không kèm đường dẫn ảnh.
- **Dữ liệu trả về:** Danh sách `id`, `occurredAtUtc`, `description`, `photoCount` qua `GET /api/children/{childId}/incidents`; một sự cố `id`, `occurredAtUtc`, `description`, `photos` (`id`, `url`) qua `GET /api/children/{childId}/incidents/{incidentId}`. Không kèm trẻ, lớp, người ghi nhận hay khóa file trên Storage (D45).
- **Luồng thay thế / ngoại lệ:** Sự cố không có ảnh → chỉ trả phần mô tả, `photos` rỗng (BR-INCIDENT-03). Con mình chưa có sự cố nào → danh sách rỗng.
- **Luồng lạm dụng:**
  - **A1 — Đổi id sự cố trên URL sang sự cố của trẻ khác:** X-404.
  - **A2 — Mở ảnh bằng đường dẫn file đoán được trong Storage:** Không mở được; bucket private, mọi lượt xem đều phải qua API (D53, NFR-SEC-19).
  - **A3 — Dùng lại đường dẫn có chữ ký sau khi hết hạn:** Không mở được; phụ huynh mở lại sự cố đó để nhận đường dẫn mới.
  - **A4 — Gửi yêu cầu tạo, sửa hoặc xóa sự cố, hay đính ảnh:** Tạo sự cố và đính ảnh → X-403; phụ huynh chỉ đọc (BR-INCIDENT-06). Hệ thống không có thao tác sửa hay xóa sự cố (UC-INCIDENT-01) nên yêu cầu sửa hoặc xóa trả 405.
- **Hậu điều kiện:** Không thay đổi dữ liệu.
- **Mã FR liên quan:** FR-INCIDENT-03

---

## 10. Ảnh hoạt động

### UC-MEDIA-01 — Chia sẻ ảnh hoạt động
- **Tác nhân chính:** Giáo viên
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Chia sẻ ảnh hoạt động của lớp tới phụ huynh của một nhóm hoặc lớp.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Giáo viên và là chủ nhiệm của lớp được chọn.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Giáo viên (X-403 với vai trò khác).
- **Phạm vi:** Lớp giáo viên chủ nhiệm, tính từ DB; lớp do client chọn phải trùng lớp đó (BR-MEDIA-03). Lớp khác → X-404.
- **Kiểm tra dữ liệu:** Giới hạn upload như UC-INCIDENT-01; chỉ ảnh, không video (D22). Người tải lên lấy từ phiên.
- **Luồng chính:**
  1. Giáo viên chọn một hoặc nhiều ảnh hoạt động để chia sẻ.
  2. Giáo viên chọn lớp của mình làm phạm vi chia sẻ.
  3. Hệ thống kiểm tra phạm vi, kiểm tra file, lưu ảnh.
  4. Hệ thống sinh thông báo cho phụ huynh của trẻ trong lớp đó (D39 mục 6).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Ảnh vi phạm giới hạn:** X-400.
  - **E2 — Chọn lớp không phải lớp mình:** X-404.
- **Hậu điều kiện:** Ảnh đã chia sẻ sẵn sàng cho phụ huynh của lớp đó (UC-MEDIA-02).
- **Mã FR liên quan:** FR-MEDIA-01

### UC-MEDIA-02 — Xem ảnh hoạt động
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Xem ảnh hoạt động lớp học của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với trẻ đang xem.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Lớp mà trẻ có liên kết với phụ huynh đang thuộc (BR-SCOPE-01, BR-MEDIA-02). Phụ huynh chọn trẻ, không chọn lớp; trẻ không liên kết → X-404.
- **Luồng chính:**
  1. Phụ huynh chọn một con của mình và mở phần ảnh hoạt động.
  2. Hệ thống kiểm tra trẻ có liên kết với phụ huynh.
  3. Hệ thống hiển thị các ảnh đã chia sẻ cho lớp mà trẻ đang thuộc, mới nhất trước, theo trang.
- **Dữ liệu trả về:** Ảnh của lớp đó và thời điểm tải lên; không kèm lớp, người tải lên, thông tin trẻ hay khóa file trên Storage (D45).
- **Luồng thay thế / ngoại lệ:** Trẻ chưa xếp lớp hoặc lớp chưa có ảnh → danh sách rỗng.
- **Luồng lạm dụng:**
  - **A1 — Đổi sang id trẻ lớp khác, hoặc gửi id lớp vào chỗ id trẻ, để xem ảnh lớp khác:** X-404 (D39 mục 10).
  - **A2 — Mở ảnh trực tiếp bằng đường dẫn Storage, không qua API:** Bị chặn. Bucket đặt private nên biết `file_reference` cũng không mở được file. Muốn xem một ảnh thì phải gọi API; hệ thống kiểm tra vai trò và phạm vi rồi mới cấp một đường dẫn có chữ ký, hết hiệu lực sau 60 phút (D53, NFR-SEC-19).
- **Hậu điều kiện:** Phụ huynh đã xem ảnh hiện có của lớp con mình.
- **Mã FR liên quan:** FR-MEDIA-02

---

## 11. Học phí & Hóa đơn

### UC-TUITION-01 — Quản lý biểu phí học
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Duy trì thông tin biểu phí học dùng để sinh hóa đơn.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Kế toán.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Mô tả bắt buộc, tối đa 500 ký tự; số tiền dương.
- **Luồng chính:**
  1. Kế toán mở thông tin biểu phí học.
  2. Kế toán tạo mức phí khi trường chưa có biểu phí, hoặc cập nhật mức phí hiện có.
  3. Hệ thống lưu thông tin phí để dùng cho việc lập hóa đơn (UC-TUITION-02).
- **Luồng thay thế / ngoại lệ:** Mô tả trống hoặc dài quá 500 ký tự, số tiền không dương → X-400. Tạo biểu phí khi trường đã có biểu phí → X-409; Kế toán sửa mức phí hiện có (D39 mục 4). Không có thao tác xóa (D40 mục 1).
- **Hậu điều kiện:** Thông tin biểu phí sẵn sàng để sinh hóa đơn. Một mức phí chung toàn trường (D39 mục 4).
- **Mã FR liên quan:** FR-TUITION-01

### UC-TUITION-02 — Quản lý hóa đơn
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Duy trì hóa đơn học phí của trẻ.
- **Điều kiện tiên quyết:** Đã có thông tin biểu phí học (UC-TUITION-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Trẻ tồn tại; số tiền dương; mô tả bắt buộc. **Trạng thái không nhận từ client** — hóa đơn mới luôn `unpaid` (BR-TUITION-09).
- **Luồng chính:**
  1. Kế toán tạo hoặc cập nhật hóa đơn cho một trẻ. Khi tạo, số tiền và mô tả lấy mặc định từ biểu phí; Kế toán ghi kỳ thu vào mô tả (D39 mục 4).
  2. Hệ thống lưu hóa đơn ở trạng thái `unpaid` và sinh mã thanh toán (với hóa đơn mới — D21 mục 1).
  3. Hệ thống sinh thông báo cho phụ huynh của đúng trẻ đó, cả khi tạo lẫn khi sửa hóa đơn (D39 mục 6), để phụ huynh xem (UC-TUITION-04) và nộp tiền mặt hoặc chuyển khoản theo mã (UC-TUITION-06); khoản đã nộp được ghi nhận ở UC-TUITION-05, UC-TUITION-07 hoặc UC-TUITION-08. Sửa hóa đơn sang trẻ khác thì phụ huynh trẻ cũ được báo không cần thanh toán hóa đơn đó.
- **Luồng thay thế / ngoại lệ:** Không có thao tác xóa (D40 mục 1).
- **Luồng lạm dụng:**
  - **A1 — Gửi `status = paid` khi tạo hóa đơn:** Bị bỏ qua, hóa đơn vẫn `unpaid` (BR-TUITION-09).
  - **A2 — Đánh dấu `paid` mà không có thanh toán:** Hệ thống không có chức năng này; `paid` chỉ đạt được qua ba đường thanh toán của D21.
  - **A3 — Sửa số tiền, mô tả hay trẻ của hóa đơn đã `paid`:** X-409; hóa đơn giữ nguyên (BR-TUITION-12), kể cả khi hóa đơn được ghi nhận thanh toán đúng lúc đang sửa (D44 mục 4).
  - **A4 — Gửi `paymentCode` khi tạo hay sửa hóa đơn:** Bị bỏ qua; mã do server sinh và không đổi (D44).
- **Hậu điều kiện:** Tồn tại một hóa đơn cho trẻ.
- **Mã FR liên quan:** FR-TUITION-02

### UC-TUITION-03 — Lập báo cáo doanh thu
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Tạo ra một báo cáo doanh thu, tùy chọn xuất file để chia sẻ ra ngoài hệ thống.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Kế toán.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Luồng chính:**
  1. Kế toán yêu cầu một báo cáo doanh thu.
  2. Hệ thống sinh báo cáo.
  3. Kế toán có thể tùy chọn xuất báo cáo ra Excel hoặc PDF.
- **Luồng thay thế / ngoại lệ:** Không có.
- **Hậu điều kiện:** Báo cáo doanh thu tồn tại và là nguồn cho dashboard của Admin (UC-DASH-01). Kỳ báo cáo là tháng hiện tại (D39 mục 12); chỉ báo cáo doanh thu hỗ trợ xuất Excel/PDF (D39 mục 8).
- **Mã FR liên quan:** FR-TUITION-03, FR-TUITION-04

### UC-TUITION-04 — Xem hóa đơn học phí
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Xem lại hóa đơn học phí của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với trẻ của hóa đơn đang xem; hóa đơn đã tồn tại (UC-TUITION-02).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Hóa đơn của trẻ có liên kết với phụ huynh (BR-TUITION-04). Hóa đơn khác → X-404.
- **Luồng chính:**
  1. Phụ huynh yêu cầu xem hóa đơn của con mình.
  2. Hệ thống kiểm tra hóa đơn thuộc trẻ có liên kết với phụ huynh.
  3. Hệ thống hiển thị hóa đơn.
- **Dữ liệu trả về:** Số tiền, mô tả ghi kỳ thu (D39 mục 4), ngày phát hành, trạng thái hóa đơn của con mình; không kèm biểu phí hay dữ liệu trẻ khác (D45).
- **Luồng lạm dụng:**
  - **A1 — Đổi id hóa đơn trên URL:** X-404 (D39 mục 10).
- **Hậu điều kiện:** Phụ huynh đã xem hóa đơn của con mình.
- **Mã FR liên quan:** FR-TUITION-05

### UC-TUITION-05 — Ghi nhận thanh toán
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Phụ huynh (nộp tiền mặt hoặc chuyển khoản cho nhà trường, ngoài hệ thống).
- **Mục tiêu:** Chuyển hóa đơn sang đã thanh toán khi phụ huynh đã nộp tiền mặt, hoặc chuyển khoản không qua tài khoản được hệ thống theo dõi (đường 1 của D21).
- **Điều kiện tiên quyết:** Tồn tại một hóa đơn `unpaid` (UC-TUITION-02); phụ huynh đã nộp đủ số tiền của hóa đơn.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác, kể cả Phụ huynh).
- **Kiểm tra dữ liệu:** Hình thức là `Cash` hoặc `BankTransfer`; chuyển khoản phải có mã giao dịch (≤ 100 ký tự). **Số tiền, trạng thái, thời điểm, người ghi nhận không nhận từ client** (D21, BR-TUITION-11).
- **Luồng chính:**
  1. Kế toán mở hóa đơn chưa thanh toán.
  2. Kế toán chọn hình thức, nhập mã giao dịch nếu là chuyển khoản.
  3. Giao diện hiện lại hóa đơn, số tiền và hình thức; Kế toán xác nhận.
  4. Hệ thống chuyển hóa đơn sang `paid` và ghi một bản ghi thanh toán với số tiền bằng số tiền hóa đơn lấy ngay lúc chuyển (D44 mục 4), trong cùng một transaction, và ghi `security_events` loại `invoice_marked_paid` (D50).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Hóa đơn đã `paid`:** X-409, không tạo thêm bản ghi thanh toán.
  - **E2 — Chuyển khoản thiếu mã giao dịch, hoặc hình thức ngoài 2 giá trị:** X-400.
  - **E3 — Hóa đơn không tồn tại:** X-404, không tạo bản ghi thanh toán (BR-TUITION-05).
- **Luồng lạm dụng:**
  - **A1 — Bấm ghi nhận nhiều lần / gửi hai yêu cầu cùng lúc cho cùng hóa đơn:** Chỉ một yêu cầu thành công, yêu cầu còn lại X-409; không có hai bản ghi thanh toán (BR-TUITION-10; D44 mục 4).
  - **A2 — Gửi kèm số tiền nhỏ hơn, `status = paid`, thời điểm hay người ghi nhận tự chọn:** Bị bỏ qua; server đặt các giá trị này (BR-TUITION-11).
  - **A3 — Muốn hủy một ghi nhận nhầm:** Không làm được trong hệ thống; ghi nhận không sửa, không xóa (BR-TUITION-13).
- **Hậu điều kiện:** Hóa đơn ở trạng thái `paid` với đúng một bản ghi thanh toán, ghi hình thức và người ghi nhận là Kế toán; phụ huynh thấy trạng thái mới ở UC-TUITION-04.
- **Mã FR liên quan:** FR-TUITION-06

### UC-TUITION-06 — Xem thông tin chuyển khoản
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Ngân hàng của phụ huynh (chuyển khoản, ngoài hệ thống).
- **Mục tiêu:** Có đủ thông tin để chuyển khoản học phí đúng số tiền, đúng nội dung, để hệ thống tự đối soát.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với trẻ của hóa đơn; hóa đơn đang `unpaid`.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Hóa đơn của trẻ có liên kết với phụ huynh (BR-TUITION-04). Hóa đơn khác, hoặc hóa đơn không thuộc trẻ trên URL → X-404.
- **Luồng chính:**
  1. Phụ huynh chọn một hóa đơn chưa thanh toán của con và yêu cầu xem thông tin chuyển khoản.
  2. Hệ thống trả tên ngân hàng, số tài khoản, chủ tài khoản của trường, số tiền hóa đơn, nội dung chuyển khoản (mã thanh toán) và URL ảnh QR (D21 mục 1).
  3. Phụ huynh chuyển khoản bằng app ngân hàng của mình; giao dịch đến hệ thống ở UC-TUITION-07.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Hóa đơn đã `paid`:** X-409; giao diện tải lại danh sách hóa đơn.
  - **E2 — Ảnh QR không tải được:** Giao diện vẫn hiện thông tin dạng chữ.
- **Dữ liệu trả về:** Như trên; không kèm id hay họ tên trẻ, không kèm thanh toán hay giao dịch ngân hàng (D45).
- **Luồng lạm dụng:**
  - **A1 — Đổi id hóa đơn hay id trẻ trên URL:** X-404 (D39 mục 10).
- **Hậu điều kiện:** Không đổi dữ liệu.
- **Mã FR liên quan:** FR-TUITION-07

### UC-TUITION-07 — Tự động đối soát giao dịch ngân hàng
- **Tác nhân chính:** Ngân hàng (hệ thống ngoài; trong đồ án là Ngân hàng giả lập — D57)
- **Tác nhân hỗ trợ:** Phụ huynh (người chuyển khoản).
- **Mục tiêu:** Tự chuyển hóa đơn sang đã thanh toán khi tiền đã vào tài khoản của trường với đúng mã và đúng số tiền.
- **Điều kiện tiên quyết:** Có một giao dịch tiền vào tài khoản của trường.
- **Xác thực / Phân quyền:** Không dùng JWT; bắt buộc chữ ký HMAC hợp lệ (X-401 nếu thiếu hoặc sai — D21 mục 2).
- **Kiểm tra dữ liệu:** Đủ trường; số tiền dương; chuỗi không quá dài; thời điểm giao dịch không ở tương lai quá 5 phút; tài khoản nhận là tài khoản của trường. Sai → X-400, không lưu gì.
- **Luồng chính:**
  1. Ngân hàng gửi giao dịch kèm chữ ký.
  2. Hệ thống kiểm chữ ký, dữ liệu và tài khoản nhận.
  3. Hệ thống lưu giao dịch, tìm mã thanh toán trong nội dung.
  4. Nội dung chứa đúng một mã của hóa đơn `unpaid` có cùng số tiền: hệ thống chuyển hóa đơn sang `paid` và tạo bản ghi thanh toán (`BankTransfer`, không có người ghi nhận, thời điểm là lúc tiền vào tài khoản) trong cùng một transaction; giao dịch `Matched`. Sau commit ghi `invoice_marked_paid` với `detail` `bank_auto` (D50).
  5. Hệ thống trả 200 chỉ báo đã nhận.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Không có mã, có nhiều mã, lệch số tiền, hoặc hóa đơn đã `paid`:** Giao dịch lưu ở `Unmatched` với lý do tương ứng; hóa đơn không đổi; Kế toán xử lý ở UC-TUITION-08.
  - **E2 — Ngân hàng gửi lại cùng giao dịch:** 200, không xử lý lại, không tạo thêm thanh toán.
- **Luồng lạm dụng:**
  - **A1 — Gửi giao dịch giả không có chữ ký, hoặc sửa body sau khi ký:** X-401, không lưu gì.
  - **A2 — Dội request vào webhook:** Quá 60 yêu cầu/phút theo IP → 429 (D54).
  - **A3 — Hai lần gửi cùng giao dịch đến cùng lúc:** UNIQUE trên mã giao dịch; chỉ một lần được xử lý.
- **Hậu điều kiện:** Giao dịch được lưu đúng một lần; nếu khớp, hóa đơn ở `paid` với đúng một bản ghi thanh toán nối với giao dịch.
- **Mã FR liên quan:** FR-TUITION-08

### UC-TUITION-08 — Đối soát giao dịch chưa khớp
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Xử lý mọi giao dịch ngân hàng không tự khớp, để tiền vào tài khoản luôn có lời giải thích.
- **Điều kiện tiên quyết:** Có giao dịch `Unmatched` (UC-TUITION-07).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Gán: hóa đơn tồn tại. Đánh dấu: ghi chú bắt buộc, ≤ 500 ký tự. **Người và thời điểm xử lý không nhận từ client.**
- **Luồng chính:**
  1. Kế toán xem danh sách giao dịch, lọc `Unmatched`.
  2. Kế toán mở một giao dịch, xem nội dung, số tiền, thời điểm và lý do không khớp.
  3. Kế toán chọn một trong hai:
     - **Gán** vào một hóa đơn `unpaid` có cùng số tiền; xem lại và xác nhận. Hệ thống chuyển hóa đơn sang `paid`, tạo bản ghi thanh toán (`BankTransfer`, người ghi nhận là Kế toán, thời điểm là lúc tiền vào tài khoản) và chuyển giao dịch sang `Matched` trong cùng một transaction; ghi `invoice_marked_paid` với `detail` `bank_matched`.
     - **Đánh dấu đã xử lý ngoài hệ thống** kèm ghi chú (ví dụ đã hoàn lại tiền chuyển thừa); xem lại và xác nhận. Giao dịch sang `Dismissed`.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Giao dịch đã `Matched` hoặc `Dismissed`:** X-409.
  - **E2 — Hóa đơn đã `paid`, hoặc số tiền khác số tiền giao dịch:** X-409; không đổi gì.
  - **E3 — Giao dịch hoặc hóa đơn không tồn tại:** X-404.
  - **E4 — Thiếu ghi chú khi đánh dấu:** X-400.
- **Luồng lạm dụng:**
  - **A1 — Hai Kế toán xử lý cùng giao dịch, hoặc gán hai giao dịch vào cùng hóa đơn cùng lúc:** Chỉ một yêu cầu thành công, yêu cầu còn lại X-409 (D44 mục 4).
  - **A2 — Muốn đổi lại giao dịch đã xử lý:** Không làm được; không hoàn tác (BR-TUITION-16).
- **Hậu điều kiện:** Giao dịch ở `Matched` hoặc `Dismissed`, lưu người và thời điểm xử lý.
- **Mã FR liên quan:** FR-TUITION-09

### UC-TUITION-09 — Lập hóa đơn hàng loạt
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Lập học phí của một kỳ cho cả lớp, cả khối hay cả trường trong một lần, không lập trùng.
- **Điều kiện tiên quyết:** Có biểu phí (UC-TUITION-01); trẻ đã được xếp lớp.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Biểu phí, lớp hoặc khối tồn tại; mô tả và số tiền theo quy tắc của hóa đơn (FR-TUITION-02).
- **Luồng chính:**
  1. Kế toán chọn biểu phí, nhập mô tả kỳ thu, sửa số tiền nếu cần, chọn phạm vi (lớp chọn từ danh sách lớp đang hoạt động).
  2. Hệ thống trả bản xem trước: số trẻ sẽ lập và danh sách trẻ bị bỏ qua vì đã có hóa đơn cùng mô tả.
  3. Kế toán xác nhận.
  4. Hệ thống lập mọi hóa đơn trong một transaction, mỗi hóa đơn có mã thanh toán riêng, rồi gửi thông báo cho phụ huynh của từng trẻ.
- **Dữ liệu trả về:** Số hóa đơn đã lập; danh sách bị bỏ qua chỉ có id, họ tên trẻ và lý do (D45).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Phạm vi không có trẻ nào để lập:** X-409.
  - **E2 — Biểu phí, lớp hoặc khối không tồn tại:** X-404.
  - **E3 — Số tiền, mô tả sai hình dạng:** X-400.
- **Luồng lạm dụng:**
  - **A1 — Bấm lập hai lần:** Lần sau bỏ qua mọi trẻ đã có hóa đơn cùng mô tả; không lập trùng (BR-TUITION-17).
  - **A2 — Gửi kèm trạng thái `paid`:** Bị bỏ qua; hóa đơn mới luôn `unpaid` (BR-TUITION-09).
- **Hậu điều kiện:** Mỗi trẻ trong phạm vi có đúng một hóa đơn với mô tả đó.
- **Mã FR liên quan:** FR-TUITION-10

---

## 12. Thực đơn tuần

### UC-MENU-01 — Quản lý thực đơn tuần
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Duy trì thực đơn tuần của nhà trường.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Kế toán.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Luồng chính:**
  1. Kế toán chọn một tuần (ngày thứ Hai của tuần) và xem thực đơn tuần đó nếu đã có (D40 mục 1).
  2. Kế toán tạo thực đơn cho tuần chưa có, hoặc cập nhật thực đơn đã có bằng cách gửi lại đủ các ngày của tuần.
  3. Hệ thống lưu thực đơn tuần.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Dữ liệu không hợp lệ:** Ngày bắt đầu tuần không phải thứ Hai, thực đơn không có ngày nào hoặc quá 5 ngày, ngày ngoài 1–5 (thứ Hai … thứ Sáu) hoặc nhập trùng, mô tả trống hoặc quá 1000 ký tự → X-400, thực đơn giữ nguyên (D39 mục 13).
  - **E2 — Tạo thực đơn cho tuần đã có thực đơn:** X-409, thực đơn đã có giữ nguyên.
  - **E3 — Sửa thực đơn không tồn tại:** X-404.
  - Sửa thực đơn không đổi được tuần; ngày không có trong danh sách gửi lại bị gỡ khỏi thực đơn (D39 mục 13). Không có thao tác xóa thực đơn (D40 mục 1).
  - **A1 — Gắn thành phần gây dị ứng cho từng ngày:** Kế toán chọn thành phần gây dị ứng của món trong danh mục; mã ngoài danh mục hoặc trùng → X-400. Có ngày trùng thành phần gây dị ứng của trẻ thì phụ huynh của trẻ và mọi Y tế đang hoạt động nhận thông báo (D39 mục 19).
- **Hậu điều kiện:** Nhà trường có một thực đơn tuần.
- **Mã FR liên quan:** FR-MENU-01, FR-MENU-03

### UC-MENU-02 — Xem thực đơn tuần
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Phụ huynh biết các bữa ăn trong tuần của trẻ.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Phụ huynh, và nhà trường đã có thực đơn tuần.
- **Xác thực / Phân quyền:** Bắt buộc / Phụ huynh; Kế toán xem cùng thực đơn này để tạo và sửa (UC-MENU-01); X-403 với vai trò khác.
- **Luồng chính:**
  1. Phụ huynh mở màn hình thực đơn tuần.
  2. Hệ thống trả về thực đơn tuần của nhà trường ở dạng chỉ đọc.
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Chưa có thực đơn cho tuần được yêu cầu:** hệ thống báo chưa có thực đơn (X-404), không tạo bản ghi rỗng.
  - **E2 — Thiếu tuần hoặc ngày bắt đầu tuần không phải thứ Hai:** X-400.
- **Luồng lạm dụng:**
  - **A1 — Gửi yêu cầu tạo hay sửa thực đơn:** X-403; phụ huynh chỉ đọc (BR-MENU-02). Hệ thống không có thao tác xóa thực đơn nên yêu cầu xóa trả 405 (D40 mục 1).
- **Hậu điều kiện:** Không thay đổi dữ liệu.
- **Mã FR liên quan:** FR-MENU-02

> Thực đơn tuần áp dụng chung cho toàn trường nên use case này không lọc theo trẻ hay theo lớp: đây là dữ liệu duy nhất phụ huynh xem được mà không đi qua phạm vi "con mình" (BR-MENU-02).

---

## 13. Thông báo

### UC-NOTI-01 — Nhận thông báo
- **Tác nhân chính:** Phụ huynh, Y tế, Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Được thông tin về các sự kiện liên quan qua hệ thống.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Phụ huynh, Y tế hoặc Admin.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh, Y tế và Admin xem thông báo (X-403 với vai trò khác).
- **Phạm vi:** Chỉ thông báo có người nhận là người đang đăng nhập (BR-NOTIFICATION-02).
- **Luồng chính:**
  1. Một trong 8 sự kiện đã chốt xảy ra: có hóa đơn mới hoặc hóa đơn chưa thanh toán được sửa, có bản ghi sự cố/sức khỏe nhanh mới, Kế toán phát thông báo nghỉ học (UC-NOTI-02), có ảnh hoạt động mới của lớp con, có phản ánh mới (UC-COMPLAINT-01), một phản ánh được xử lý xong (UC-COMPLAINT-02), thực đơn tuần trùng thành phần gây dị ứng của trẻ (UC-MENU-01), hoặc trẻ vắng không phép và không liên lạc được với người đón (UC-ATT-01, UC-ATT-04) (D39 mục 6).
  2. Hệ thống tự sinh thông báo cho đúng phụ huynh liên quan. Nếu sự kiện là sự cố, hệ thống sinh thêm một thông báo cho mỗi tài khoản Y tế đang hoạt động. Nếu sự kiện là phản ánh mới, hệ thống sinh một thông báo cho mỗi tài khoản Admin đang hoạt động thay vì phụ huynh; phản ánh xử lý xong chỉ báo phụ huynh đã gửi. Thực đơn trùng dị ứng báo phụ huynh của trẻ và mọi Y tế đang hoạt động; vắng không phép báo phụ huynh, không liên lạc được báo mọi Admin đang hoạt động. Người nhận và nội dung do hệ thống quyết định (D25, D44).
  3. Người nhận xem danh sách thông báo của mình trong ứng dụng.
- **Dữ liệu trả về:** Nội dung và thời điểm tạo của thông báo gửi cho chính người gọi. Thông báo sự cố gửi phụ huynh và Y tế cùng một nội dung: họ tên trẻ, thời điểm sự cố và mô tả, không ghi lớp (D40 mục 3).
- **Luồng lạm dụng:**
  - **A1 — Yêu cầu xem thông báo của người khác:** Không nằm trong danh sách trả về; yêu cầu trực tiếp theo id → X-404.
- **Hậu điều kiện:** Người nhận đã được thông tin về sự kiện. Kênh gửi **chỉ in-app**, **không** đánh dấu đã đọc được (D25), nên thông báo không thay thế việc gọi điện khi khẩn cấp (D39 mục 15).
- **Mã FR liên quan:** FR-NOTI-01, FR-NOTI-02, FR-NOTI-04

### UC-NOTI-02 — Phát thông báo nghỉ học
- **Tác nhân chính:** Kế toán / Văn phòng
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Báo cho toàn bộ phụ huynh biết nhà trường cho trẻ nghỉ học.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Kế toán.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Kế toán (X-403 với vai trò khác).
- **Kiểm tra dữ liệu:** Nội dung bắt buộc, tối đa 500 ký tự. Người nhận không nhận từ client (D44).
- **Luồng chính:**
  1. Kế toán nhập nội dung thông báo, ví dụ ngày nghỉ và lý do.
  2. Giao diện hiện lại nội dung; Kế toán xác nhận gửi.
  3. Hệ thống ghép tiền tố cố định "Nhà trường thông báo nghỉ học: " với nội dung, và tạo một thông báo cho mỗi tài khoản Phụ huynh đang hoạt động (D25).
  4. Phụ huynh thấy thông báo trong danh sách của mình (UC-NOTI-01).
- **Luồng thay thế / ngoại lệ:**
  - **E1 — Nội dung rỗng hoặc quá 500 ký tự:** X-400, không tạo thông báo nào.
- **Luồng lạm dụng:**
  - **A1 — Gửi kèm danh sách người nhận tự chọn:** Bị bỏ qua; người nhận là mọi tài khoản Phụ huynh đang hoạt động.
  - **A2 — Nhập thẻ HTML hoặc script vào nội dung:** Lưu nguyên văn; frontend hiển thị dạng văn bản thuần nên không thực thi.
  - **A3 — Muốn sửa hoặc thu hồi thông báo đã gửi:** Không làm được; thông báo đã gửi giữ nguyên (FR-NOTI-03).
- **Hậu điều kiện:** Mỗi tài khoản Phụ huynh đang hoạt động có đúng một thông báo nghỉ học mới.
- **Mã FR liên quan:** FR-NOTI-03

---

## 14. Dashboard & Báo cáo

### UC-DASH-01 — Xem dashboard & thống kê
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Có được cái nhìn tổng quan toàn trường về trẻ, điểm danh và doanh thu.
- **Điều kiện tiên quyết:** Tác nhân đã xác thực với vai trò Admin.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác).
- **Luồng chính:**
  1. Admin mở dashboard.
  2. Hệ thống tính và hiển thị tổng quan, thống kê số lượng trẻ, thống kê điểm danh, và thống kê doanh thu.
- **Dữ liệu trả về:** Chỉ số liệu tổng hợp (tổng, tỷ lệ, tách theo 3 khối); **không** danh sách trẻ hay bản ghi chi tiết (BR-DASHBOARD-03).
- **Luồng thay thế / ngoại lệ:** Vai trò khác → X-403.
- **Hậu điều kiện:** Admin đã xem các thống kê hiện tại — tháng hiện tại, tách theo 3 khối (D39 mục 12).
- **Mã FR liên quan:** FR-DASH-01, FR-DASH-02, FR-DASH-03, FR-DASH-04

---

## 14b. Phản ánh

### UC-COMPLAINT-01 — Phụ huynh gửi và theo dõi phản ánh
- **Tác nhân chính:** Phụ huynh
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Báo cho Ban giám hiệu một việc liên quan tới con mình mà không đi qua giáo viên, và biết việc đó đã được xử lý ra sao.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ.
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Phụ huynh (X-403 với vai trò khác).
- **Phạm vi:** Trẻ có liên kết với phụ huynh trong `child_guardians` (BR-SCOPE-01). Trẻ khác → X-404.
- **Kiểm tra dữ liệu:** Nội dung bắt buộc, tối đa 2000 ký tự sau khi bỏ khoảng trắng hai đầu (BR-COMPLAINT-01).
- **Luồng chính:**
  1. Phụ huynh chọn con và nhập nội dung phản ánh.
  2. Hệ thống ghi phản ánh ở trạng thái mới, người gửi lấy từ phiên đăng nhập, rồi báo cho mỗi tài khoản Admin đang hoạt động (UC-NOTI-01).
  3. Phụ huynh xem danh sách phản ánh của con cùng trạng thái và kết quả xử lý.
- **Dữ liệu trả về:** Nội dung, trạng thái, kết quả, thời điểm gửi và thời điểm xử lý xong của từng phản ánh; không kèm người xử lý (D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Phản ánh được xử lý xong:** Phụ huynh đã gửi nhận thông báo (UC-NOTI-01) và thấy kết quả trong danh sách.
  - **E1 — Nội dung rỗng hoặc quá 2000 ký tự:** X-400, không ghi phản ánh.
  - **E2 — Trẻ không liên kết với phụ huynh hoặc không tồn tại:** X-404.
- **Luồng lạm dụng:**
  - **A2 — Muốn sửa hoặc xóa phản ánh đã gửi:** Không làm được; phản ánh giữ nguyên.
  - **A3 — Gửi kèm trạng thái hoặc người xử lý:** Bị bỏ qua; phản ánh mới luôn ở trạng thái mới (D44).
- **Hậu điều kiện:** Phản ánh nằm trong danh sách của Ban giám hiệu; giáo viên không xem được (BR-COMPLAINT-03).
- **Mã FR liên quan:** FR-COMPLAINT-01

### UC-COMPLAINT-02 — Ban giám hiệu xử lý phản ánh
- **Tác nhân chính:** Admin / Ban giám hiệu
- **Tác nhân hỗ trợ:** Không có.
- **Mục tiêu:** Mỗi phản ánh của phụ huynh có người chịu trách nhiệm xử lý và có kết quả ghi lại.
- **Điều kiện tiên quyết:** Có phản ánh do phụ huynh gửi (UC-COMPLAINT-01).
- **Xác thực / Phân quyền:** Bắt buộc / chỉ Admin (X-403 với vai trò khác, kể cả giáo viên bị phản ánh).
- **Kiểm tra dữ liệu:** Trạng thái mới là `InProgress` hoặc `Resolved`; `Resolved` phải kèm kết quả, tối đa 2000 ký tự (BR-COMPLAINT-02).
- **Luồng chính:**
  1. Admin mở danh sách phản ánh, lọc các phản ánh mới.
  2. Admin chuyển một phản ánh sang đang xử lý, rồi làm việc với phụ huynh và giáo viên ngoài hệ thống (BR-COMPLAINT-04).
  3. Admin chuyển phản ánh sang đã xử lý, kèm kết quả.
  4. Hệ thống ghi người xử lý và thời điểm xử lý xong, rồi báo cho phụ huynh đã gửi (UC-NOTI-01).
- **Dữ liệu trả về:** Mỗi phản ánh kèm họ tên trẻ, lớp hiện tại, họ tên phụ huynh gửi, nội dung, trạng thái, kết quả; không kèm điểm danh, sức khỏe, sự cố hay học phí của trẻ (D40 mục 3, D45).
- **Luồng thay thế / ngoại lệ:**
  - **A1 — Xử lý xong ngay:** Admin chuyển thẳng từ mới sang đã xử lý, kèm kết quả.
  - **E1 — Chuyển sang đã xử lý mà thiếu kết quả, hoặc kết quả quá dài:** X-400.
  - **E2 — Phản ánh không tồn tại:** X-404.
  - **E3 — Phản ánh đã xử lý xong:** X-409, trạng thái và kết quả giữ nguyên.
- **Hậu điều kiện:** Phản ánh đã xử lý xong có kết quả và không đổi được nữa.
- **Mã FR liên quan:** FR-COMPLAINT-02

---

## 15. Bảng tổng hợp Use Case

| Mã UC | Tên Use Case | Tác nhân chính | Phạm vi dữ liệu | Nhạy cảm bảo mật | Mã FR liên quan |
|---|---|---|---|---|---|
| UC-AUTH-01 | Đăng nhập | Mọi vai trò | — | Cao | FR-AUTH-01, FR-AUTH-02 |
| UC-AUTH-02 | Đăng xuất | Mọi vai trò | Phiên của chính mình | Cao | FR-AUTH-03 |
| UC-AUTH-03 | Kích hoạt và bảo vệ tài khoản | Mọi vai trò | Chỉ tài khoản tự quản của mình | Cao | FR-AUTH-04 |
| UC-USER-01 | Quản lý tài khoản người dùng | Admin / Ban giám hiệu | Mọi tài khoản | Cao | FR-USER-01 |
| UC-USER-02 | Quản lý vai trò / phân quyền | Admin / Ban giám hiệu | Mọi tài khoản | Cao | FR-USER-02 |
| UC-CLASS-01 | Xếp trẻ vào lớp theo nhóm tuổi | Admin / Ban giám hiệu | Thông tin tối thiểu của trẻ | Trung bình | FR-CLASS-01, FR-CLASS-04 |
| UC-CLASS-02 | Phân công giáo viên phụ cho lớp | Admin / Ban giám hiệu | Lớp và giáo viên; không kèm dữ liệu trẻ | Trung bình | FR-CLASS-02 |
| UC-CLASS-03 | Quản lý lớp theo khối | Admin / Ban giám hiệu | Lớp, khối, sĩ số, số trẻ và giáo viên; không kèm dữ liệu từng trẻ | Trung bình | FR-CLASS-03, FR-CLASS-04 |
| UC-STU-01 | Quản lý hồ sơ nhập học của trẻ | Kế toán / Văn phòng | Mọi hồ sơ trẻ | Trung bình | FR-STU-01 |
| UC-STU-02 | Liên kết phụ huynh với trẻ | Kế toán / Văn phòng | Mọi hồ sơ trẻ, tài khoản Phụ huynh | Cao | FR-STU-02 |
| UC-TEACHER-01 | Quản lý hồ sơ giáo viên | Kế toán / Văn phòng | Mọi hồ sơ giáo viên | Thấp | FR-TEACHER-01 |
| UC-ATT-01 | Ghi nhận điểm danh vào lớp | Giáo viên | Lớp mình | Cao | FR-ATT-01 |
| UC-ATT-02 | Xem lịch sử điểm danh của con | Phụ huynh | Con mình | Cao | FR-ATT-02 |
| UC-ATT-03 | Xem lịch sử điểm danh của lớp mình | Giáo viên | Lớp mình | Trung bình | FR-ATT-03 |
| UC-ATT-04 | Theo dõi trẻ vắng không phép | Giáo viên; Admin / Ban giám hiệu | Lớp mình; Admin chỉ danh sách cần xử lý | Cao | FR-ATT-04 |
| UC-PICKUP-01 | Ghi nhận điểm danh đón về | Giáo viên | Lớp mình | Cao | FR-PICKUP-01, FR-PICKUP-02 |
| UC-PICKUP-02 | Quản lý người đón đã đăng ký | Phụ huynh | Con mình | Cao | FR-PICKUP-03 |
| UC-HEALTH-01 | Ghi nhận tình trạng sức khỏe nhanh | Giáo viên | Lớp mình | Cao | FR-HEALTH-01 |
| UC-HEALTH-02 | Ghi nhận số đo tăng trưởng | Y tế | Toàn trường | Trung bình | FR-HEALTH-02, FR-HEALTH-03 |
| UC-HEALTH-03 | Xem lại lịch sử sức khỏe & sự cố | Y tế | Toàn trường (không phân lớp) | Cao | FR-HEALTH-04 |
| UC-HEALTH-04 | Phụ huynh xem sức khỏe của con | Phụ huynh | Con mình | Cao | FR-HEALTH-05 |
| UC-HEALTH-05 | Ghi lưu ý sức khỏe của trẻ | Y tế | Toàn trường | Cao | FR-HEALTH-06 |
| UC-HEALTH-06 | Giáo viên xem lưu ý sức khỏe của trẻ lớp mình | Giáo viên | Lớp mình | Cao | FR-HEALTH-07 |
| UC-HEALTH-07 | Ghi thành phần gây dị ứng của trẻ | Y tế; Giáo viên, Phụ huynh (xem) | Toàn trường | Cao | FR-HEALTH-08 |
| UC-HEALTH-08 | Xác nhận cảnh báo dị ứng trước bữa ăn | Giáo viên; Y tế (xem) | Lớp mình; Y tế xem toàn trường | Cao | FR-HEALTH-09 |
| UC-INCIDENT-01 | Ghi nhận sự cố / tai nạn | Giáo viên | Lớp mình | Cao | FR-INCIDENT-01, FR-INCIDENT-02 |
| UC-INCIDENT-02 | Phụ huynh xem sự cố của con | Phụ huynh | Con mình | Cao | FR-INCIDENT-03 |
| UC-MEDIA-01 | Chia sẻ ảnh hoạt động | Giáo viên | Lớp mình | Cao | FR-MEDIA-01 |
| UC-MEDIA-02 | Xem ảnh hoạt động | Phụ huynh | Lớp của con mình | Cao | FR-MEDIA-02 |
| UC-TUITION-01 | Quản lý biểu phí học | Kế toán / Văn phòng | Toàn trường | Thấp | FR-TUITION-01 |
| UC-TUITION-02 | Quản lý hóa đơn | Kế toán / Văn phòng | Mọi hóa đơn | Cao | FR-TUITION-02 |
| UC-TUITION-03 | Lập báo cáo doanh thu | Kế toán / Văn phòng | Tổng hợp | Trung bình | FR-TUITION-03, FR-TUITION-04 |
| UC-TUITION-04 | Xem hóa đơn học phí | Phụ huynh | Con mình | Cao | FR-TUITION-05 |
| UC-TUITION-05 | Ghi nhận thanh toán | Kế toán / Văn phòng | Mọi hóa đơn | Cao | FR-TUITION-06 |
| UC-TUITION-06 | Xem thông tin chuyển khoản | Phụ huynh | Con mình, hóa đơn `unpaid` | Trung bình | FR-TUITION-07 |
| UC-TUITION-07 | Tự động đối soát giao dịch ngân hàng | Ngân hàng (hệ thống ngoài) | Tài khoản của trường | Trung bình | FR-TUITION-08 |
| UC-TUITION-08 | Đối soát giao dịch chưa khớp | Kế toán / Văn phòng | Mọi giao dịch ngân hàng | Trung bình | FR-TUITION-09 |
| UC-TUITION-09 | Lập hóa đơn hàng loạt | Kế toán / Văn phòng | Trẻ đang xếp lớp | Cao | FR-TUITION-10 |
| UC-MENU-01 | Quản lý thực đơn tuần | Kế toán / Văn phòng | Toàn trường | Trung bình | FR-MENU-01, FR-MENU-03 |
| UC-MENU-02 | Xem thực đơn tuần | Phụ huynh | Toàn trường | Thấp | FR-MENU-02 |
| UC-NOTI-01 | Nhận thông báo | Phụ huynh, Y tế, Admin / Ban giám hiệu | Thông báo của mình | Trung bình | FR-NOTI-01, FR-NOTI-02, FR-NOTI-04 |
| UC-NOTI-02 | Phát thông báo nghỉ học | Kế toán / Văn phòng | Mọi phụ huynh | Trung bình | FR-NOTI-03 |
| UC-DASH-01 | Xem dashboard & thống kê | Admin / Ban giám hiệu | Tổng hợp | Trung bình | FR-DASH-01, FR-DASH-02, FR-DASH-03, FR-DASH-04 |
| UC-COMPLAINT-01 | Phụ huynh gửi và theo dõi phản ánh | Phụ huynh | Con mình | Trung bình | FR-COMPLAINT-01 |
| UC-COMPLAINT-02 | Ban giám hiệu xử lý phản ánh | Admin / Ban giám hiệu | Mọi phản ánh; không kèm dữ liệu khác của trẻ | Trung bình | FR-COMPLAINT-02 |

---

## 16. Ma trận Tác nhân → Use Case

| Tác nhân | Use Case |
|---|---|
| Admin / Ban giám hiệu | UC-AUTH-01, UC-AUTH-02, UC-AUTH-03, UC-USER-01, UC-USER-02, UC-CLASS-01, UC-CLASS-02, UC-CLASS-03, UC-ATT-04, UC-NOTI-01, UC-COMPLAINT-02, UC-DASH-01 |
| Giáo viên | UC-AUTH-01, UC-AUTH-02, UC-AUTH-03, UC-ATT-01, UC-ATT-03, UC-ATT-04, UC-PICKUP-01, UC-HEALTH-01, UC-HEALTH-06, UC-HEALTH-07, UC-HEALTH-08, UC-INCIDENT-01, UC-MEDIA-01 |
| Kế toán / Văn phòng | UC-AUTH-01, UC-AUTH-02, UC-AUTH-03, UC-STU-01, UC-STU-02, UC-TEACHER-01, UC-TUITION-01, UC-TUITION-02, UC-TUITION-03, UC-TUITION-05, UC-TUITION-08, UC-TUITION-09, UC-MENU-01, UC-NOTI-02 |
| Y tế | UC-AUTH-01, UC-AUTH-02, UC-AUTH-03, UC-HEALTH-02, UC-HEALTH-03, UC-HEALTH-05, UC-HEALTH-07, UC-HEALTH-08, UC-NOTI-01 |
| Phụ huynh | UC-AUTH-01, UC-AUTH-02, UC-AUTH-03, UC-ATT-02, UC-HEALTH-04, UC-HEALTH-07, UC-INCIDENT-02, UC-PICKUP-02, UC-MEDIA-02, UC-TUITION-04, UC-TUITION-06, UC-MENU-02, UC-NOTI-01, UC-COMPLAINT-01 |
| Ngân hàng (hệ thống ngoài) | UC-TUITION-07 |

Mọi ô không có trong ma trận này → X-403 (`user-roles.md` §7).

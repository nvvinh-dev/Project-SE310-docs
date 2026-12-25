# Yêu cầu Chức năng — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Các yêu cầu chức năng của hệ thống, nhóm theo module. Mỗi yêu cầu nêu tác nhân, mô tả,
luồng chính, quy tắc nghiệp vụ liên quan và — với các chức năng nhạy cảm — phạm vi dữ liệu
mà tác nhân được thao tác.

Yêu cầu phi chức năng ở `non-functional-requirements.md`; quy tắc nghiệp vụ đầy đủ ở
`business-rules.md`; tiêu chí nghiệm thu ở `acceptance-criteria.md`.

**Ưu tiên** (Cao / Trung bình / Thấp) phục vụ lập kế hoạch, không phải quy tắc nghiệp vụ.

---

## 1. Các tác nhân

| Tác nhân | Trách nhiệm |
|---|---|
| Admin / Ban giám hiệu | Quản lý người dùng, phân quyền, phân lớp theo độ tuổi, và xem dashboard/thống kê toàn trường. |
| Giáo viên | Điểm danh hằng ngày, xử lý đón trả trẻ, ghi nhận sức khỏe nhanh và sự cố, xem lưu ý sức khỏe của trẻ lớp mình, chia sẻ ảnh hoạt động. |
| Kế toán / Văn phòng | Quản lý học phí, hóa đơn, thực đơn tuần, hồ sơ nhập học của trẻ, liên kết phụ huynh với trẻ, hồ sơ nhân sự giáo viên, và báo cáo doanh thu; ghi nhận thanh toán tiền mặt/chuyển khoản và đối soát giao dịch ngân hàng chưa khớp; phát thông báo nghỉ học. |
| Y tế | Theo dõi chiều cao và cân nặng của trẻ, ghi lưu ý sức khỏe (dị ứng, bệnh nền), nhận thông báo sự cố, xem lại lịch sử sức khỏe/sự cố trong phạm vi đã quy định. |
| Phụ huynh | Xem điểm danh, sức khỏe, sự cố, ảnh hoạt động, hóa đơn và thông tin chuyển khoản học phí của con, và thực đơn tuần; nhận thông báo; quản lý người đón trẻ đã đăng ký. |
| Ngân hàng (hệ thống ngoài) | Gửi giao dịch tiền vào tài khoản của trường qua webhook có chữ ký (FR-TUITION-08). Trong đồ án là Ngân hàng giả lập (D57). |

Mỗi vai trò chỉ được truy cập chức năng phù hợp với quyền của mình. Ma trận phân quyền đầy đủ ở `user-roles.md` §7.

---

## 2. Quy tắc xuyên suốt

- **CC-01 — Truy cập theo vai trò:** Mọi yêu cầu chức năng dưới đây đều giới hạn ở (các) tác nhân liệt kê cho nó. Người dùng không được thực hiện hành động thuộc vai trò khác (sai vai trò → 403).
- **CC-02 — Không tự mở rộng phạm vi:** Chức năng không được liệt kê ở tài liệu này thì không được thêm vào.
- **CC-03 — Quyết định kỹ thuật nằm ở `DECISIONS.md`:** cơ chế xác thực (D20), luồng thanh toán (D21), nơi lưu ảnh (D22, D53) và cơ chế thông báo (D25) được tham chiếu ở đây, không được quyết lại trong tài liệu này.
- **CC-04 — Backend là nơi enforce (Complete Mediation):** Xác thực, vai trò và phạm vi dữ liệu của mọi yêu cầu dưới đây được backend kiểm tra lại ở **mỗi** request, bất kể request đến từ giao diện hay công cụ khác. Giao diện ẩn một chức năng không được coi là đã chặn nó. Khi không xác định được quyền thì từ chối (D43, D46).
- **CC-05 — Phạm vi dữ liệu:** Phụ huynh chỉ thao tác trên trẻ có liên kết với mình (`child_guardians`); giáo viên chỉ thao tác trên trẻ thuộc lớp mình phụ trách (chủ nhiệm hoặc giáo viên phụ — D40 mục 2); Admin chỉ xem số liệu tổng hợp, trừ họ tên, ngày sinh và lớp hiện tại của trẻ khi xếp lớp (FR-CLASS-01) và phản ánh của phụ huynh (FR-COMPLAINT-02); Kế toán/Y tế không xem chéo dữ liệu của nhau. Đúng vai trò nhưng tài nguyên ngoài phạm vi → **404** (`business-rules.md` BR-SCOPE).
- **CC-06 — Dữ liệu client không đáng tin:** Mọi input được validate ở backend. Các giá trị hệ thống phải tự xác định — người thực hiện/người ghi nhận, ngày và giờ điểm danh, trạng thái hóa đơn, số tiền và thời điểm thanh toán, người nhận thông báo — không được nhận từ client (D44).

---

## 3. Module: Xác thực & Truy cập (FR-AUTH)

### FR-AUTH-01 — Đăng nhập
- **Tác nhân:** Mọi vai trò
- **Mô tả:** Hệ thống phải cho phép người dùng đã đăng ký đăng nhập và được nhận diện theo vai trò, để phơi bày đúng chức năng tương ứng.
- **Luồng chính:** Người dùng gửi thông tin đăng nhập → hệ thống xác thực → hệ thống thiết lập danh tính/phiên và vai trò của người dùng.
- **Kết quả mong đợi:** Người dùng truy cập được các chức năng cho phép với vai trò của mình.
- **Ưu tiên:** Cao
- **Cơ chế:** JWT do backend phát hành, hạn 10 giờ, không refresh token (D20). Tài khoản tự quản phải kích hoạt trước (FR-AUTH-04).
- **Phân quyền & phạm vi:** Đăng nhập không cần phiên. Tài khoản bị vô hiệu hóa không đăng nhập được. Sai thông tin → một thông báo chung, không cho biết sai email hay sai mật khẩu; tối đa 5 lần thử/phút/IP (BR-AUTH-05). Không có đăng ký tài khoản công khai.

### FR-AUTH-04 — Kích hoạt và bảo vệ tài khoản phụ huynh
- **Tác nhân:** Mọi vai trò
- **Mô tả:** Chỉ chủ tài khoản thuộc diện tự quản (Phụ huynh hoặc đã chuyển từ Phụ huynh) được tự quản lý mật khẩu và xác minh địa chỉ nhận mã (BR-AUTH-08).
- **Luồng chính:** Nhận lời mời → nhập email, OTP và mật khẩu mới → kích hoạt → đăng nhập. Khi quên, yêu cầu OTP bằng email đã đăng ký rồi xác nhận mã cùng mật khẩu mới.
- **Phân quyền & phạm vi:** Hai luồng trên không yêu cầu JWT. Khi có phiên, chủ tài khoản dùng mật khẩu hiện tại để đổi mật khẩu hoặc xác minh hai địa chỉ bằng OTP để đổi email. Quyền tự quản đi theo tài khoản kể cả khi chuyển vai trò (D20).
- **Kết quả mong đợi:** Chỉ thay đổi sau xác minh thành công. Không tự đăng nhập. Thu hồi phiên cũ và ghi sự kiện theo D48, D50. Không ảnh hưởng liên kết với trẻ.
- **Ưu tiên:** Cao


### FR-AUTH-03 — Đăng xuất
- **Tác nhân:** Mọi vai trò
- **Mô tả:** Hệ thống phải cho phép người dùng chủ động kết thúc phiên làm việc của mình.
- **Luồng chính:** Người dùng bấm Đăng xuất → hệ thống vô hiệu hóa mọi token đang có hiệu lực của người đó → giao diện xóa phiên và quay về màn hình đăng nhập.
- **Kết quả mong đợi:** Token cũ dùng lại (kể cả bằng Postman) đều bị từ chối ngay ở request kế tiếp.
- **Ưu tiên:** Cao
- **Cơ chế (D48):** đăng xuất tăng `users.token_version`; hiệu lực trên **mọi** thiết bị. Ba thao tác của Admin — đặt lại mật khẩu, đổi vai trò, vô hiệu hóa tài khoản — cũng có hiệu lực tương tự với tài khoản bị tác động.
- Đổi hoặc khôi phục mật khẩu và đổi email đã xác minh cũng thu hồi mọi phiên (BR-AUTH-06).
- **Phân quyền & phạm vi:** Yêu cầu đã xác thực. Người dùng chỉ kết thúc được phiên của **chính mình**; không có chức năng "ép đăng xuất người khác" tách riêng (Admin dùng vô hiệu hóa tài khoản hoặc đổi vai trò).

### FR-AUTH-02 — Giới hạn truy cập theo vai trò
- **Tác nhân:** Mọi vai trò
- **Mô tả:** Hệ thống phải giới hạn mỗi người dùng đã xác thực trong phạm vi chức năng gán cho vai trò của họ.
- **Quy tắc nghiệp vụ:**
 - Một vai trò chỉ được truy cập chức năng liệt kê cho vai trò đó trong đặc tả.
- **Ưu tiên:** Cao
- **Mô hình phân quyền (D40, D43):** phân quyền **chỉ theo vai trò**, không có quyền tùy biến theo từng người.
- **Phân quyền & phạm vi:** Mọi request riêng của vai trò phải mang phiên hợp lệ; backend đọc lại vai trò và trạng thái tài khoản ở mỗi request, nên đổi vai trò/vô hiệu hóa có hiệu lực ngay. Không có chức năng nào chỉ yêu cầu "đã đăng nhập" mà không giới hạn vai trò (D20, D43 mục 4).

---

## 4. Module: Quản lý Người dùng & Phân quyền (FR-USER)

### FR-USER-01 — Quản lý tài khoản người dùng
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin quản lý tài khoản người dùng trong hệ thống.
- **Luồng chính:** Admin tạo, xem, sửa họ tên, vô hiệu hóa và mở lại tài khoản. Với Phụ huynh, chỉ nhập họ tên, email, vai trò và gửi lời mời. Cho gửi lại khi đang chờ, không bị khóa.
- **Kết quả mong đợi:** Tài khoản người dùng tồn tại và gắn với một vai trò.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 7):** chỉ **vô hiệu hóa** (`is_active = false`), **không xóa cứng** tài khoản; tài khoản đã vô hiệu hóa mở lại được. Chỉ sửa trực tiếp email của nhân sự chưa thuộc diện tự quản.
- **Phân quyền & phạm vi:** Admin chỉ đặt và đặt lại mật khẩu cho nhân sự chưa thuộc diện tự quản (D20). Vai trò phải được chọn tường minh khi tạo, không có vai trò mặc định (D43 mục 5). Họ tên bắt buộc, ≤ 100 ký tự; email ≤ 254 ký tự, chuẩn hóa chữ thường và không trùng; mật khẩu 8–128 ký tự khi tạo và khi đặt lại (D20). Mật khẩu hash ngay khi nhận; danh sách/chi tiết tài khoản **không bao giờ** trả mật khẩu hay hash (D45). Tài khoản bị vô hiệu hóa mất quyền ngay ở request kế tiếp (D20). Admin không vô hiệu hóa được chính tài khoản mình, và không thao tác nào được làm hệ thống không còn Admin đang hoạt động → 409 (D39 mục 7). Vô hiệu hóa tài khoản đã bị vô hiệu hóa, hoặc mở lại tài khoản đang hoạt động → 409.

### FR-USER-02 — Quản lý vai trò / phân quyền
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin quản lý quyền trong hệ thống.
- **Quy tắc nghiệp vụ:**
 - Quyền phải theo vai trò; không được hard-code quyền ở nhiều nơi.
 - Không vai trò nào được cấp chức năng vượt quá đặc tả nếu chưa được duyệt.
- **Ưu tiên:** Cao
- **Quy định (D40 mục 1):** chỉ 5 vai trò cố định. "Quản lý quyền" = đổi vai trò của một user, không tạo/sửa quyền chi tiết.
- **Phân quyền & phạm vi:** Chỉ Admin đổi vai trò của một user sang một trong 5 giá trị; giá trị khác bị từ chối. Giữ cờ khóa. Chặn đổi vai trò khi chờ kích hoạt (409). Chuyển sang Phụ huynh lần đầu phải kích hoạt theo D20. Người bị đổi vai trò mất quyền vai trò cũ ngay ở request kế tiếp (D20). Admin không đổi được vai trò của chính mình, và không được hạ vai trò Admin đang hoạt động cuối cùng → 409 (D39 mục 7). Đổi sang đúng vai trò tài khoản đang có → 409. Mỗi lần đổi ghi `security_events` loại `role_changed` kèm vai trò mới (D50). Đổi vai trò không xóa thông báo tài khoản đã nhận (FR-NOTI-01, FR-NOTI-02): tài khoản Y tế đổi sang Phụ huynh vẫn đọc được thông báo sự cố cũ của trẻ toàn trường, nên cần tài khoản Phụ huynh thì tạo tài khoản mới, không đổi vai trò tài khoản Y tế.

---

## 5. Module: Quản lý Lớp (FR-CLASS)

### FR-CLASS-01 — Quản lý lớp theo nhóm tuổi
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin phân loại/tổ chức trẻ vào lớp theo nhóm tuổi.
- **Luồng chính:** Admin xếp trẻ vào một lớp đang hoạt động thuộc khối khớp độ tuổi.
- **Kết quả mong đợi:** Mỗi trẻ gắn với một lớp phù hợp nhóm tuổi của mình.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 3):** 3 khối cố định — Mầm 36–48 tháng, Chồi 48–60, Lá 60–72; mỗi khối có nhiều lớp do Admin tạo (FR-CLASS-03), lớp lấy khoảng tuổi của khối. Phân công giáo viên chủ nhiệm **thuộc** phạm vi này, qua `classes.homeroom_teacher_id`; giáo viên phụ thuộc FR-CLASS-02.
- **Phân quyền & phạm vi:** Chỉ Admin xếp trẻ vào lớp và gán giáo viên chủ nhiệm. Backend tính tuổi từ ngày sinh đã lưu và từ chối lớp không thuộc khối khớp độ tuổi → 400 (BR-CLASS-03). Lớp đã lưu trữ → 409 (BR-CLASS-05); lớp đã đủ sĩ số tối đa → 409 (BR-CLASS-06). Việc gán giáo viên chủ nhiệm quyết định luôn phạm vi dữ liệu của giáo viên đó (CC-05). Khi xếp lớp, Admin chỉ nhận thông tin tối thiểu của trẻ (họ tên, ngày sinh, lớp hiện tại). Gán giáo viên chủ nhiệm cho người đang là giáo viên phụ của lớp đó → 409 (BR-CLASS-04).
- **Xếp nhiều trẻ (D39 mục 21):** Admin chọn tối đa 50 trẻ và một lớp; tất cả hoặc không — một trẻ sai tuổi → 400, lớp đã lưu trữ hoặc không đủ chỗ cho cả lô → 409, không trẻ nào được xếp.

### FR-CLASS-02 — Phân công giáo viên phụ cho lớp
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin phân công thêm giáo viên phụ cho một lớp, ngoài giáo viên chủ nhiệm.
- **Luồng chính:** Admin chọn danh sách giáo viên phụ của lớp; hệ thống thay danh sách cũ bằng danh sách mới.
- **Kết quả mong đợi:** Một lớp có thể có nhiều giáo viên làm việc trên hệ thống; giáo viên chủ nhiệm vắng thì giáo viên phụ vẫn điểm danh, đón trả trẻ, ghi sức khỏe và sự cố cho trẻ lớp đó.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 3, D40 mục 2):** Giáo viên phụ lưu ở bảng `class_teachers`. Giáo viên phụ có quyền như giáo viên chủ nhiệm với trẻ lớp đó. Một giáo viên không vừa là giáo viên chủ nhiệm vừa là giáo viên phụ của cùng một lớp; một giáo viên được phụ trách nhiều lớp. Phân công không có thời hạn: giáo viên lớp khác đến trông thay thì Admin thêm vào rồi gỡ ra.
- **Phân quyền & phạm vi:** Chỉ Admin; vai trò khác → 403. Admin gửi **toàn bộ** danh sách giáo viên phụ của lớp, mỗi phần tử là id tài khoản vai trò Giáo viên, backend tự tìm hồ sơ `teachers`; danh sách rỗng là gỡ hết. Danh sách có id trùng nhau hoặc thiếu trường → 400; lớp không tồn tại → 404; tài khoản không phải giáo viên đang hoạt động có hồ sơ, hoặc đang là giáo viên chủ nhiệm của lớp → 409, danh sách cũ giữ nguyên. Thay đổi có hiệu lực từ request kế tiếp của giáo viên. Response chỉ kèm id tài khoản và họ tên giáo viên, không kèm dữ liệu trẻ (D45). Không ghi `security_events` (D50), như gán giáo viên chủ nhiệm. Lớp đã lưu trữ → 409 (BR-CLASS-05).

### FR-CLASS-03 — Tạo, sửa và lưu trữ lớp theo khối
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin tạo lớp trong một trong 3 khối, đổi tên hoặc khối của lớp, và lưu trữ lớp không còn dùng.
- **Luồng chính:** Admin chọn khối và nhập tên để tạo lớp; sửa tên hoặc khối; lưu trữ lớp đã chuyển hết trẻ.
- **Kết quả mong đợi:** Mỗi khối có đúng số lớp nhà trường cần; lớp đã lưu trữ không còn dùng cho xếp lớp, phân công và dashboard, ảnh hoạt động của lớp vẫn còn.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 3, D40 mục 1):** khối là danh mục cố định, không tạo hay sửa. Tên lớp bỏ khoảng trắng hai đầu, không trống, tối đa 100 ký tự, không trùng tên lớp khác kể cả lớp đã lưu trữ, so không phân biệt hoa thường. Chỉ đổi khối khi lớp chưa có trẻ. Không có xóa lớp; lưu trữ là một chiều, chỉ khi lớp không còn trẻ, và gỡ giáo viên chủ nhiệm cùng mọi giáo viên phụ của lớp.
- **Phân quyền & phạm vi:** Chỉ Admin; vai trò khác → 403. Dữ liệu sai hình dạng → 400; lớp hoặc khối không tồn tại → 404; trùng tên, đổi khối hay lưu trữ lớp còn trẻ, thao tác trên lớp đã lưu trữ → 409, lớp giữ nguyên (BR-CLASS-05). Response chỉ kèm thông tin lớp, số trẻ hiện có và giáo viên, không kèm dữ liệu từng trẻ (D45). Không ghi `security_events` (D50).

### FR-CLASS-04 — Sĩ số tối thiểu và tối đa của lớp
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin đặt sĩ số tối thiểu và tối đa cho từng lớp.
- **Luồng chính:** Admin nhập sĩ số khi tạo hoặc sửa lớp; để trống là không giới hạn. Khi xếp trẻ, hệ thống chặn lớp đã đủ sĩ số tối đa; trên danh sách lớp, lớp dưới sĩ số tối thiểu hiện cảnh báo.
- **Kết quả mong đợi:** Không lớp nào vượt sĩ số tối đa; Admin thấy lớp nào còn thiếu trẻ.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 3, D51):** khi đặt cả hai thì `1 ≤ tối thiểu ≤ tối đa`. Tối đa chặn cứng, kể cả khi hai Admin xếp cùng lúc vào chỗ trống cuối cùng; trẻ đang ở chính lớp đó không tính thêm. Không hạ tối đa xuống dưới số trẻ đang có. Tối thiểu chỉ cảnh báo, không chặn xếp, chuyển hay gỡ trẻ.
- **Phân quyền & phạm vi:** Chỉ Admin; vai trò khác → 403. Sĩ số nhỏ hơn 1 hoặc tối thiểu lớn hơn tối đa → 400; xếp vào lớp đã đủ, hạ tối đa dưới số trẻ đang có → 409, dữ liệu giữ nguyên (BR-CLASS-06).

---

## 6. Module: Quản lý Trẻ (FR-STU)

### FR-STU-01 — Quản lý hồ sơ nhập học của trẻ
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán quản lý hồ sơ nhập học của trẻ.
- **Luồng chính:** Kế toán tạo và duy trì hồ sơ nhập học của trẻ khi trẻ vào trường.
- **Kết quả mong đợi:** Mỗi trẻ có một hồ sơ nhập học, dùng được cho các module khác (phân lớp, điểm danh, sức khỏe, học phí).
- **Ưu tiên:** Cao
- **Quy định (D39 mục 2):** Kế toán nhập 3 trường của `children`: họ tên, ngày sinh, ngày nhập học. Lớp do Admin xếp (FR-CLASS-01); lưu ý sức khỏe do Y tế ghi (FR-HEALTH-06). Không giấy tờ đính kèm, không cột trạng thái. Quan hệ phụ huynh–trẻ qua `child_guardians`, không lưu loại quan hệ.
- **Phân quyền & phạm vi:** Chỉ Kế toán tạo và sửa hồ sơ trẻ; không xóa (D40 mục 1). Kế toán không xem, không sửa lưu ý sức khỏe: API hồ sơ trẻ không nhận và không trả `health_notes` (D45).

### FR-STU-02 — Kế toán liên kết phụ huynh với trẻ
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán tạo và gỡ liên kết giữa tài khoản Phụ huynh và hồ sơ trẻ.
- **Điều kiện tiên quyết:** Trẻ đã có hồ sơ nhập học (FR-STU-01); Admin đã tạo tài khoản Phụ huynh (FR-USER-01).
- **Luồng chính:** Trong màn hình hồ sơ trẻ, Kế toán tìm tài khoản Phụ huynh theo họ tên hoặc email, đối chiếu rồi lưu liên kết; xem các phụ huynh đã liên kết với trẻ và gỡ liên kết khi gán sai hoặc không còn đúng.
- **Kết quả mong đợi:** Phụ huynh xem được dữ liệu của con mình ngay từ request kế tiếp sau khi được liên kết, và mất quyền ngay sau khi bị gỡ.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 16):** Một trẻ có thể liên kết với nhiều phụ huynh, một phụ huynh với nhiều trẻ. Kế toán không tạo hay sửa tài khoản. Gỡ liên kết là ngoại lệ Xóa (D40 mục 1).
- **Phân quyền & phạm vi:** Chỉ Kế toán tạo, xem và gỡ liên kết; vai trò khác → 403. Khi chọn tài khoản, Kế toán chỉ nhận id, họ tên và email của tài khoản vai trò Phụ huynh đã kích hoạt và đang hoạt động (D45). Danh sách phụ huynh đã liên kết với trẻ gồm cả tài khoản đã bị vô hiệu hóa hoặc đã đổi vai trò, để gỡ được liên kết sai, và cũng chỉ có id, họ tên, email. Tài khoản không tồn tại, không phải Phụ huynh, chưa kích hoạt hoặc đang bị vô hiệu hóa → 400, cùng một message; liên kết đã có → 409; trẻ không tồn tại hoặc gỡ một liên kết không có → 404. Mỗi lần tạo hay gỡ liên kết ghi `security_events` loại `guardian_link_changed` (D50).

---

## 7. Module: Quản lý Nhân sự Giáo viên (FR-TEACHER)

### FR-TEACHER-01 — Quản lý hồ sơ giáo viên
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán lập và xem hồ sơ giáo viên cho tài khoản vai trò Giáo viên.
- **Điều kiện tiên quyết:** Admin đã tạo tài khoản vai trò Giáo viên (FR-USER-01).
- **Luồng chính:** Kế toán chọn một tài khoản Giáo viên đang hoạt động chưa có hồ sơ rồi lập hồ sơ; xem danh sách và chi tiết các hồ sơ đã lập.
- **Kết quả mong đợi:** Hồ sơ giáo viên tồn tại, dùng được cho việc phân công lớp (FR-CLASS-01).
- **Ưu tiên:** Trung bình
- **Quy định (D40, cùng nguyên tắc mục 4):** dùng đúng schema `teachers` hiện có (liên kết 1:1 với `users`). **Không** thêm trường hợp đồng, bằng cấp — không cần migration. Hồ sơ chỉ có Tạo + Xem, không sửa, không xóa (D40 mục 1).
- **Phân quyền & phạm vi:** Chỉ Kế toán lập và xem hồ sơ giáo viên; vai trò khác → 403. Khi chọn tài khoản, Kế toán chỉ nhận id, họ tên và email của tài khoản vai trò Giáo viên đang hoạt động chưa có hồ sơ (D45). Danh sách hồ sơ gồm cả hồ sơ của tài khoản đã bị vô hiệu hóa hoặc đã đổi vai trò; mỗi hồ sơ chỉ có id hồ sơ, id tài khoản, họ tên, email và thời điểm lập. Tài khoản không tồn tại, không phải Giáo viên hoặc đang bị vô hiệu hóa → 400, cùng một message; tài khoản đã có hồ sơ → 409; hồ sơ không tồn tại → 404. Hồ sơ giáo viên không cấp thêm quyền nào — quyền vẫn đến từ vai trò của tài khoản (FR-USER-02).

---

## 8. Module: Điểm danh (FR-ATT)

### FR-ATT-01 — Giáo viên điểm danh vào lớp
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên điểm danh học sinh khi trẻ đến lớp.
- **Điều kiện tiên quyết:** Trẻ có hồ sơ nhập học và đã được xếp vào lớp của giáo viên đó.
- **Luồng chính:** Giáo viên đánh dấu trạng thái điểm danh của từng trẻ khi đến.
- **Đầu vào:** Định danh trẻ, trạng thái điểm danh. Ngày và thời điểm ghi nhận do server đặt.
- **Kết quả mong đợi:** Một bản ghi điểm danh được tạo cho trẻ trong ngày hôm đó.
- **Ưu tiên:** Cao
- **Quy định:** Trạng thái điểm danh là `Present` / `AbsentExcused` / `AbsentUnexcused` — xem `DECISIONS.md` D23. Không có trạng thái "Đi muộn"; việc đi muộn suy ra từ `check_in_time`.
- **Phân quyền & phạm vi:** Giáo viên chỉ **tạo** điểm danh cho trẻ thuộc **lớp mình phụ trách** (D40 mục 2); trẻ lớp khác → 404. Người ghi nhận lấy từ phiên đăng nhập, không từ client (D44). Chỉ điểm danh cho **hôm nay**: ngày điểm danh là ngày hiện tại theo giờ Việt Nam, `check_in_time` là giờ server; ngày hay giờ client gửi bị bỏ qua (D23). Mỗi trẻ một bản ghi mỗi ngày; gửi lần hai bị từ chối, không ghi đè (BR-ATTENDANCE-04). Không sửa/xóa sau khi tạo.
- **Điểm danh cả lớp (D39 mục 21):** giáo viên gửi trạng thái của nhiều trẻ trong một lần, tối đa 50; giao diện mặc định có mặt. Trẻ ngoài lớp mình → 404 cho cả lần gửi; trẻ đã điểm danh hôm nay bỏ qua; trả kết quả từng trẻ.
- **Vắng không phép (D39 mục 6, 20):** bản ghi `AbsentUnexcused` sinh thông báo cho phụ huynh của trẻ và đưa trẻ vào danh sách cần liên hệ của FR-ATT-04.

### FR-ATT-02 — Phụ huynh xem lịch sử điểm danh
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem lịch sử điểm danh của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ.
- **Luồng chính:** Phụ huynh yêu cầu và xem lịch sử điểm danh đã ghi nhận của trẻ.
- **Kết quả mong đợi:** Phụ huynh thấy các lần điểm danh trước đó **chỉ của con mình**.
- **Quy tắc nghiệp vụ:** Phụ huynh chỉ được xem lịch sử điểm danh của (các) con mình đã liên kết — căn cứ chữ "của con" trong đặc tả.
- **Ưu tiên:** Cao
- **Phân quyền & phạm vi:** Phụ huynh chỉ **xem** điểm danh của trẻ có liên kết trong `child_guardians`; trẻ khác → 404 kể cả khi đổi id trên URL (D39 mục 10). Chỉ trả các trường cần để hiển thị lịch sử (D45).

### FR-ATT-03 — Giáo viên xem lịch sử điểm danh lớp mình
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên xem lịch sử điểm danh của trẻ trong lớp mình phụ trách.
- **Điều kiện tiên quyết:** Giáo viên đã được gán làm chủ nhiệm một lớp.
- **Luồng chính:** Giáo viên chọn một trẻ hoặc một ngày trong lớp mình và xem các bản ghi điểm danh đã có.
- **Kết quả mong đợi:** Giáo viên thấy lịch sử điểm danh của trẻ thuộc lớp mình.
- **Ưu tiên:** Trung bình
- **Phân quyền & phạm vi:** Giáo viên chỉ **xem**, không sửa, không xóa (bản ghi điểm danh không sửa được sau khi tạo — BR-ATTENDANCE-04). Phạm vi tính từ `classes.homeroom_teacher_id` và `class_teachers`, không từ id lớp client gửi; trẻ lớp khác → 404 (D40 mục 2). Giáo viên chưa được gán lớp không thấy bản ghi nào. Chỉ trả các trường cần để hiển thị lịch sử (D45).


### FR-ATT-04 — Theo dõi trẻ vắng không phép
- **Tác nhân:** Giáo viên; Admin / Ban giám hiệu
- **Mô tả:** Giáo viên liên hệ người đón của trẻ vắng không phép trong ngày và ghi kết quả; trường hợp không liên lạc được được đưa lên Ban giám hiệu.
- **Điều kiện tiên quyết:** Trẻ có bản điểm danh `AbsentUnexcused` của hôm nay (FR-ATT-01).
- **Luồng chính:** Giáo viên mở danh sách trẻ vắng không phép hôm nay của lớp, gọi người đón chính rồi người dự phòng, ghi kết quả: liên lạc được (kèm ghi chú) hoặc không liên lạc được. Admin xem danh sách cần xử lý của hôm nay.
- **Kết quả mong đợi:** Mỗi trẻ vắng không phép có ít nhất một lần liên hệ được ghi lại; trẻ không liên lạc được được Ban giám hiệu biết ngay trong ngày.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 20):** kết quả là `Reached` (ghi chú bắt buộc, tối đa 500 ký tự) hoặc `Unreachable`; ghi nhiều lần được, kết quả là lần sau cùng; lần đã ghi không sửa, không xóa; người ghi và thời điểm do server đặt. `Unreachable` sinh thông báo cho mọi Admin đang hoạt động. Danh sách của Admin gồm trẻ có kết quả sau cùng là `Unreachable`, và từ 10:00 giờ Việt Nam thêm trẻ chưa có lần liên hệ nào.
- **Phân quyền & phạm vi:** Giáo viên chỉ ghi và xem cho trẻ lớp mình; ngoài phạm vi → 404. Ghi cho bản điểm danh không phải `AbsentUnexcused` hoặc không phải hôm nay → 409. Admin chỉ xem, chỉ nhận họ tên trẻ, lớp và các lần liên hệ (D40 mục 3, D45). Kế toán, Y tế, Phụ huynh → 403.
---

## 9. Module: Điểm danh đón trả trẻ & Người đón đã đăng ký (FR-PICKUP)

### FR-PICKUP-01 — Giáo viên điểm danh đón về
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên ghi nhận việc trẻ được đón về, và ai đã đón.
- **Luồng chính:** Sau khi xác minh người đến đón (FR-PICKUP-02), giáo viên giao trẻ và ghi nhận một trong ba cách đón: người đón chính, người dự phòng, hoặc người khác đã được xác nhận qua điện thoại.
- **Kết quả mong đợi:** Một bản ghi đón về được tạo, gắn với bản điểm danh của ngày hôm đó, lưu cách đón và họ tên người thực tế đón trẻ.
- **Ưu tiên:** Cao
- **Quy định (D24, D39 mục 11):** `pickup_method` là `Primary`, `Backup` hoặc `PhoneConfirmed`. Với `Primary`/`Backup`, họ tên người đón do backend chép từ người đón đã đăng ký. Với `PhoneConfirmed`, giáo viên nhập họ tên người đến đón (bắt buộc, ≤ 100 ký tự) và chọn người đã xác nhận (người đón chính hoặc dự phòng); backend chép họ tên người xác nhận. Bản ghi đón lưu họ tên tại thời điểm đón, nên phụ huynh thay người đón sau đó không làm đổi lịch sử.
- **Phân quyền & phạm vi:** Giáo viên chỉ **tạo** bản ghi đón về cho trẻ thuộc **lớp mình**, trên bản điểm danh trong ngày của chính trẻ đó (D40 mục 2); một lần đón cho mỗi bản điểm danh (BR-PICKUP-06). Người đón hoặc người xác nhận chọn phải là người đã đăng ký **cho đúng trẻ đó** (BR-PICKUP-04). Trẻ chưa có người đón chính → 409. Trẻ có trạng thái điểm danh vắng → 409 (D24). Không ai xác nhận → không tạo bản ghi (D39 mục 11). Người ghi nhận lấy từ phiên đăng nhập (D44).

### FR-PICKUP-02 — Hỗ trợ người đón đã đăng ký trước
- **Tác nhân:** Giáo viên
- **Mô tả:** Hệ thống phải hỗ trợ giáo viên xác minh người đến đón trẻ bằng thông tin mà phụ huynh đã đăng ký trước.
- **Điều kiện tiên quyết:** Phụ huynh của trẻ đã đăng ký người đón chính (FR-PICKUP-03).
- **Luồng chính:**
  1. Giáo viên mở màn hình đón về của lớp: trẻ đã được đón trong ngày hiện là đã đón, không giao lần nữa (BR-PICKUP-06). Với trẻ chưa được đón, giáo viên mở thông tin người đón của trẻ: người đón chính trước, người dự phòng sau; mỗi người có ảnh khuôn mặt, họ tên, mối liên hệ với trẻ, số điện thoại, số CCCD.
  2. Giáo viên so khuôn mặt người đến đón với ảnh đã đăng ký, khi cần thì so số CCCD người đó xuất trình.
  3. Khớp một trong hai người → giao trẻ, ghi nhận theo FR-PICKUP-01.
  4. Không khớp → giáo viên gọi người đón chính; người chính không nghe máy thì gọi người dự phòng. Một trong hai xác nhận → giao trẻ, ghi nhận `PhoneConfirmed`. Không ai xác nhận → không giao trẻ.
- **Kết quả mong đợi:** Trẻ chỉ được giao cho người đã đăng ký, hoặc người được một trong hai người đã đăng ký xác nhận qua điện thoại.
- **Ưu tiên:** Cao
- **Quy định:** Giáo viên **so khuôn mặt bằng mắt**; hệ thống không nhận diện khuôn mặt tự động (D24). Hệ thống không thực hiện hay kiểm tra cuộc gọi; thứ tự ưu tiên do giao diện luôn hiện người đón chính trước (D39 mục 11).
- **Phân quyền & phạm vi:** Giáo viên chỉ **xem** thông tin người đón và các bản ghi đón về của trẻ thuộc lớp mình; trẻ lớp khác → 404 (D40 mục 2). Mỗi người đón kèm thứ tự ưu tiên (1 chính, 2 dự phòng) để giao diện ghi đúng cách đón (D45). Ảnh khuôn mặt mở qua URL ký hạn 60 phút do backend cấp sau khi kiểm phạm vi, trả cùng thông tin người đón (D53). Trẻ lớp mình chưa có người đón → danh sách rỗng, không phải lỗi; ghi đón về cho trẻ đó mới bị 409 (FR-PICKUP-01). Bản ghi đón về xem theo từng ngày, gộp mọi lớp mình phụ trách, không phân trang; giáo viên chưa được gán lớp không thấy bản ghi nào. Giáo viên không tạo, sửa, xóa người đón.

### FR-PICKUP-03 — Phụ huynh quản lý người đón đã đăng ký
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh đăng ký người đón chính và người đón dự phòng của con mình.
- **Luồng chính:** Phụ huynh đăng ký người đón chính, có thể thêm một người dự phòng, và thay thông tin của họ khi cần.
- **Kết quả mong đợi:** Mỗi trẻ có đúng một người đón chính và tối đa một người dự phòng, đủ thông tin để giáo viên xác minh (FR-PICKUP-02).
- **Ưu tiên:** Cao
- **Quy định (D24):** Mỗi người đón có đủ 5 thông tin bắt buộc: họ tên (≤ 100 ký tự), mối liên hệ với trẻ (≤ 50 ký tự), số điện thoại (10 chữ số, bắt đầu bằng 0), số CCCD (12 chữ số), đúng 1 ảnh khuôn mặt (JPEG/PNG, ≤ 5 MB — D39 mục 5). Phải có người đón chính trước mới thêm được người dự phòng; người dự phòng không được trùng số CCCD với người đón chính. Phụ huynh muốn tự đón con thì đăng ký chính mình làm một trong hai người. Thay ảnh, thay người hay xóa người dự phòng thì file ảnh cũ bị xóa khỏi Storage.
- **Xác nhận đồng ý (D24):** Form có một ô xác nhận bắt buộc, chưa đánh dấu sẵn: người được đăng ký (hoặc chính phụ huynh, nếu tự đăng ký) đồng ý cung cấp các thông tin trên để nhà trường xác minh khi đón trẻ. Ô này phải được đánh dấu ở mỗi lần thêm hoặc sửa; backend từ chối (400) nếu `consentConfirmed` khác `true`, không lưu gì kể cả ảnh. Mỗi lần lưu, backend ghi thời điểm xác nhận (giờ server) và phụ huynh đã xác nhận (lấy từ phiên đăng nhập).
- **Phân quyền & phạm vi:** Phụ huynh chỉ **thêm, xem, sửa** người đón của trẻ có liên kết với mình; trẻ khác → 404 (D39 mục 10). **Xóa** chỉ áp dụng cho người dự phòng; người đón chính chỉ thay được, không xóa được (D40 mục 1). Thêm người đón chính thứ hai, thêm người dự phòng khi chưa có người chính, hay người dự phòng trùng CCCD người chính → 409. Số CCCD, số điện thoại và ảnh khuôn mặt chỉ phụ huynh của trẻ và giáo viên chủ nhiệm lớp của trẻ xem được (D24).

---

## 10. Module: Theo dõi Sức khỏe (FR-HEALTH)

### FR-HEALTH-01 — Giáo viên ghi nhận sức khỏe nhanh
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên ghi nhanh một ghi chú về tình trạng sức khỏe của trẻ.
- **Luồng chính:** Giáo viên ghi lại một quan sát ngắn về tình trạng sức khỏe của trẻ.
- **Kết quả mong đợi:** Một bản ghi sức khỏe nhanh được lưu vào hồ sơ của trẻ.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 1):** đúng 3 trường — `mood` (4 giá trị), `temperature_celsius` (tùy chọn, °C), `notes` (bắt buộc, tối đa 1000 ký tự).
- **Phân quyền & phạm vi:** Giáo viên chỉ **tạo** bản ghi cho trẻ thuộc lớp mình; trẻ khác → 404 (D40 mục 2). `mood` ngoài 4 giá trị hoặc `notes` quá 1000 ký tự → 400. Người ghi nhận lấy từ phiên đăng nhập (D44). Không sửa/xóa sau khi tạo. Giáo viên không xem được lịch sử sức khỏe tổng hợp (thuộc FR-HEALTH-04). Tạo bản ghi sinh thông báo cho phụ huynh của đúng trẻ đó, không gửi Y tế (D39 mục 6).
- **Ghi cho nhiều trẻ (D39 mục 21):** giáo viên gửi nhiều bản ghi trong một lần, tối đa 50, mỗi dòng đủ 3 trường như trên. Một dòng sai → 400, một trẻ ngoài lớp mình → 404, cả lần gửi không lưu; hợp lệ thì lưu mọi dòng, mỗi bản ghi một thông báo.

### FR-HEALTH-02 — Theo dõi chiều cao
- **Tác nhân:** Y tế
- **Mô tả:** Y tế theo dõi chiều cao của trẻ theo thời gian.
- **Luồng chính:** Y tế ghi nhận số đo chiều cao của trẻ tại các thời điểm.
- **Kết quả mong đợi:** Mỗi trẻ có một lịch sử số đo chiều cao.
- **Ưu tiên:** Trung bình
- **Quy định (D40 mục 4):** không có lịch đo cố định, hệ thống không nhắc hạn. Thời điểm đo là giờ server lúc ghi; không nhập bù số đo của ngày trước.
- **Phân quyền & phạm vi:** Chỉ Y tế **tạo** số đo. Y tế xem số đo của trẻ toàn trường; phụ huynh xem số đo của con mình (FR-HEALTH-05). Y tế không bị giới hạn theo lớp (D43 mục 2). Mỗi lần đo phải có ít nhất chiều cao hoặc cân nặng. Người ghi nhận lấy từ phiên đăng nhập (D44). Miền giá trị hợp lệ đã chốt ở D51: chiều cao 0–200 cm, cân nặng 0–100 kg; validator chặn, database chặn thêm một lớp bằng CHECK. Mỗi giá trị tối đa 2 chữ số thập phân như cột `numeric(5,2)`; quá thì 400, không để database tự làm tròn. Y tế xem toàn bộ số đo của một trẻ, mới nhất trước, không phân trang; trẻ chưa có số đo → danh sách rỗng. Không sửa, không xóa số đo đã tạo.

### FR-HEALTH-03 — Theo dõi cân nặng
- **Tác nhân:** Y tế
- **Mô tả:** Y tế theo dõi cân nặng của trẻ theo thời gian.
- **Luồng chính:** Y tế ghi nhận số đo cân nặng của trẻ tại các thời điểm.
- **Kết quả mong đợi:** Mỗi trẻ có một lịch sử số đo cân nặng.
- **Ưu tiên:** Trung bình
- **Quy định (D40 mục 4):** không có lịch đo cố định, hệ thống không nhắc hạn.
- **Phân quyền & phạm vi:** Như FR-HEALTH-02.

### FR-HEALTH-04 — Xem lịch sử sức khỏe / sự cố
- **Tác nhân:** Y tế
- **Mô tả:** Y tế xem lại lịch sử sự cố và vấn đề sức khỏe liên quan tới một trẻ, trong phạm vi đặc tả quy định.
- **Luồng chính:** Y tế xem lịch sử sự cố đã ghi nhận (tạo theo FR-INCIDENT-01) và các bản ghi sức khỏe của trẻ. Sự cố có ảnh (FR-INCIDENT-02) thì Y tế mở sự cố đó để xem ảnh.
- **Kết quả mong đợi:** Y tế thấy được lịch sử sự cố/vấn đề sức khỏe của trẻ theo thứ tự thời gian, và ảnh của từng sự cố.
- **Quy tắc nghiệp vụ:** Chức năng liên quan sức khỏe không được mở rộng vượt quá đặc tả nếu chưa được duyệt.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 9):** lịch sử gộp `incidents`, `growth_measurements`, `quick_health_statuses`. Mỗi sự cố trong lịch sử kèm `photoCount`, không kèm URL ảnh. Y tế xem ảnh bằng cách mở sự cố qua `GET /api/incidents/{id}`: response kèm từng ảnh với URL ký hạn 60 phút (D53); URL hết hạn thì gọi lại route này.
- **Phân quyền & phạm vi:** Chỉ Y tế xem **lịch sử gộp toàn trường** này; Admin, Kế toán, Giáo viên → 403 (D40 mục 3). Phụ huynh có đường xem riêng, giới hạn ở con mình (FR-HEALTH-05, FR-INCIDENT-03). Khi chọn trẻ, Y tế nhận thông tin nhận diện trẻ (id, họ tên, ngày sinh) và lưu ý sức khỏe (FR-HEALTH-06), nhưng không nhận thông tin phân lớp hay điểm danh (D40 mục 3, D45). Y tế mở được sự cố của mọi trẻ trong trường, chỉ sự cố không tồn tại mới 404; Y tế chỉ xem ảnh, không đính ảnh (FR-INCIDENT-02). Admin, Kế toán, Phụ huynh gọi `GET /api/incidents/{id}` → 403.
- **API đã triển khai:** `GET /api/school-children/{childId}/health-history`, chỉ Y tế (Phụ huynh gọi route này cũng 403); trẻ toàn trường nên chỉ trẻ không tồn tại mới 404. 200 trả `{ child, items }`: `child` cùng dạng danh sách Y tế chọn trẻ (`id`, `fullName`, `dateOfBirth`, `healthNotes`). Mỗi phần tử `items` mở đầu bằng `type` (`Incident`, `QuickHealthStatus`, `GrowthMeasurement`), `id`, `occurredAtUtc` (thời điểm xảy ra sự cố, ghi sức khỏe nhanh hoặc đo), rồi đúng các trường của loại đó: `description`, `photoCount` (số ảnh đã đính); `mood`, `temperatureCelsius`, `notes`; `heightCm`, `weightKg`. Mới nhất trước, trùng thời điểm theo id tăng dần, không phân trang; trẻ chưa có bản ghi thì `items` rỗng. Không kèm lớp, điểm danh hay người ghi nhận. Lịch sử không có URL ảnh: Y tế mở sự cố qua `GET /api/incidents/{id}` (Giáo viên và Y tế; Y tế mở được sự cố của mọi trẻ, chỉ sự cố không tồn tại mới 404) để nhận `photos` với `id`, `url` ký hạn 60 phút (PR #60).

### FR-HEALTH-05 — Phụ huynh xem sức khỏe của con
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem lưu ý sức khỏe, các bản ghi sức khỏe nhanh và số đo chiều cao/cân nặng của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ.
- **Luồng chính:** Phụ huynh chọn con mình và xem lưu ý sức khỏe mà Y tế đã ghi, cùng các bản ghi sức khỏe nhanh và lịch sử số đo tăng trưởng theo thứ tự thời gian.
- **Kết quả mong đợi:** Phụ huynh nắm được tình trạng sức khỏe và chỉ số tăng trưởng của con, và kiểm tra được nhà trường đã ghi đúng dị ứng, bệnh nền của con hay chưa.
- **Ưu tiên:** Trung bình
- **Phân quyền & phạm vi:** Phụ huynh chỉ **xem**, không tạo, không sửa. Lưu ý sức khỏe sai hoặc thiếu thì phụ huynh báo Y tế để Y tế sửa (FR-HEALTH-06). Phạm vi tính từ `child_guardians` theo người đang đăng nhập, không phụ thuộc lớp; trẻ khác và trẻ không tồn tại cùng trả 404 kể cả khi đổi id trên URL (D39 mục 10). Chỉ trả các trường cần để hiển thị (D45).
- **API đã triển khai:** `GET /api/children/{childId}/health` trả `healthNotes`, `quickHealthStatuses`, `growthMeasurements`; mỗi danh sách mới nhất trước, trùng thời điểm theo id tăng dần, không phân trang. Lưu ý rỗng/whitespace → `null`; chưa có bản ghi thì danh sách tương ứng rỗng. Route số đo của Y tế giữ nguyên chỉ Y tế; sự cố thuộc FR-INCIDENT-03. Xem [hợp đồng response](../api/parent-health.md).

### FR-HEALTH-06 — Y tế ghi lưu ý sức khỏe của trẻ
- **Tác nhân:** Y tế
- **Mô tả:** Y tế ghi và cập nhật lưu ý sức khỏe của trẻ: dị ứng (thức ăn, thuốc), bệnh nền và những điều cần chú ý khi chăm sóc.
- **Điều kiện tiên quyết:** Trẻ đã có hồ sơ nhập học (FR-STU-01).
- **Luồng chính:** Y tế chọn trẻ, nhập hoặc sửa lưu ý theo thông tin phụ huynh cung cấp, rồi lưu.
- **Kết quả mong đợi:** Lưu ý hiện cho giáo viên phụ trách lớp của trẻ (FR-HEALTH-07) và phụ huynh của trẻ (FR-HEALTH-05).
- **Ưu tiên:** Cao
- **Quy định (D39 mục 14):** Một trường văn bản tự do `children.health_notes`, cho phép rỗng, tối đa 1000 ký tự. Không có danh mục thành phần gây dị ứng; hệ thống không tự đối chiếu lưu ý với thực đơn tuần. Trẻ không còn lưu ý thì Y tế xóa trắng nội dung. Backend bỏ khoảng trắng hai đầu rồi mới đo độ dài và lưu; còn rỗng thì lưu `null`.
- **Phân quyền & phạm vi:** Chỉ Y tế ghi và sửa; vai trò khác → 403. Y tế không bị giới hạn theo lớp (D43 mục 2). Trẻ không tồn tại → 404. Nội dung quá 1000 ký tự → 400. Endpoint chỉ nhận `health_notes`, không sửa được họ tên, ngày sinh hay lớp của trẻ.
- **API đã triển khai:** `PUT /api/children/{childId}/health-notes`, chỉ Y tế, body `{ "healthNotes": ... }`, ghi đè toàn bộ lưu ý. Trường `healthNotes` phải có mặt: thiếu hoặc gõ sai tên trường → 400, không bị hiểu thành xóa trắng; `null`, chuỗi rỗng hay chỉ khoảng trắng là xóa trắng. 200 trả trẻ đã sửa gồm `id`, `fullName`, `dateOfBirth`, `healthNotes`, cùng dạng danh sách Y tế chọn trẻ (`GET /api/school-children`). Không sinh thông báo, không lưu lịch sử các lần sửa.

### FR-HEALTH-07 — Giáo viên xem lưu ý sức khỏe của trẻ lớp mình
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên xem lưu ý sức khỏe của trẻ thuộc lớp mình phụ trách.
- **Điều kiện tiên quyết:** Giáo viên đã được gán làm chủ nhiệm một lớp.
- **Luồng chính:** Giáo viên mở danh sách trẻ của lớp; trẻ có lưu ý được đánh dấu, và giáo viên xem được nội dung lưu ý ngay tại đó.
- **Kết quả mong đợi:** Giáo viên biết trước trẻ nào dị ứng gì hoặc có bệnh nền, trước khi cho trẻ ăn hay cho trẻ hoạt động.
- **Ưu tiên:** Cao
- **Phân quyền & phạm vi:** Giáo viên chỉ **xem**, không sửa. Phạm vi tính từ `classes.homeroom_teacher_id` và `class_teachers`; trẻ lớp khác → 404 (D40 mục 2). Giáo viên chỉ nhận id, họ tên trẻ và lưu ý, không nhận lịch sử sức khỏe gộp (FR-HEALTH-04) (D45). Trẻ không có lưu ý thì lưu ý trả về là `null`.


### FR-HEALTH-08 — Y tế ghi thành phần gây dị ứng của trẻ
- **Tác nhân:** Y tế; Giáo viên, Phụ huynh (xem)
- **Mô tả:** Y tế chọn các thành phần gây dị ứng của trẻ trong danh mục chung, để hệ thống đối chiếu với thực đơn tuần.
- **Luồng chính:** Y tế mở trẻ, chọn các thành phần gây dị ứng theo thông tin phụ huynh cung cấp, lưu. Phụ huynh xem danh sách thành phần gây dị ứng của con để kiểm lại.
- **Kết quả mong đợi:** Trẻ có danh sách thành phần gây dị ứng đúng với thông tin phụ huynh, dùng được cho cảnh báo dị ứng (FR-HEALTH-09).
- **Ưu tiên:** Cao
- **Quy định (D39 mục 19):** danh mục có sẵn 10 thành phần phổ biến. Thành phần chưa có thì Y tế hoặc Kế toán thêm vào danh mục dưới mục "Khác" (tên không trống, tối đa 100 ký tự, không trùng tên đã có, không phân biệt hoa thường); mục đã thêm dùng chung cho mọi trẻ và mọi thực đơn, không sửa, không xóa. Y tế gửi toàn bộ danh sách mã, tối đa 30 mã; rỗng là bỏ hết. Lưu ý sức khỏe văn bản (FR-HEALTH-06) vẫn giữ cho dị ứng thuốc và bệnh nền.
- **Phân quyền & phạm vi:** Chỉ Y tế ghi, cho mọi trẻ; trẻ không tồn tại → 404. Mã ngoài danh mục, trùng mã, quá 30 mã hoặc thiếu trường → 400. Thêm mục "Khác" trùng tên → 409; vai trò khác Y tế và Kế toán thêm mục → 403. Giáo viên xem trẻ lớp mình, Phụ huynh xem con mình; ngoài phạm vi → 404. Kế toán, Admin → 403.

### FR-HEALTH-09 — Cảnh báo dị ứng theo thực đơn và giáo viên xác nhận
- **Tác nhân:** Giáo viên; Y tế (xem)
- **Mô tả:** Hệ thống cảnh báo trẻ có thành phần gây dị ứng trùng với món trong ngày; giáo viên xác nhận đã xem trước bữa ăn.
- **Luồng chính:** Giáo viên mở cảnh báo hôm nay của lớp, xem trẻ nào trùng thành phần gây dị ứng gì với món nào, xác nhận từng trẻ. Y tế xem cảnh báo cả tuần của toàn trường.
- **Kết quả mong đợi:** Không trẻ nào bị cảnh báo mà giáo viên chưa xác nhận trước bữa ăn; mỗi lần xác nhận là bằng chứng ai đã xem cảnh báo, lúc nào.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 19):** cảnh báo khi tập thành phần gây dị ứng của trẻ giao tập thành phần gây dị ứng của ngày thực đơn. Xác nhận chỉ cho hôm nay, mỗi lần một dòng chỉ ghi (người xác nhận, thời điểm, thành phần gây dị ứng trùng); thực đơn của ngày bị sửa sau lần xác nhận gần nhất, hoặc lần đó không gồm đủ các thành phần gây dị ứng đang trùng (Y tế thêm thành phần gây dị ứng cho trẻ sau khi xác nhận), thì cảnh báo về chưa xác nhận.
- **Phân quyền & phạm vi:** Giáo viên xem và xác nhận trẻ lớp mình; ngoài phạm vi → 404; xác nhận cho trẻ không có cảnh báo hôm nay → 409. Y tế xem toàn trường, không xác nhận, không nhận lớp của trẻ (D40 mục 3). Kế toán, Admin, Phụ huynh → 403 (phụ huynh xem cảnh báo của con qua FR-MENU-02).
---

## 11. Module: Ghi nhận Sự cố (FR-INCIDENT)

### FR-INCIDENT-01 — Ghi nhận sự cố / tai nạn
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên ghi nhận một sự cố hoặc tai nạn liên quan tới trẻ.
- **Luồng chính:** Giáo viên tạo một bản ghi sự cố mô tả điều đã xảy ra.
- **Kết quả mong đợi:** Một bản ghi sự cố được tạo và trở thành một phần lịch sử sự cố của trẻ (Y tế xem theo FR-HEALTH-04, phụ huynh của trẻ xem theo FR-INCIDENT-03).
- **Ưu tiên:** Cao
- **Quy định (D39 mục 15, 17):** Ghi sự cố là ghi nhận sau khi đã xử lý. Sơ cứu, gọi cấp cứu và gọi điện cho phụ huynh khi trẻ bị dị ứng cấp, ngộ độc hay tai nạn làm theo quy trình của nhà trường, bên ngoài hệ thống. Một sự việc ảnh hưởng nhiều trẻ (ví dụ ngộ độc thực phẩm) được ghi thành một sự cố cho mỗi trẻ. Giáo viên nhập 2 trường: thời điểm xảy ra (bắt buộc, ghi rõ múi giờ, không sau thời điểm hiện tại, không giới hạn phía quá khứ) và mô tả (bắt buộc, tối đa 1000 ký tự).
- **Phân quyền & phạm vi:** Giáo viên chỉ **tạo** sự cố cho trẻ thuộc lớp mình; trẻ khác → 404 (D40 mục 2). Thiếu mô tả hoặc thời điểm, mô tả quá 1000 ký tự, thời điểm không có múi giờ hoặc ở tương lai → 400. Người ghi nhận lấy từ phiên đăng nhập (D44). Không sửa mô tả, không xóa sau khi tạo. Tạo sự cố sinh thông báo cho phụ huynh của đúng trẻ đó và cho mọi tài khoản Y tế đang hoạt động (D39 mục 6, FR-NOTI-02).

### FR-INCIDENT-02 — Đính kèm ảnh sự cố
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên có thể đính kèm ảnh vào bản ghi sự cố.
- **Điều kiện tiên quyết:** Đã có một bản ghi sự cố (FR-INCIDENT-01).
- **Luồng chính:** Giáo viên tùy chọn đính kèm một hoặc nhiều ảnh vào bản ghi sự cố.
- **Kết quả mong đợi:** (Các) ảnh được gắn với bản ghi sự cố.
- **Ưu tiên:** Trung bình
- **Quy định:** Nơi lưu ảnh là Supabase Storage, **chỉ ảnh** (D22). Giới hạn: tối đa **5 ảnh/lần**, mỗi ảnh **≤ 5 MB**, chỉ `image/jpeg` và `image/png` (D39 mục 5).
- **Phân quyền & phạm vi:** Giáo viên chỉ đính ảnh vào sự cố của trẻ thuộc lớp mình (D40 mục 2). Kiểm tra số lượng/dung lượng/định dạng ở backend **trước** khi đẩy lên Storage; vi phạm → 400, không lưu file nào (D39 mục 5). Ảnh sự cố là dữ liệu nhạy cảm: bucket private, mỗi lượt xem phải gọi API để backend kiểm phạm vi rồi cấp URL ký hạn 60 phút (D53, NFR-SEC-19).

### FR-INCIDENT-03 — Phụ huynh xem sự cố của con
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem bản ghi sự cố và ảnh sự cố của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ; đã có bản ghi sự cố (FR-INCIDENT-01).
- **Luồng chính:** Phụ huynh mở thông báo sự cố hoặc danh sách sự cố của con và xem mô tả cùng ảnh đính kèm.
- **Kết quả mong đợi:** Phụ huynh biết điều gì đã xảy ra với con mình.
- **Ưu tiên:** Trung bình
- **Phân quyền & phạm vi:** Phụ huynh chỉ **xem**, không tạo, không sửa, không xóa. Phạm vi tính từ `child_guardians`; sự cố của trẻ khác → 404 (D39 mục 10). Ảnh sự cố đi qua đúng cơ chế của FR-INCIDENT-02: bucket private, mỗi lượt xem gọi API để backend kiểm phạm vi rồi cấp URL ký hạn 60 phút (D53, NFR-SEC-19).
- **API đã triển khai:** `GET /api/children/{childId}/incidents` trả danh sách `id`, `occurredAtUtc`, `description`, `photoCount`, mới nhất trước, trùng thời điểm theo id tăng dần, không phân trang, không kèm URL ảnh; con mình chưa có sự cố thì danh sách rỗng. `GET /api/children/{childId}/incidents/{incidentId}` trả `id`, `occurredAtUtc`, `description`, `photos` (`id`, `url` ký hạn 60 phút, xếp theo id); URL hết hạn thì gọi lại route này. Trẻ ngoài phạm vi → 404 "Không tìm thấy trẻ."; sự cố không tồn tại, của trẻ khác hay trẻ không liên kết → 404 "Không tìm thấy sự cố." (D39 mục 10). Thông báo sự cố không kèm id sự cố, nên phụ huynh mở sự cố từ danh sách.

---

## 12. Module: Chia sẻ Ảnh hoạt động (FR-MEDIA)

### FR-MEDIA-01 — Giáo viên chia sẻ ảnh hoạt động theo nhóm / lớp
- **Tác nhân:** Giáo viên
- **Mô tả:** Giáo viên chia sẻ ảnh hoạt động với một nhóm hoặc lớp.
- **Luồng chính:** Giáo viên tải lên/chia sẻ một hoặc nhiều ảnh hoạt động trong phạm vi một nhóm hoặc lớp cụ thể.
- **Kết quả mong đợi:** Ảnh đã chia sẻ hiển thị được cho phụ huynh của trẻ trong nhóm/lớp đó (xem FR-MEDIA-02).
- **Ưu tiên:** Trung bình
- **Quy định:** Nơi lưu ảnh là Supabase Storage, **chỉ ảnh, không video** — xem `DECISIONS.md` D22.
- **Phân quyền & phạm vi:** Giáo viên chỉ chia sẻ ảnh cho **lớp mình phụ trách**; lớp khác → 404, kể cả khi client gửi id lớp khác (D40 mục 2, D43 mục 1). Cùng giới hạn upload như FR-INCIDENT-02 (D39 mục 5). Người tải lên lấy từ phiên đăng nhập (D44). Chia sẻ ảnh sinh thông báo cho phụ huynh của các trẻ trong lớp đó (D39 mục 6).

### FR-MEDIA-02 — Phụ huynh xem ảnh hoạt động
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem ảnh hoạt động của lớp con mình.
- **Luồng chính:** Phụ huynh chọn một con của mình và xem ảnh hoạt động của lớp/nhóm con đang thuộc.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với trẻ đang xem.
- **Kết quả mong đợi:** Phụ huynh thấy ảnh được chia sẻ cho lớp của con mình, mới nhất trước, theo trang. Con chưa xếp lớp hoặc lớp chưa có ảnh → danh sách rỗng.
- **Ưu tiên:** Trung bình
- **Quy định:** **Chỉ ảnh, không video** — xem `DECISIONS.md` D22.
- **Phân quyền & phạm vi:** Phụ huynh chọn con, không chọn lớp: chỉ **xem** ảnh của lớp mà con mình (liên kết trong `child_guardians`) đang thuộc; trẻ không liên kết với mình → 404 (D39 mục 10). Người ngoài phạm vi không xem được ảnh chỉ bằng cách biết đường dẫn file: bucket private, backend kiểm phạm vi rồi cấp URL ký hạn 60 phút (D53, NFR-SEC-19).

---

## 13. Module: Học phí, Hóa đơn & Thanh toán (FR-TUITION)

### FR-TUITION-01 — Quản lý biểu phí học
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán quản lý học phí.
- **Kết quả mong đợi:** Thông tin biểu phí tồn tại và dùng được để sinh hóa đơn.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 4):** một mức phí chung toàn trường, không phân theo lớp/tuổi/dịch vụ. Trường chỉ có một biểu phí: đã có thì Kế toán sửa biểu phí đó, tạo thêm → 409.
- **Phân quyền & phạm vi:** Chỉ Kế toán tạo và sửa biểu phí; không xóa (D40 mục 1). Mô tả bắt buộc, tối đa 500 ký tự; số tiền phải dương.

### FR-TUITION-02 — Quản lý hóa đơn
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán quản lý hóa đơn.
- **Kết quả mong đợi:** Mỗi hóa đơn thuộc một trẻ, có mô tả ghi kỳ thu và một mã thanh toán do hệ thống sinh; phụ huynh xem được (FR-TUITION-05) và chuyển khoản theo mã (FR-TUITION-07); hóa đơn sang đã thanh toán qua một trong ba đường của D21 (FR-TUITION-06, FR-TUITION-08, FR-TUITION-09).
- **Ưu tiên:** Cao
- **Quy định (D39 mục 4):** số tiền và mô tả lấy mặc định từ biểu phí rồi chép vào hóa đơn; Kế toán ghi kỳ thu vào mô tả (ví dụ "Học phí tháng 10/2026"). Sửa biểu phí không làm đổi hóa đơn đã lập.
- **Phân quyền & phạm vi:** Chỉ Kế toán tạo, sửa, xem hóa đơn; không xóa (D40 mục 1). Hóa đơn mới luôn `unpaid` do server đặt; Kế toán không tự chọn trạng thái (BR-TUITION-09). Chỉ hóa đơn `unpaid` sửa được; hóa đơn `paid` bị khóa, mọi yêu cầu sửa → 409, kể cả khi hóa đơn được ghi nhận thanh toán đúng lúc đang sửa (D44 mục 4). Tạo hóa đơn và sửa hóa đơn `unpaid` sinh thông báo cho phụ huynh của đúng trẻ đó; sửa sang trẻ khác thì báo cả phụ huynh trẻ cũ rằng không cần thanh toán (D39 mục 6).

### FR-TUITION-03 — Báo cáo doanh thu
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán lập báo cáo doanh thu.
- **Kết quả mong đợi:** Một báo cáo doanh thu được tạo ra, đồng thời là nguồn cho thống kê doanh thu trên dashboard của Admin (FR-DASH-04).
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 12):** kỳ báo cáo là **tháng hiện tại**; doanh thu gồm tổng thu trong tháng + số hóa đơn chưa thanh toán (mọi hóa đơn còn `unpaid`, không lọc theo tháng).
- **Phân quyền & phạm vi:** Chỉ Kế toán sinh và xem báo cáo; vai trò khác → 403 (Admin xem số liệu doanh thu qua dashboard, FR-DASH-04).

### FR-TUITION-04 — Xuất báo cáo (Excel/PDF)
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán xuất báo cáo ra Excel/PDF.
- **Kết quả mong đợi:** Báo cáo được tạo ra ở định dạng Excel và/hoặc PDF.
- **Ưu tiên:** Thấp
- **Quy định (D39 mục 8):** **chỉ báo cáo doanh thu** hỗ trợ xuất Excel/PDF.
- **Phân quyền & phạm vi:** Như FR-TUITION-03.

### FR-TUITION-05 — Phụ huynh xem hóa đơn
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem hóa đơn học phí của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với trẻ của hóa đơn đang xem.
- **Ưu tiên:** Cao
- **Phân quyền & phạm vi:** Phụ huynh chỉ **xem** hóa đơn của trẻ có liên kết với mình; hóa đơn của trẻ khác → 404 kể cả khi đổi id trên URL (D39 mục 10). Phụ huynh không tự đánh dấu đã thanh toán; hóa đơn chuyển sang `paid` khi Kế toán ghi nhận khoản đã nộp hoặc khi giao dịch chuyển khoản khớp (D21).

### FR-TUITION-06 — Kế toán ghi nhận thanh toán
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán ghi nhận khoản học phí phụ huynh đã nộp bằng tiền mặt, hoặc bằng chuyển khoản không đi qua tài khoản được hệ thống theo dõi. Đây là đường 1 trong ba đường để hóa đơn chuyển sang `paid` (D21).
- **Điều kiện tiên quyết:** Hóa đơn đang `unpaid`; phụ huynh đã nộp đủ số tiền của hóa đơn.
- **Luồng chính:** Kế toán mở hóa đơn, chọn hình thức (tiền mặt hoặc chuyển khoản), nhập mã giao dịch nếu là chuyển khoản, xem lại hóa đơn và số tiền rồi xác nhận.
- **Kết quả mong đợi:** Một bản ghi thanh toán được tạo và hóa đơn chuyển sang `paid`; phụ huynh thấy hóa đơn đã thanh toán.
- **Ưu tiên:** Cao
- **Quy định (D21):** `payment_method` là `Cash` hoặc `BankTransfer`; mã giao dịch bắt buộc với chuyển khoản (≤ 100 ký tự), để rỗng với tiền mặt. Thu đủ số tiền hóa đơn, không thu một phần. Không hoàn tác: ghi nhận nhầm không sửa, không xóa được, nên giao diện phải có bước xác nhận lại. Ghi `security_events` loại `invoice_marked_paid` (D50).
- **Phân quyền & phạm vi:** Chỉ Kế toán; vai trò khác → 403. Hóa đơn không tồn tại → 404. Hóa đơn đã `paid` → 409 và không tạo thêm bản ghi thanh toán, kể cả khi hai yêu cầu ghi nhận đến cùng lúc (D44 mục 4). Hình thức ngoài 2 giá trị, hoặc chuyển khoản thiếu mã giao dịch → 400. Số tiền, thời điểm và người ghi nhận do server đặt; giá trị client gửi bị bỏ qua (BR-TUITION-11, D44). Số tiền là số tiền hóa đơn lấy ngay lúc chuyển `paid`, nên khoản đã thu luôn bằng số tiền hóa đơn kể cả khi hóa đơn vừa được sửa (D44 mục 4).

### FR-TUITION-07 — Phụ huynh xem thông tin chuyển khoản
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem thông tin để chuyển khoản học phí cho một hóa đơn chưa thanh toán của con mình.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với trẻ của hóa đơn; hóa đơn đang `unpaid`.
- **Luồng chính:** Phụ huynh mở hóa đơn chưa thanh toán, xem tên ngân hàng, số tài khoản, chủ tài khoản của trường, số tiền, nội dung chuyển khoản và mã QR; chuyển khoản bằng app ngân hàng của mình, ngoài hệ thống.
- **Kết quả mong đợi:** Phụ huynh có đủ thông tin để chuyển đúng số tiền với đúng nội dung, để hệ thống tự đối soát (FR-TUITION-08).
- **Ưu tiên:** Trung bình
- **Quy định (D21 mục 1):** nội dung chuyển khoản là mã thanh toán của hóa đơn (`HP` + 8 ký tự), do server sinh lúc tạo hóa đơn, duy nhất và không đổi. Tài khoản nhận lấy từ cấu hình của trường. Ảnh QR theo chuẩn VietQR, tải từ `img.vietqr.io` theo URL backend trả về (ngoại lệ D11, D17); ảnh không tải được thì vẫn hiện thông tin dạng chữ.
- **Phân quyền & phạm vi:** Chỉ Phụ huynh; vai trò khác → 403. Hóa đơn của trẻ khác, hoặc hóa đơn không thuộc trẻ trên URL → 404 (D39 mục 10). Hóa đơn đã `paid` → 409.

### FR-TUITION-08 — Tự động đối soát giao dịch ngân hàng
- **Tác nhân:** Ngân hàng (hệ thống ngoài; trong đồ án là Ngân hàng giả lập — D57)
- **Mô tả:** Hệ thống nhận thông báo giao dịch tiền vào tài khoản của trường qua webhook và tự gạch nợ hóa đơn khớp.
- **Luồng chính:** Ngân hàng gửi giao dịch kèm chữ ký; hệ thống kiểm chữ ký và tài khoản nhận, lưu giao dịch, tìm mã thanh toán trong nội dung, và nếu khớp đúng một hóa đơn `unpaid` cùng số tiền thì chuyển hóa đơn sang `paid` và tạo bản ghi thanh toán.
- **Kết quả mong đợi:** Giao dịch được lưu đúng một lần, ở trạng thái `Matched` (hóa đơn đã sang `paid`) hoặc `Unmatched` kèm lý do để Kế toán đối soát (FR-TUITION-09).
- **Ưu tiên:** Trung bình
- **Quy định (D21 mục 2):** chữ ký HMAC-SHA256 trên header `X-Signature`; chỉ nhận giao dịch vào tài khoản của trường; mỗi `transactionId` xử lý một lần, gửi lại trả 200 và không đổi gì. Lý do không khớp: `NoInvoiceCode`, `AmbiguousInvoiceCode`, `AmountMismatch`, `InvoiceAlreadyPaid`. Không gạch nợ một phần. Thanh toán tạo ra có hình thức `BankTransfer`, mã giao dịch là `transactionId`, thời điểm là lúc tiền vào tài khoản, không có người ghi nhận. Ghi `security_events` loại `invoice_marked_paid`, `detail` là `bank_auto` (D50).
- **Phân quyền & phạm vi:** Không dùng JWT. Thiếu hoặc sai chữ ký → 401; dữ liệu sai hoặc sai tài khoản nhận → 400; không lưu gì trong ba trường hợp này. Giới hạn 60 yêu cầu/phút theo IP (D54). Response chỉ báo đã nhận, không trả kết quả đối soát (D45).

### FR-TUITION-09 — Kế toán đối soát giao dịch ngân hàng
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán xem giao dịch ngân hàng và xử lý giao dịch chưa tự khớp.
- **Điều kiện tiên quyết:** Có giao dịch ngân hàng đã được lưu (FR-TUITION-08).
- **Luồng chính:** Kế toán lọc giao dịch theo trạng thái; với giao dịch `Unmatched`, Kế toán xem nội dung, số tiền và lý do, rồi (a) chọn hóa đơn `unpaid` cùng số tiền để gán, hoặc (b) đánh dấu đã xử lý ngoài hệ thống kèm ghi chú; xem lại và xác nhận.
- **Kết quả mong đợi:** (a) Hóa đơn sang `paid` với một bản ghi thanh toán nối với giao dịch, giao dịch sang `Matched`; (b) giao dịch sang `Dismissed`. Cả hai lưu người và thời điểm xử lý.
- **Ưu tiên:** Trung bình
- **Quy định (D21 mục 3):** chỉ giao dịch `Unmatched` mới xử lý được, mỗi giao dịch một lần, không hoàn tác. Gán: thu đủ, số tiền giao dịch phải bằng số tiền hóa đơn; thanh toán tạo ra có hình thức `BankTransfer`, mã giao dịch là `transactionId`, thời điểm là lúc tiền vào tài khoản, người ghi nhận là Kế toán; ghi `invoice_marked_paid` với `detail` là `bank_matched` (D50). Đánh dấu: ghi chú bắt buộc ≤ 500 ký tự; hệ thống không hoàn tiền.
- **Phân quyền & phạm vi:** Chỉ Kế toán; vai trò khác → 403. Giao dịch hoặc hóa đơn không tồn tại → 404. Giao dịch đã `Matched`/`Dismissed`, hóa đơn đã `paid`, hoặc lệch số tiền → 409; hai yêu cầu đồng thời cho cùng giao dịch hay cùng hóa đơn chỉ một yêu cầu thành công (D44 mục 4). Người và thời điểm xử lý do server đặt.


### FR-TUITION-10 — Lập hóa đơn hàng loạt
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán lập cùng một hóa đơn cho mọi trẻ của một lớp, một khối hoặc toàn trường trong một lần.
- **Luồng chính:** Kế toán chọn biểu phí, nhập mô tả kỳ thu (số tiền mặc định từ biểu phí, sửa được), chọn phạm vi, xem trước số trẻ sẽ lập và số trẻ bị bỏ qua, rồi xác nhận.
- **Kết quả mong đợi:** Mỗi trẻ trong phạm vi chưa có hóa đơn cùng mô tả có một hóa đơn `unpaid` với mã thanh toán riêng; phụ huynh của từng trẻ nhận thông báo.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 4, 21):** chỉ trẻ đang ở lớp chưa lưu trữ. Trẻ đã có hóa đơn cùng mô tả (so sau khi bỏ khoảng trắng hai đầu) bỏ qua và được báo lại. Lập trong một transaction. Mỗi hóa đơn theo đúng quy tắc của FR-TUITION-02; không ghi `security_events` (D50).
- **Phân quyền & phạm vi:** Chỉ Kế toán; vai trò khác → 403. Biểu phí, lớp hoặc khối không tồn tại → 404; số tiền, mô tả sai hình dạng → 400; phạm vi không có trẻ nào để lập → 409. Kết quả chỉ kèm id, họ tên trẻ bị bỏ qua và lý do (D45). Để chọn phạm vi một lớp, Kế toán xem được danh sách lớp đang hoạt động (`GET /api/classes`, như Admin); không xem trẻ thuộc lớp nào, không tạo hay sửa lớp.
---

## 14. Module: Quản lý Thực đơn tuần (FR-MENU)

### FR-MENU-01 — Quản lý thực đơn tuần
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán quản lý thực đơn tuần.
- **Kết quả mong đợi:** Nhà trường có một thực đơn tuần.
- **Ưu tiên:** Trung bình
- **Quy định:** Kế toán là vai trò duy nhất tạo và sửa thực đơn tuần, và xem được thực đơn của mọi tuần. Mỗi tuần một thực đơn, 1–5 ngày từ thứ Hai đến thứ Sáu; sửa là gửi lại đủ các ngày của tuần, ngày không gửi bị gỡ khỏi thực đơn (D39 mục 13). Không có thao tác xóa (D40 mục 1).

### FR-MENU-02 — Phụ huynh xem thực đơn tuần
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh xem thực đơn tuần của nhà trường.
- **Kết quả mong đợi:** Phụ huynh biết các bữa ăn trong tuần của trẻ.
- **Ưu tiên:** Trung bình
- **Quy định:** Chỉ đọc, không sửa. Thực đơn áp dụng chung cho toàn trường nên không lọc theo trẻ hay theo lớp; đây là dữ liệu duy nhất phụ huynh xem được mà không giới hạn theo phạm vi "con mình". Mỗi ngày kèm thành phần gây dị ứng của món; khi phụ huynh chọn một con, thực đơn đánh dấu ngày trùng thành phần gây dị ứng của con đó (D39 mục 19). Con không liên kết với mình → 404.


### FR-MENU-03 — Kế toán gắn thành phần gây dị ứng cho thực đơn tuần
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Khi lập hoặc sửa thực đơn tuần, Kế toán gắn cho từng ngày các thành phần gây dị ứng có trong món.
- **Luồng chính:** Trong form thực đơn tuần, mỗi ngày có ô chọn thành phần gây dị ứng từ danh mục; thành phần chưa có thì Kế toán nhập tên ở mục "Khác" để thêm vào danh mục và chọn luôn cho ngày đó; lưu cùng thực đơn.
- **Kết quả mong đợi:** Thực đơn đủ thông tin để hệ thống cảnh báo dị ứng (FR-HEALTH-09); phụ huynh và Y tế biết trước tuần nào có món trùng dị ứng của trẻ.
- **Ưu tiên:** Cao
- **Quy định (D39 mục 13, 19):** mã ngoài danh mục, trùng mã hoặc quá 30 mã trong một ngày → 400. Tạo hoặc sửa thực đơn có ngày trùng thành phần gây dị ứng của trẻ thì gửi thông báo cho phụ huynh của trẻ đó và mọi Y tế đang hoạt động; sửa mà tập trẻ, ngày, thành phần gây dị ứng bị trùng không đổi thì không gửi lại (D39 mục 6).
- **Phân quyền & phạm vi:** Như FR-MENU-01: chỉ Kế toán; vai trò khác → 403.
---

## 15. Module: Thông báo (FR-NOTI)

### FR-NOTI-01 — Phụ huynh nhận thông báo
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh nhận thông báo từ hệ thống.
- **Kết quả mong đợi:** Phụ huynh được thông tin về các sự kiện liên quan qua thông báo.
- **Ưu tiên:** Trung bình
- **Quy định:** Kênh gửi **chỉ in-app**, không đánh dấu đã đọc (D25). Đúng **7 sự kiện** kích hoạt thông báo cho phụ huynh: hóa đơn mới hoặc hóa đơn chưa thanh toán được sửa, sự cố/sức khỏe nhanh mới (số đo chiều cao, cân nặng không sinh thông báo), thông báo nghỉ học do Kế toán phát (FR-NOTI-03), ảnh hoạt động mới, phản ánh của mình đã được xử lý xong (FR-COMPLAINT-02), thực đơn tuần trùng thành phần gây dị ứng của con (FR-MENU-03) và con bị điểm danh vắng không phép (FR-ATT-01) (D39 mục 6). Ngoài Phụ huynh, chỉ Y tế nhận thông báo khi có sự cố hoặc thực đơn trùng dị ứng của trẻ (FR-NOTI-02) và Admin nhận thông báo khi có phản ánh mới hoặc không liên lạc được với người đón của trẻ vắng không phép (FR-NOTI-04); Giáo viên, Kế toán không nhận thông báo.
- **Phân quyền & phạm vi:** Phụ huynh chỉ **xem** thông báo có người nhận là chính mình. Thông báo do backend sinh khi xảy ra sự kiện; người nhận và nội dung không do client quyết định (D25, D44).

### FR-NOTI-02 — Y tế nhận thông báo sự cố
- **Tác nhân:** Y tế
- **Mô tả:** Y tế nhận thông báo khi giáo viên ghi một sự cố mới.
- **Điều kiện tiên quyết:** Giáo viên vừa tạo một bản ghi sự cố (FR-INCIDENT-01).
- **Luồng chính:** Hệ thống sinh một thông báo cho mỗi tài khoản Y tế đang hoạt động; Y tế mở danh sách thông báo của mình, rồi xem chi tiết sự cố trong lịch sử của trẻ (FR-HEALTH-04).
- **Kết quả mong đợi:** Y tế biết có sự cố ngay, không phải tự mở lịch sử để kiểm tra.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 6, D25):** Sự cố, và thực đơn tuần có ngày trùng thành phần gây dị ứng của trẻ (FR-MENU-03); bản ghi sức khỏe nhanh không sinh thông báo cho Y tế. Cùng kênh in-app, không đánh dấu đã đọc, nên thông báo không thay thế việc gọi điện báo Y tế khi khẩn cấp (D39 mục 15). Nội dung ghi họ tên trẻ, thời điểm xảy ra sự cố và mô tả, không ghi lớp (D40 mục 3); phụ huynh của trẻ nhận cùng nội dung này.
- **Phân quyền & phạm vi:** Y tế chỉ **xem** thông báo có người nhận là chính mình. Người nhận do backend xác định từ các tài khoản Y tế có `is_active = true` lúc tạo sự cố, không do client gửi (D44).

### FR-NOTI-03 — Kế toán phát thông báo nghỉ học
- **Tác nhân:** Kế toán / Văn phòng
- **Mô tả:** Kế toán phát thông báo nghỉ học tới toàn bộ phụ huynh.
- **Luồng chính:** Kế toán nhập nội dung (ví dụ ngày nghỉ và lý do), xem lại rồi gửi; hệ thống tạo một thông báo cho mỗi tài khoản Phụ huynh đang hoạt động.
- **Kết quả mong đợi:** Mọi phụ huynh đang hoạt động thấy thông báo nghỉ học trong danh sách thông báo của mình (FR-NOTI-01).
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 6, D25):** Nội dung bắt buộc, tối đa 500 ký tự. Backend ghép tiền tố cố định "Nhà trường thông báo nghỉ học: " với nội dung; frontend hiển thị dạng văn bản thuần. Thông báo đã gửi không sửa, không thu hồi được. Kế toán không nhận thông báo và không có danh sách thông báo đã gửi; gửi xong chỉ biết số phụ huynh đã nhận (0 khi chưa có tài khoản Phụ huynh nào đang hoạt động).
- **Phân quyền & phạm vi:** Chỉ Kế toán phát; vai trò khác → 403. Nội dung rỗng hoặc quá 500 ký tự → 400. Người nhận do backend xác định từ các tài khoản vai trò Phụ huynh có `is_active = true` lúc gửi, không do client gửi (D44).

### FR-NOTI-04 — Ban giám hiệu nhận thông báo phản ánh mới
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin nhận thông báo khi phụ huynh gửi một phản ánh mới.
- **Điều kiện tiên quyết:** Phụ huynh vừa gửi một phản ánh (FR-COMPLAINT-01).
- **Luồng chính:** Hệ thống sinh một thông báo cho mỗi tài khoản Admin đang hoạt động; Admin mở danh sách thông báo của mình, rồi xử lý phản ánh (FR-COMPLAINT-02).
- **Kết quả mong đợi:** Ban giám hiệu biết có phản ánh ngay, không phải tự mở danh sách phản ánh để kiểm tra.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 6, D25):** Phản ánh mới, và giáo viên ghi không liên lạc được với người đón của trẻ vắng không phép (FR-ATT-04, nội dung ghi họ tên trẻ và lớp); Admin không nhận thông báo của sự kiện nào khác. Nội dung ghi họ tên phụ huynh và họ tên trẻ, không chép nội dung phản ánh. Cùng kênh in-app, không đánh dấu đã đọc.
- **Phân quyền & phạm vi:** Admin chỉ **xem** thông báo có người nhận là chính mình, qua cùng API xem thông báo của Phụ huynh và Y tế. Người nhận do backend xác định từ các tài khoản Admin có `is_active = true` lúc phản ánh được gửi, không do client gửi (D44).

---

## 16. Module: Dashboard & Thống kê cho Admin (FR-DASH)

> **Phân quyền & phạm vi chung cho FR-DASH-01..04:** chỉ Admin xem; vai trò khác → 403. Dashboard
> chỉ chứa số liệu **tổng hợp** (tổng, tỷ lệ, tách theo khối), không chứa danh sách trẻ hay bản ghi
> chi tiết (D40 mục 3, D45).

### FR-DASH-01 — Dashboard tổng quan
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin xem một dashboard tổng quan.
- **Ưu tiên:** Trung bình

### FR-DASH-02 — Thống kê số lượng trẻ
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin xem thống kê về số lượng trẻ.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 12):** tổng toàn trường và số trẻ tách theo 3 khối Mầm, Chồi, Lá; trẻ tính vào khối của lớp hiện tại.

### FR-DASH-03 — Thống kê điểm danh
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin xem thống kê điểm danh.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 12):** tỷ lệ có mặt trong tháng hiện tại, toàn trường và tách theo 3 khối; bản ghi điểm danh tính vào khối của lớp hiện tại của trẻ. Không có bộ lọc khoảng ngày tùy chọn.

### FR-DASH-04 — Thống kê doanh thu
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin xem thống kê doanh thu, lấy nguồn từ FR-TUITION-03.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 12):** tháng hiện tại; tổng thu trong tháng + số hóa đơn chưa thanh toán, cùng số liệu với báo cáo FR-TUITION-03. Không có bộ lọc khoảng ngày tùy chọn.

---

## 17. Module: Phản ánh của phụ huynh (FR-COMPLAINT)

### FR-COMPLAINT-01 — Phụ huynh gửi và theo dõi phản ánh
- **Tác nhân:** Phụ huynh
- **Mô tả:** Phụ huynh gửi phản ánh về con mình tới Ban giám hiệu và theo dõi kết quả xử lý.
- **Điều kiện tiên quyết:** Phụ huynh có liên kết với hồ sơ của trẻ.
- **Luồng chính:** Phụ huynh chọn con, nhập nội dung phản ánh và gửi; sau đó xem lại các phản ánh của con cùng trạng thái và kết quả xử lý.
- **Kết quả mong đợi:** Phản ánh tới Ban giám hiệu mà không đi qua giáo viên; phụ huynh biết phản ánh đã được xử lý chưa và kết quả ra sao.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 18):** Nội dung bắt buộc, tối đa 2000 ký tự sau khi bỏ khoảng trắng hai đầu, chỉ là chữ. Phản ánh mới luôn ở trạng thái `New` do server đặt; người gửi lấy từ phiên đăng nhập (D44). Gửi xong không sửa, không xóa. Gửi phản ánh sinh thông báo cho mọi tài khoản Admin đang hoạt động (FR-NOTI-04).
- **Phân quyền & phạm vi:** Chỉ Phụ huynh; vai trò khác → 403. Phạm vi tính từ `child_guardians`; trẻ không liên kết hoặc không tồn tại → 404 (D39 mục 10). Nội dung rỗng hoặc quá 2000 ký tự → 400. Phụ huynh xem mọi phản ánh của con, kể cả do phụ huynh khác của trẻ gửi, mới nhất trước, không phân trang; mỗi phản ánh có nội dung, trạng thái, kết quả, thời điểm gửi và thời điểm xử lý xong, không kèm người xử lý (D45). Con chưa có phản ánh → danh sách rỗng.

### FR-COMPLAINT-02 — Ban giám hiệu xử lý phản ánh
- **Tác nhân:** Admin / Ban giám hiệu
- **Mô tả:** Admin xem các phản ánh của phụ huynh, cập nhật trạng thái xử lý và ghi kết quả.
- **Luồng chính:** Admin mở danh sách phản ánh, lọc theo trạng thái, chuyển một phản ánh sang đang xử lý, rồi sang đã xử lý kèm kết quả.
- **Kết quả mong đợi:** Mỗi phản ánh có người chịu trách nhiệm xử lý là Ban giám hiệu, và có kết quả ghi lại trên hệ thống.
- **Ưu tiên:** Trung bình
- **Quy định (D39 mục 18):** Trạng thái `New` → `InProgress` → `Resolved`, hoặc thẳng `New` → `Resolved`. Sang `Resolved` phải kèm kết quả, tối đa 2000 ký tự. Đã `Resolved` thì không đổi được. Người xử lý và thời điểm xử lý xong do server đặt. Xử lý xong sinh thông báo cho phụ huynh đã gửi phản ánh (D39 mục 6). Việc xử lý thật làm ngoài hệ thống theo quy trình của nhà trường.
- **Phân quyền & phạm vi:** Chỉ Admin; vai trò khác → 403, kể cả giáo viên bị phản ánh. Admin xem mọi phản ánh, mới nhất trước, có phân trang (`api-conventions.md` §2.1) và lọc theo trạng thái; mỗi phản ánh kèm họ tên trẻ, lớp hiện tại, họ tên phụ huynh gửi, không kèm điểm danh, sức khỏe, sự cố hay học phí của trẻ (D40 mục 3, D45). Trạng thái không hợp lệ, thiếu kết quả khi `Resolved` hoặc kết quả quá dài → 400; phản ánh không tồn tại → 404; phản ánh đã `Resolved` → 409. Không ghi `security_events` (D50).

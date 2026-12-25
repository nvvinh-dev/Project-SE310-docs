# Tiêu chí Nghiệm thu — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Tiêu chí nghiệm thu cho từng yêu cầu chức năng và phi chức năng, viết theo cấu trúc
Given/When/Then (Cho trước / Khi / Thì). Mỗi tiêu chí kiểm chứng được bằng một thao tác cụ
thể trên hệ thống.

Quy ước:

- "Quản lý" nghĩa là Tạo + Sửa + Xem, **không có Xóa** (D40). Ngoại lệ Xóa duy nhất là người
  đón dự phòng, có tiêu chí riêng ở AC-PICKUP-08.
- Mọi phản hồi lỗi theo khuôn `ApiResponse<T>` (D38) — điều này được ngầm hiểu cho mọi tiêu
  chí phủ định.
- Tiêu chí bảo mật viết ở dạng **phủ định** (sai vai trò, ngoài phạm vi, input sai, giá trị
  client không được quyết) vì đó là cách kiểm chứng được rằng kiểm soát thật sự tồn tại.

---

## 1. Xác thực

### AC-AUTH-01 — Đăng nhập
- **Cho trước:** Người dùng có thông tin đăng nhập hợp lệ đã đăng ký, gắn với một vai trò, tài khoản đang hoạt động.
- **Khi:** Người dùng gửi thông tin đăng nhập.
- **Thì:** Hệ thống xác thực người dùng và cấp quyền truy cập các chức năng cho phép với vai trò của họ.
- **Truy vết:** FR-AUTH-01 | BR-AUTH-01 | UC-AUTH-01

### AC-AUTH-02 — Giới hạn truy cập theo vai trò
- **Cho trước:** Người dùng đã xác thực, có một vai trò được gán.
- **Khi:** Người dùng thử một hành động không được phép với vai trò của mình.
- **Thì:** Hệ thống từ chối hành động đó với mã 403 và không thay đổi dữ liệu.
- **Truy vết:** FR-AUTH-02 | BR-AUTH-02 | UC-AUTH-01 (E2) | NFR-SEC-10

### AC-AUTH-03 — Sai thông tin đăng nhập không tiết lộ lý do
- **Cho trước:** (a) một email không tồn tại; (b) một email tồn tại nhưng mật khẩu sai.
- **Khi:** Gửi đăng nhập với từng trường hợp.
- **Thì:** Cả hai trường hợp đều trả 401 với **cùng** thông báo "Email hoặc mật khẩu không đúng."; không cấp phiên.
- **Truy vết:** FR-AUTH-01 | BR-AUTH-01 | UC-AUTH-01 (E1) | NFR-SEC-09

### AC-AUTH-04 — Giới hạn tần suất đăng nhập
- **Cho trước:** Một IP đã gửi 5 yêu cầu đăng nhập trong vòng 1 phút.
- **Khi:** IP đó gửi yêu cầu đăng nhập thứ 6 trong cùng phút, kể cả với mật khẩu đúng.
- **Thì:** Yêu cầu bị chặn tạm thời với mã 429, body theo khuôn `ApiResponse<T>` (D38, D54); không cấp phiên.
- **Truy vết:** FR-AUTH-01 | — | UC-AUTH-01 (A1) | NFR-SEC-09, NFR-SEC-23

### AC-AUTH-05 — Không có phiên hợp lệ thì bị từ chối
- **Cho trước:** Một chức năng cần phiên JWT.
- **Khi:** Gọi chức năng đó (a) không kèm token; (b) với token hết hạn; (c) với token ký bằng khóa khác.
- **Thì:** Cả ba trường hợp đều trả 401; không thực hiện thao tác, không trả dữ liệu.
- **Truy vết:** FR-AUTH-02 | BR-AUTH-01 | UC-AUTH-01 (X-401) | NFR-SEC-07

### AC-AUTH-06 — Sửa vai trò trong token không leo được quyền
- **Cho trước:** Token hợp lệ của một Phụ huynh.
- **Khi:** Sửa claim vai trò trong token thành Admin (không ký lại được bằng khóa thật) rồi gọi chức năng quản lý người dùng.
- **Thì:** Hệ thống trả 401; không cấp quyền Admin.
- **Truy vết:** FR-AUTH-02 | BR-AUTH-03 | UC-AUTH-01 (A2) | NFR-SEC-07

### AC-AUTH-07 — Vô hiệu hóa hoặc đổi vai trò có hiệu lực ngay
- **Cho trước:** Một Giáo viên đang có token còn hạn.
- **Khi:** Admin (a) vô hiệu hóa tài khoản đó, hoặc (b) đổi vai trò của tài khoản đó; sau đó Giáo viên gửi request tiếp theo bằng token cũ.
- **Thì:** Request trả 401 ở cả hai trường hợp.
- **Truy vết:** FR-USER-01, FR-USER-02 | BR-USER-03, BR-USER-04 | UC-USER-01 (E3), UC-USER-02 (A1) | NFR-SEC-08

### AC-AUTH-08 — Đăng xuất làm token cũ hết hiệu lực ngay
- **Cho trước:** Một Giáo viên đã đăng nhập, token còn hạn, và đã sao token đó ra Postman.
- **Khi:** Giáo viên gọi `POST /api/auth/logout`, sau đó dùng **token cũ** trong Postman để gọi một chức năng bất kỳ.
- **Thì:** Request trả 401. Đăng nhập lại cấp token mới và token mới dùng được bình thường.
- **Truy vết:** FR-AUTH-03 | BR-AUTH-06 | UC-AUTH-02 | NFR-SEC-08, NFR-SEC-25

### AC-AUTH-09 — Kích hoạt bằng lời mời
- **Cho trước:** Admin mời Phụ huynh bằng họ tên, email và vai trò.
- **Khi:** Thử đăng nhập trước rồi xác nhận OTP với mật khẩu hợp lệ.
- **Thì:** Trước xác minh không đăng nhập được, không hiện trong danh sách liên kết, gửi trực tiếp id để liên kết trả 400. Sau đó đăng nhập được, không tự gắn trẻ hay cấp JWT từ OTP.
- **Truy vết:** FR-AUTH-04 | BR-AUTH-08 | UC-AUTH-03 | NFR-SEC-09, NFR-SEC-23, NFR-SEC-25

### AC-AUTH-10 — Khôi phục không tiết lộ tài khoản
- **Cho trước:** Các email thuộc tài khoản hoạt động, đang chờ, bị khóa hoặc không tồn tại.
- **Khi:** Yêu cầu khôi phục rồi xác nhận bằng mã đúng của tài khoản đủ điều kiện.
- **Thì:** Cùng phản hồi 202, chỉ tài khoản tự quản đang hoạt động nhận mã. Mật khẩu cũ và mọi JWT cũ hết hiệu lực sau khi đặt lại.
- **Truy vết:** FR-AUTH-04 | BR-AUTH-08 | UC-AUTH-03 (E1) | NFR-SEC-09, NFR-SEC-23, NFR-SEC-25

### AC-AUTH-11 — OTP chỉ dùng một lần
- **Cho trước:** Có mã hết 10 phút, mã cũ sau gửi lại và mã mới.
- **Khi:** Thử mã cũ, sai mục đích, sai tài khoản, sai 5 lần hoặc gửi đồng thời hai lần với cùng mã hợp lệ.
- **Thì:** Mã không hợp lệ bị từ chối, không đổi thông tin. Mã hết lượt bị hủy. Chỉ một yêu cầu đồng thời thành công. Vượt hạn mức IP trả 429.
- **Truy vết:** FR-AUTH-04 | BR-AUTH-08 | UC-AUTH-03 (E3, A1) | NFR-SEC-09, NFR-SEC-23, NFR-SEC-25

### AC-AUTH-12 — Đổi mật khẩu và email
- **Cho trước:** Chủ tài khoản có phiên hợp lệ.
- **Khi:** Thử sai mật khẩu cũ, đổi email thiếu một mã, email trùng, rồi thử từng thao tác hợp lệ.
- **Thì:** Lỗi giữ nguyên dữ liệu. Chỉ đổi email khi đủ hai mã và email mới duy nhất. Mỗi lần đổi thành công thu hồi mọi phiên, ghi sự kiện, giữ liên kết trẻ.
- **Truy vết:** FR-AUTH-04 | BR-AUTH-08 | UC-AUTH-03 (E2) | NFR-SEC-09, NFR-SEC-23, NFR-SEC-25

### AC-AUTH-13 — Quyền Admin không vượt qua xác minh
- **Cho trước:** Một tài khoản tự quản đang chờ và một đã kích hoạt.
- **Khi:** Admin gửi kèm mật khẩu khi tạo, sửa trực tiếp email, gọi đặt lại mật khẩu, mở khóa hoặc đổi vai trò để thử lại.
- **Thì:** Từ chối thao tác trái quyền, mở khóa không kích hoạt. Đổi vai trò không trả quyền đặt mật khẩu cho Admin. Gửi lại chỉ tới email đã lưu.
- **Chuyển sang Phụ huynh lần đầu:** Mật khẩu nhân sự hết hiệu lực, không thể liên kết trẻ trước khi kích hoạt.
- **Truy vết:** FR-AUTH-04 | BR-AUTH-08 | UC-AUTH-03 | NFR-SEC-09, NFR-SEC-23, NFR-SEC-25


---

## 2. Quản lý Người dùng & Phân quyền

### AC-USER-01 — Quản lý tài khoản người dùng
- **Cho trước:** Một Admin / Ban giám hiệu đã xác thực.
- **Khi:** Admin tạo hoặc cập nhật một tài khoản người dùng với một vai trò hợp lệ.
- **Thì:** Hệ thống lưu tài khoản, gắn với vai trò đó.
- **Phụ huynh:** Tạo ở trạng thái chờ, gửi lời mời. Thư lỗi vẫn giữ một tài khoản chờ để gửi lại.
- **Truy vết:** FR-USER-01 | BR-USER-01 | UC-USER-01

### AC-USER-02 — Đổi vai trò của người dùng
- **Cho trước:** Một Admin đã xác thực và một người dùng đang có vai trò Kế toán.
- **Khi:** Admin đổi vai trò của người dùng đó sang Y tế.
- **Thì:** Người dùng có vai trò Y tế; sau khi đăng nhập lại, người đó dùng được chức năng của Y tế và bị 403 với chức năng của Kế toán. Không có màn hình/chức năng cấu hình quyền chi tiết (D39 mục 13).
- **Truy vết:** FR-USER-02 | BR-USER-02, BR-USER-04 | UC-USER-02

### AC-USER-03 — Vô hiệu hóa không xóa dữ liệu
- **Cho trước:** Một Giáo viên đã ghi nhận điểm danh và sự cố.
- **Khi:** Admin vô hiệu hóa tài khoản của Giáo viên đó.
- **Thì:** Tài khoản có `is_active = false`, không bị xóa; Giáo viên không đăng nhập được; các bản ghi điểm danh, sự cố người đó đã tạo vẫn còn nguyên, kèm thông tin người ghi nhận.
- **Truy vết:** FR-USER-01 | BR-USER-03 | UC-USER-01 (E3) | NFR-SEC-08, NFR-SEC-24

### AC-USER-04 — Vai trò khác không quản lý được người dùng
- **Cho trước:** Một người dùng đã xác thực với vai trò Kế toán (lặp lại với Giáo viên, Y tế, Phụ huynh).
- **Khi:** Gọi thẳng API tạo tài khoản, đổi vai trò, hoặc vô hiệu hóa tài khoản.
- **Thì:** Hệ thống trả 403, không tạo/sửa tài khoản nào.
- **Truy vết:** FR-USER-01, FR-USER-02 | BR-USER-02 | UC-USER-01 (E4), UC-USER-02 | NFR-SEC-10

### AC-USER-05 — Không lộ mật khẩu hay hash
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin tạo tài khoản, xem danh sách và xem chi tiết tài khoản.
- **Thì:** Không phản hồi nào chứa mật khẩu, `credential_reference` hay hash mật khẩu; trong DB mật khẩu được lưu dạng hash, không phải chuỗi đã nhập.
- **Truy vết:** FR-USER-01 | — | UC-USER-01 | NFR-SEC-09, NFR-SEC-18

### AC-USER-06 — Không có vai trò mặc định
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin tạo tài khoản (a) không chọn vai trò, hoặc (b) với một vai trò ngoài 5 giá trị.
- **Thì:** Hệ thống trả 400, không tạo tài khoản; không gán vai trò mặc định nào.
- **Truy vết:** FR-USER-01 | BR-USER-01 | UC-USER-01 (E1) | NFR-SEC-14

### AC-USER-07 — Email không trùng
- **Cho trước:** Đã có tài khoản với email `a@truong.vn`.
- **Khi:** Admin tạo tài khoản mới với email `A@Truong.vn`.
- **Thì:** Hệ thống từ chối, không tạo tài khoản thứ hai (email được chuẩn hóa chữ thường — D20).
- **Truy vết:** FR-USER-01 | BR-USER-01 | UC-USER-01 (E2)

### AC-USER-08 — Admin không tự khóa mình, luôn còn một Admin đang hoạt động
- **Cho trước:** Hai tài khoản Admin A và B đang hoạt động.
- **Khi:** (a) A vô hiệu hóa chính tài khoản A; (b) A đổi vai trò của chính A sang Kế toán; (c) A vô hiệu hóa B.
- **Thì:** (a) và (b) trả **409**, tài khoản A giữ nguyên. (c) thành công; sau đó hệ thống còn đúng một Admin đang hoạt động là A, và A vẫn không tự vô hiệu hóa được.
- **Truy vết:** FR-USER-01, FR-USER-02 | BR-USER-05 | UC-USER-01 (A1), UC-USER-02 (A2)

---

## 3. Quản lý Lớp

### AC-CLASS-01 — Xếp trẻ vào lớp theo nhóm tuổi
- **Cho trước:** Một Admin đã xác thực và một trẻ 50 tháng tuổi đã có hồ sơ nhập học.
- **Khi:** Admin xếp trẻ vào lớp Chồi 1 (khối Chồi, 48–60 tháng).
- **Thì:** Hệ thống ghi nhận việc xếp lớp của trẻ.
- **Truy vết:** FR-CLASS-01 | BR-CLASS-01 | UC-CLASS-01

### AC-CLASS-02 — Phân lớp đòi hỏi đã có hồ sơ nhập học
- **Cho trước:** Một trẻ chưa có hồ sơ nhập học.
- **Khi:** Admin thử xếp trẻ vào lớp.
- **Thì:** Hệ thống không hoàn tất việc xếp lớp.
- **Truy vết:** FR-CLASS-01 | BR-CLASS-02, BR-STUDENT-02 | UC-CLASS-01 (E2)

### AC-CLASS-03 — Xếp sai nhóm tuổi bị từ chối
- **Cho trước:** Một trẻ 50 tháng tuổi.
- **Khi:** Admin xếp trẻ vào lớp Lá 1 (khối Lá, 60–72 tháng), kể cả khi request gửi kèm một giá trị tuổi giả.
- **Thì:** Hệ thống từ chối (400); lớp của trẻ không đổi. Tuổi được tính từ ngày sinh đã lưu.
- **Truy vết:** FR-CLASS-01 | BR-CLASS-03 | UC-CLASS-01 (E1) | NFR-SEC-14, NFR-SEC-17

### AC-CLASS-04 — Dữ liệu trả về khi xếp lớp là tối thiểu
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin mở danh sách trẻ cần xếp lớp.
- **Thì:** Mỗi trẻ chỉ có họ tên, ngày sinh, lớp hiện tại; không có dữ liệu điểm danh, sức khỏe, hóa đơn.
- **Truy vết:** FR-CLASS-01 | BR-SCOPE-03 | UC-CLASS-01 | NFR-SEC-13, NFR-SEC-18

### AC-CLASS-05 — Admin phân công giáo viên phụ cho lớp
- **Cho trước:** Admin đã xác thực; lớp Chồi 1 có giáo viên chủ nhiệm T1; T2 và T3 là tài khoản Giáo viên đang hoạt động có hồ sơ giáo viên.
- **Khi:** Admin gửi danh sách giáo viên phụ của lớp Chồi 1 là (a) [T2, T3]; (b) [T2, T2]; (c) [T1]; (d) một tài khoản Kế toán; (e) danh sách rỗng; (f) Kế toán gọi thẳng API này.
- **Thì:** (a) **200**, lớp kèm hai giáo viên phụ T2, T3 (id tài khoản, họ tên); (b) **400**; (c) **409**, vì T1 là giáo viên chủ nhiệm của lớp; (d) **409**; với (b), (c), (d) danh sách cũ giữ nguyên; (e) **200**, lớp không còn giáo viên phụ; (f) **403**.
- **Truy vết:** FR-CLASS-02 | BR-CLASS-04 | UC-CLASS-02 (A1, E1, E3, E4) | NFR-SEC-12

### AC-CLASS-06 — Giáo viên phụ thao tác được với trẻ lớp mình phụ trách
- **Cho trước:** T2 là giáo viên phụ của lớp Chồi 1 và không phụ trách lớp Mầm 1; trẻ A thuộc lớp Chồi 1, chưa được điểm danh hôm nay; trẻ C thuộc lớp Mầm 1.
- **Khi:** (a) T2 điểm danh trẻ A; (b) T2 xem lưu ý sức khỏe của trẻ A; (c) T2 điểm danh trẻ C; (d) Admin gỡ T2 khỏi lớp Chồi 1, rồi T2 xem lưu ý sức khỏe của trẻ A.
- **Thì:** (a) **201**, người ghi nhận là T2; (b) **200**; (c) **404**; (d) **404** ngay ở request sau khi gỡ.
- **Truy vết:** FR-CLASS-02, FR-ATT-01, FR-HEALTH-07 | BR-CLASS-04, BR-SCOPE-02 | UC-CLASS-02, UC-ATT-01, UC-HEALTH-06 | NFR-SEC-12

### AC-CLASS-07 — Tên lớp không trùng
- **Cho trước:** Admin đã xác thực; đã có lớp Chồi 1 và một lớp đã lưu trữ tên Chồi 9.
- **Khi:** Admin tạo lớp mới trong khối Chồi tên (a) "Chồi 1"; (b) "Chồi 9"; (c) "chồi 1"; (d) "Chồi 2"; rồi (e) đổi tên lớp Chồi 1 thành "CHỒI 1".
- **Thì:** (a), (b), (c) **409**, không tạo lớp mới; (d) **201**, lớp Chồi 2 thuộc khối Chồi, chưa có trẻ và giáo viên; (e) **200**, tên lớp là "CHỒI 1".
- **Truy vết:** FR-CLASS-03 | BR-CLASS-05 | UC-CLASS-03 (E3)

### AC-CLASS-08 — Không lưu trữ lớp còn trẻ
- **Cho trước:** Admin đã xác thực; lớp Mầm 1 còn ít nhất một trẻ.
- **Khi:** Admin lưu trữ lớp Mầm 1.
- **Thì:** Hệ thống trả **409**; lớp vẫn đang hoạt động, giữ nguyên trẻ và giáo viên.
- **Truy vết:** FR-CLASS-03 | BR-CLASS-05 | UC-CLASS-03 (E4)

### AC-CLASS-09 — Lưu trữ lớp không còn trẻ nhưng có ảnh
- **Cho trước:** Admin đã xác thực; lớp Mầm 2 không còn trẻ, có giáo viên chủ nhiệm T1, giáo viên phụ T2 và ảnh hoạt động đã chia sẻ.
- **Khi:** Admin lưu trữ lớp Mầm 2, rồi (a) mở danh sách lớp; (b) xếp một trẻ vào lớp Mầm 2; (c) T1 mở danh sách lớp mình phụ trách.
- **Thì:** Lưu trữ trả **200**; (a) không còn lớp Mầm 2; (b) **409**; (c) không còn lớp Mầm 2. Bản ghi ảnh và file trên Storage của lớp vẫn còn.
- **Truy vết:** FR-CLASS-03 | BR-CLASS-05, BR-SCOPE-02 | UC-CLASS-03 (A2), UC-CLASS-01 (E5)

### AC-CLASS-10 — Hai Admin cùng xếp vào chỗ trống cuối cùng
- **Cho trước:** Lớp Chồi 1 có sĩ số tối đa 20 và đang có 19 trẻ; trẻ A và trẻ B đều 50 tháng tuổi, chưa thuộc lớp Chồi 1.
- **Khi:** Hai Admin gửi cùng lúc yêu cầu xếp trẻ A và trẻ B vào lớp Chồi 1.
- **Thì:** Chỉ một yêu cầu thành công (**200**); yêu cầu còn lại trả **409** và trẻ đó giữ lớp cũ. Lớp Chồi 1 có đúng 20 trẻ.
- **Truy vết:** FR-CLASS-01, FR-CLASS-04 | BR-CLASS-06 | UC-CLASS-01 (E6) | NFR-SEC-16

### AC-CLASS-11 — Không hạ sĩ số tối đa dưới số trẻ đang có
- **Cho trước:** Lớp Lá 1 có sĩ số tối đa 25 và đang có 18 trẻ.
- **Khi:** Admin sửa sĩ số tối đa của lớp Lá 1 thành (a) 15; (b) 18.
- **Thì:** (a) **409**, sĩ số tối đa vẫn là 25; (b) **200**, sĩ số tối đa là 18.
- **Truy vết:** FR-CLASS-04 | BR-CLASS-06 | UC-CLASS-03 (E5)

### AC-CLASS-12 — Lớp dưới sĩ số tối thiểu chỉ hiện cảnh báo
- **Cho trước:** Lớp Mầm 3 có sĩ số tối thiểu 10 và đang có 3 trẻ.
- **Khi:** Admin mở danh sách lớp, rồi xếp thêm một trẻ vào lớp Mầm 3 và gỡ một trẻ khác khỏi lớp.
- **Thì:** Thẻ lớp Mầm 3 hiện cảnh báo dưới sĩ số tối thiểu; cả hai thao tác xếp và gỡ đều thành công.
- **Truy vết:** FR-CLASS-04 | BR-CLASS-06 | UC-CLASS-03 (A3)

### AC-CLASS-13 — Xếp nhiều trẻ vào một lớp là tất cả hoặc không
- **Cho trước:** Admin đã xác thực; lớp Chồi 1 có sĩ số tối đa 20 và đang có 16 trẻ; năm trẻ A–E chưa xếp lớp, đều 50 tháng tuổi; trẻ F 40 tháng tuổi.
- **Khi:** Admin xếp cùng lúc (a) A–E vào lớp Chồi 1; (b) A–D vào lớp Chồi 1; (c) A và F vào lớp Chồi 1.
- **Thì:** (a) **409**, không trẻ nào được xếp; (b) **200**, bốn trẻ vào lớp, lớp có 20 trẻ; (c) **400**, A cũng không được xếp.
- **Truy vết:** FR-CLASS-01 | BR-CLASS-03, BR-CLASS-06 | UC-CLASS-01 (A1)

---

## 4. Quản lý Trẻ

### AC-STU-01 — Quản lý hồ sơ nhập học của trẻ
- **Cho trước:** Một người dùng Kế toán / Văn phòng đã xác thực.
- **Khi:** Kế toán tạo hoặc cập nhật hồ sơ nhập học của một trẻ.
- **Thì:** Hệ thống lưu hồ sơ nhập học, sẵn sàng cho các module khác dùng.
- **Truy vết:** FR-STU-01 | BR-STUDENT-01 | UC-STU-01

### AC-STU-02 — Kế toán không xem, không sửa lưu ý sức khỏe
- **Cho trước:** Trẻ A có lưu ý sức khỏe do Y tế ghi; một người dùng Kế toán đã xác thực.
- **Khi:** Kế toán (a) xem hồ sơ trẻ A; (b) gửi yêu cầu sửa hồ sơ trẻ A kèm một giá trị `health_notes` khác.
- **Thì:** (a) Phản hồi không chứa `health_notes`. (b) Họ tên, ngày sinh, ngày nhập học được cập nhật nếu hợp lệ; `health_notes` bị bỏ qua và giữ nguyên nội dung Y tế đã ghi.
- **Truy vết:** FR-STU-01 | BR-STUDENT-01, BR-SCOPE-03 | UC-STU-01, UC-HEALTH-05 (A1) | NFR-SEC-13

### AC-STU-03 — Kế toán liên kết phụ huynh với trẻ
- **Cho trước:** Trẻ A có hồ sơ; tài khoản Phụ huynh P đang hoạt động, chưa liên kết với trẻ nào; trẻ A đã có một bản điểm danh.
- **Khi:** Kế toán mở danh sách tài khoản Phụ huynh để chọn, rồi liên kết P với trẻ A.
- **Thì:** Danh sách chỉ có id, họ tên và email của các tài khoản Phụ huynh đã kích hoạt và đang hoạt động. Liên kết được lưu; ngay request kế tiếp, P xem được lịch sử điểm danh của trẻ A. `security_events` có một dòng `guardian_link_changed` với người thực hiện là Kế toán, tài khoản bị tác động là P, `target_reference` là id trẻ A, `detail` là `linked`.
- **Truy vết:** FR-STU-02 | BR-STUDENT-03, BR-SCOPE-01 | UC-STU-02 | NFR-SEC-18

### AC-STU-04 — Không liên kết sai loại tài khoản hay liên kết trùng
- **Cho trước:** Trẻ A đã liên kết với phụ huynh P; có tài khoản Giáo viên T và tài khoản Phụ huynh Q đã bị vô hiệu hóa.
- **Khi:** Kế toán liên kết trẻ A với (a) T; (b) Q; (c) P lần nữa.
- **Thì:** (a) và (b) trả 400; (c) trả **409**. Liên kết của trẻ A không đổi.
- **Truy vết:** FR-STU-02 | BR-STUDENT-03 | UC-STU-02 (E2, E3) | NFR-SEC-14

### AC-STU-05 — Gỡ liên kết có hiệu lực ngay
- **Cho trước:** Phụ huynh P liên kết với trẻ A và đang đăng nhập.
- **Khi:** Kế toán gỡ liên kết giữa P và trẻ A, rồi P xem lịch sử điểm danh của trẻ A bằng token đang có.
- **Thì:** Yêu cầu của P trả **404**. Bản ghi điểm danh, sức khỏe, hóa đơn của trẻ A vẫn còn nguyên. `security_events` có một dòng `guardian_link_changed` với `detail` là `unlinked`.
- **Truy vết:** FR-STU-02 | BR-STUDENT-03, BR-SCOPE-01 | UC-STU-02 (E1) | NFR-SEC-11

### AC-STU-06 — Chỉ Kế toán tạo và gỡ được liên kết
- **Cho trước:** Người dùng đã xác thực với vai trò Admin (lặp lại với Giáo viên, Y tế, Phụ huynh).
- **Khi:** Gọi thẳng API tạo liên kết giữa một tài khoản Phụ huynh và trẻ A, rồi API gỡ một liên kết có sẵn.
- **Thì:** Cả hai trả **403**; liên kết không đổi.
- **Truy vết:** FR-STU-02 | BR-STUDENT-03 | UC-STU-02 (A1) | NFR-SEC-10

---

## 5. Quản lý Giáo viên

### AC-TEACHER-01 — Quản lý hồ sơ giáo viên
- **Cho trước:** Một người dùng Kế toán / Văn phòng đã xác thực; tài khoản Giáo viên G đang hoạt động, chưa có hồ sơ.
- **Khi:** Kế toán mở danh sách tài khoản Giáo viên để chọn, rồi lập hồ sơ cho G.
- **Thì:** Danh sách chỉ có id, họ tên và email của các tài khoản Giáo viên đang hoạt động chưa có hồ sơ. Hồ sơ của G được lưu và G không còn trong danh sách đó; Admin gán được G làm giáo viên chủ nhiệm.
- **Truy vết:** FR-TEACHER-01 | BR-TEACHER-01, BR-TEACHER-02 | UC-TEACHER-01

---

## 6. Điểm danh

### AC-ATT-01 — Ghi nhận điểm danh vào lớp
- **Cho trước:** Giáo viên đã xác thực, và trẻ có hồ sơ nhập học đồng thời đã được xếp vào lớp của giáo viên đó.
- **Khi:** Giáo viên ghi nhận điểm danh vào lớp cho trẻ.
- **Thì:** Hệ thống ghi nhận điểm danh của trẻ, với trạng thái là một trong `Present` / `AbsentExcused` / `AbsentUnexcused` (D23), và người ghi nhận là giáo viên đang đăng nhập.
- **Truy vết:** FR-ATT-01 | BR-ATTENDANCE-01, BR-AUTH-04 | UC-ATT-01

### AC-ATT-02 — Điểm danh đòi hỏi đã nhập học và đã được phân lớp
- **Cho trước:** Một trẻ chưa có hồ sơ nhập học, hoặc chưa được xếp vào lớp nào.
- **Khi:** Giáo viên thử ghi nhận điểm danh vào lớp cho trẻ.
- **Thì:** Hệ thống không ghi nhận điểm danh.
- **Truy vết:** FR-ATT-01 | BR-ATTENDANCE-02 | UC-ATT-01 (E2)

### AC-ATT-03 — Phụ huynh xem lịch sử điểm danh của con mình
- **Cho trước:** Một phụ huynh có liên kết với hồ sơ của trẻ.
- **Khi:** Phụ huynh yêu cầu xem lịch sử điểm danh của trẻ đó.
- **Thì:** Hệ thống hiển thị lịch sử điểm danh của trẻ đó.
- **Truy vết:** FR-ATT-02 | BR-ATTENDANCE-03 | UC-ATT-02

### AC-ATT-04 — Phụ huynh không xem được lịch sử điểm danh của trẻ khác
- **Cho trước:** Phụ huynh P chỉ liên kết với trẻ A; trẻ B tồn tại và không liên kết với P.
- **Khi:** P gọi thẳng API xem lịch sử điểm danh với id của trẻ B.
- **Thì:** Hệ thống trả **404**, không trả dữ liệu nào của trẻ B.
- **Truy vết:** FR-ATT-02 | BR-ATTENDANCE-03, BR-SCOPE-01, BR-SCOPE-04 | UC-ATT-02 (A1) | NFR-SEC-11

### AC-ATT-05 — Giáo viên không điểm danh được trẻ lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ C thuộc lớp Chồi 1.
- **Khi:** T gọi thẳng API ghi điểm danh cho trẻ C.
- **Thì:** Hệ thống trả **404**; không tạo bản ghi điểm danh.
- **Truy vết:** FR-ATT-01 | BR-SCOPE-02 | UC-ATT-01 (E2) | NFR-SEC-12

### AC-ATT-06 — Điểm danh lặp không ghi đè
- **Cho trước:** Trẻ đã có bản điểm danh hôm nay với trạng thái `Present`.
- **Khi:** Giáo viên gửi điểm danh lần nữa cho trẻ đó hôm nay với trạng thái `AbsentUnexcused`.
- **Thì:** Hệ thống từ chối; chỉ có một bản điểm danh, trạng thái vẫn `Present`.
- **Truy vết:** FR-ATT-01 | BR-ATTENDANCE-04 | UC-ATT-01 (A1) | NFR-SEC-16, NFR-SEC-23

### AC-ATT-07 — Trạng thái điểm danh ngoài danh sách bị từ chối
- **Cho trước:** Giáo viên đã xác thực, trẻ thuộc lớp mình.
- **Khi:** Gửi điểm danh với trạng thái `Late`.
- **Thì:** Hệ thống trả 400, chỉ nêu tên trường sai; không tạo bản ghi.
- **Truy vết:** FR-ATT-01 | BR-ATTENDANCE-05 | UC-ATT-01 (E1) | NFR-SEC-14

### AC-ATT-08 — Giáo viên xem lịch sử điểm danh lớp mình
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ A thuộc lớp Mầm 1 và đã có bản ghi điểm danh.
- **Khi:** T yêu cầu xem lịch sử điểm danh của trẻ A.
- **Thì:** Hệ thống trả về các bản ghi điểm danh của trẻ A.
- **Truy vết:** FR-ATT-03 | BR-ATTENDANCE-03, BR-SCOPE-02 | UC-ATT-03 | NFR-SEC-12

### AC-ATT-09 — Giáo viên không xem được lịch sử điểm danh lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ C thuộc lớp Chồi 1.
- **Khi:** T gọi thẳng API xem lịch sử điểm danh với id của trẻ C, hoặc gửi kèm id của lớp Chồi 1.
- **Thì:** Hệ thống trả **404**; phạm vi tính từ `classes.homeroom_teacher_id` và `class_teachers`, không từ giá trị client gửi.
- **Truy vết:** FR-ATT-03 | BR-SCOPE-02, BR-SCOPE-04 | UC-ATT-03 (A1) | NFR-SEC-12

### AC-ATT-10 — Ngày và giờ điểm danh do server đặt
- **Cho trước:** Giáo viên T đã xác thực; trẻ A thuộc lớp của T, chưa có bản điểm danh hôm nay.
- **Khi:** T ghi điểm danh cho trẻ A, request gửi kèm ngày điểm danh là hôm qua và giờ ghi nhận là 07:00.
- **Thì:** Bản ghi được lưu với ngày điểm danh là hôm nay theo giờ Việt Nam và giờ ghi nhận là giờ server; ngày và giờ client gửi bị bỏ qua.
- **Truy vết:** FR-ATT-01 | BR-ATTENDANCE-06 | UC-ATT-01 (A3) | NFR-SEC-15

### AC-ATT-11 — Điểm danh cả lớp một lần
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1 có trẻ A, B, C; trẻ A đã được điểm danh hôm nay; trẻ D thuộc lớp Chồi 1.
- **Khi:** T gửi một lần điểm danh (a) A, B, C với B vắng có phép; (b) B, D.
- **Thì:** (a) **200**; B và C có bản điểm danh với người ghi nhận là T, A được báo là đã điểm danh và giữ nguyên; (b) **404**, không bản ghi nào được tạo.
- **Truy vết:** FR-ATT-01 | BR-ATTENDANCE-04, BR-ATTENDANCE-06 | UC-ATT-01 (A4)

### AC-ATT-12 — Vắng không phép được báo phụ huynh và vào danh sách cần liên hệ
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ A thuộc lớp Mầm 1, có người đón chính và người dự phòng; phụ huynh P liên kết với A.
- **Khi:** T điểm danh A là vắng không phép, rồi mở danh sách trẻ vắng không phép hôm nay.
- **Thì:** P nhận thông báo; danh sách có A kèm họ tên, mối liên hệ, số điện thoại của hai người đón, chưa có lần liên hệ nào, không kèm số CCCD hay ảnh khuôn mặt.
- **Truy vết:** FR-ATT-04 | BR-ATTENDANCE-07 | UC-ATT-04 | NFR-SEC-13

### AC-ATT-13 — Không liên lạc được thì báo Ban giám hiệu
- **Cho trước:** Trẻ A của lớp Mầm 1 vắng không phép hôm nay; có hai tài khoản Admin đang hoạt động.
- **Khi:** Giáo viên T của lớp ghi (a) "không liên lạc được"; (b) sau đó ghi "liên lạc được" kèm ghi chú "Bé ốm, mẹ quên báo".
- **Thì:** (a) **201**, cả hai Admin nhận thông báo ghi họ tên A và lớp; A có trong danh sách cần xử lý của Admin; (b) **201**, A rời khỏi danh sách cần xử lý, hai lần liên hệ vẫn còn; trạng thái điểm danh của A vẫn là vắng không phép.
- **Truy vết:** FR-ATT-04 | BR-ATTENDANCE-07, BR-ATTENDANCE-08 | UC-ATT-04 (A1, A2)

### AC-ATT-14 — Chưa liên hệ trước 10:00 thì lên danh sách của Admin
- **Cho trước:** Trẻ B vắng không phép hôm nay, chưa có lần liên hệ nào.
- **Khi:** Admin mở danh sách cần xử lý lúc (a) 9:30; (b) 10:05 giờ Việt Nam.
- **Thì:** (a) Không có B; (b) có B, mỗi dòng chỉ có họ tên trẻ, lớp và các lần liên hệ, không có id trẻ, người đón hay dữ liệu khác.
- **Truy vết:** FR-ATT-04 | BR-ATTENDANCE-08, BR-SCOPE-03 | UC-ATT-04 (A3) | NFR-SEC-13

### AC-ATT-15 — Ghi liên hệ sai điều kiện bị từ chối
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ A lớp Mầm 1 có mặt hôm nay; trẻ C lớp Chồi 1 vắng không phép hôm nay.
- **Khi:** T ghi kết quả liên hệ cho (a) bản điểm danh của A; (b) bản điểm danh của C; (c) bản của C nhưng kết quả "liên lạc được" không có ghi chú, do giáo viên lớp Chồi 1 gửi.
- **Thì:** (a) **409**; (b) **404**; (c) **400**; không lần liên hệ nào được ghi.
- **Truy vết:** FR-ATT-04 | BR-ATTENDANCE-07, BR-SCOPE-02 | UC-ATT-04 (E1, E2) | NFR-SEC-12

---

## 7. Đón trả trẻ

### AC-PICKUP-01 — Ghi nhận đón về khi người đến đón khớp người đã đăng ký
- **Cho trước:** Giáo viên T đã xác thực; trẻ A thuộc lớp của T, đã điểm danh `Present` hôm nay; người đón chính của trẻ A là X.
- **Khi:** X đến đón, T chọn X và ghi nhận đón về, request gửi kèm họ tên người đón là "Nguyễn Văn Z".
- **Thì:** Hệ thống tạo một bản ghi đón về gắn với bản điểm danh hôm nay của trẻ A, `pickup_method = Primary`, họ tên người đón là họ tên của X; giá trị "Nguyễn Văn Z" bị bỏ qua. Người ghi nhận là T.
- **Truy vết:** FR-PICKUP-01 | BR-PICKUP-01, BR-PICKUP-02 | UC-PICKUP-01 (A4) | NFR-SEC-15

### AC-PICKUP-02 — Giáo viên xem đủ thông tin để xác minh người đón
- **Cho trước:** Trẻ A thuộc lớp của giáo viên T, có người đón chính X và người dự phòng Y.
- **Khi:** T mở thông tin người đón của trẻ A.
- **Thì:** Hệ thống trả X trước, Y sau; mỗi người có họ tên, mối liên hệ, số điện thoại, số CCCD và một đường dẫn ảnh khuôn mặt có chữ ký hạn 60 phút. Không có người đón của trẻ nào khác.
- **Truy vết:** FR-PICKUP-02 | BR-PICKUP-02, BR-PICKUP-09 | UC-PICKUP-01 | NFR-SEC-19

### AC-PICKUP-03 — Phụ huynh đăng ký người đón chính và người dự phòng
- **Cho trước:** Phụ huynh P đã xác thực, liên kết với trẻ A; trẻ A chưa có người đón nào.
- **Khi:** P đăng ký người đón chính với đủ họ tên, mối liên hệ, số điện thoại 10 chữ số, số CCCD 12 chữ số, một ảnh JPEG 2 MB và đánh dấu ô xác nhận đồng ý; sau đó đăng ký người dự phòng tương tự.
- **Thì:** Hệ thống lưu cả hai người; ảnh nằm trong bucket private; mỗi người ghi P là người xác nhận đồng ý. Khi P mở lại, người đón chính hiện trước.
- **Truy vết:** FR-PICKUP-03 | BR-PICKUP-03, BR-PICKUP-08, BR-PICKUP-10 | UC-PICKUP-02

### AC-PICKUP-04 — Người đến đón không khớp: xác nhận qua điện thoại
- **Cho trước:** Trẻ A đã điểm danh `Present` hôm nay, có người đón chính X và người dự phòng Y. Người đến đón là Z, không khớp X hay Y.
- **Khi:** (a) T ghi nhận `PhoneConfirmed`, người xác nhận là Y, họ tên người đến đón là Z. (b) T ghi nhận `PhoneConfirmed` nhưng để trống họ tên người đến đón, hoặc nhập họ tên dài 101 ký tự.
- **Thì:** (a) Hệ thống tạo bản ghi đón về với `pickup_method = PhoneConfirmed`, họ tên người đón là Z, họ tên người xác nhận là họ tên của Y. (b) Hệ thống trả 400, không tạo bản ghi.
- **Truy vết:** FR-PICKUP-01, FR-PICKUP-02 | BR-PICKUP-05 | UC-PICKUP-01 (E1, E6) | NFR-SEC-17

### AC-PICKUP-05 — Không dùng được người đón của trẻ khác
- **Cho trước:** Trẻ A và trẻ B cùng lớp giáo viên T; người X chỉ được đăng ký cho trẻ B.
- **Khi:** T gọi thẳng API ghi đón về cho trẻ A với (a) người đón là X; (b) cách đón `PhoneConfirmed` và người xác nhận là X.
- **Thì:** Cả hai bị từ chối, không tạo bản ghi đón về cho trẻ A.
- **Truy vết:** FR-PICKUP-01, FR-PICKUP-02 | BR-PICKUP-04 | UC-PICKUP-01 (A1) | NFR-SEC-17

### AC-PICKUP-06 — Giáo viên không thao tác đón trả với trẻ lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ C thuộc lớp Chồi 1.
- **Khi:** T gọi thẳng API (a) xem thông tin người đón của trẻ C, (b) ghi đón về cho trẻ C.
- **Thì:** Cả hai trả **404**; không lộ họ tên, số điện thoại, số CCCD hay ảnh của người đón, không tạo bản ghi.
- **Truy vết:** FR-PICKUP-01, FR-PICKUP-02 | BR-SCOPE-02 | UC-PICKUP-01 (E3) | NFR-SEC-12

### AC-PICKUP-07 — Phụ huynh không quản lý được người đón của trẻ khác
- **Cho trước:** Phụ huynh P chỉ liên kết với trẻ A.
- **Khi:** P gọi thẳng API xem, thêm, sửa người đón với id của trẻ B.
- **Thì:** Mọi yêu cầu trả **404**; người đón của trẻ B không đổi.
- **Truy vết:** FR-PICKUP-03 | BR-PICKUP-03, BR-SCOPE-01 | UC-PICKUP-02 (A1) | NFR-SEC-11

### AC-PICKUP-08 — Người đón chính không xóa được, người dự phòng xóa được
- **Cho trước:** Trẻ của phụ huynh P có người đón chính X và người dự phòng Y.
- **Khi:** P xóa X, rồi xóa Y.
- **Thì:** Xóa X bị từ chối, X giữ nguyên. Xóa Y thành công và file ảnh của Y không còn trong Storage.
- **Truy vết:** FR-PICKUP-03 | BR-PICKUP-07, BR-PICKUP-09 | UC-PICKUP-02 (E2, E3)

### AC-PICKUP-09 — Không ghi đón về hai lần
- **Cho trước:** Bản điểm danh hôm nay của trẻ đã có bản ghi đón về.
- **Khi:** Giáo viên gửi ghi nhận đón về lần nữa cho cùng bản điểm danh.
- **Thì:** Hệ thống từ chối; chỉ có một bản ghi đón về.
- **Truy vết:** FR-PICKUP-01 | BR-PICKUP-06 | UC-PICKUP-01 (A2) | NFR-SEC-16

### AC-PICKUP-10 — Thông tin người đón sai hoặc thiếu bị từ chối toàn bộ
- **Cho trước:** Phụ huynh P liên kết với trẻ A.
- **Khi:** P đăng ký người đón với lần lượt: (a) số điện thoại 9 chữ số; (b) số CCCD 11 chữ số; (c) thiếu mối liên hệ; (d) không có ảnh; (e) ảnh là file PDF; (f) ảnh 6 MB.
- **Thì:** Mọi trường hợp trả 400; không tạo người đón và **không file nào** được lưu lên Storage.
- **Truy vết:** FR-PICKUP-03 | BR-PICKUP-08 | UC-PICKUP-02 (E6) | NFR-SEC-14

### AC-PICKUP-11 — Chỉ một người đón chính và một người dự phòng
- **Cho trước:** Phụ huynh P liên kết với trẻ A.
- **Khi:** (a) Trẻ A chưa có người đón chính, P thêm người dự phòng. (b) Trẻ A đã có người đón chính X, P thêm một người đón chính khác. (c) P thêm người dự phòng có số CCCD trùng với X.
- **Thì:** Cả ba trả **409**; người đón của trẻ A không đổi.
- **Truy vết:** FR-PICKUP-03 | BR-PICKUP-03, BR-PICKUP-08 | UC-PICKUP-02 (E4, E5) | NFR-SEC-16

### AC-PICKUP-12 — Thay người đón không làm đổi lịch sử đón
- **Cho trước:** Hôm qua trẻ A được người đón chính X đón, bản ghi đón lưu họ tên X.
- **Khi:** Phụ huynh thay người đón chính thành W, kèm ảnh mới.
- **Thì:** Bản ghi đón hôm qua vẫn ghi họ tên X. File ảnh cũ của X không còn trong Storage.
- **Truy vết:** FR-PICKUP-01, FR-PICKUP-03 | BR-PICKUP-07, BR-PICKUP-09 | UC-PICKUP-01, UC-PICKUP-02 (E1, A2) | NFR-SEC-24

### AC-PICKUP-13 — Vai trò khác không xem được thông tin người đón
- **Cho trước:** Trẻ A có người đón chính X; người dùng đã xác thực với vai trò Admin (lặp lại với Kế toán, Y tế).
- **Khi:** Gọi thẳng API xem thông tin người đón của trẻ A, rồi thử mở ảnh khuôn mặt của X bằng đường dẫn file trong Storage.
- **Thì:** Lời gọi API trả **403**; đường dẫn file trực tiếp không mở được ảnh vì bucket là private.
- **Truy vết:** FR-PICKUP-02, FR-PICKUP-03 | BR-PICKUP-09, BR-SCOPE-03 | UC-PICKUP-01, UC-PICKUP-02 (A3) | NFR-SEC-13, NFR-SEC-19

### AC-PICKUP-14 — Trẻ chưa có người đón chính thì không ghi nhận đón về
- **Cho trước:** Trẻ A thuộc lớp của giáo viên T, đã điểm danh `Present` hôm nay, chưa có người đón nào.
- **Khi:** T ghi nhận đón về cho trẻ A với bất kỳ cách đón nào.
- **Thì:** Hệ thống trả **409**; không tạo bản ghi đón về.
- **Truy vết:** FR-PICKUP-01 | BR-PICKUP-05 | UC-PICKUP-01 (E5)

### AC-PICKUP-15 — Không lưu người đón khi chưa xác nhận đồng ý
- **Cho trước:** Phụ huynh P liên kết với trẻ A; trẻ A có người đón chính X, xác nhận đồng ý lần trước là của phụ huynh Q.
- **Khi:** (a) P gọi thẳng API thêm người dự phòng với đủ thông tin và ảnh hợp lệ nhưng thiếu `consentConfirmed`; (b) như (a) nhưng `consentConfirmed = false`; (c) P sửa số điện thoại của X với `consentConfirmed = true`, request gửi kèm thời điểm xác nhận là ngày hôm qua và người xác nhận là Q.
- **Thì:** (a) và (b) trả 400; không tạo người dự phòng, không file nào được lưu lên Storage. (c) Lưu thành công; thời điểm xác nhận là giờ server lúc lưu, người xác nhận là P.
- **Truy vết:** FR-PICKUP-03 | BR-PICKUP-10 | UC-PICKUP-02 (E7, A4) | NFR-SEC-14, NFR-SEC-15

### AC-PICKUP-16 — Không ghi đón về cho trẻ vắng
- **Cho trước:** Trẻ A thuộc lớp của giáo viên T, có người đón chính X; bản điểm danh hôm nay của trẻ A là `AbsentExcused`.
- **Khi:** T ghi nhận đón về cho trẻ A với người đón là X.
- **Thì:** Hệ thống trả **409**; không tạo bản ghi đón về.
- **Truy vết:** FR-PICKUP-01 | BR-PICKUP-11 | UC-PICKUP-01 (A3)

---

## 8. Theo dõi Sức khỏe

### AC-HEALTH-01 — Ghi nhận tình trạng sức khỏe nhanh
- **Cho trước:** Một Giáo viên đã xác thực và một trẻ thuộc lớp mình.
- **Khi:** Giáo viên ghi một bản ghi sức khỏe nhanh với `mood` hợp lệ và `notes`.
- **Thì:** Hệ thống lưu bản ghi vào hồ sơ của trẻ đó, người ghi nhận là giáo viên đang đăng nhập.
- **Truy vết:** FR-HEALTH-01 | BR-HEALTH-01, BR-HEALTH-03 | UC-HEALTH-01

### AC-HEALTH-02 — Ghi nhận số đo chiều cao
- **Cho trước:** Một người dùng Y tế đã xác thực.
- **Khi:** Y tế ghi nhận một số đo chiều cao cho trẻ.
- **Thì:** Hệ thống lưu số đo vào lịch sử tăng trưởng của trẻ đó.
- **Truy vết:** FR-HEALTH-02 | BR-HEALTH-02, BR-HEALTH-03 | UC-HEALTH-02

### AC-HEALTH-03 — Ghi nhận số đo cân nặng
- **Cho trước:** Một người dùng Y tế đã xác thực.
- **Khi:** Y tế ghi nhận một số đo cân nặng cho trẻ.
- **Thì:** Hệ thống lưu số đo vào lịch sử tăng trưởng của trẻ đó.
- **Truy vết:** FR-HEALTH-03 | BR-HEALTH-02, BR-HEALTH-03 | UC-HEALTH-02

### AC-HEALTH-04 — Y tế xem lại lịch sử sức khỏe & sự cố
- **Cho trước:** Một người dùng Y tế đã xác thực; trẻ có 1 sự cố, 1 số đo tăng trưởng và 1 bản ghi sức khỏe nhanh.
- **Khi:** Y tế chọn trẻ đó.
- **Thì:** Cả ba bản ghi xuất hiện trong lịch sử, theo thứ tự thời gian giảm dần (D39 mục 9); phản hồi không chứa lớp hay dữ liệu điểm danh của trẻ.
- **Truy vết:** FR-HEALTH-04 | BR-HEALTH-04 | UC-HEALTH-03

### AC-HEALTH-05 — `mood` ngoài danh sách bị từ chối
- **Cho trước:** Giáo viên đã xác thực, trẻ thuộc lớp mình.
- **Khi:** Gửi bản ghi sức khỏe nhanh với `mood = Angry`.
- **Thì:** Hệ thống trả 400; không tạo bản ghi.
- **Truy vết:** FR-HEALTH-01 | BR-HEALTH-05 | UC-HEALTH-01 (E1) | NFR-SEC-14

### AC-HEALTH-06 — Giáo viên không ghi sức khỏe cho trẻ lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ C thuộc lớp Chồi 1.
- **Khi:** T gọi thẳng API ghi sức khỏe nhanh cho trẻ C.
- **Thì:** Hệ thống trả **404**; không tạo bản ghi.
- **Truy vết:** FR-HEALTH-01 | BR-SCOPE-02 | UC-HEALTH-01 (E2) | NFR-SEC-12

### AC-HEALTH-07 — Số đo phải có ít nhất một giá trị
- **Cho trước:** Một người dùng Y tế đã xác thực.
- **Khi:** Gửi số đo với cả chiều cao và cân nặng đều trống.
- **Thì:** Hệ thống trả 400; không tạo bản ghi.
- **Truy vết:** FR-HEALTH-02, FR-HEALTH-03 | BR-HEALTH-05 | UC-HEALTH-02 (E1) | NFR-SEC-14

### AC-HEALTH-08 — Chỉ Y tế xem được lịch sử sức khỏe toàn trường
- **Cho trước:** Người dùng đã xác thực với vai trò Admin (lặp lại với Kế toán, Giáo viên, Phụ huynh).
- **Khi:** Gọi thẳng API xem lịch sử sức khỏe/sự cố gộp toàn trường của một trẻ.
- **Thì:** Hệ thống trả **403**; không trả dữ liệu sức khỏe nào. Phụ huynh muốn xem con mình phải đi qua API riêng của FR-HEALTH-05.
- **Truy vết:** FR-HEALTH-04 | BR-HEALTH-04, BR-SCOPE-03 | UC-HEALTH-03 | NFR-SEC-13

### AC-HEALTH-09 — Người ghi nhận số đo lấy từ phiên
- **Cho trước:** Hai người dùng Y tế là M1 và M2.
- **Khi:** M1 ghi số đo, request gửi kèm người ghi nhận là M2.
- **Thì:** Bản ghi lưu người ghi nhận là M1.
- **Truy vết:** FR-HEALTH-02 | BR-AUTH-04 | UC-HEALTH-02 | NFR-SEC-15

### AC-HEALTH-10 — Phụ huynh xem sức khỏe của con
- **Cho trước:** Phụ huynh P liên kết với trẻ A; trẻ A đã có lưu ý sức khỏe, bản ghi sức khỏe nhanh và số đo tăng trưởng.
- **Khi:** P gọi `GET /api/children/{childId}/health` với id trẻ A.
- **Thì:** Hệ thống trả 200, `data` gồm `healthNotes`, `quickHealthStatuses`, `growthMeasurements` của trẻ A theo [hợp đồng API](../api/parent-health.md). Mỗi danh sách mới nhất trước, trùng thời điểm theo id tăng dần, không phân trang; trường không có giá trị giữ `null`.
- **Biến thể:** Con mình chưa có bản ghi thì hai danh sách rỗng; lưu ý rỗng/whitespace → `null`, vẫn trả 200 (UC-HEALTH-04 E1).
- **Truy vết:** FR-HEALTH-05 | BR-HEALTH-06, BR-SCOPE-01 | UC-HEALTH-04 | NFR-SEC-11

### AC-HEALTH-11 — Phụ huynh không xem được sức khỏe của trẻ khác
- **Cho trước:** Phụ huynh P chỉ liên kết với trẻ A; trẻ B tồn tại và không liên kết với P.
- **Khi:** P gọi `GET /api/children/{childId}/health` với id trẻ B.
- **Thì:** Hệ thống trả **404**, `data: null`, message "Không tìm thấy trẻ." giống hệt khi id trẻ không tồn tại; không trả dữ liệu nào của trẻ B.
- **Truy vết:** FR-HEALTH-05 | BR-SCOPE-01, BR-SCOPE-04 | UC-HEALTH-04 (A1) | NFR-SEC-11

### AC-HEALTH-12 — Phụ huynh không tạo hay sửa được bản ghi sức khỏe
- **Cho trước:** Phụ huynh P liên kết với trẻ A.
- **Khi:** P gửi yêu cầu tạo bản ghi sức khỏe nhanh, tạo số đo tăng trưởng, hoặc sửa lưu ý sức khỏe của trẻ A qua route ghi tương ứng.
- **Thì:** Hệ thống trả **403**; không dữ liệu nào thay đổi.
- **Phạm vi kiểm thử:** Tạo bản ghi nhanh dùng `POST /api/quick-health-statuses`; tạo số đo dùng `POST /api/children/{childId}/growth-measurements`; sửa lưu ý dùng `PUT /api/children/{childId}/health-notes`. Số đo đã tạo không có chức năng sửa (FR-HEALTH-02/03); `POST`/`PUT`/`DELETE` vào route chỉ đọc `/api/children/{childId}/health` trả 405, không phải ca phân quyền của route ghi.
- **Truy vết:** FR-HEALTH-05 | BR-HEALTH-06 | UC-HEALTH-04 (A2) | NFR-SEC-10

### AC-HEALTH-13 — Y tế ghi lưu ý sức khỏe của trẻ
- **Cho trước:** Một người dùng Y tế đã xác thực; trẻ A chưa có lưu ý sức khỏe.
- **Khi:** Y tế gọi `PUT /api/children/{childId}/health-notes` ghi lưu ý "Dị ứng tôm, cua" cho trẻ A, sau đó sửa thành "Dị ứng tôm, cua. Hen suyễn nhẹ".
- **Thì:** Mỗi lần trả 200 kèm trẻ A đã sửa (`id`, `fullName`, `dateOfBirth`, `healthNotes`). Hồ sơ trẻ A mang nội dung sau cùng; họ tên, ngày sinh và lớp của trẻ A không đổi. Khi Y tế chọn trẻ A (FR-HEALTH-04), phản hồi có lưu ý này nhưng không có lớp.
- **Truy vết:** FR-HEALTH-06 | BR-HEALTH-07 | UC-HEALTH-05

### AC-HEALTH-14 — Lưu ý sức khỏe quá dài bị từ chối, xóa trắng được chấp nhận
- **Cho trước:** Một người dùng Y tế đã xác thực; trẻ A đang có lưu ý sức khỏe.
- **Khi:** Y tế gửi (a) lưu ý dài 1001 ký tự sau khi bỏ khoảng trắng hai đầu; (b) lưu ý rỗng (`""`, chỉ khoảng trắng hoặc `null`).
- **Thì:** (a) Hệ thống trả 400, lưu ý cũ giữ nguyên. (b) Hệ thống trả 200 với `healthNotes: null`; trẻ A không còn lưu ý.
- **Biến thể:** Body thiếu trường `healthNotes` (ví dụ `{}`) hoặc gõ sai tên trường → 400, lưu ý cũ giữ nguyên.
- **Truy vết:** FR-HEALTH-06 | BR-HEALTH-07 | UC-HEALTH-05 (E1, E2) | NFR-SEC-14

### AC-HEALTH-15 — Chỉ Y tế ghi được lưu ý sức khỏe
- **Cho trước:** Người dùng đã xác thực với vai trò Admin (lặp lại với Kế toán, Giáo viên chủ nhiệm lớp của trẻ, Phụ huynh của trẻ).
- **Khi:** Gọi thẳng `PUT /api/children/{childId}/health-notes` với id trẻ A.
- **Thì:** Hệ thống trả **403**; lưu ý của trẻ A không đổi.
- **Truy vết:** FR-HEALTH-06 | BR-HEALTH-07 | UC-HEALTH-05, UC-HEALTH-06 (A2) | NFR-SEC-10

### AC-HEALTH-16 — Giáo viên thấy lưu ý sức khỏe trong danh sách lớp
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ A thuộc lớp Mầm 1 có lưu ý "Dị ứng sữa bò", trẻ B cùng lớp không có lưu ý.
- **Khi:** T mở danh sách trẻ của lớp mình.
- **Thì:** Trẻ A được đánh dấu có lưu ý và T xem được nội dung "Dị ứng sữa bò"; trẻ B không có đánh dấu. Phản hồi chỉ có id, họ tên và lưu ý, không có bản ghi sức khỏe nhanh, số đo hay sự cố.
- **Truy vết:** FR-HEALTH-07 | BR-HEALTH-08 | UC-HEALTH-06 | NFR-SEC-12

### AC-HEALTH-17 — Giáo viên không xem được lưu ý sức khỏe của trẻ lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ C thuộc lớp Chồi 1 và có lưu ý sức khỏe.
- **Khi:** T gọi thẳng API xem lưu ý sức khỏe với id của trẻ C.
- **Thì:** Hệ thống trả **404**, không trả nội dung lưu ý.
- **Truy vết:** FR-HEALTH-07 | BR-SCOPE-02, BR-SCOPE-04 | UC-HEALTH-06 (A1) | NFR-SEC-12

### AC-HEALTH-18 — Y tế xem ảnh sự cố
- **Cho trước:** Y tế đã xác thực; trẻ C thuộc lớp Chồi 1 có một sự cố kèm 2 ảnh; giáo viên T chủ nhiệm lớp Mầm 1.
- **Khi:** (a) Y tế xem lịch sử gộp của trẻ C; (b) Y tế mở sự cố đó; (c) Y tế mở một sự cố không tồn tại; (d) T mở sự cố đó; (e) Admin, Kế toán hoặc Phụ huynh gọi thẳng API mở sự cố đó.
- **Thì:** (a) Sự cố có số ảnh là 2, không kèm đường dẫn ảnh; (b) **200** kèm mô tả, thời điểm và 2 ảnh, mỗi ảnh một đường dẫn có chữ ký hạn 60 phút; không kèm lớp hay người ghi nhận; (c) **404**; (d) **404**, vì trẻ C không thuộc lớp của T; (e) **403**.
- **Truy vết:** FR-HEALTH-04 | BR-HEALTH-04, BR-INCIDENT-04, BR-SCOPE-02 | UC-HEALTH-03 | NFR-SEC-13, NFR-SEC-19

### AC-HEALTH-19 — Ghi sức khỏe nhanh cho nhiều trẻ
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1 có trẻ A, B; trẻ C thuộc lớp Chồi 1.
- **Khi:** T gửi một lần bản ghi cho (a) A, B, đủ trường; (b) A, B với dòng B thiếu ghi chú; (c) A, C.
- **Thì:** (a) **201**, hai bản ghi, phụ huynh của A và của B mỗi người một thông báo; (b) **400**; (c) **404**; với (b), (c) không bản ghi nào được lưu.
- **Truy vết:** FR-HEALTH-01 | BR-HEALTH-01 | UC-HEALTH-01 (A1)

### AC-HEALTH-20 — Y tế ghi thành phần gây dị ứng của trẻ
- **Cho trước:** Y tế đã xác thực; trẻ A chưa có thành phần gây dị ứng; phụ huynh P liên kết với A.
- **Khi:** Y tế ghi cho A (a) [`Milk`, `Egg`]; (b) [`Milk`, `Milk`]; (c) [`Chocolate`]; rồi P xem thành phần gây dị ứng của A; Kế toán gọi thẳng API xem thành phần gây dị ứng của A.
- **Thì:** (a) **200**; (b), (c) **400**, danh sách giữ [`Milk`, `Egg`]; P thấy Sữa bò và Trứng; Kế toán nhận **403**.
- **Truy vết:** FR-HEALTH-08 | BR-HEALTH-09 | UC-HEALTH-07 (E1) | NFR-SEC-13

### AC-HEALTH-21 — Cảnh báo dị ứng hôm nay và giáo viên xác nhận
- **Cho trước:** Trẻ A lớp Mầm 1 dị ứng `Milk`; thực đơn hôm nay có `Milk`; trẻ B cùng lớp không có thành phần gây dị ứng; giáo viên T chủ nhiệm lớp Mầm 1.
- **Khi:** T mở cảnh báo hôm nay, xác nhận A, rồi xác nhận B.
- **Thì:** Trước khi xác nhận, A hiện chưa xác nhận kèm Sữa bò và mô tả thực đơn; B không có trong danh sách. Xác nhận A → **201**, A hiện đã xác nhận với họ tên T và thời điểm. Xác nhận B → **409**.
- **Truy vết:** FR-HEALTH-09 | BR-HEALTH-10 | UC-HEALTH-08 (E1)

### AC-HEALTH-22 — Thực đơn đổi sau khi xác nhận thì phải xác nhận lại
- **Cho trước:** Trẻ A dị ứng `Milk` và `Egg`; thực đơn hôm nay có `Milk`; giáo viên T đã xác nhận A.
- **Khi:** Kế toán sửa thực đơn hôm nay, bỏ `Milk`, thêm `Egg`; T mở lại cảnh báo.
- **Thì:** A hiện chưa xác nhận với thành phần gây dị ứng Trứng; lần xác nhận cũ vẫn còn trong dữ liệu với thành phần gây dị ứng Sữa bò.
- **Truy vết:** FR-HEALTH-09 | BR-HEALTH-10 | UC-HEALTH-08 (A1)

### AC-HEALTH-23 — Phạm vi của cảnh báo dị ứng
- **Cho trước:** Trẻ C lớp Chồi 1 có cảnh báo hôm nay; giáo viên T chỉ phụ trách lớp Mầm 1.
- **Khi:** (a) T xác nhận cho C; (b) Y tế xem cảnh báo tuần này; (c) Admin gọi thẳng API cảnh báo.
- **Thì:** (a) **404**, không ghi xác nhận; (b) có C theo ngày, không kèm lớp; (c) **403**.
- **Truy vết:** FR-HEALTH-09 | BR-HEALTH-10, BR-SCOPE-02, BR-SCOPE-03 | UC-HEALTH-08 (A2) | NFR-SEC-12, NFR-SEC-13

### AC-HEALTH-24 — Thêm thành phần gây dị ứng "Khác" vào danh mục
- **Cho trước:** Y tế và Kế toán đã xác thực; danh mục chưa có "Đậu Hà Lan".
- **Khi:** (a) Kế toán thêm "Đậu Hà Lan"; (b) Y tế thêm "đậu  hà lan"; (c) Y tế ghi cho trẻ A mã vừa thêm; (d) Giáo viên gọi thẳng API thêm mục.
- **Thì:** (a) **201**, mục mới có trong danh mục cho mọi màn hình; (b) **409**, kèm mục "Đậu Hà Lan" đã có; (c) **200**, cảnh báo dị ứng so khớp mục này như mục có sẵn; (d) **403**.
- **Truy vết:** FR-HEALTH-08 | BR-HEALTH-09 | UC-HEALTH-07 (A1)

---

## 9. Quản lý Sự cố

### AC-INCIDENT-01 — Ghi nhận sự cố / tai nạn
- **Cho trước:** Một Giáo viên đã xác thực và một trẻ thuộc lớp mình.
- **Khi:** Giáo viên tạo một bản ghi sự cố mô tả sự việc liên quan tới trẻ đó.
- **Thì:** Hệ thống lưu bản ghi sự cố, gắn với trẻ đó và giáo viên ghi nhận; phụ huynh của trẻ đó và mỗi tài khoản Y tế đang hoạt động nhận một thông báo.
- **Truy vết:** FR-INCIDENT-01 | BR-INCIDENT-01, BR-INCIDENT-02 | UC-INCIDENT-01

### AC-INCIDENT-02 — Đính ảnh vào bản ghi sự cố
- **Cho trước:** Một bản ghi sự cố của trẻ thuộc lớp mình đã tồn tại.
- **Khi:** Giáo viên đính kèm 1–5 ảnh JPEG/PNG, mỗi ảnh ≤ 5 MB.
- **Thì:** Hệ thống gắn (các) ảnh đã đính với bản ghi sự cố.
- **Truy vết:** FR-INCIDENT-02 | BR-INCIDENT-03, BR-INCIDENT-05 | UC-INCIDENT-01

### AC-INCIDENT-03 — Đính ảnh sự cố là tùy chọn
- **Cho trước:** Một bản ghi sự cố không có ảnh đính kèm.
- **Khi:** Giáo viên lưu bản ghi sự cố.
- **Thì:** Hệ thống chấp nhận bản ghi là hợp lệ mà không đòi phải có ảnh.
- **Truy vết:** FR-INCIDENT-02 | BR-INCIDENT-03 | UC-INCIDENT-01 (E3)

### AC-INCIDENT-04 — Sự cố trở thành một phần lịch sử sức khỏe của trẻ
- **Cho trước:** Một bản ghi sự cố đã được tạo cho một trẻ.
- **Khi:** Y tế xem lại lịch sử sức khỏe/sự cố của trẻ đó.
- **Thì:** Bản ghi sự cố xuất hiện trong lịch sử đó.
- **Truy vết:** FR-INCIDENT-01 | BR-INCIDENT-04 | UC-INCIDENT-01, UC-HEALTH-03

### AC-INCIDENT-05 — Giáo viên không ghi sự cố cho trẻ lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1; trẻ C thuộc lớp Chồi 1 và có một sự cố do giáo viên khác tạo.
- **Khi:** T gọi thẳng API (a) tạo sự cố cho trẻ C, (b) đính ảnh vào sự cố của trẻ C.
- **Thì:** Cả hai trả **404**; không tạo sự cố, không lưu ảnh.
- **Truy vết:** FR-INCIDENT-01, FR-INCIDENT-02 | BR-SCOPE-02 | UC-INCIDENT-01 (E2, A3) | NFR-SEC-12

### AC-INCIDENT-06 — Upload vi phạm giới hạn bị từ chối toàn bộ
- **Cho trước:** Một bản ghi sự cố của trẻ thuộc lớp mình.
- **Khi:** Giáo viên upload (a) 6 ảnh; (b) một ảnh 6 MB; (c) một file PDF; (d) một file không phải ảnh bị đổi đuôi thành `.jpg`.
- **Thì:** (a), (b), (c) đều trả 400 và **không file nào** của lần upload đó được lưu lên Storage. Trường hợp (d) cũng trả 400 nếu `Content-Type` do client gửi không phải JPEG/PNG; hệ thống không đọc chữ ký nội dung file nên không phát hiện được file đổi đuôi mà vẫn khai đúng `Content-Type`.
- **Truy vết:** FR-INCIDENT-02 | BR-INCIDENT-05 | UC-INCIDENT-01 (E1, A1) | NFR-SEC-14, NFR-SEC-23

### AC-INCIDENT-07 — Phụ huynh xem sự cố của con
- **Cho trước:** Phụ huynh P liên kết với trẻ A; trẻ A có một bản ghi sự cố kèm 2 ảnh.
- **Khi:** P mở bản ghi sự cố đó và mở từng ảnh.
- **Thì:** Hệ thống trả về mô tả, thời điểm, và với mỗi ảnh là một đường dẫn có chữ ký hạn 60 phút cấp sau khi kiểm phạm vi.
- **Truy vết:** FR-INCIDENT-03 | BR-INCIDENT-04, BR-INCIDENT-06, BR-SCOPE-01 | UC-INCIDENT-02 | NFR-SEC-11, NFR-SEC-19

### AC-INCIDENT-08 — Phụ huynh không xem được sự cố của trẻ khác
- **Cho trước:** Phụ huynh P chỉ liên kết với trẻ A; trẻ B có một bản ghi sự cố.
- **Khi:** P gọi thẳng API với id sự cố của trẻ B, và thử mở ảnh của sự cố đó bằng đường dẫn file trong Storage.
- **Thì:** Lời gọi API trả **404**; đường dẫn file trực tiếp không mở được ảnh vì bucket là private.
- **Truy vết:** FR-INCIDENT-03 | BR-SCOPE-01, BR-SCOPE-04, BR-INCIDENT-06 | UC-INCIDENT-02 (A1, A2) | NFR-SEC-11, NFR-SEC-19

---

## 10. Ảnh hoạt động

### AC-MEDIA-01 — Chia sẻ ảnh hoạt động theo lớp
- **Cho trước:** Một Giáo viên đã xác thực, là chủ nhiệm lớp Mầm 1.
- **Khi:** Giáo viên chia sẻ một hoặc nhiều ảnh hoạt động cho lớp Mầm 1.
- **Thì:** Hệ thống lưu ảnh, giới hạn trong lớp đó, người tải lên là giáo viên đang đăng nhập; phụ huynh của trẻ lớp Mầm 1 nhận thông báo.
- **Truy vết:** FR-MEDIA-01 | BR-MEDIA-01 | UC-MEDIA-01

### AC-MEDIA-02 — Phụ huynh xem ảnh hoạt động của lớp con mình
- **Cho trước:** Một phụ huynh đã xác thực, có liên kết với một trẻ thuộc lớp Mầm 1.
- **Khi:** Phụ huynh chọn trẻ đó và mở phần ảnh hoạt động.
- **Thì:** Hệ thống hiển thị các ảnh đã chia sẻ cho lớp Mầm 1, mới nhất trước.
- **Truy vết:** FR-MEDIA-02 | BR-MEDIA-02 | UC-MEDIA-02

### AC-MEDIA-03 — Giáo viên không chia sẻ ảnh cho lớp khác
- **Cho trước:** Giáo viên T chủ nhiệm lớp Mầm 1.
- **Khi:** T gọi thẳng API chia sẻ ảnh với id lớp Chồi 1.
- **Thì:** Hệ thống trả **404**; không lưu ảnh nào.
- **Truy vết:** FR-MEDIA-01 | BR-MEDIA-03, BR-SCOPE-02 | UC-MEDIA-01 (E2) | NFR-SEC-12

### AC-MEDIA-04 — Phụ huynh không xem được ảnh lớp khác
- **Cho trước:** Phụ huynh P chỉ có con thuộc lớp Mầm 1; lớp Chồi 1 có ảnh đã chia sẻ.
- **Khi:** P gọi thẳng API xem ảnh với id một trẻ lớp Chồi 1 không liên kết với mình, hoặc đặt id lớp Chồi 1 vào chỗ id trẻ.
- **Thì:** Hệ thống trả **404**; không trả ảnh hay khóa file nào của lớp Chồi 1.
- **Truy vết:** FR-MEDIA-02 | BR-MEDIA-02, BR-SCOPE-01 | UC-MEDIA-02 (A1) | NFR-SEC-11, NFR-SEC-19
- **Ghi chú:** Tiêu chí cho việc mở file trực tiếp qua đường dẫn Storage (không qua API) nay ở **AC-SEC-12** (D53 — bucket private, URL ký hạn 60 phút).

### AC-MEDIA-05 — Giới hạn upload ảnh hoạt động
- **Cho trước:** Giáo viên là chủ nhiệm của lớp đích.
- **Khi:** Upload vi phạm giới hạn như các trường hợp của AC-INCIDENT-06.
- **Thì:** Kết quả như AC-INCIDENT-06.
- **Truy vết:** FR-MEDIA-01 | BR-MEDIA-03 | UC-MEDIA-01 (E1) | NFR-SEC-14, NFR-SEC-23

---

## 11. Học phí & Thanh toán

### AC-TUITION-01 — Quản lý biểu phí học
- **Cho trước:** Một người dùng Kế toán / Văn phòng đã xác thực.
- **Khi:** Kế toán tạo hoặc cập nhật thông tin biểu phí học với số tiền dương.
- **Thì:** Hệ thống lưu thông tin phí, sẵn sàng cho việc sinh hóa đơn.
- **Truy vết:** FR-TUITION-01 | BR-TUITION-01 | UC-TUITION-01

### AC-TUITION-02 — Quản lý hóa đơn
- **Cho trước:** Một người dùng Kế toán / Văn phòng đã xác thực và đã có thông tin biểu phí học.
- **Khi:** Kế toán tạo hoặc cập nhật một hóa đơn cho trẻ.
- **Thì:** Hệ thống lưu hóa đơn. Phụ huynh của trẻ nhận thông báo khi hóa đơn mới được tạo, và khi hóa đơn `unpaid` được sửa số tiền hoặc mô tả. Sửa hóa đơn sang trẻ khác thì phụ huynh trẻ cũ nhận thông báo không cần thanh toán hóa đơn đó, phụ huynh trẻ mới nhận thông báo như hóa đơn mới. Yêu cầu sửa không đổi gì thì không sinh thông báo.
- **Truy vết:** FR-TUITION-02 | BR-TUITION-02, BR-TUITION-03 | UC-TUITION-02

### AC-TUITION-03 — Lập báo cáo doanh thu
- **Cho trước:** Một người dùng Kế toán / Văn phòng đã xác thực.
- **Khi:** Kế toán yêu cầu một báo cáo doanh thu.
- **Thì:** Hệ thống sinh báo cáo doanh thu dựa trên dữ liệu học phí và thanh toán của hệ thống.
- **Truy vết:** FR-TUITION-03 | BR-TUITION-07, BR-TUITION-08 | UC-TUITION-03

### AC-TUITION-04 — Xuất báo cáo doanh thu
- **Cho trước:** Một báo cáo doanh thu đã được sinh ra.
- **Khi:** Kế toán chọn xuất báo cáo.
- **Thì:** Hệ thống tạo ra báo cáo ở định dạng Excel và/hoặc PDF.
- **Truy vết:** FR-TUITION-04 | — | UC-TUITION-03

### AC-TUITION-05 — Phụ huynh xem hóa đơn
- **Cho trước:** Một phụ huynh có liên kết với trẻ đã có hóa đơn.
- **Khi:** Phụ huynh yêu cầu xem hóa đơn của trẻ đó.
- **Thì:** Hệ thống hiển thị hóa đơn.
- **Truy vết:** FR-TUITION-05 | BR-TUITION-04 | UC-TUITION-04

### AC-TUITION-06 — Phụ huynh thấy hóa đơn đã thanh toán sau khi Kế toán ghi nhận
- **Cho trước:** Hóa đơn H ở trạng thái `unpaid` của trẻ có liên kết với phụ huynh P.
- **Khi:** Kế toán ghi nhận thanh toán H bằng tiền mặt; sau đó P xem hóa đơn H.
- **Thì:** P thấy H ở trạng thái `paid`. Giao diện hóa đơn của phụ huynh không có nút hay chức năng tự đánh dấu đã thanh toán.
- **Truy vết:** FR-TUITION-05, FR-TUITION-06 | BR-TUITION-06 | UC-TUITION-04, UC-TUITION-05

### AC-TUITION-07 — Phụ huynh không xem được hóa đơn của trẻ khác
- **Cho trước:** Phụ huynh P chỉ liên kết với trẻ A; trẻ B có hóa đơn H.
- **Khi:** P gọi thẳng API xem hóa đơn H.
- **Thì:** Hệ thống trả **404**; không trả dữ liệu hóa đơn H.
- **Truy vết:** FR-TUITION-05 | BR-TUITION-04, BR-SCOPE-01 | UC-TUITION-04 (A1) | NFR-SEC-11

### AC-TUITION-08 — Không ghi nhận lại hóa đơn đã `paid`
- **Cho trước:** Hóa đơn H đã ở trạng thái `paid` với một bản ghi thanh toán.
- **Khi:** Kế toán gửi yêu cầu ghi nhận thanh toán H lần nữa.
- **Thì:** Hệ thống trả **409**; vẫn chỉ có một bản ghi thanh toán.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-10 | UC-TUITION-05 (E1) | NFR-SEC-16

### AC-TUITION-09 — Không ghi nhận thanh toán cho hóa đơn không tồn tại
- **Cho trước:** Một người dùng Kế toán đã xác thực.
- **Khi:** Kế toán gửi yêu cầu ghi nhận thanh toán với một id hóa đơn không tồn tại.
- **Thì:** Hệ thống trả **404**; không có bản ghi thanh toán nào được tạo.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-05 | UC-TUITION-05 (E3)

### AC-TUITION-10 — Giá trị thanh toán client gửi bị bỏ qua
- **Cho trước:** Hóa đơn `unpaid` 3.000.000 đ; Kế toán K đã xác thực.
- **Khi:** K ghi nhận thanh toán bằng tiền mặt, request gửi kèm `amount = 1000`, `status = "paid"`, một `paidAt` trong quá khứ và id của một người dùng khác làm người ghi nhận.
- **Thì:** Bản ghi thanh toán có số tiền 3.000.000 đ, thời điểm là giờ server lúc xử lý, người ghi nhận là K; hóa đơn sang `paid` chỉ vì thanh toán đã được ghi nhận.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-11 | UC-TUITION-05 (A2) | NFR-SEC-15

### AC-TUITION-11 — Hai yêu cầu ghi nhận đồng thời chỉ tạo một thanh toán
- **Cho trước:** Hóa đơn H ở trạng thái `unpaid`.
- **Khi:** Gửi đồng thời hai yêu cầu ghi nhận thanh toán cho H (Kế toán bấm hai lần, hoặc hai tài khoản Kế toán cùng lúc).
- **Thì:** Đúng một yêu cầu thành công, yêu cầu còn lại trả 409; chỉ có một bản ghi thanh toán.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-10 | UC-TUITION-05 (A1) | NFR-SEC-16, NFR-SEC-23

### AC-TUITION-12 — Hóa đơn mới luôn `unpaid`
- **Cho trước:** Một người dùng Kế toán đã xác thực.
- **Khi:** Kế toán tạo hóa đơn, request gửi kèm `status = "paid"`.
- **Thì:** Hóa đơn được tạo với trạng thái `unpaid`; không có bản ghi thanh toán nào được tạo.
- **Truy vết:** FR-TUITION-02 | BR-TUITION-09 | UC-TUITION-02 (A1) | NFR-SEC-15

### AC-TUITION-13 — Hóa đơn đã `paid` không sửa được
- **Cho trước:** Hóa đơn H ở trạng thái `paid`; hóa đơn K ở trạng thái `unpaid`.
- **Khi:** Kế toán sửa số tiền của H, sửa mô tả của H, rồi sửa số tiền của K.
- **Thì:** Hai yêu cầu sửa H đều trả **409**, H giữ nguyên. Sửa K thành công.
- **Truy vết:** FR-TUITION-02 | BR-TUITION-12 | UC-TUITION-02 (A3) | NFR-SEC-16

### AC-TUITION-14 — Kế toán ghi nhận thanh toán tiền mặt và chuyển khoản
- **Cho trước:** Hóa đơn H1 và H2 ở trạng thái `unpaid`, mỗi hóa đơn 2.000.000 đ.
- **Khi:** Kế toán K ghi nhận H1 bằng tiền mặt, request gửi kèm số tiền 1.000.000 đ; rồi ghi nhận H2 bằng chuyển khoản với mã giao dịch.
- **Thì:** Cả hai hóa đơn sang `paid`, mỗi hóa đơn có đúng một bản ghi thanh toán 2.000.000 đ, hình thức lần lượt là `Cash` và `BankTransfer`, người ghi nhận là K, thời điểm là giờ server; số tiền client gửi bị bỏ qua. `security_events` có hai dòng `invoice_marked_paid` với người thực hiện là K.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-11, BR-TUITION-13 | UC-TUITION-05 (A2) | NFR-SEC-15, NFR-SEC-24

### AC-TUITION-15 — Ghi nhận thanh toán sai dữ liệu bị từ chối
- **Cho trước:** Hóa đơn H ở trạng thái `unpaid`.
- **Khi:** Kế toán ghi nhận H với (a) hình thức chuyển khoản nhưng không có mã giao dịch; (b) hình thức `Card`.
- **Thì:** Cả hai trả 400; H vẫn `unpaid`, không có bản ghi thanh toán.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-13 | UC-TUITION-05 (E2) | NFR-SEC-14

### AC-TUITION-16 — Chỉ Kế toán ghi nhận thanh toán
- **Cho trước:** Hóa đơn H ở trạng thái `unpaid` của trẻ có phụ huynh P; người dùng Admin đã xác thực.
- **Khi:** P, rồi Admin, gọi thẳng API ghi nhận thanh toán cho H.
- **Thì:** Cả hai trả **403**; H vẫn `unpaid`.
- **Truy vết:** FR-TUITION-06 | BR-TUITION-13 | UC-TUITION-05 | NFR-SEC-10

### AC-TUITION-17 — Hóa đơn mới có mã thanh toán do server sinh
- **Cho trước:** Một người dùng Kế toán đã xác thực.
- **Khi:** Kế toán tạo hai hóa đơn, request thứ nhất gửi kèm `paymentCode = "HPAAAAAAAA"`; rồi sửa số tiền và mô tả của hóa đơn thứ hai.
- **Thì:** Mỗi hóa đơn có một mã dạng `HP` + 8 ký tự không chứa `0`, `1`, `I`, `O`; hai mã khác nhau; mã client gửi bị bỏ qua; mã của hóa đơn thứ hai không đổi sau khi sửa.
- **Truy vết:** FR-TUITION-02, FR-TUITION-07 | BR-TUITION-14 | UC-TUITION-02 (A4), UC-TUITION-06 | NFR-SEC-15

### AC-TUITION-18 — Phụ huynh xem thông tin chuyển khoản của hóa đơn chưa thanh toán
- **Cho trước:** Phụ huynh P liên kết với trẻ A; A có hóa đơn H1 `unpaid` 1.500.000 đ và H2 `paid`.
- **Khi:** P xem thông tin chuyển khoản của H1, rồi của H2.
- **Thì:** H1 trả tên ngân hàng, số tài khoản và chủ tài khoản của trường, số tiền 1.500.000 đ, nội dung đúng bằng mã thanh toán của H1, và `qrImageUrl` thuộc `img.vietqr.io` có cùng số tiền và nội dung; không kèm id hay họ tên trẻ. H2 trả **409**.
- **Truy vết:** FR-TUITION-07 | BR-TUITION-14 | UC-TUITION-06 (E1)

### AC-TUITION-19 — Không xem được thông tin chuyển khoản ngoài phạm vi
- **Cho trước:** Phụ huynh P chỉ liên kết với trẻ A; trẻ B có hóa đơn H `unpaid`; một tài khoản Kế toán.
- **Khi:** P gọi API thông tin chuyển khoản của H, với `childId` là B, rồi với `childId` là A; Kế toán gọi cùng API.
- **Thì:** Hai yêu cầu của P trả **404**; yêu cầu của Kế toán trả **403**.
- **Truy vết:** FR-TUITION-07 | BR-TUITION-04, BR-SCOPE-01 | UC-TUITION-06 (A1) | NFR-SEC-11

### AC-TUITION-20 — Giao dịch đúng mã, đúng số tiền tự gạch nợ
- **Cho trước:** Hóa đơn H `unpaid` 1.500.000 đ, mã `HPK7M2Q9XA`.
- **Khi:** Webhook nhận giao dịch có chữ ký hợp lệ vào tài khoản của trường, 1.500.000 đ, nội dung `"Nguyen Van B ck hp k7m2 q9xa"`.
- **Thì:** Trả 200. H sang `paid` với đúng một bản ghi thanh toán: 1.500.000 đ, `BankTransfer`, mã giao dịch bằng `transactionId`, thời điểm bằng thời điểm giao dịch, không có người ghi nhận, nối với giao dịch. Giao dịch ở `Matched`. `security_events` có một dòng `invoice_marked_paid` với `actor_user_id` rỗng và `detail` `bank_auto`.
- **Truy vết:** FR-TUITION-08 | BR-TUITION-10, BR-TUITION-15 | UC-TUITION-07 | NFR-SEC-24

### AC-TUITION-21 — Giao dịch không khớp được lưu, hóa đơn không đổi
- **Cho trước:** Hóa đơn H1 `unpaid` 1.500.000 đ; hóa đơn H2 đã `paid`.
- **Khi:** Webhook nhận bốn giao dịch hợp lệ: (a) nội dung không có mã; (b) mã của H1 nhưng 1.000.000 đ; (c) mã của H2 với đúng số tiền của H2; (d) nội dung chứa mã của cả H1 và một hóa đơn khác.
- **Thì:** Cả bốn trả 200 và được lưu ở `Unmatched` với lý do lần lượt `NoInvoiceCode`, `AmountMismatch`, `InvoiceAlreadyPaid`, `AmbiguousInvoiceCode`. H1 vẫn `unpaid`; không có bản ghi thanh toán mới.
- **Truy vết:** FR-TUITION-08 | BR-TUITION-15 | UC-TUITION-07 (E1)

### AC-TUITION-22 — Webhook từ chối chữ ký sai và tài khoản lạ
- **Cho trước:** Hóa đơn H `unpaid`.
- **Khi:** Gửi giao dịch đúng mã và số tiền của H (a) không có `X-Signature`; (b) ký đúng rồi sửa số tiền trong body; (c) ký đúng nhưng `accountNumber` không phải của trường.
- **Thì:** (a), (b) trả **401**; (c) trả **400**. Không giao dịch nào được lưu; H vẫn `unpaid`.
- **Truy vết:** FR-TUITION-08 | BR-AUTH-01, BR-TUITION-15 | UC-TUITION-07 (A1) | NFR-SEC-14

### AC-TUITION-23 — Gửi lại cùng giao dịch không tạo thêm thanh toán
- **Cho trước:** Hóa đơn H `unpaid`; một giao dịch hợp lệ khớp H.
- **Khi:** Gửi giao dịch đó ba lần, trong đó hai lần cùng lúc.
- **Thì:** Cả ba trả 200; chỉ có một dòng giao dịch, một bản ghi thanh toán và một dòng `invoice_marked_paid`.
- **Truy vết:** FR-TUITION-08 | BR-TUITION-10, BR-TUITION-15 | UC-TUITION-07 (E2, A3) | NFR-SEC-16

### AC-TUITION-24 — Kế toán gán giao dịch chưa khớp vào hóa đơn
- **Cho trước:** Giao dịch G `Unmatched`/`NoInvoiceCode` 1.500.000 đ; hóa đơn H1 `unpaid` 1.500.000 đ, H2 `unpaid` 2.000.000 đ; Kế toán K đã xác thực.
- **Khi:** K gán G vào H2, rồi gán G vào H1, rồi gán G vào H1 lần nữa.
- **Thì:** Lần 1 trả **409** (lệch số tiền), không đổi gì. Lần 2 thành công: H1 `paid` với một bản ghi thanh toán `BankTransfer` nối với G, người ghi nhận K, thời điểm là thời điểm giao dịch; G `Matched`, lưu K và thời điểm xử lý; `security_events` có dòng `invoice_marked_paid` với người thực hiện K, `detail` `bank_matched`. Lần 3 trả **409**.
- **Truy vết:** FR-TUITION-09 | BR-TUITION-10, BR-TUITION-16 | UC-TUITION-08 (E1, E2)

### AC-TUITION-25 — Kế toán đánh dấu giao dịch đã xử lý ngoài hệ thống
- **Cho trước:** Giao dịch G `Unmatched`/`AmountMismatch`; Kế toán K đã xác thực.
- **Khi:** K đánh dấu G không kèm ghi chú; rồi kèm ghi chú "Đã hoàn lại 500.000 đ chuyển thừa"; rồi gán G vào một hóa đơn.
- **Thì:** Lần 1 trả **400**. Lần 2 thành công: G `Dismissed`, lưu ghi chú, K và thời điểm xử lý; không hóa đơn nào đổi. Lần 3 trả **409**.
- **Truy vết:** FR-TUITION-09 | BR-TUITION-16 | UC-TUITION-08 (E1, E4, A2)

### AC-TUITION-26 — Chỉ Kế toán xem và đối soát giao dịch ngân hàng
- **Cho trước:** Giao dịch G `Unmatched`; tài khoản Phụ huynh, Admin, Y tế.
- **Khi:** Từng tài khoản gọi API danh sách giao dịch, gán G và đánh dấu G.
- **Thì:** Mọi yêu cầu trả **403**; G vẫn `Unmatched`.
- **Truy vết:** FR-TUITION-09 | BR-TUITION-16 | UC-TUITION-08 | NFR-SEC-10

### AC-TUITION-27 — Ngân hàng giả lập chuyển khoản qua webhook
- **Cho trước:** Backend chạy ở Development với `MockBank:Enabled = true`; phụ huynh P có hóa đơn H `unpaid` 1.500.000 đ.
- **Khi:** P mở Ngân hàng giả lập từ thông tin chuyển khoản của H và chuyển khoản với số tiền, nội dung điền sẵn; rồi chuyển khoản lần nữa với nội dung "hoc phi".
- **Thì:** Lần 1 trả biên lai, không kèm kết quả đối soát; H sang `paid` qua webhook như AC-TUITION-20. Lần 2 tạo một giao dịch `Unmatched`/`NoInvoiceCode`. Chạy backend ở môi trường khác Development, hoặc tắt cờ, thì `POST /api/mock-bank/transfers` trả **404**.
- **Truy vết:** FR-TUITION-08 | BR-TUITION-15 | UC-TUITION-07 | NFR-SEC-22

### AC-TUITION-28 — Lập hóa đơn hàng loạt không lập trùng
- **Cho trước:** Kế toán đã xác thực; khối Chồi có 30 trẻ đang xếp lớp, trong đó trẻ A và B đã có hóa đơn "Học phí tháng 12/2026".
- **Khi:** Kế toán xem trước rồi lập hóa đơn "Học phí tháng 12/2026" cho khối Chồi, sau đó bấm lập lại lần nữa.
- **Thì:** Xem trước báo 28 trẻ sẽ lập, A và B bị bỏ qua. Lần lập đầu **201**, 28 hóa đơn `unpaid`, mỗi hóa đơn một mã thanh toán riêng, phụ huynh của 28 trẻ mỗi người một thông báo. Lần lập lại **409** vì không còn trẻ nào để lập.
- **Truy vết:** FR-TUITION-10 | BR-TUITION-09, BR-TUITION-17 | UC-TUITION-09 (A1, E1)

### AC-TUITION-29 — Lập hóa đơn hàng loạt chỉ dành cho Kế toán
- **Cho trước:** Một tài khoản Admin và một tài khoản Giáo viên đã xác thực.
- **Khi:** Mỗi tài khoản gọi thẳng API lập hóa đơn hàng loạt cho toàn trường; Kế toán gọi với lớp không tồn tại.
- **Thì:** Admin và Giáo viên nhận **403**; Kế toán nhận **404**; không hóa đơn nào được lập.
- **Truy vết:** FR-TUITION-10 | BR-TUITION-17 | UC-TUITION-09 (E2) | NFR-SEC-12

### AC-TUITION-30 — Kế toán xem danh sách lớp để chọn phạm vi lập hóa đơn hàng loạt
- **Cho trước:** Một tài khoản Kế toán, một Giáo viên, một Y tế và một Phụ huynh đã xác thực; trường có lớp đang hoạt động và lớp đã lưu trữ.
- **Khi:** Mỗi tài khoản gọi `GET /api/classes`; Kế toán gọi thêm `POST /api/classes`.
- **Thì:** Kế toán nhận **200** với danh sách lớp đang hoạt động như Admin, không có lớp đã lưu trữ; Giáo viên, Y tế, Phụ huynh nhận **403**; `POST /api/classes` của Kế toán nhận **403**, không lớp nào được tạo.
- **Truy vết:** FR-TUITION-10 | UC-TUITION-09 | NFR-SEC-12

---

## 12. Thực đơn tuần

### AC-MENU-01 — Quản lý thực đơn tuần
- **Cho trước:** Một người dùng Kế toán / Văn phòng đã xác thực.
- **Khi:** Kế toán tạo hoặc cập nhật thực đơn tuần.
- **Thì:** Hệ thống lưu thực đơn tuần.
- **Truy vết:** FR-MENU-01 | BR-MENU-01 | UC-MENU-01

### AC-MENU-02 — Phụ huynh xem thực đơn tuần
- **Cho trước:** Một người dùng Phụ huynh đã xác thực, và nhà trường đã có thực đơn tuần.
- **Khi:** Phụ huynh mở màn hình thực đơn tuần.
- **Thì:** Hệ thống trả về thực đơn tuần của nhà trường ở dạng chỉ đọc, không phụ thuộc vào việc phụ huynh có liên kết với trẻ nào.
- **Truy vết:** FR-MENU-02 | BR-MENU-02 | UC-MENU-02

### AC-MENU-03 — Phụ huynh không sửa được thực đơn tuần
- **Cho trước:** Một người dùng Phụ huynh đã xác thực.
- **Khi:** Phụ huynh gửi yêu cầu tạo hoặc sửa thực đơn tuần.
- **Thì:** Hệ thống từ chối với mã 403 và không thay đổi dữ liệu.
- **Phạm vi kiểm thử:** Tạo dùng `POST /api/weekly-menus`, sửa dùng `PUT /api/weekly-menus/{id}`. Thực đơn tuần không có thao tác xóa (D40 mục 1): `DELETE` vào các route này trả 405, không phải ca phân quyền.
- **Truy vết:** FR-MENU-02 | BR-MENU-02 | UC-MENU-02 (A1)

### AC-MENU-04 — Thực đơn trùng dị ứng được báo trước
- **Cho trước:** Trẻ A dị ứng `Peanut`; phụ huynh P liên kết với A; có một tài khoản Y tế đang hoạt động.
- **Khi:** Kế toán tạo thực đơn tuần sau có thứ Tư gắn `Peanut`; sau đó sửa mô tả thứ Hai mà không đổi thành phần gây dị ứng nào.
- **Thì:** Khi tạo, P và Y tế nhận thông báo ghi họ tên A, thứ Tư và Đậu phộng. Khi sửa, không ai nhận thông báo mới.
- **Truy vết:** FR-MENU-03 | BR-MENU-03 | UC-MENU-01 (A1)

### AC-MENU-05 — Phụ huynh thấy ngày trùng dị ứng của con
- **Cho trước:** Phụ huynh P có con A dị ứng `Peanut`; thực đơn tuần này có thứ Tư gắn `Peanut`; trẻ C không liên kết với P.
- **Khi:** P xem thực đơn tuần này (a) cho A; (b) đặt id của C.
- **Thì:** (a) Thứ Tư được đánh dấu trùng Đậu phộng của A; (b) **404**.
- **Truy vết:** FR-MENU-02 | BR-MENU-02, BR-SCOPE-01 | UC-MENU-02 | NFR-SEC-12

---

## 13. Thông báo

### AC-NOTI-01 — Phụ huynh xem thông báo
- **Cho trước:** Trong hệ thống có một thông báo gửi cho phụ huynh P.
- **Khi:** P mở phần thông báo của mình.
- **Thì:** P xem được thông báo đó trong ứng dụng.
- **Truy vết:** FR-NOTI-01 | BR-NOTIFICATION-01 | UC-NOTI-01

### AC-NOTI-02 — Phụ huynh chỉ thấy thông báo của mình
- **Cho trước:** Có thông báo N1 gửi cho phụ huynh P1 và N2 gửi cho phụ huynh P2.
- **Khi:** P1 mở danh sách thông báo, rồi gọi thẳng API xem N2 theo id (nếu có chức năng xem theo id).
- **Thì:** Danh sách của P1 chỉ chứa N1; yêu cầu xem N2 trả **404**.
- **Truy vết:** FR-NOTI-01 | BR-NOTIFICATION-02, BR-SCOPE-01 | UC-NOTI-01 (A1) | NFR-SEC-11

### AC-NOTI-03 — Y tế nhận thông báo khi có sự cố mới
- **Cho trước:** Hai tài khoản Y tế M1, M2 đang hoạt động và một tài khoản Y tế M3 đã bị vô hiệu hóa; trẻ A thuộc lớp của giáo viên T.
- **Khi:** T tạo một sự cố cho trẻ A.
- **Thì:** M1 và M2 mỗi người nhận đúng một thông báo ghi họ tên trẻ A và thời điểm sự cố, không ghi lớp; M3 không nhận. M1 mở danh sách thông báo thì chỉ thấy thông báo gửi cho M1.
- **Truy vết:** FR-NOTI-02, FR-INCIDENT-01 | BR-NOTIFICATION-01, BR-NOTIFICATION-02, BR-INCIDENT-04 | UC-NOTI-01, UC-INCIDENT-01 | NFR-SEC-15

### AC-NOTI-04 — Sức khỏe nhanh không sinh thông báo cho Y tế
- **Cho trước:** Một tài khoản Y tế M1 đang hoạt động; trẻ A thuộc lớp của giáo viên T, có phụ huynh P.
- **Khi:** T ghi một bản ghi sức khỏe nhanh cho trẻ A.
- **Thì:** P nhận một thông báo; M1 không nhận thông báo nào.
- **Truy vết:** FR-NOTI-02 | BR-NOTIFICATION-01 | UC-NOTI-01

### AC-NOTI-05 — Vai trò không nhận thông báo bị từ chối
- **Cho trước:** Người dùng đã xác thực với vai trò Kế toán (lặp lại với Giáo viên).
- **Khi:** Gọi thẳng API xem danh sách thông báo.
- **Thì:** Hệ thống trả **403**.
- **Truy vết:** FR-NOTI-01, FR-NOTI-02, FR-NOTI-04 | BR-NOTIFICATION-01 | UC-NOTI-01 | NFR-SEC-10

### AC-NOTI-06 — Kế toán phát thông báo nghỉ học
- **Cho trước:** Ba tài khoản Phụ huynh P1, P2 đang hoạt động và P3 đã bị vô hiệu hóa; một tài khoản Y tế M.
- **Khi:** Kế toán phát thông báo với nội dung "Thứ Hai 01/12 nghỉ học do mất điện".
- **Thì:** P1 và P2 mỗi người nhận đúng một thông báo "Nhà trường thông báo nghỉ học: Thứ Hai 01/12 nghỉ học do mất điện"; P3 và M không nhận.
- **Truy vết:** FR-NOTI-03 | BR-NOTIFICATION-03 | UC-NOTI-02 | NFR-SEC-15

### AC-NOTI-07 — Thông báo nghỉ học sai dữ liệu hoặc sai vai trò bị từ chối
- **Cho trước:** Người dùng Kế toán và người dùng Admin đã xác thực.
- **Khi:** (a) Kế toán gửi nội dung rỗng; (b) Kế toán gửi nội dung 501 ký tự; (c) Admin gọi thẳng API phát thông báo nghỉ học.
- **Thì:** (a) và (b) trả 400; (c) trả **403**. Không thông báo nào được tạo.
- **Truy vết:** FR-NOTI-03 | BR-NOTIFICATION-03 | UC-NOTI-02 (E1) | NFR-SEC-10, NFR-SEC-14

---

## 14. Dashboard cho Admin

### AC-DASH-01 — Xem dashboard tổng quan
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin mở dashboard.
- **Thì:** Hệ thống hiển thị phần tổng quan.
- **Truy vết:** FR-DASH-01 | BR-DASHBOARD-01 | UC-DASH-01

### AC-DASH-02 — Xem thống kê số lượng trẻ
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin xem dashboard.
- **Thì:** Hệ thống hiển thị tổng số trẻ và số trẻ tách theo 3 khối Mầm, Chồi, Lá; trẻ tính vào khối của lớp hiện tại.
- **Truy vết:** FR-DASH-02 | BR-DASHBOARD-01, BR-DASHBOARD-02 | UC-DASH-01

### AC-DASH-03 — Xem thống kê điểm danh
- **Cho trước:** Một Admin đã xác thực; có dữ liệu điểm danh trong và ngoài tháng hiện tại.
- **Khi:** Admin xem dashboard.
- **Thì:** Hệ thống hiển thị tỷ lệ có mặt của tháng hiện tại, toàn trường và tách theo 3 khối, chỉ tính bản ghi `Present` là có mặt.
- **Truy vết:** FR-DASH-03 | BR-DASHBOARD-01, BR-DASHBOARD-02 | UC-DASH-01

### AC-DASH-04 — Xem thống kê doanh thu
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin xem dashboard.
- **Thì:** Hệ thống hiển thị tổng thu tháng hiện tại và số hóa đơn chưa thanh toán, dựa trên dữ liệu học phí và thanh toán của hệ thống.
- **Truy vết:** FR-DASH-04 | BR-DASHBOARD-01, BR-DASHBOARD-02, BR-TUITION-08 | UC-DASH-01

### AC-DASH-05 — Chỉ Admin truy cập được dashboard
- **Cho trước:** Một người dùng đã xác thực nhưng không phải Admin.
- **Khi:** Người dùng gọi thẳng API dashboard.
- **Thì:** Hệ thống trả 403.
- **Truy vết:** FR-DASH-01 tới FR-DASH-04 | BR-DASHBOARD-01, BR-AUTH-02 | UC-DASH-01 | NFR-SEC-10

### AC-DASH-06 — Dashboard không chứa dữ liệu mức từng trẻ
- **Cho trước:** Một Admin đã xác thực.
- **Khi:** Admin gọi API dashboard và kiểm tra toàn bộ phản hồi.
- **Thì:** Phản hồi chỉ chứa số liệu tổng hợp; không có tên trẻ, id trẻ, hay bản ghi điểm danh/hóa đơn riêng lẻ.
- **Truy vết:** FR-DASH-01 tới FR-DASH-04 | BR-DASHBOARD-03 | UC-DASH-01 | NFR-SEC-13, NFR-SEC-18

---

## 14b. Phản ánh

### AC-COMPLAINT-01 — Phụ huynh gửi phản ánh về con
- **Cho trước:** Phụ huynh P liên kết với trẻ A; có hai tài khoản Admin đang hoạt động và một tài khoản Admin đã bị vô hiệu hóa.
- **Khi:** P gửi phản ánh về trẻ A với nội dung hợp lệ, gửi kèm `status = Resolved`.
- **Thì:** **201**; phản ánh ở trạng thái `New`, người gửi là P, trạng thái gửi kèm bị bỏ qua. Mỗi tài khoản Admin đang hoạt động nhận đúng một thông báo ghi họ tên P và trẻ A, không chép nội dung phản ánh; tài khoản Admin đã vô hiệu hóa không nhận. P xem danh sách phản ánh của trẻ A thấy phản ánh vừa gửi, không kèm người xử lý.
- **Truy vết:** FR-COMPLAINT-01, FR-NOTI-04 | BR-COMPLAINT-01, BR-NOTIFICATION-01 | UC-COMPLAINT-01 (A3), UC-NOTI-01 | NFR-SEC-11

### AC-COMPLAINT-02 — Phản ánh sai dữ liệu hoặc ngoài phạm vi bị từ chối
- **Cho trước:** Phụ huynh P liên kết với trẻ A, không liên kết với trẻ C.
- **Khi:** P gửi phản ánh (a) nội dung rỗng; (b) nội dung 2001 ký tự; (c) về trẻ C; P (d) xem danh sách phản ánh của trẻ C.
- **Thì:** (a), (b) **400**; (c), (d) **404**. Không phản ánh và không thông báo nào được tạo.
- **Truy vết:** FR-COMPLAINT-01 | BR-COMPLAINT-01, BR-SCOPE-01 | UC-COMPLAINT-01 (E1, E2) | NFR-SEC-11, NFR-SEC-14

### AC-COMPLAINT-03 — Ban giám hiệu xử lý phản ánh
- **Cho trước:** Admin đã xác thực; phản ánh R của phụ huynh P đang ở trạng thái `New`.
- **Khi:** Admin (a) chuyển R sang `InProgress`; (b) chuyển R sang `Resolved` không kèm kết quả; (c) chuyển R sang `Resolved` kèm kết quả; (d) chuyển R về `InProgress`; (e) xử lý một phản ánh không tồn tại.
- **Thì:** (a) **200**; (b) **400**, R giữ `InProgress`; (c) **200**, R có kết quả, người xử lý là Admin đó và có thời điểm xử lý xong; P nhận đúng một thông báo và xem danh sách thấy trạng thái đã xử lý cùng kết quả; (d) **409**, R giữ nguyên; (e) **404**.
- **Truy vết:** FR-COMPLAINT-02 | BR-COMPLAINT-02 | UC-COMPLAINT-02 (E1, E2, E3) | NFR-SEC-14

### AC-COMPLAINT-04 — Vai trò khác không xem hay xử lý phản ánh
- **Cho trước:** Giáo viên T chủ nhiệm lớp của trẻ A; trẻ A có phản ánh R nói về T; người dùng Kế toán và Y tế đã xác thực; P là phụ huynh của trẻ A.
- **Khi:** T (lặp lại với Kế toán, Y tế) gọi thẳng API xem danh sách phản ánh của Admin, xử lý R, và xem phản ánh của trẻ A; P gọi thẳng API xem danh sách phản ánh của Admin.
- **Thì:** Mọi yêu cầu trả **403**; không trả nội dung phản ánh nào.
- **Truy vết:** FR-COMPLAINT-01, FR-COMPLAINT-02 | BR-COMPLAINT-03 | UC-COMPLAINT-01, UC-COMPLAINT-02 | NFR-SEC-10, NFR-SEC-13

---

## 15. Tiêu chí Nghiệm thu Phi chức năng

Chỉ đưa vào những NFR kiểm chứng được qua hành vi quan sát được, không cần mục tiêu bằng số.

### AC-NFR-01 — Backend validate độc lập với frontend
- **Cho trước:** Dữ liệu được gửi thẳng lên API (Postman), bỏ qua validate của giao diện.
- **Khi:** Backend xử lý request.
- **Thì:** Backend tự validate dữ liệu và trả 400 với dữ liệu sai, bất kể frontend đã kiểm tra gì.
- **Truy vết:** NFR-SEC-02, NFR-SEC-14 | — | —

### AC-NFR-02 — Không lộ chi tiết lỗi nội bộ ra người dùng
- **Cho trước:** Xảy ra một lỗi nội bộ trong lúc xử lý request, hoặc request có JSON sai kiểu.
- **Khi:** Hệ thống phản hồi cho người dùng.
- **Thì:** Phản hồi không chứa chi tiết exception, stack trace, câu SQL hay tên class DTO; lỗi được xử lý nhất quán theo khuôn `ApiResponse<T>` (D38).
- **Truy vết:** NFR-SEC-03, NFR-SEC-18, NFR-SEC-21, NFR-DATA-02 | — | —

### AC-NFR-03 — Giao diện responsive trên các cỡ thiết bị
- **Cho trước:** Người dùng truy cập hệ thống từ một cỡ màn hình desktop hoặc di động phổ biến.
- **Khi:** Người dùng xem một trang.
- **Thì:** Giao diện vẫn dùng được ở cỡ màn hình đó.
- **Truy vết:** NFR-USE-01, NFR-COMPAT-01 | — | —

### AC-NFR-04 — Có trạng thái đang tải, lỗi và rỗng
- **Cho trước:** Một tính năng đang tải dữ liệu, đã gặp lỗi, hoặc không có dữ liệu để hiển thị.
- **Khi:** Người dùng xem tính năng đó.
- **Thì:** Hệ thống hiển thị đúng trạng thái đang tải, lỗi, hoặc rỗng tương ứng.
- **Truy vết:** NFR-USE-02 | — | —

### AC-NFR-05 — Truy cập dữ liệu giới hạn trong phạm vi được phép
- **Cho trước:** Một người dùng đã xác thực.
- **Khi:** Người dùng thử truy cập dữ liệu hoặc chức năng ngoài phạm vi cho phép với vai trò của mình.
- **Thì:** Hệ thống ngăn việc truy cập đó (403 nếu sai vai trò, 404 nếu ngoài phạm vi dữ liệu).
- **Truy vết:** NFR-SEC-01, NFR-SEC-05 | BR-AUTH-02, BR-SCOPE-04 | UC-AUTH-01

---

## 15b. Tiêu chí Nghiệm thu Bảo mật xuyên suốt

### AC-SEC-01 — Backend tự enforce, không dựa vào giao diện (Complete Mediation)
- **Cho trước:** Một chức năng mà giao diện không hiển thị cho vai trò Phụ huynh (ví dụ tạo hóa đơn).
- **Khi:** Dùng token Phụ huynh gọi thẳng API tạo hóa đơn bằng Postman.
- **Thì:** Hệ thống trả 403, không tạo hóa đơn. Lặp lại không kèm token → 401.
- **Truy vết:** FR-AUTH-02 | BR-AUTH-03 | UC-AUTH-01 (X-401, X-403) | NFR-SEC-07, NFR-SEC-10

### AC-SEC-02 — Người ghi nhận không nhận từ client
- **Cho trước:** Hai giáo viên T1, T2; trẻ thuộc lớp T1.
- **Khi:** T1 ghi điểm danh/sự cố/sức khỏe nhanh, request gửi kèm người ghi nhận là T2.
- **Thì:** Bản ghi lưu người ghi nhận là T1.
- **Truy vết:** FR-ATT-01, FR-INCIDENT-01, FR-HEALTH-01 | BR-AUTH-04 | UC-ATT-01 (A2), UC-HEALTH-01, UC-INCIDENT-01 | NFR-SEC-15, NFR-SEC-24

### AC-SEC-03 — Fail closed khi không xác định được phạm vi
- **Cho trước:** Một tài khoản vai trò Giáo viên chưa được gán làm chủ nhiệm lớp nào.
- **Khi:** Tài khoản đó gọi chức năng ghi điểm danh cho một trẻ bất kỳ.
- **Thì:** Hệ thống trả 404, không tạo bản ghi, không trả danh sách trẻ nào. Mọi lỗi phát sinh khi kiểm tra quyền dẫn tới từ chối (không bao giờ trả 200 kèm dữ liệu) và được ghi log.
- **Truy vết:** FR-ATT-01 | BR-AUTH-03, BR-SCOPE-02 | UC-ATT-01 (E3) | NFR-SEC-21

### AC-SEC-04 — Không phơi bày endpoint thừa ngoài Development
- **Cho trước:** Backend chạy ở môi trường khác Development.
- **Khi:** Truy cập `/swagger` và rà danh sách endpoint được đăng ký.
- **Thì:** `/swagger` không truy cập được; không có endpoint debug/test/seed nào; `POST /api/mock-bank/transfers` trả 404 (D57).
- **Truy vết:** — | — | — | NFR-SEC-22

### AC-SEC-05 — Không có secret trong repository
- **Cho trước:** Mã nguồn backend, frontend và các file cấu hình đã commit.
- **Khi:** Rà soát (review + tìm kiếm chuỗi) connection string có mật khẩu, `Jwt:Key`, Supabase service key.
- **Thì:** Không tìm thấy giá trị secret thật nào; backend chạy được khi secret được nạp từ user-secrets/biến môi trường; bundle frontend không chứa service key.
- **Truy vết:** — | — | — | NFR-SEC-20, NFR-DEPLOY-02

### AC-SEC-06 — Token chỉ chứa claim tối thiểu
- **Cho trước:** Một token vừa đăng nhập.
- **Khi:** Giải mã phần payload của token.
- **Thì:** Payload chỉ gồm `sub`, `role`, `tv`, `iss`, `aud`, `iat`, `jti`, `exp`; không có họ tên, email hay mật khẩu (D20).
- **Truy vết:** FR-AUTH-01 | — | UC-AUTH-01 | NFR-SEC-18

### AC-SEC-07 — CORS chỉ cho origin của frontend
- **Cho trước:** Backend đang chạy với cấu hình CORS.
- **Khi:** Gửi request có header `Origin` của một trang web khác.
- **Thì:** Phản hồi không có `Access-Control-Allow-Origin` cho origin đó.
- **Truy vết:** — | — | — | NFR-SEC-22

### AC-SEC-08 — Kiểm thử ma trận phân quyền phủ định
- **Cho trước:** Ma trận `user-roles.md` §7 và một tài khoản cho mỗi vai trò.
- **Khi:** Với **mỗi ô `–`** trong ma trận, dùng tài khoản của vai trò đó gọi thẳng chức năng tương ứng. Tối thiểu phải có: Admin gọi xem bản ghi điểm danh/sức khỏe/hóa đơn chi tiết; Kế toán gọi xem điểm danh và sức khỏe; Y tế gọi xem điểm danh và phân lớp; Giáo viên gọi tạo hóa đơn; Phụ huynh gọi ghi điểm danh.
- **Thì:** Mọi yêu cầu trả **403** và không thay đổi dữ liệu.
- **Truy vết:** FR-AUTH-02 | BR-AUTH-02, BR-SCOPE-03 | Mọi UC (X-403) | NFR-SEC-10, NFR-SEC-13

### AC-SEC-09 — Vô hiệu hóa tài khoản không làm mất người ghi nhận
- **Cho trước:** Giáo viên T đã ghi điểm danh, đón về, sức khỏe nhanh, sự cố, ảnh hoạt động.
- **Khi:** Admin vô hiệu hóa tài khoản T.
- **Thì:** Mọi bản ghi vẫn tồn tại và vẫn trỏ tới T là người ghi nhận/người tải lên.
- **Truy vết:** FR-USER-01 | BR-USER-03, BR-AUTH-04 | UC-USER-01 (E3) | NFR-SEC-24

### AC-SEC-10 — Log không chứa dữ liệu nhạy cảm
- **Cho trước:** Đã thực hiện đăng nhập thành công, đăng nhập sai, tạo tài khoản, gửi và xác nhận OTP và thanh toán hóa đơn.
- **Khi:** Rà log Serilog của các thao tác đó.
- **Thì:** Log không chứa mật khẩu, OTP, khóa HMAC, thông tin xác thực SMTP, token, `Jwt:Key`, connection string hay service key. Bảng `security_events` cũng không chứa các giá trị đó.
- **Truy vết:** — | — | — | NFR-SEC-04, NFR-LOG-02, NFR-SEC-20

### AC-SEC-11 — Database chặn giá trị sai kể cả khi không qua validator
- **Cho trước:** Kết nối trực tiếp tới database (không qua API).
- **Khi:** Chạy `INSERT`/`UPDATE` đặt `attendances.status = 'Late'`, `quick_health_statuses.mood = 'Sad'`, `temperature_celsius = 999`, `growth_measurements.weight_kg = -5`, hoặc thêm `payments` có cả `recorded_by_user_id` lẫn `bank_transaction_id` rỗng.
- **Thì:** Database từ chối từng lệnh vì vi phạm ràng buộc CHECK.
- **Truy vết:** — | BR-ATTENDANCE-05, BR-HEALTH-05 | — | NFR-SEC-26

### AC-SEC-12 — Biết đường dẫn file không mở được ảnh
- **Cho trước:** Giá trị `file_reference` của một ảnh hoạt động, lấy từ database.
- **Khi:** (a) Ghép đường dẫn công khai của bucket với `file_reference` đó và mở trên trình duyệt; (b) một phụ huynh **không** có con trong lớp đó gọi API xem ảnh hoạt động với id một trẻ của lớp đó.
- **Thì:** (a) bị từ chối vì bucket private; (b) trả 404. Chỉ người trong phạm vi mới nhận được URL ký, và URL đó hết hiệu lực sau 60 phút.
- **Truy vết:** FR-MEDIA-02 | BR-SCOPE-01, BR-MEDIA-02 | UC-MEDIA-02 (A2) | NFR-SEC-19

### AC-SEC-13 — Lưu lượng đi qua kênh mã hóa
- **Cho trước:** API đang chạy.
- **Khi:** Gửi một request bằng `http://` thay vì `https://`; kiểm tra connection string tới Supabase.
- **Thì:** Request bị chuyển hướng sang HTTPS; connection string không tắt SSL.
- **Truy vết:** — | — | — | NFR-SEC-27

### AC-SEC-14 — Response API mang hai header bảo mật
- **Cho trước:** Một endpoint bất kỳ của API.
- **Khi:** Gọi endpoint đó và đọc header của response.
- **Thì:** Có `X-Content-Type-Options: nosniff` và `X-Frame-Options: DENY`.
- **Truy vết:** — | — | — | NFR-SEC-28

### AC-SEC-15 — Sự kiện về tài khoản, liên kết phụ huynh và tiền được ghi lại
- **Cho trước:** Database trống bảng `security_events`.
- **Khi:** Thực hiện lần lượt: đăng nhập sai, đăng nhập đúng, đăng xuất, Admin đặt lại mật khẩu nhân sự, Phụ huynh hoàn tất khôi phục, Admin đổi vai trò một user, Admin vô hiệu hóa một tài khoản, Kế toán ghi nhận thanh toán cho một hóa đơn, Kế toán liên kết một phụ huynh với một trẻ rồi gỡ liên kết đó, webhook tự gạch nợ một hóa đơn.
- **Thì:** Mỗi thao tác sinh đúng một dòng trong `security_events` với `event_type` tương ứng, kèm thời điểm, và kèm người thực hiện với mọi thao tác trừ đăng nhập sai và tự gạch nợ. Không dòng nào chứa mật khẩu hay token. Không có endpoint nào sửa hay xóa được các dòng này.
- **Truy vết:** FR-AUTH-01, FR-AUTH-03, FR-USER-01, FR-USER-02, FR-TUITION-06, FR-TUITION-08, FR-STU-02 | BR-AUTH-07 | UC-AUTH-01, UC-AUTH-02, UC-USER-01, UC-USER-02, UC-TUITION-05, UC-TUITION-07, UC-STU-02 | NFR-SEC-24

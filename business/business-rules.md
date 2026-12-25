# Quy tắc Nghiệp vụ — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Tài liệu mô tả các quy tắc nghiệp vụ mà hệ thống phải tuân theo: ai được làm gì, trên dữ
liệu nào, trong điều kiện nào. Quy tắc nói **được phép gì**; việc thực thi luôn nằm ở
backend và được kiểm tra lại ở mỗi request (BR-AUTH-03). Ràng buộc ở database là lớp
phòng thủ bổ sung, không thay thế kiểm tra ở backend.

---

## 1. BR-AUTH — Xác thực & Truy cập

### BR-AUTH-01 — Bắt buộc xác thực
- **Quy tắc:** Mọi vai trò phải được xác thực trước khi truy cập bất kỳ chức năng riêng của vai trò nào. Đăng nhập, kích hoạt và khôi phục không cần phiên. Hai luồng sau xác minh bằng OTP (BR-AUTH-08). Riêng webhook nhận giao dịch ngân hàng không gắn với người dùng nào: nó được xác thực bằng chữ ký của ngân hàng thay vì tài khoản đăng nhập (BR-TUITION-15, D21 mục 2).
- **Áp dụng cho:** Tất cả vai trò.

### BR-AUTH-02 — Giới hạn truy cập theo vai trò
- **Quy tắc:** Người dùng chỉ được truy cập chức năng và dữ liệu gán cho vai trò của chính mình. Không được thực hiện hành động thuộc vai trò khác.
- **Áp dụng cho:** Tất cả vai trò.

### BR-AUTH-03 — Quyền được kiểm tra lại ở mọi thao tác
- **Quy tắc:** Mỗi thao tác đều được kiểm tra lại vai trò, trạng thái tài khoản và phạm vi dữ liệu tại thời điểm thực hiện, bất kể thao tác đến từ màn hình nào hay công cụ nào. Việc giao diện không hiển thị một chức năng **không** được coi là đã chặn chức năng đó. Khi không xác định được quyền thì từ chối.
- **Áp dụng cho:** Tất cả vai trò.

### BR-AUTH-04 — Người thực hiện là người đang đăng nhập
- **Quy tắc:** Người ghi nhận/người tải lên của một bản ghi (điểm danh, đón về, sức khỏe nhanh, số đo, sự cố, ảnh hoạt động), người ghi nhận thanh toán và người đối soát giao dịch ngân hàng (Kế toán), người xác nhận đồng ý khi đăng ký người đón và "con mình" của phụ huynh luôn được xác định từ tài khoản đang đăng nhập. Không ai được ghi nhận thay, hay khai báo mình là người khác. Khoản thu được tự động đối soát không có người ghi nhận; bằng chứng của nó là giao dịch ngân hàng (BR-TUITION-15).
- **Áp dụng cho:** Giáo viên, Y tế, Phụ huynh, Kế toán / Văn phòng.

### BR-AUTH-05 — Giới hạn số lần thử đăng nhập
- **Quy tắc:** Mỗi địa chỉ IP chỉ được gửi tối đa 5 yêu cầu đăng nhập trong một phút. Vượt ngưỡng thì yêu cầu bị từ chối tạm thời, kể cả khi lần thử đó nhập đúng mật khẩu.
- **Áp dụng cho:** Tất cả vai trò.
- **Ghi chú:** Hệ thống cố ý **không** khóa tài khoản sau nhiều lần sai. Khóa theo tài khoản cho phép người ngoài vô hiệu hóa tài khoản của nhân sự chỉ bằng cách biết email, tức là đánh vào tính sẵn sàng của hệ thống.

### BR-AUTH-06 — Đăng xuất chấm dứt phiên trên mọi thiết bị
- **Quy tắc:** Người dùng đăng xuất thì mọi token đang có hiệu lực của người đó ngừng dùng được ngay, trên mọi thiết bị. Ba thao tác của Admin cũng có hiệu lực tương tự với tài khoản bị tác động: đặt lại mật khẩu, đổi vai trò, vô hiệu hóa tài khoản.
- Chủ tài khoản đổi mật khẩu, khôi phục mật khẩu hoặc đổi email thành công cũng chấm dứt mọi phiên.
- **Áp dụng cho:** Tất cả vai trò.

### BR-AUTH-07 — Sự kiện về tài khoản, liên kết phụ huynh và tiền phải được ghi lại
- **Quy tắc:** Chín sự kiện sau được ghi lại kèm thời điểm, người thực hiện và đối tượng bị tác động: đăng nhập thành công, đăng nhập thất bại, đăng xuất, đổi vai trò, bật/tắt tài khoản, Admin đặt lại mật khẩu nhân sự, chủ tài khoản hoàn tất một thao tác tự xác minh (D50), hóa đơn chuyển sang đã thanh toán, Kế toán tạo hoặc gỡ liên kết phụ huynh–trẻ. Bản ghi đã tạo không sửa, không xóa.
- **Áp dụng cho:** Tất cả vai trò (hệ thống tự ghi, không phải thao tác của người dùng).
- **Ghi chú:** Đây **không** phải audit log tổng quát. Việc tạo và sửa biểu phí, thực đơn, hồ sơ trẻ, hồ sơ giáo viên không được ghi vết.

### BR-AUTH-08 — Quyền sở hữu tài khoản phụ huynh
- **Quy tắc:** Không tự đăng ký. Admin tạo lời mời theo email duy nhất. Chờ kích hoạt thì chưa đăng nhập hay liên kết trẻ được. Chỉ chủ hộp thư đặt mật khẩu qua OTP kích hoạt. Khi quên, chỉ OTP khôi phục gửi tới email đã xác minh mới cho đặt lại. Khi có phiên, đổi mật khẩu cần mật khẩu hiện tại, đổi email cần thêm xác minh cả hai hộp thư.
- **Áp dụng cho:** Tài khoản tự quản theo D20. Không chuyển quyền đặt mật khẩu về Admin khi đổi vai trò. Mở lại tài khoản chưa kích hoạt vẫn phải xác minh. Không tiết lộ email có tồn tại khi yêu cầu khôi phục.
- **Giới hạn:** OTP đúng mục đích, còn hạn, dùng một lần. Áp dụng D54 cho cả gửi lại và thử mã.


---

## 2. BR-SCOPE — Phạm vi dữ liệu

### BR-SCOPE-01 — Phụ huynh chỉ thao tác trên dữ liệu con mình
- **Quy tắc:** Phụ huynh chỉ được xem lịch sử điểm danh, xem lưu ý sức khỏe, bản ghi sức khỏe nhanh và số đo tăng trưởng, xem thành phần gây dị ứng và cảnh báo dị ứng, xem sự cố và ảnh sự cố, xem ảnh hoạt động, xem hóa đơn, quản lý người đón — của **trẻ có liên kết với mình** (`child_guardians`). Ảnh hoạt động giới hạn ở lớp mà các trẻ đó đang thuộc. Thông báo chỉ là thông báo gửi cho chính mình. Thực đơn tuần là ngoại lệ duy nhất, xem được không qua phạm vi này (BR-MENU-02).
- **Áp dụng cho:** Phụ huynh.

### BR-SCOPE-02 — Giáo viên chỉ thao tác trên trẻ lớp mình
- **Quy tắc:** Mọi thao tác của giáo viên — điểm danh vào lớp, xem lịch sử điểm danh, đón về, xem thông tin người đón, sức khỏe nhanh, xem lưu ý sức khỏe và cảnh báo dị ứng, xác nhận cảnh báo dị ứng, liên hệ người đón khi trẻ vắng không phép, sự cố và ảnh sự cố, ảnh hoạt động — chỉ áp dụng cho trẻ/lớp mà giáo viên phụ trách: là giáo viên chủ nhiệm hoặc giáo viên phụ của lớp đó (BR-CLASS-04). Giáo viên chưa được gán lớp không thao tác được với trẻ nào.
- **Áp dụng cho:** Giáo viên.

### BR-SCOPE-03 — Không xem chéo dữ liệu giữa các vai trò
- **Quy tắc:** Admin chỉ xem số liệu tổng hợp, không xem bản ghi chi tiết của trẻ, điểm danh, sức khỏe, học phí; ngoại lệ là họ tên, ngày sinh và lớp hiện tại của trẻ khi xếp lớp (FR-CLASS-01), phản ánh của phụ huynh khi xử lý phản ánh (BR-COMPLAINT-02), và họ tên, lớp, các lần liên hệ của trẻ vắng không phép cần xử lý trong ngày (BR-ATTENDANCE-08). Kế toán không xem điểm danh, sức khỏe, kể cả lưu ý sức khỏe trong hồ sơ trẻ. Y tế không xem điểm danh, phân lớp. Admin, Kế toán, Y tế không xem thông tin người đón (BR-PICKUP-09).
- **Áp dụng cho:** Admin, Kế toán, Y tế.

### BR-SCOPE-04 — Cách từ chối
- **Quy tắc:** Sai vai trò → từ chối với mã **403**. Đúng vai trò nhưng tài nguyên nằm ngoài phạm vi (hoặc không tồn tại) → **404**, để không xác nhận rằng bản ghi của người khác có tồn tại.
- **Áp dụng cho:** Tất cả vai trò.

---

## 3. BR-USER — Quản lý người dùng

### BR-USER-01 — Tài khoản gắn với một vai trò
- **Quy tắc:** Mọi tài khoản người dùng phải gắn với một trong 5 vai trò đã định nghĩa. Không có vai trò mặc định — vai trò phải được chọn tường minh khi tạo tài khoản.
- **Áp dụng cho:** Admin / Ban giám hiệu (quản lý tài khoản); tất cả vai trò (sở hữu tài khoản).

### BR-USER-02 — Chỉ Admin được quản lý tài khoản và phân quyền
- **Quy tắc:** Chỉ Admin / Ban giám hiệu được quản lý tài khoản người dùng và đổi vai trò của người dùng.
- Admin chỉ quản lý thông tin và trạng thái trong giới hạn BR-AUTH-08. Không đặt mật khẩu hay thay địa chỉ nhận mã của tài khoản tự quản.
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-USER-03 — Chỉ vô hiệu hóa, có hiệu lực ngay
- **Quy tắc:** Tài khoản không bị xóa cứng, chỉ bị vô hiệu hóa. Tài khoản bị vô hiệu hóa không dùng được hệ thống kể từ thao tác kế tiếp, kể cả khi còn phiên đăng nhập cũ. Dữ liệu người đó đã ghi nhận vẫn được giữ nguyên. Admin mở lại được tài khoản đã bị vô hiệu hóa; người dùng phải đăng nhập lại, phiên cũ không dùng lại được.
- **Áp dụng cho:** Admin / Ban giám hiệu; tất cả vai trò (bị ảnh hưởng).

### BR-USER-04 — "Quản lý quyền" là đổi vai trò, có hiệu lực ngay
- **Quy tắc:** "Quản lý quyền" chỉ là đổi vai trò của một người dùng sang một trong 5 vai trò cố định; không có quyền tùy biến theo từng người. Người bị đổi vai trò mất quyền của vai trò cũ kể từ thao tác kế tiếp. Dữ liệu gắn với vai trò cũ được giữ nguyên nhưng không còn cho quyền nào.
- Giữ cờ khóa khi đổi vai trò. Chặn đổi vai trò khi chờ kích hoạt. Chuyển sang Phụ huynh lần đầu phải kích hoạt theo D20.
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-USER-05 — Luôn còn ít nhất một Admin đang hoạt động
- **Quy tắc:** Admin không vô hiệu hóa và không đổi vai trò của chính tài khoản mình. Không thao tác nào được làm hệ thống không còn tài khoản Admin đang hoạt động. Vi phạm → từ chối (409), tài khoản giữ nguyên.
- **Áp dụng cho:** Admin / Ban giám hiệu.

---

## 4. BR-CLASS — Quản lý lớp

### BR-CLASS-01 — Phân lớp theo khối tuổi
- **Quy tắc:** Trường có đúng 3 khối cố định theo nhóm tuổi: Mầm (36–48 tháng), Chồi (48–60 tháng), Lá (60–72 tháng). Mỗi lớp thuộc đúng một khối và lấy khoảng tuổi của khối; một khối có nhiều lớp (D39 mục 3). Không tạo, sửa hay bỏ khối.
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-CLASS-02 — Phải có hồ sơ nhập học trước khi phân lớp
- **Quy tắc:** Trẻ phải có hồ sơ nhập học trước khi được xếp vào lớp.
- **Áp dụng cho:** Admin / Ban giám hiệu, Kế toán / Văn phòng.

### BR-CLASS-03 — Lớp phải khớp độ tuổi của trẻ
- **Quy tắc:** Trẻ chỉ được xếp vào lớp thuộc khối có khoảng tuổi (tính theo tháng) chứa tuổi của trẻ. Khoảng tuổi tính nửa mở: tuổi không nhỏ hơn cận dưới và nhỏ hơn cận trên, nên trẻ ở đúng mốc 48 hoặc 60 tháng thuộc khối lớn hơn (D39 mục 3). Xếp sai nhóm tuổi bị từ chối. Tuổi là số tháng tròn tính từ ngày sinh đã lưu, không từ giá trị tuổi client gửi. Không xếp được trẻ vào lớp đã lưu trữ (BR-CLASS-05). Xếp nhiều trẻ vào một lớp trong một lần gửi theo nguyên tắc tất cả hoặc không: một trẻ sai tuổi hoặc lớp không đủ chỗ cho cả lô thì không trẻ nào được xếp (D39 mục 21).
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-CLASS-04 — Lớp có giáo viên chủ nhiệm và giáo viên phụ
- **Quy tắc:** Mỗi lớp có tối đa một giáo viên chủ nhiệm và có thể có thêm giáo viên phụ. Giáo viên phụ làm được mọi thao tác của giáo viên với trẻ lớp đó như giáo viên chủ nhiệm (BR-SCOPE-02). Một giáo viên không vừa là giáo viên chủ nhiệm vừa là giáo viên phụ của cùng một lớp. Chỉ Admin phân công; giáo viên bị gỡ khỏi lớp mất quyền với trẻ lớp đó ngay ở request kế tiếp.
- **Áp dụng cho:** Admin / Ban giám hiệu (phân công); Giáo viên (bị ảnh hưởng).

### BR-CLASS-05 — Lớp do Admin tạo, chỉ lưu trữ, không xóa
- **Quy tắc:** Chỉ Admin tạo lớp trong một khối, đổi tên lớp và lưu trữ lớp. Tên lớp không trùng tên lớp nào khác, kể cả lớp đã lưu trữ, so không phân biệt hoa thường. Chỉ đổi khối khi lớp chưa có trẻ. Lớp không bị xóa; lưu trữ là một chiều và chỉ làm được khi lớp không còn trẻ. Lưu trữ gỡ giáo viên chủ nhiệm và mọi giáo viên phụ của lớp; sau đó lớp không còn ở danh sách xếp lớp, phân công và dashboard, và không thao tác nào trên lớp được chấp nhận. Ảnh hoạt động của lớp được giữ nguyên (D39 mục 3). Vi phạm → từ chối (409), lớp giữ nguyên.
- **Áp dụng cho:** Admin / Ban giám hiệu; Giáo viên (mất phân công khi lớp bị lưu trữ).

### BR-CLASS-06 — Sĩ số tối thiểu và tối đa của lớp
- **Quy tắc:** Mỗi lớp có thể có sĩ số tối thiểu và sĩ số tối đa do Admin đặt riêng; để trống là không giới hạn, khi đặt cả hai thì tối thiểu không lớn hơn tối đa và cả hai từ 1 trở lên. Lớp đã đủ sĩ số tối đa thì không xếp thêm trẻ, kể cả khi hai Admin xếp cùng lúc. Không hạ sĩ số tối đa xuống dưới số trẻ đang có. Lớp có ít trẻ hơn sĩ số tối thiểu chỉ hiện cảnh báo, không chặn xếp, chuyển hay gỡ trẻ (D39 mục 3). Vi phạm sĩ số tối đa → từ chối (409), dữ liệu giữ nguyên.
- **Áp dụng cho:** Admin / Ban giám hiệu.

---

## 5. BR-STUDENT — Quản lý trẻ

### BR-STUDENT-01 — Hồ sơ nhập học do Kế toán quản lý
- **Quy tắc:** Chỉ Kế toán / Văn phòng được tạo và duy trì hồ sơ nhập học của trẻ (họ tên, ngày sinh, ngày nhập học). Lưu ý sức khỏe trong hồ sơ do Y tế ghi (BR-HEALTH-07); Kế toán không xem, không sửa phần này. Hồ sơ không bị xóa (D40 mục 1).
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-STUDENT-02 — Phải có hồ sơ nhập học mới được phân lớp và điểm danh
- **Quy tắc:** Hồ sơ nhập học của trẻ phải tồn tại trước khi trẻ được xếp lớp hoặc được ghi nhận điểm danh vào lớp.
- **Áp dụng cho:** Kế toán / Văn phòng, Admin / Ban giám hiệu, Giáo viên.

### BR-STUDENT-03 — Liên kết phụ huynh–trẻ do Kế toán quản lý
- **Quy tắc:** Chỉ Kế toán / Văn phòng tạo và gỡ liên kết giữa tài khoản Phụ huynh và hồ sơ trẻ. Chỉ sau khi kích hoạt mới liên kết được tài khoản vai trò Phụ huynh đang hoạt động; không liên kết trùng. Gỡ liên kết thì phụ huynh mất quyền xem trẻ đó ngay từ thao tác kế tiếp; dữ liệu của trẻ giữ nguyên. Mỗi lần tạo hay gỡ liên kết đều được ghi lại (BR-AUTH-07).
- **Áp dụng cho:** Kế toán / Văn phòng.

---

## 6. BR-TEACHER — Quản lý giáo viên

### BR-TEACHER-01 — Hồ sơ giáo viên do Kế toán quản lý
- **Quy tắc:** Chỉ Kế toán / Văn phòng được lập và xem hồ sơ giáo viên. Hồ sơ không sửa, không xóa (D40 mục 1).
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TEACHER-02 — Phải có hồ sơ giáo viên mới phân công được lớp
- **Quy tắc:** Hồ sơ giáo viên phải tồn tại trước khi được dùng để phân công lớp.
- **Áp dụng cho:** Kế toán / Văn phòng, Admin / Ban giám hiệu.

---

## 7. BR-ATTENDANCE — Điểm danh

### BR-ATTENDANCE-01 — Giáo viên là người ghi nhận điểm danh vào lớp
- **Quy tắc:** Chỉ Giáo viên được **tạo** bản ghi điểm danh vào lớp của trẻ.
- **Áp dụng cho:** Giáo viên.

### BR-ATTENDANCE-02 — Điểm danh đòi hỏi đã nhập học và đã được phân lớp
- **Quy tắc:** Trẻ phải có hồ sơ nhập học và đã được xếp vào lớp của giáo viên đó thì mới ghi nhận được điểm danh vào lớp.
- **Áp dụng cho:** Giáo viên.

### BR-ATTENDANCE-03 — Lịch sử điểm danh giới hạn theo phạm vi của người xem
- **Quy tắc:** Phụ huynh chỉ được xem lịch sử điểm danh của (các) con mình đã liên kết. Giáo viên chỉ được xem lịch sử điểm danh của trẻ thuộc lớp mình phụ trách. Cả hai đều chỉ đọc, không sửa được bản ghi đã có.
- **Áp dụng cho:** Phụ huynh, Giáo viên.

### BR-ATTENDANCE-04 — Mỗi trẻ một bản điểm danh mỗi ngày, không ghi đè
- **Quy tắc:** Mỗi trẻ chỉ có một bản ghi điểm danh cho một ngày. Ghi nhận lần thứ hai cho cùng trẻ cùng ngày bị từ chối, không ghi đè bản ghi đã có. Bản ghi đã tạo không sửa được (vai trò chỉ có mức "Tạo").
- **Áp dụng cho:** Giáo viên.

### BR-ATTENDANCE-05 — Trạng thái điểm danh chỉ gồm 3 giá trị
- **Quy tắc:** Trạng thái điểm danh chỉ là `Present`, `AbsentExcused` hoặc `AbsentUnexcused`. Giá trị khác bị từ chối ở backend, và bị chặn thêm một lần nữa bằng ràng buộc CHECK ở database.
- **Áp dụng cho:** Giáo viên.

### BR-ATTENDANCE-06 — Chỉ điểm danh cho ngày hôm nay
- **Quy tắc:** Ngày điểm danh là ngày hiện tại theo giờ Việt Nam và giờ ghi nhận là giờ server, đều do hệ thống đặt. Giáo viên không chọn được ngày khác; ngày nào quên điểm danh thì không ghi bù được. Điểm danh cả lớp trong một lần gửi theo đúng các quy tắc này cho từng trẻ; trẻ đã điểm danh hôm nay thì bỏ qua, trẻ ngoài lớp mình làm cả lần gửi bị từ chối (D39 mục 21).
- **Áp dụng cho:** Giáo viên.

### BR-ATTENDANCE-07 — Vắng không phép phải được liên hệ trong ngày
- **Quy tắc:** Trẻ bị điểm danh vắng không phép thì phụ huynh của trẻ nhận thông báo ngay. Giáo viên chủ nhiệm hoặc giáo viên phụ của lớp gọi người đón chính trước, rồi người dự phòng, và ghi kết quả từng lần gọi: liên lạc được (kèm ghi chú) hoặc không liên lạc được. Chỉ ghi được cho bản điểm danh vắng không phép của hôm nay; lần ghi không sửa, không xóa; trạng thái điểm danh không đổi (D39 mục 20).
- **Áp dụng cho:** Giáo viên.

### BR-ATTENDANCE-08 — Không liên lạc được thì báo Ban giám hiệu
- **Quy tắc:** Giáo viên ghi "không liên lạc được" thì mọi Admin đang hoạt động nhận thông báo ngay. Admin xem danh sách cần xử lý của hôm nay, gồm trẻ vắng không phép có kết quả sau cùng là không liên lạc được, và từ 10:00 giờ Việt Nam thêm trẻ vắng không phép chưa có lần liên hệ nào. Danh sách chỉ có họ tên trẻ, lớp và các lần liên hệ; Admin chỉ xem (D39 mục 20).
- **Áp dụng cho:** Admin / Ban giám hiệu.

---

## 8. BR-PICKUP — Đón trả trẻ

### BR-PICKUP-01 — Giáo viên là người ghi nhận điểm danh đón về
- **Quy tắc:** Chỉ Giáo viên được ghi nhận điểm danh đón về cho một trẻ.
- **Áp dụng cho:** Giáo viên.

### BR-PICKUP-02 — Chỉ người đón đã đăng ký được nhận trẻ trực tiếp
- **Quy tắc:** Mỗi trẻ có đúng một người đón chính và tối đa một người dự phòng. Giáo viên chỉ giao trẻ trực tiếp cho một trong hai người này, sau khi so khuôn mặt với ảnh đã đăng ký (và số CCCD khi cần). Phụ huynh có tài khoản cũng phải là một trong hai người này mới được nhận trẻ trực tiếp.
- **Áp dụng cho:** Giáo viên, Phụ huynh.

### BR-PICKUP-03 — Người đón do Phụ huynh đăng ký
- **Quy tắc:** Chỉ Phụ huynh được đăng ký và thay người đón chính, người dự phòng của con mình (BR-SCOPE-01). Phải có người đón chính trước mới thêm được người dự phòng.
- **Áp dụng cho:** Phụ huynh.

### BR-PICKUP-04 — Người đón phải thuộc đúng trẻ đó
- **Quy tắc:** Khi ghi nhận đón về, người đón được chọn — hoặc người xác nhận qua điện thoại — phải là người đã được đăng ký **cho chính trẻ đang được đón**. Người đã đăng ký cho một trẻ khác (kể cả anh chị em) không được dùng để hợp thức hóa việc đón trẻ này.
- **Áp dụng cho:** Giáo viên.

### BR-PICKUP-05 — Người đến đón không khớp thì gọi xác minh theo thứ tự ưu tiên
- **Quy tắc:** Người đến đón không khớp người đón chính hay người dự phòng thì giáo viên gọi người đón chính trước; người chính không nghe máy thì gọi người dự phòng. Một trong hai xác nhận thì giáo viên giao trẻ và ghi nhận là "đã xác nhận qua điện thoại", kèm họ tên người đến đón và người đã xác nhận. Không ai xác nhận thì **không giao trẻ và không tạo** bản ghi đón về. Trẻ chưa có người đón chính thì hệ thống từ chối ghi nhận đón về.
- **Áp dụng cho:** Giáo viên.

### BR-PICKUP-06 — Mỗi bản điểm danh chỉ có một lần đón về
- **Quy tắc:** Đón về gắn với bản điểm danh trong ngày của trẻ; mỗi bản điểm danh chỉ có một bản ghi đón về. Ghi nhận lần thứ hai bị từ chối.
- **Áp dụng cho:** Giáo viên.

### BR-PICKUP-07 — Người đón chính không xóa được; lịch sử đón không đổi theo
- **Quy tắc:** Người đón chính không xóa được, chỉ thay thông tin, để trẻ luôn có người đón. Người dự phòng xóa được. Bản ghi đón lưu họ tên người đón tại thời điểm đón, nên thay hay xóa người đón đã đăng ký không làm đổi bằng chứng ai đã đón trẻ.
- **Áp dụng cho:** Phụ huynh.

### BR-PICKUP-08 — Thông tin người đón đầy đủ và hợp lệ
- **Quy tắc:** Mỗi người đón có đủ họ tên, mối liên hệ với trẻ, số điện thoại (10 chữ số, bắt đầu bằng 0), số CCCD (12 chữ số) và đúng một ảnh khuôn mặt (JPEG/PNG, tối đa 5 MB). Thiếu hoặc sai bất kỳ thông tin nào thì không lưu, kể cả ảnh. Người dự phòng không được trùng số CCCD với người đón chính.
- **Áp dụng cho:** Phụ huynh.

### BR-PICKUP-09 — Thông tin định danh người đón chỉ người cần mới xem được
- **Quy tắc:** Số điện thoại, số CCCD và ảnh khuôn mặt của người đón chỉ phụ huynh của trẻ và giáo viên phụ trách lớp của trẻ (chủ nhiệm hoặc giáo viên phụ) xem được. Admin, Kế toán, Y tế không xem. Ảnh khuôn mặt chỉ mở qua đường dẫn có chữ ký do backend cấp sau khi kiểm phạm vi. Ảnh cũ bị xóa khỏi nơi lưu trữ khi phụ huynh thay ảnh, thay người hay xóa người dự phòng.
- **Áp dụng cho:** Phụ huynh, Giáo viên.

### BR-PICKUP-10 — Phải có xác nhận đồng ý trước khi lưu thông tin người đón
- **Quy tắc:** Mỗi lần thêm hoặc sửa người đón, phụ huynh phải đánh dấu ô xác nhận rằng người được đăng ký (hoặc chính mình, nếu tự đăng ký) đồng ý cung cấp họ tên, số điện thoại, số CCCD và ảnh khuôn mặt để nhà trường xác minh khi đón trẻ. Không xác nhận thì không lưu gì. Hệ thống ghi lại ai đã xác nhận và vào lúc nào; hai giá trị này do hệ thống tự xác định.
- **Áp dụng cho:** Phụ huynh.

### BR-PICKUP-11 — Chỉ ghi đón về cho trẻ có mặt
- **Quy tắc:** Đón về chỉ ghi nhận được cho trẻ có bản điểm danh hôm nay với trạng thái có mặt (`Present`). Trẻ vắng có phép hay không phép → từ chối (409).
- **Áp dụng cho:** Giáo viên.

---

## 9. BR-HEALTH — Quản lý sức khỏe

### BR-HEALTH-01 — Giáo viên ghi nhận tình trạng sức khỏe nhanh
- **Quy tắc:** Chỉ Giáo viên được **tạo** bản ghi tình trạng sức khỏe nhanh cho trẻ (lớp mình — BR-SCOPE-02). Giáo viên ghi được cho nhiều trẻ trong một lần gửi; mỗi trẻ vẫn là một bản ghi đủ trường bắt buộc, một dòng sai hoặc một trẻ ngoài lớp mình làm cả lần gửi bị từ chối (D39 mục 21).
- **Áp dụng cho:** Giáo viên.

### BR-HEALTH-02 — Y tế ghi nhận chỉ số tăng trưởng
- **Quy tắc:** Chỉ Y tế được **tạo** số đo chiều cao và cân nặng của trẻ.
- **Áp dụng cho:** Y tế.

### BR-HEALTH-03 — Bản ghi sức khỏe gắn với một trẻ cụ thể
- **Quy tắc:** Bản ghi sức khỏe nhanh và số đo tăng trưởng phải gắn với đúng trẻ mà nó mô tả.
- **Áp dụng cho:** Giáo viên, Y tế.

### BR-HEALTH-04 — Y tế xem lịch sử sức khỏe/sự cố toàn trường
- **Quy tắc:** Y tế xem lại lịch sử sự cố và vấn đề sức khỏe của bất kỳ trẻ nào trong trường. Lịch sử gộp sự cố, số đo tăng trưởng và sức khỏe nhanh. Y tế xem được cả ảnh sự cố, qua đường dẫn có chữ ký do backend cấp khi mở từng sự cố. Admin, Kế toán và Giáo viên không xem lịch sử này.
- **Áp dụng cho:** Y tế.

### BR-HEALTH-05 — Giá trị hợp lệ của bản ghi sức khỏe
- **Quy tắc:** `mood` chỉ nhận `Happy`, `Normal`, `Tired`, `Fussy`; `notes` bắt buộc, tối đa 1000 ký tự; nhiệt độ tùy chọn. Mỗi lần đo tăng trưởng phải có ít nhất chiều cao hoặc cân nặng. Miền giá trị: nhiệt độ 30–45 °C, chiều cao lớn hơn 0 và không quá 200 cm, cân nặng lớn hơn 0 và không quá 100 kg; chiều cao, cân nặng tối đa 2 chữ số thập phân. Giá trị ngoài các điều kiện này bị từ chối ở backend và bị chặn thêm một lần nữa bằng ràng buộc CHECK ở database.
- **Áp dụng cho:** Giáo viên, Y tế.
- **Ghi chú:** Miền giá trị trên là **giới hạn an toàn** chống dữ liệu nhập nhầm, không phải ngưỡng y tế. Hệ thống không cảnh báo theo chuẩn tăng trưởng.

### BR-HEALTH-06 — Phụ huynh xem sức khỏe của con
- **Quy tắc:** Phụ huynh xem được lưu ý sức khỏe, bản ghi sức khỏe nhanh và số đo chiều cao/cân nặng của trẻ có liên kết với mình (BR-SCOPE-01), ở dạng chỉ đọc. Phụ huynh không tạo, không sửa các dữ liệu này và không xem dữ liệu sức khỏe của trẻ khác. Lưu ý sức khỏe sai hoặc thiếu thì phụ huynh báo Y tế để Y tế sửa.
- **Áp dụng cho:** Phụ huynh.

### BR-HEALTH-07 — Y tế ghi lưu ý sức khỏe của trẻ
- **Quy tắc:** Chỉ Y tế được ghi và sửa lưu ý sức khỏe của trẻ — dị ứng (thức ăn, thuốc), bệnh nền và những điều cần chú ý khi chăm sóc — theo thông tin phụ huynh cung cấp. Lưu ý là văn bản tự do, cho phép rỗng, tối đa 1000 ký tự; trẻ không còn lưu ý thì Y tế xóa trắng nội dung.
- **Áp dụng cho:** Y tế.
- **Ghi chú:** Hệ thống không đối chiếu văn bản lưu ý với thực đơn tuần; chỉ thành phần gây dị ứng trong danh mục (BR-HEALTH-09) mới được đối chiếu.

### BR-HEALTH-08 — Giáo viên thấy lưu ý sức khỏe của trẻ lớp mình
- **Quy tắc:** Giáo viên xem được lưu ý sức khỏe của trẻ lớp mình (BR-SCOPE-02) ngay trong danh sách trẻ của lớp, ở dạng chỉ đọc. Giáo viên không sửa lưu ý và không vì thế mà xem được lịch sử sức khỏe gộp (BR-HEALTH-04).
- **Áp dụng cho:** Giáo viên.

### BR-HEALTH-09 — Y tế ghi thành phần gây dị ứng của trẻ theo danh mục
- **Quy tắc:** Chỉ Y tế ghi danh sách thành phần gây dị ứng của trẻ, chọn trong danh mục chung, theo thông tin phụ huynh cung cấp; gửi lại toàn bộ danh sách mỗi lần sửa, rỗng là bỏ hết. Danh mục có sẵn 10 thành phần phổ biến; thành phần chưa có thì Y tế hoặc Kế toán thêm vào danh mục dưới mục "Khác", tên không trùng mục đã có (không phân biệt hoa thường). Không sửa hay xóa được mục nào của danh mục. Giáo viên xem thành phần gây dị ứng của trẻ lớp mình, phụ huynh xem của con mình để kiểm lại; Kế toán và Admin không xem (D39 mục 19).
- **Áp dụng cho:** Y tế; Giáo viên, Phụ huynh (xem).

### BR-HEALTH-10 — Cảnh báo dị ứng và giáo viên xác nhận trước bữa ăn
- **Quy tắc:** Trẻ có thành phần gây dị ứng trùng với thành phần gây dị ứng của món trong ngày thì có cảnh báo dị ứng của ngày đó. Giáo viên chủ nhiệm hoặc giáo viên phụ xác nhận từng trẻ bị cảnh báo trong ngày hôm nay; mỗi lần xác nhận lưu người xác nhận, thời điểm và thành phần gây dị ứng trùng, không sửa, không xóa. Thực đơn của ngày bị sửa sau lần xác nhận gần nhất, hoặc lần đó không gồm đủ các thành phần gây dị ứng đang trùng (Y tế thêm thành phần gây dị ứng cho trẻ sau khi xác nhận), thì cảnh báo về chưa xác nhận. Xác nhận cho trẻ không có cảnh báo bị từ chối (409) (D39 mục 19).
- **Áp dụng cho:** Giáo viên; Y tế (xem cảnh báo toàn trường).

---

## 10. BR-INCIDENT — Quản lý sự cố

### BR-INCIDENT-01 — Giáo viên là người ghi nhận sự cố
- **Quy tắc:** Chỉ Giáo viên được tạo bản ghi sự cố/tai nạn (trẻ lớp mình — BR-SCOPE-02).
- **Áp dụng cho:** Giáo viên.

### BR-INCIDENT-02 — Bản ghi sự cố gắn với một trẻ cụ thể
- **Quy tắc:** Bản ghi sự cố phải gắn với trẻ liên quan, có thời điểm xảy ra và mô tả. Thời điểm xảy ra do giáo viên nhập, ghi rõ múi giờ, không sau thời điểm hiện tại; mô tả tối đa 1000 ký tự (D39 mục 17).
- **Áp dụng cho:** Giáo viên.

### BR-INCIDENT-03 — Đính kèm ảnh sự cố là tùy chọn
- **Quy tắc:** Giáo viên có thể đính kèm một hoặc nhiều ảnh vào bản ghi sự cố; việc đính kèm không bắt buộc.
- **Áp dụng cho:** Giáo viên.

### BR-INCIDENT-04 — Sự cố trở thành một phần lịch sử sức khỏe của trẻ
- **Quy tắc:** Bản ghi sự cố trở thành một phần lịch sử sự cố của trẻ; Y tế xem được trên toàn trường, kể cả ảnh sự cố, và được thông báo khi có sự cố mới (BR-NOTIFICATION-01), phụ huynh của trẻ xem được bản ghi của con mình.
- **Áp dụng cho:** Giáo viên (tạo), Y tế và Phụ huynh (xem).

### BR-INCIDENT-05 — Giới hạn ảnh upload
- **Quy tắc:** Mỗi lần đính kèm tối đa 5 ảnh, mỗi ảnh tối đa 5 MB, chỉ JPEG hoặc PNG. Vi phạm bất kỳ điều kiện nào thì cả lần upload bị từ chối và không file nào được lưu.
- **Áp dụng cho:** Giáo viên.

### BR-INCIDENT-06 — Phụ huynh xem sự cố của con
- **Quy tắc:** Phụ huynh xem được bản ghi sự cố và ảnh sự cố của trẻ có liên kết với mình (BR-SCOPE-01), ở dạng chỉ đọc. Ảnh sự cố chỉ mở được qua đường dẫn có chữ ký do backend cấp sau khi kiểm phạm vi, không mở được bằng cách biết đường dẫn file.
- **Áp dụng cho:** Phụ huynh.

### BR-INCIDENT-07 — Ghi sự cố không thay thế xử lý khẩn cấp
- **Quy tắc:** Hệ thống chỉ ghi nhận và thông báo. Khi trẻ bị dị ứng cấp, ngộ độc hay tai nạn, việc sơ cứu, gọi cấp cứu và gọi điện cho phụ huynh làm theo quy trình của nhà trường, bên ngoài hệ thống; giáo viên ghi sự cố sau khi đã xử lý. Một sự việc ảnh hưởng nhiều trẻ được ghi thành một sự cố cho mỗi trẻ.
- **Áp dụng cho:** Giáo viên.
- **Ghi chú:** Thông báo trong ứng dụng không có trạng thái đã đọc (D25), nên không dùng được để xác nhận rằng phụ huynh hay Y tế đã biết chuyện.

---

## 11. BR-MEDIA — Ảnh hoạt động

### BR-MEDIA-01 — Giáo viên chia sẻ ảnh hoạt động theo nhóm/lớp
- **Quy tắc:** Giáo viên chia sẻ ảnh hoạt động trong phạm vi một nhóm hoặc lớp cụ thể.
- **Áp dụng cho:** Giáo viên.

### BR-MEDIA-02 — Phụ huynh chỉ xem ảnh của lớp con mình
- **Quy tắc:** Phụ huynh chỉ xem ảnh hoạt động gắn với lớp mà con mình đang thuộc; không xem được ảnh của lớp khác.
- **Áp dụng cho:** Phụ huynh.
- **Ghi chú:** Bucket lưu ảnh đặt private. Mỗi lượt xem đi qua API: backend kiểm tra phạm vi rồi cấp một đường dẫn có chữ ký, hết hiệu lực sau 60 phút. Biết đường dẫn file không mở được ảnh.

### BR-MEDIA-03 — Giáo viên chỉ chia sẻ cho lớp mình, trong giới hạn upload
- **Quy tắc:** Giáo viên chỉ chia sẻ ảnh hoạt động cho lớp mình phụ trách, với cùng giới hạn upload như BR-INCIDENT-05. Chỉ ảnh, không video.
- **Áp dụng cho:** Giáo viên.

---

## 12. BR-TUITION — Học phí & Thanh toán

### BR-TUITION-01 — Kế toán quản lý biểu phí học
- **Quy tắc:** Chỉ Kế toán / Văn phòng quản lý thông tin biểu phí học.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-02 — Kế toán quản lý hóa đơn
- **Quy tắc:** Chỉ Kế toán / Văn phòng quản lý hóa đơn (Tạo + Sửa + Xem, không Xóa).
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-03 — Hóa đơn được sinh từ thông tin biểu phí
- **Quy tắc:** Hóa đơn được sinh ra dựa trên thông tin biểu phí học: số tiền và mô tả lấy mặc định từ biểu phí rồi chép vào hóa đơn, Kế toán ghi kỳ thu vào mô tả. Sửa biểu phí sau đó không làm đổi hóa đơn đã lập (D39 mục 4).
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-04 — Phụ huynh chỉ xem hóa đơn của con mình
- **Quy tắc:** Phụ huynh chỉ xem hóa đơn học phí của trẻ có liên kết với mình; không xem được hóa đơn của trẻ khác.
- **Áp dụng cho:** Phụ huynh.

### BR-TUITION-05 — Ghi nhận thanh toán đòi hỏi hóa đơn đã tồn tại
- **Quy tắc:** Kế toán chỉ ghi nhận thanh toán được cho một hóa đơn đã tồn tại và chưa thanh toán.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-06 — Thanh toán cập nhật trạng thái hóa đơn
- **Quy tắc:** Khi một khoản thu được ghi nhận — Kế toán ghi nhận, giao dịch ngân hàng tự khớp, hoặc Kế toán gán giao dịch — trạng thái hóa đơn tương ứng chuyển sang đã thanh toán, và phụ huynh của trẻ thấy trạng thái mới khi xem hóa đơn. Phụ huynh không tự đánh dấu đã thanh toán; họ nộp tiền mặt cho nhà trường hoặc chuyển khoản vào tài khoản của trường (D21).
- **Áp dụng cho:** Kế toán / Văn phòng (người ghi nhận, người đối soát); Phụ huynh (người xem).

### BR-TUITION-07 — Kế toán lập báo cáo doanh thu
- **Quy tắc:** Chỉ Kế toán / Văn phòng lập báo cáo doanh thu.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-08 — Thống kê doanh thu trên dashboard phản ánh dữ liệu học phí và thanh toán
- **Quy tắc:** Dashboard của Admin phải phản ánh thống kê doanh thu dựa trên dữ liệu học phí và thanh toán của hệ thống.
- **Áp dụng cho:** Kế toán / Văn phòng (nguồn dữ liệu); Admin / Ban giám hiệu (người xem).

### BR-TUITION-09 — Hóa đơn mới luôn ở trạng thái chưa thanh toán
- **Quy tắc:** Hóa đơn khi được tạo luôn ở trạng thái `unpaid`, do hệ thống đặt. Người tạo hóa đơn không chọn được trạng thái ban đầu.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-10 — Hóa đơn chỉ chuyển `unpaid → paid` qua thanh toán, một lần
- **Quy tắc:** Hóa đơn chỉ sang `paid` qua một trong ba đường: Kế toán ghi nhận thanh toán (BR-TUITION-13), giao dịch ngân hàng tự khớp (BR-TUITION-15), Kế toán gán giao dịch chưa khớp (BR-TUITION-16). Không có chiều ngược lại `paid → unpaid` (không có hoàn tiền). Yêu cầu ghi nhận hay gán giao dịch cho một hóa đơn đã `paid` bị từ chối (**409**) và không tạo thêm bản ghi thanh toán — kể cả khi hai đường đến cùng lúc. Giao dịch ngân hàng tới sau cho hóa đơn đã `paid` được lưu ở trạng thái chưa khớp.
- **Áp dụng cho:** Kế toán / Văn phòng; hệ thống (tự động đối soát).

### BR-TUITION-11 — Số tiền thanh toán do hệ thống xác định
- **Quy tắc:** Số tiền, thời điểm thanh toán và người ghi nhận do hệ thống lấy từ hóa đơn, thời gian hiện tại và tài khoản đang đăng nhập; Kế toán không tự nhập hay gửi số tiền. Với khoản thu qua giao dịch ngân hàng, thời điểm thanh toán là lúc tiền vào tài khoản theo ngân hàng, và số tiền giao dịch phải bằng đúng số tiền hóa đơn.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-12 — Hóa đơn đã thanh toán không sửa được
- **Quy tắc:** Chỉ hóa đơn `unpaid` sửa được. Hóa đơn `paid` bị khóa: mọi yêu cầu sửa số tiền, mô tả hay trẻ đều bị từ chối (409), để số tiền đã thu luôn khớp với số tiền hóa đơn.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-13 — Kế toán ghi nhận thanh toán
- **Quy tắc:** Khi phụ huynh nộp tiền mặt, hoặc chuyển khoản không qua tài khoản được hệ thống theo dõi, Kế toán ghi nhận thanh toán cho hóa đơn `unpaid`: chọn hình thức tiền mặt hoặc chuyển khoản, nhập mã giao dịch nếu là chuyển khoản. Thu đủ số tiền hóa đơn, không thu một phần. Ghi nhận đã lưu không sửa, không xóa được.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-TUITION-14 — Chuyển khoản theo mã thanh toán
- **Quy tắc:** Mỗi hóa đơn có một mã thanh toán do hệ thống sinh, duy nhất và không đổi. Phụ huynh xem được thông tin chuyển khoản (tài khoản của trường, số tiền, nội dung là mã thanh toán, mã QR) của hóa đơn chưa thanh toán thuộc con mình; hóa đơn đã thanh toán không còn thông tin chuyển khoản.
- **Áp dụng cho:** Phụ huynh.

### BR-TUITION-15 — Tự động đối soát giao dịch ngân hàng
- **Quy tắc:** Hệ thống chỉ nhận giao dịch ngân hàng có chữ ký hợp lệ và vào đúng tài khoản của trường; mỗi giao dịch chỉ được xử lý một lần dù ngân hàng gửi lại. Giao dịch có nội dung chứa đúng một mã thanh toán của hóa đơn chưa thanh toán và số tiền bằng số tiền hóa đơn thì hóa đơn tự chuyển sang đã thanh toán; mọi trường hợp khác (thiếu mã, nhiều mã, lệch số tiền, hóa đơn đã thanh toán) lưu ở trạng thái chưa khớp, không đụng tới hóa đơn. Không gạch nợ một phần.
- **Áp dụng cho:** Hệ thống (webhook ngân hàng); Kế toán / Văn phòng (người xem kết quả).

### BR-TUITION-16 — Kế toán đối soát giao dịch chưa khớp
- **Quy tắc:** Chỉ Kế toán / Văn phòng xem giao dịch ngân hàng và xử lý giao dịch chưa khớp: gán vào một hóa đơn chưa thanh toán có cùng số tiền, hoặc đánh dấu đã xử lý ngoài hệ thống kèm ghi chú (hoàn tiền, chuyển nhầm, không phải học phí). Mỗi giao dịch xử lý một lần, không hoàn tác; người và thời điểm xử lý được lưu lại.
- **Áp dụng cho:** Kế toán / Văn phòng.


### BR-TUITION-17 — Lập hóa đơn hàng loạt không lập trùng
- **Quy tắc:** Kế toán lập được cùng một hóa đơn (biểu phí, mô tả kỳ thu, số tiền) cho mọi trẻ đang ở một lớp, một khối hoặc toàn trường, sau khi xem trước số trẻ sẽ lập. Trẻ đã có hóa đơn cùng mô tả thì bỏ qua và được báo lại. Mỗi hóa đơn lập ra tuân đủ BR-TUITION-09 và BR-TUITION-14, có mã thanh toán riêng, và phụ huynh của từng trẻ nhận thông báo riêng (D39 mục 21).
- **Áp dụng cho:** Kế toán / Văn phòng.
---

## 13. BR-MENU — Thực đơn tuần

### BR-MENU-01 — Kế toán quản lý thực đơn tuần
- **Quy tắc:** Chỉ Kế toán / Văn phòng được tạo và sửa thực đơn tuần. Mỗi tuần (tính từ thứ Hai) có tối đa một thực đơn gồm 1–5 ngày, chỉ từ thứ Hai đến thứ Sáu, mỗi ngày một mô tả không trống và tối đa 1000 ký tự; tuần đã có thực đơn thì không tạo lại mà sửa. Sửa là gửi lại đủ các ngày của tuần, ngày không gửi bị gỡ khỏi thực đơn, và không đổi được tuần (D39 mục 13). Không có thao tác xóa.
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-MENU-03 — Kế toán gắn thành phần gây dị ứng cho từng ngày thực đơn
- **Quy tắc:** Khi tạo hoặc sửa thực đơn tuần, Kế toán gắn cho mỗi ngày các thành phần gây dị ứng có trong món, chọn trong danh mục chung hoặc thêm mục "Khác" (BR-HEALTH-09). Thực đơn có ngày trùng thành phần gây dị ứng của trẻ thì phụ huynh của trẻ đó và mọi Y tế đang hoạt động nhận thông báo; sửa mà tập trẻ, ngày, thành phần gây dị ứng bị trùng không đổi thì không gửi lại (D39 mục 19).
- **Áp dụng cho:** Kế toán / Văn phòng.

### BR-MENU-02 — Phụ huynh xem thực đơn tuần
- **Quy tắc:** Phụ huynh xem được thực đơn tuần của nhà trường, chỉ đọc. Thực đơn áp dụng chung cho toàn trường nên không lọc theo trẻ hay theo lớp, và không áp quy tắc phạm vi "con mình" của BR-SCOPE-01. Riêng phần cảnh báo dị ứng trên thực đơn chỉ hiện cho con mình (BR-SCOPE-01).
- **Áp dụng cho:** Phụ huynh.

---

## 14. BR-NOTIFICATION — Thông báo

### BR-NOTIFICATION-01 — Người nhận thông báo
- **Quy tắc:** Phụ huynh nhận thông báo theo 7 sự kiện đã chốt, gồm phản ánh của mình đã được xử lý xong, thực đơn trùng dị ứng của con và con bị điểm danh vắng không phép. Y tế nhận thông báo khi có sự cố mới và khi thực đơn trùng dị ứng của trẻ; thông báo gửi tới mọi tài khoản Y tế đang hoạt động. Admin nhận thông báo khi có phản ánh mới và khi giáo viên không liên lạc được với người đón của trẻ vắng không phép; thông báo gửi tới mọi tài khoản Admin đang hoạt động. Giáo viên, Kế toán không nhận thông báo.
- **Áp dụng cho:** Phụ huynh, Y tế, Admin / Ban giám hiệu.

### BR-NOTIFICATION-02 — Thông báo do hệ thống sinh, chỉ người nhận xem được
- **Quy tắc:** Thông báo do hệ thống sinh ra khi xảy ra một trong 8 sự kiện đã chốt, gửi tới đúng người nhận theo BR-NOTIFICATION-01; người dùng không tự chọn người nhận. Nội dung do hệ thống sinh, trừ phần nội dung của thông báo nghỉ học do Kế toán nhập (BR-NOTIFICATION-03). Mỗi người chỉ xem được thông báo gửi cho chính mình.
- **Áp dụng cho:** Phụ huynh, Y tế, Admin / Ban giám hiệu.

### BR-NOTIFICATION-03 — Kế toán phát thông báo nghỉ học
- **Quy tắc:** Chỉ Kế toán / Văn phòng phát thông báo nghỉ học. Nội dung bắt buộc, tối đa 500 ký tự; hệ thống gửi cho mọi tài khoản Phụ huynh đang hoạt động, kèm tiền tố cố định cho biết đây là thông báo nghỉ học của nhà trường. Thông báo đã gửi không sửa, không thu hồi được.
- **Áp dụng cho:** Kế toán / Văn phòng.

---

## 15. BR-DASHBOARD — Dashboard & Thống kê

### BR-DASHBOARD-01 — Dashboard giới hạn cho Admin
- **Quy tắc:** Chỉ Admin / Ban giám hiệu xem dashboard và thống kê toàn trường.
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-DASHBOARD-02 — Dashboard chỉ thể hiện các thống kê đã định nghĩa
- **Quy tắc:** Dashboard thể hiện tổng quan, thống kê số lượng trẻ, thống kê điểm danh, và thống kê doanh thu — không có chỉ số nào khác được định nghĩa.
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-DASHBOARD-03 — Dashboard chỉ chứa số liệu tổng hợp
- **Quy tắc:** Dashboard chỉ chứa số liệu tổng hợp (tổng, tỷ lệ, tách theo khối); không chứa danh sách trẻ hay bản ghi chi tiết của từng trẻ.
- **Áp dụng cho:** Admin / Ban giám hiệu.

---

## 16. BR-COMPLAINT — Phản ánh của phụ huynh

### BR-COMPLAINT-01 — Phụ huynh gửi phản ánh về con mình
- **Quy tắc:** Chỉ phụ huynh gửi phản ánh, và chỉ cho trẻ có liên kết với mình (BR-SCOPE-01). Nội dung bắt buộc, tối đa 2000 ký tự. Phản ánh đã gửi không sửa, không xóa. Phụ huynh của trẻ xem được mọi phản ánh của trẻ đó cùng trạng thái và kết quả xử lý.
- **Áp dụng cho:** Phụ huynh.

### BR-COMPLAINT-02 — Ban giám hiệu xử lý phản ánh
- **Quy tắc:** Ban giám hiệu (Admin) là người nhận và xử lý phản ánh: xem mọi phản ánh, chuyển trạng thái và ghi kết quả. Phản ánh đã xử lý xong phải có kết quả và không đổi được nữa; phụ huynh đã gửi được báo khi phản ánh xử lý xong.
- **Áp dụng cho:** Admin / Ban giám hiệu.

### BR-COMPLAINT-03 — Giáo viên và nhân viên khác không xem phản ánh
- **Quy tắc:** Giáo viên, Kế toán, Y tế không xem phản ánh nào, kể cả phản ánh nói về chính mình.
- **Áp dụng cho:** Giáo viên, Kế toán / Văn phòng, Y tế.

### BR-COMPLAINT-04 — Phản ánh không thay thế quy trình xử lý của nhà trường
- **Quy tắc:** Hệ thống chỉ ghi nhận phản ánh, chuyển tới Ban giám hiệu và báo kết quả cho phụ huynh. Việc xử lý thật — gặp phụ huynh, làm rõ với giáo viên, kỷ luật — làm ngoài hệ thống theo quy trình của nhà trường. Trẻ bị thương hay gặp nguy hiểm thì vẫn xử lý khẩn cấp như BR-INCIDENT-07.
- **Áp dụng cho:** Admin / Ban giám hiệu, Phụ huynh.

---

## 17. Vòng đời trạng thái

Các trạng thái nghiệp vụ của hệ thống và những chuyển đổi hợp lệ giữa chúng.

| Đối tượng | Trạng thái / Vòng đời | Chuyển hợp lệ | Chuyển bị cấm / bỏ qua bước | Quy tắc |
|---|---|---|---|---|
| Tài khoản (`users.is_active`) | `true` ↔ `false` | Admin vô hiệu hóa → mất quyền ngay; Admin mở lại → vẫn phải kích hoạt nếu đang chờ | Xóa cứng tài khoản; Admin tự vô hiệu hóa chính mình; vô hiệu hóa Admin đang hoạt động cuối cùng; vô hiệu hóa tài khoản đã bị vô hiệu hóa hoặc mở lại tài khoản đang hoạt động (409) | BR-USER-03, BR-USER-05 |
| Vai trò (`users.role_id`) | 1 trong 5 vai trò | Admin đổi vai trò → quyền mới ngay | Không có vai trò; vai trò ngoài 5 giá trị; Admin tự đổi vai trò chính mình; hạ vai trò Admin đang hoạt động cuối cùng; đổi sang vai trò đang có (409) | BR-USER-01, BR-USER-04, BR-USER-05 |
| Liên kết phụ huynh–trẻ (`child_guardians`) | chưa liên kết ↔ đã liên kết | Kế toán liên kết tài khoản Phụ huynh đã kích hoạt và đang hoạt động; Kế toán gỡ liên kết | Liên kết tài khoản không tồn tại, không phải Phụ huynh hoặc đã vô hiệu hóa; liên kết trùng | BR-STUDENT-03 |
| Hồ sơ trẻ / phân lớp | Có hồ sơ → (có lớp ↔ `class_id = null`) | Có hồ sơ rồi mới xếp lớp; lớp phải khớp tuổi của khối và còn chỗ | Xếp lớp khi chưa có hồ sơ; xếp sai nhóm tuổi; xếp vào lớp đã lưu trữ hoặc đã đủ sĩ số tối đa; xóa hồ sơ | BR-CLASS-02, BR-CLASS-03, BR-CLASS-06, BR-STUDENT-01 |
| Lớp (`classes.archived_at_utc`) | đang hoạt động → đã lưu trữ | Admin tạo lớp đang hoạt động; sửa tên, sĩ số; đổi khối khi lớp chưa có trẻ; lưu trữ khi lớp không còn trẻ | Xóa lớp; mở lại lớp đã lưu trữ; lưu trữ lớp còn trẻ; đổi khối lớp còn trẻ; trùng tên lớp khác; sửa hay xếp trẻ vào lớp đã lưu trữ (409) | BR-CLASS-05, BR-CLASS-06 |
| Điểm danh | (chưa có) → đã ghi nhận với 1 trong 3 trạng thái | Tạo một lần/trẻ/ngày, trẻ lớp mình | Tạo lần 2 cùng ngày; đổi trạng thái sau khi tạo; ghi cho trẻ chưa xếp lớp; ghi cho ngày khác hôm nay | BR-ATTENDANCE-02, 04, 05, 06 |
| Liên hệ khi vắng không phép (`absence_follow_ups`) | (chưa liên hệ) → `Reached` hoặc `Unreachable`, ghi thêm được nhiều lần | Giáo viên lớp mình ghi cho bản điểm danh vắng không phép của hôm nay; kết quả là lần sau cùng; `Unreachable` báo Admin | Ghi cho bản điểm danh khác `AbsentUnexcused` hoặc ngày khác (409); `Reached` không kèm ghi chú; sửa, xóa lần đã ghi | BR-ATTENDANCE-07, BR-ATTENDANCE-08 |
| Cảnh báo dị ứng trong ngày | chưa xác nhận → đã xác nhận → (thực đơn đổi hoặc trẻ thêm thành phần gây dị ứng trùng) chưa xác nhận | Giáo viên lớp mình xác nhận trẻ đang có cảnh báo hôm nay | Xác nhận cho trẻ không có cảnh báo (409), cho ngày khác; sửa, xóa lần xác nhận | BR-HEALTH-10 |
| Đón về | (chưa có) → đã đón (`Primary` / `Backup` / `PhoneConfirmed`) | Có bản điểm danh trong ngày → tạo một lần: người đến đón khớp người chính hoặc dự phòng, hoặc được một trong hai xác nhận qua điện thoại | Tạo lần 2; người đón của trẻ khác; người lạ chưa được xác nhận; trẻ chưa có người đón chính; trẻ vắng | BR-PICKUP-04, 05, 06, 11 |
| Người đón đã đăng ký | chưa có → có người chính → (có thêm người dự phòng) | Thêm người chính trước; thay thông tin bất kỳ lúc nào; thêm hoặc xóa người dự phòng | Xóa người chính; thêm người dự phòng khi chưa có người chính; thêm người thứ ba; người dự phòng trùng CCCD người chính | BR-PICKUP-03, 07, 08 |
| Lưu ý sức khỏe (`children.health_notes`) | rỗng ↔ có nội dung | Y tế ghi, sửa hoặc xóa trắng | Vai trò khác ghi hoặc sửa; nội dung quá 1000 ký tự | BR-HEALTH-07 |
| Sự cố | đã tạo → (có thể đính thêm ảnh) | Đính thêm ảnh trong giới hạn upload | Sửa mô tả; xóa sự cố | BR-INCIDENT-03, 05 |
| Phản ánh (`complaints.status`) | `New` → `InProgress` → `Resolved` | Tạo luôn `New`; Admin chuyển `New` → `InProgress`, hoặc `New`/`InProgress` → `Resolved` kèm kết quả | Tạo thẳng `InProgress`/`Resolved`; `Resolved` không kèm kết quả; đổi trạng thái sau `Resolved`; phụ huynh sửa hoặc xóa phản ánh đã gửi | BR-COMPLAINT-01, BR-COMPLAINT-02 |
| Hóa đơn (`invoices.status`) | `unpaid` → `paid` | Tạo luôn `unpaid`; sửa khi còn `unpaid`; sang `paid` chỉ khi Kế toán ghi nhận thanh toán | Tạo thẳng `paid`; `paid → unpaid`; ghi nhận thanh toán lần 2; đổi `paid` không qua ghi nhận thanh toán; sửa hóa đơn đã `paid` | BR-TUITION-09, 10, 12 |
| Thanh toán (`payments`) | (chưa có) → đã ghi nhận | Một lần cho hóa đơn `unpaid`: Kế toán ghi nhận tiền mặt/chuyển khoản phụ huynh đã nộp; số tiền = số tiền hóa đơn | Ghi nhận cho hóa đơn đã `paid` hoặc không tồn tại; số tiền do client gửi; thu một phần; sửa hoặc xóa thanh toán đã ghi | BR-TUITION-05, 10, 11, 13 |

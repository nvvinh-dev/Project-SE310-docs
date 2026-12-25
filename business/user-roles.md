# Vai trò & Phân quyền — Hệ thống Quản lý Nhà trẻ

## 0. Về tài liệu này

Năm vai trò của hệ thống: mỗi vai trò được làm gì, **không** được làm gì, và thao tác được
trên phạm vi dữ liệu nào. §7 là ma trận phân quyền đầy đủ; §8 là các quy tắc phân quyền áp
dụng xuyên suốt.

Phạm vi ghi rõ vai trò được thao tác trên **tài nguyên nào**. Đúng vai trò nhưng tài nguyên
ngoài phạm vi → **404**; sai vai trò → **403** (D43).

---

## 1. Tổng quan các vai trò

| Mã vai trò | Tên vai trò | Mô tả ngắn | Phạm vi dữ liệu |
|---|---|---|---|
| ROLE-ADMIN | Admin / Ban giám hiệu | Quản lý người dùng, phân quyền, quản lý lớp theo khối và phân lớp theo độ tuổi, và xem dashboard/thống kê toàn trường. | Tài khoản người dùng, 3 khối và các lớp của khối, số liệu **tổng hợp** toàn trường. |
| ROLE-TEACHER | Giáo viên | Điểm danh hằng ngày và điểm danh lúc đón về, ghi nhận tình trạng sức khỏe nhanh và sự cố, xem lưu ý sức khỏe của trẻ, chia sẻ ảnh hoạt động. | Chỉ trẻ thuộc **lớp mình phụ trách** (chủ nhiệm hoặc giáo viên phụ). |
| ROLE-ACCOUNTING | Kế toán / Văn phòng | Quản lý học phí, hóa đơn, thực đơn tuần, hồ sơ nhập học của trẻ, liên kết phụ huynh với trẻ, hồ sơ nhân sự giáo viên, và báo cáo doanh thu; ghi nhận thanh toán tiền mặt/chuyển khoản và đối soát giao dịch ngân hàng chưa khớp; phát thông báo nghỉ học. | Dữ liệu của các module mình quản lý; không có dữ liệu điểm danh/sức khỏe, kể cả lưu ý sức khỏe trong hồ sơ trẻ. |
| ROLE-MEDICAL | Y tế | Theo dõi chiều cao và cân nặng của trẻ, ghi lưu ý sức khỏe (dị ứng, bệnh nền), nhận thông báo sự cố, xem lại lịch sử sức khỏe/sự cố trong phạm vi đã quy định. | Dữ liệu sức khỏe/sự cố của trẻ toàn trường và thông báo gửi cho chính mình; không có điểm danh/phân lớp. |
| ROLE-PARENT | Phụ huynh | Xem điểm danh, sức khỏe, sự cố, ảnh hoạt động, thông báo và hóa đơn của con mình, xem thực đơn tuần; quản lý người được đăng ký đón trẻ. | Chỉ trẻ có liên kết với mình (`child_guardians`) và thông báo gửi cho chính mình. |

Mỗi vai trò chỉ được truy cập chức năng phù hợp với quyền của chính mình. Không được mở rộng quyền của vai trò nào vượt quá đặc tả nếu chưa được duyệt.

**Không có vai trò mặc định:** Admin phải chọn tường minh một trong 5 vai trò khi tạo tài khoản (D43 mục 5). Một tài khoản chỉ có đúng một vai trò tại một thời điểm; đổi vai trò có hiệu lực ngay ở request kế tiếp (D20).

---

## 2. Vai trò: Admin / Ban giám hiệu (ROLE-ADMIN)

**Mô tả:** Vai trò ban giám hiệu/quản trị nhà trường, chịu trách nhiệm quản lý người dùng và phân quyền, mở và lưu trữ lớp trong 3 khối, tổ chức trẻ vào lớp theo độ tuổi, và giám sát toàn trường qua thống kê trên dashboard.

**Trách nhiệm chính:**
- Quản lý tài khoản người dùng.
- Quản lý phân quyền.
- Tạo, sửa, lưu trữ lớp trong 3 khối và đặt sĩ số cho từng lớp.
- Phân loại/tổ chức trẻ vào lớp theo nhóm tuổi.
- Phân công giáo viên chủ nhiệm và giáo viên phụ cho lớp.
- Xem dashboard tổng quan và thống kê (số lượng trẻ, điểm danh, doanh thu).
- Nhận và xử lý phản ánh của phụ huynh.

**Nhóm chức năng được phép:** Quản lý Người dùng & Phân quyền, Quản lý Lớp, Dashboard & Thống kê cho Admin, Phản ánh, Thông báo (chỉ thông báo phản ánh mới).

**Hành động được phép:**

| Mã FR | Yêu cầu | Mức hành động | Phạm vi / Điều kiện |
|---|---|---|---|
| FR-USER-01 | Quản lý tài khoản người dùng | Quản lý | Mọi tài khoản. Chỉ vô hiệu hóa (`is_active = false`), không xóa cứng; mở lại được tài khoản đã vô hiệu hóa; sửa họ tên, chỉ sửa email nhân sự chưa tự quản (D39 mục 7). Mời hoặc gửi lại lời mời cho Phụ huynh. Chỉ với nhân sự chưa tự quản mới đặt mật khẩu ban đầu và đặt lại thủ công, 8–128 ký tự; họ tên ≤ 100 ký tự, email ≤ 254 ký tự (D20). Không bao giờ xem được mật khẩu/hash đã lưu (D45). Không vô hiệu hóa chính mình; không vô hiệu hóa Admin đang hoạt động cuối cùng (D39 mục 7). |
| FR-USER-02 | Quản lý vai trò / phân quyền | Quản lý | "Quản lý quyền" = đổi vai trò của một user trong 5 vai trò cố định; không tạo/sửa quyền chi tiết (D39 mục 13, D40 mục 1). Giữ cờ khóa, chặn đổi vai trò khi chờ kích hoạt (D20). Không đổi vai trò của chính mình; không hạ vai trò Admin đang hoạt động cuối cùng; không đổi sang vai trò đang có (D39 mục 7). |
| FR-CLASS-01 | Quản lý lớp theo nhóm tuổi | Quản lý | 3 khối cố định 36–48 / 48–60 / 60–72 tháng, mỗi khối nhiều lớp (D39 mục 3); phân công giáo viên chủ nhiệm. Trẻ chỉ được xếp vào lớp đang hoạt động, thuộc khối khớp độ tuổi (BR-CLASS-03) và còn chỗ (BR-CLASS-06). Khi xếp lớp chỉ cần họ tên, ngày sinh, lớp hiện tại của trẻ. |
| FR-CLASS-03 | Tạo, sửa và lưu trữ lớp theo khối | Quản lý | Tạo lớp trong một khối, đổi tên, đổi khối khi lớp chưa có trẻ, lưu trữ lớp không còn trẻ; không xóa lớp, không tạo hay sửa khối (BR-CLASS-05, D40 mục 1). |
| FR-CLASS-04 | Sĩ số tối thiểu và tối đa của lớp | Quản lý | Đặt riêng từng lớp, để trống là không giới hạn; tối đa chặn khi xếp lớp, tối thiểu chỉ cảnh báo (BR-CLASS-06). |
| FR-DASH-01 | Dashboard tổng quan | Xem | Chỉ số liệu tổng hợp. |
| FR-DASH-02 | Thống kê số lượng trẻ | Xem | Tổng + tách theo 3 khối (D39 mục 12). |
| FR-DASH-03 | Thống kê điểm danh | Xem | Tỷ lệ có mặt trong tháng hiện tại, tách theo 3 khối (D39 mục 12). |
| FR-DASH-04 | Thống kê doanh thu | Xem | Tổng thu + số hóa đơn chưa thanh toán. |
| FR-COMPLAINT-02 | Ban giám hiệu xử lý phản ánh | Xem / Sửa | Mọi phản ánh. Chuyển trạng thái và ghi kết quả; đã xử lý xong thì không đổi được (D39 mục 18). Kèm họ tên trẻ, lớp, họ tên phụ huynh gửi; không kèm dữ liệu khác của trẻ. |
| FR-NOTI-04 | Ban giám hiệu nhận thông báo phản ánh mới | Xem | Chỉ thông báo gửi cho chính mình; chỉ sinh khi có phản ánh mới (D39 mục 6). |
| FR-ATT-04 | Theo dõi trẻ vắng không phép | Xem | Chỉ danh sách cần xử lý của hôm nay: họ tên trẻ, lớp và các lần liên hệ (D39 mục 20, D40 mục 3). Nhận thông báo khi giáo viên ghi không liên lạc được. Không ghi, không xem người đón. |

**Vai trò này KHÔNG được phép:**
- Truy cập trực tiếp từng bản ghi trẻ, điểm danh, sức khỏe, sự cố, ảnh, học phí hay thông tin người đón; không xem module Theo dõi Sức khỏe (D40 mục 3, BR-PICKUP-09). Ba ngoại lệ: họ tên, ngày sinh và lớp hiện tại của trẻ khi xếp lớp (FR-CLASS-01); phản ánh của phụ huynh (FR-COMPLAINT-02); họ tên, lớp và các lần liên hệ của trẻ vắng không phép cần xử lý hôm nay (FR-ATT-04).
- Ghi nhận dữ liệu nghiệp vụ của vai trò khác (điểm danh, sức khỏe, hóa đơn, thanh toán…) (CC-01).
- Xem mật khẩu hoặc `credential_reference` của bất kỳ ai (D45).
- Đặt mật khẩu, thay email hoặc kích hoạt thay chủ tài khoản tự quản, kể cả qua đổi vai trò.
- Xóa cứng tài khoản; vô hiệu hóa hay đổi vai trò của chính mình (D39 mục 7).
- Xóa lớp, mở lại lớp đã lưu trữ, hay tạo, sửa khối (D39 mục 3).
- Liên kết phụ huynh với trẻ (thuộc Kế toán — FR-STU-02).
- Gửi phản ánh (thuộc Phụ huynh — FR-COMPLAINT-01); đổi trạng thái hay kết quả của phản ánh đã xử lý xong.

---

## 3. Vai trò: Giáo viên (ROLE-TEACHER)

**Mô tả:** Giáo viên đứng lớp, chịu trách nhiệm điểm danh hằng ngày, xử lý việc đón trả trẻ, quan sát sức khỏe nhanh, ghi nhận sự cố, và chia sẻ ảnh hoạt động cho phụ huynh.

**Trách nhiệm chính:**
- Điểm danh khi trẻ đến lớp.
- Xem lại lịch sử điểm danh của lớp mình.
- Điểm danh khi phụ huynh đón trẻ về.
- Xác minh người đến đón bằng ảnh khuôn mặt và CCCD đã đăng ký; gọi điện cho người đón chính rồi người dự phòng khi người đến đón không khớp.
- Ghi nhận tình trạng sức khỏe nhanh.
- Nắm lưu ý sức khỏe (dị ứng, bệnh nền) của trẻ lớp mình trước khi cho trẻ ăn, cho trẻ hoạt động; xác nhận từng cảnh báo dị ứng của ngày trước bữa ăn.
- Gọi người đón của trẻ vắng không phép trong ngày và ghi kết quả liên hệ.
- Ghi nhận sự cố/tai nạn, kèm ảnh nếu cần.
- Chia sẻ ảnh hoạt động theo nhóm/lớp.

**Nhóm chức năng được phép:** Điểm danh (ghi và xem lịch sử), Điểm danh đón trả trẻ & Người đón đã đăng ký, Theo dõi Sức khỏe (ghi nhanh và xem lưu ý sức khỏe), Ghi nhận Sự cố, Chia sẻ Ảnh hoạt động.

**Phạm vi dữ liệu (D40 mục 2):** mọi hành động dưới đây chỉ áp dụng cho **trẻ thuộc lớp mà giáo viên phụ trách**: là giáo viên chủ nhiệm (`classes.homeroom_teacher_id`) hoặc giáo viên phụ (`class_teachers`) của lớp đó, với quyền như nhau (BR-CLASS-04). Phạm vi do backend tính từ dữ liệu trong DB, không từ lớp mà client gửi lên. Trẻ lớp khác → **404**. Giáo viên chưa được gán lớp nào → không thao tác được với trẻ nào (fail closed, D46).

**Hành động được phép:**

| Mã FR | Yêu cầu | Mức hành động | Phạm vi / Điều kiện |
|---|---|---|---|
| FR-ATT-01 | Giáo viên điểm danh vào lớp | Tạo | Trẻ lớp mình. Trạng thái `Present` / `AbsentExcused` / `AbsentUnexcused` (D23). Một bản ghi/trẻ/ngày (BR-ATTENDANCE-04). Chỉ cho ngày hôm nay; ngày và giờ do server đặt (D23). |
| FR-ATT-03 | Giáo viên xem lịch sử điểm danh lớp mình | Xem | Trẻ lớp mình; chỉ đọc, không sửa bản ghi đã có (BR-ATTENDANCE-03/04). |
| FR-ATT-04 | Theo dõi trẻ vắng không phép | Tạo / Xem | Trẻ lớp mình, bản điểm danh vắng không phép của hôm nay. Xem người đón chính và dự phòng (không kèm CCCD, ảnh), ghi kết quả từng lần liên hệ; không sửa, không xóa (D39 mục 20). |
| FR-PICKUP-01 | Giáo viên điểm danh đón về | Tạo | Trẻ lớp mình, có bản điểm danh hôm nay với trạng thái `Present` (trẻ vắng → 409); một lần đón/bản điểm danh (BR-PICKUP-06). Cách đón `Primary` / `Backup` / `PhoneConfirmed`; người đón hoặc người xác nhận phải là người đã đăng ký của **đúng trẻ đó** (BR-PICKUP-04). Không ai xác nhận thì không giao trẻ, không ghi nhận (D39 mục 11). |
| FR-PICKUP-02 | Hỗ trợ người đón đã đăng ký trước | Xem | Trẻ lớp mình. Xem họ tên, mối liên hệ, số điện thoại, số CCCD và ảnh khuôn mặt (URL ký 60 phút) của người đón chính và dự phòng để xác minh (D24); xem bản ghi đón về của lớp mình trong một ngày để biết trẻ nào đã được đón. Không tạo, sửa, xóa người đón. |
| FR-HEALTH-01 | Giáo viên ghi nhận sức khỏe nhanh | Tạo | Trẻ lớp mình. 3 trường: `mood` (4 giá trị), `temperature_celsius` (tùy chọn), `notes` ≤ 1000 ký tự (D39 mục 1). |
| FR-HEALTH-07 | Giáo viên xem lưu ý sức khỏe của trẻ lớp mình | Xem | Trẻ lớp mình; hiện trong danh sách trẻ của lớp. Chỉ id, họ tên và lưu ý, không kèm lịch sử sức khỏe (D39 mục 14, D45). |
| FR-HEALTH-08 | Y tế ghi thành phần gây dị ứng của trẻ | Xem | Thành phần gây dị ứng của trẻ lớp mình, chỉ đọc. |
| FR-HEALTH-09 | Cảnh báo dị ứng theo thực đơn và giáo viên xác nhận | Tạo / Xem | Trẻ lớp mình có cảnh báo hôm nay; xác nhận từng trẻ, không sửa, không xóa lần xác nhận (D39 mục 19). |
| FR-INCIDENT-01 | Ghi nhận sự cố / tai nạn | Tạo | Trẻ lớp mình. 2 trường: thời điểm xảy ra (ghi rõ múi giờ, không sau hiện tại), mô tả ≤ 1000 ký tự (D39 mục 17). Ghi sau khi nhà trường đã xử lý theo quy trình khẩn cấp; sự việc ảnh hưởng nhiều trẻ ghi một sự cố cho mỗi trẻ (D39 mục 15). |
| FR-INCIDENT-02 | Đính kèm ảnh sự cố | Tạo / Sửa | "Sửa" ở đây là **đính thêm ảnh** vào sự cố đã có, không phải sửa mô tả sự cố. Sự cố của trẻ lớp mình; ≤ 5 ảnh/lần, ≤ 5 MB/ảnh, JPEG/PNG (D39 mục 5). |
| FR-MEDIA-01 | Chia sẻ ảnh hoạt động theo nhóm / lớp | Tạo | Chỉ cho lớp mình phụ trách; giới hạn upload như trên. |

**Vai trò này KHÔNG được phép:**
- Thao tác với trẻ không thuộc lớp mình (D40 mục 2).
- Sửa hoặc xóa bản ghi điểm danh, đón về, sức khỏe nhanh, sự cố đã tạo (chỉ có mức "Tạo").
- Ghi hoặc sửa lưu ý sức khỏe của trẻ (thuộc Y tế — FR-HEALTH-06).
- Chọn người ghi nhận khác mình — người ghi nhận luôn lấy từ phiên đăng nhập (BR-AUTH-04).
- Tạo, sửa, xóa người đón (thuộc Phụ huynh — FR-PICKUP-03).
- Xem lịch sử sức khỏe/sự cố gộp toàn trường (thuộc Y tế — FR-HEALTH-04), ghi số đo chiều cao/cân nặng.
- Xem hồ sơ nhập học, hóa đơn, học phí, thực đơn, dashboard; quản lý người dùng hay lớp.
- Xem phản ánh của phụ huynh, kể cả phản ánh nói về chính mình (BR-COMPLAINT-03).

---

## 4. Vai trò: Kế toán / Văn phòng (ROLE-ACCOUNTING)

**Mô tả:** Vai trò văn phòng/kế toán, chịu trách nhiệm học phí, lập hóa đơn, thực đơn tuần, hồ sơ nhập học của trẻ, hồ sơ nhân sự giáo viên, và báo cáo doanh thu.

**Trách nhiệm chính:**
- Quản lý học phí.
- Quản lý hóa đơn.
- Quản lý thực đơn tuần.
- Quản lý hồ sơ nhập học của trẻ.
- Liên kết tài khoản phụ huynh với trẻ khi làm hồ sơ nhập học.
- Lập và xem hồ sơ giáo viên.
- Lập báo cáo doanh thu.
- Ghi nhận thanh toán khi phụ huynh nộp tiền mặt, hoặc chuyển khoản không qua tài khoản được hệ thống theo dõi.
- Đối soát giao dịch ngân hàng chưa tự khớp với hóa đơn.
- Phát thông báo nghỉ học tới toàn bộ phụ huynh.
- Hỗ trợ xuất file Excel/PDF.

**Nhóm chức năng được phép:** Hồ sơ nhập học của trẻ (gồm liên kết phụ huynh–trẻ), Quản lý Nhân sự Giáo viên, Học phí & Hóa đơn (gồm ghi nhận thanh toán và đối soát giao dịch ngân hàng), Quản lý Thực đơn tuần, Thông báo (chỉ phát thông báo nghỉ học).

**Hành động được phép:**

| Mã FR | Yêu cầu | Mức hành động | Phạm vi / Điều kiện |
|---|---|---|---|
| FR-STU-01 | Quản lý hồ sơ nhập học của trẻ | Quản lý | Họ tên, ngày sinh, ngày nhập học (D39 mục 2). Không xem, không sửa `health_notes` (D45). |
| FR-STU-02 | Kế toán liên kết phụ huynh với trẻ | Tạo / Xem / Gỡ | Chỉ chọn tài khoản vai trò Phụ huynh đã kích hoạt và đang hoạt động; khi chọn chỉ nhận id, họ tên, email (D45). **Ngoại lệ Xóa:** gỡ liên kết (D40 mục 1). Không tạo hay sửa tài khoản (D39 mục 16). |
| FR-TEACHER-01 | Quản lý hồ sơ giáo viên | Tạo / Xem | Schema `teachers` hiện có (liên kết 1:1 với `users`). Chỉ lập hồ sơ cho tài khoản vai trò Giáo viên đang hoạt động chưa có hồ sơ; khi chọn chỉ nhận id, họ tên, email (D45). Không sửa, không xóa (D40 mục 1). |
| FR-TUITION-01 | Quản lý biểu phí học | Quản lý | Một mức phí chung toàn trường (D39 mục 4). |
| FR-TUITION-02 | Quản lý hóa đơn | Quản lý | Hóa đơn mới luôn ở `unpaid` do server đặt (BR-TUITION-09). Không tự đổi sang `paid`; `paid` chỉ đạt được qua ba đường thanh toán của D21 (FR-TUITION-06, FR-TUITION-08, FR-TUITION-09). Mã thanh toán do server sinh, không sửa được. Chỉ sửa hóa đơn `unpaid`; hóa đơn `paid` bị khóa → 409 (BR-TUITION-12). |
| FR-TUITION-03 | Báo cáo doanh thu | Tạo / Xem | "Sinh" báo cáo theo tháng hiện tại: tổng thu trong tháng + số hóa đơn chưa thanh toán (D39 mục 12). |
| FR-TUITION-04 | Xuất báo cáo (Excel/PDF) | Tạo | Chỉ báo cáo doanh thu hỗ trợ xuất Excel/PDF (D39 mục 8). |
| FR-MENU-01 | Quản lý thực đơn tuần | Quản lý | Kế toán là vai trò duy nhất tạo và sửa, và xem được thực đơn của mọi tuần; phụ huynh xem được ở dạng chỉ đọc (FR-MENU-02). Sửa là gửi lại đủ các ngày của tuần, ngày không gửi bị gỡ khỏi thực đơn (D39 mục 13). Không có thao tác xóa (D40 mục 1). |
| FR-MENU-03 | Kế toán gắn thành phần gây dị ứng cho thực đơn tuần | Quản lý | Gắn thành phần gây dị ứng của món cho từng ngày khi tạo hoặc sửa thực đơn, chọn trong danh mục hoặc thêm mục "Khác" vào danh mục (D39 mục 19). Không xem thành phần gây dị ứng của trẻ. |
| FR-TUITION-06 | Kế toán ghi nhận thanh toán | Tạo | Hóa đơn `unpaid`; hình thức `Cash` hoặc `BankTransfer` (chuyển khoản có mã giao dịch). Số tiền = số tiền hóa đơn, thời điểm và người ghi nhận do server đặt; không sửa, không xóa sau khi ghi (D21). |
| FR-TUITION-09 | Kế toán đối soát giao dịch ngân hàng | Xem / Sửa | Xem mọi giao dịch ngân hàng của tài khoản trường. Chỉ giao dịch `Unmatched`: gán vào hóa đơn `unpaid` cùng số tiền, hoặc đánh dấu đã xử lý ngoài hệ thống kèm ghi chú. Không hoàn tác, không xóa giao dịch (D21 mục 3). |
| FR-TUITION-10 | Lập hóa đơn hàng loạt | Tạo | Trẻ đang ở một lớp, một khối hoặc toàn trường; xem trước rồi lập; trẻ đã có hóa đơn cùng mô tả bị bỏ qua (D39 mục 21). Xem danh sách lớp đang hoạt động để chọn phạm vi; không xem trẻ thuộc lớp nào, không tạo hay sửa lớp. |
| FR-NOTI-03 | Kế toán phát thông báo nghỉ học | Tạo | Nội dung ≤ 500 ký tự; gửi mọi tài khoản Phụ huynh đang hoạt động; không sửa, không thu hồi (D39 mục 6). Kế toán không nhận thông báo. |

**Vai trò này KHÔNG được phép:**
- Xem bản ghi điểm danh, đón về, sức khỏe, sự cố hay ảnh, kể cả để phục vụ tính phí; xem hay sửa lưu ý sức khỏe trong hồ sơ trẻ; xem thông tin người đón (D40 mục 3, BR-PICKUP-09).
- Đánh dấu hóa đơn `paid` mà không ghi nhận thanh toán; ghi nhận thu một phần; gán giao dịch lệch số tiền; sửa hay xóa thanh toán hoặc giao dịch ngân hàng đã lưu; đổi lại giao dịch đã khớp hay đã đánh dấu; sửa hóa đơn đã `paid` (D21, BR-TUITION-12, BR-TUITION-16).
- Xóa hồ sơ trẻ, hồ sơ giáo viên, hóa đơn, biểu phí, thực đơn; sửa hồ sơ giáo viên (D40 mục 1).
- Tạo hay sửa tài khoản người dùng (kể cả tài khoản Phụ huynh), đổi vai trò, phân lớp, xem dashboard của Admin.
- Xem danh sách thông báo (Kế toán không nhận thông báo); xem phản ánh của phụ huynh (BR-COMPLAINT-03).

---

## 5. Vai trò: Y tế (ROLE-MEDICAL)

**Mô tả:** Vai trò y tế/theo dõi sức khỏe, chịu trách nhiệm theo dõi các chỉ số tăng trưởng thể chất, ghi lưu ý sức khỏe của trẻ, và xem lại lịch sử sự cố/sức khỏe trong phạm vi dự án đã xác định.

**Trách nhiệm chính:**
- Theo dõi chiều cao.
- Theo dõi cân nặng.
- Ghi và cập nhật lưu ý sức khỏe (dị ứng, bệnh nền) của trẻ theo thông tin phụ huynh cung cấp.
- Nhận thông báo khi có sự cố mới.
- Theo dõi lịch sử sự cố/vấn đề sức khỏe liên quan tới trẻ, kể cả ảnh sự cố, trong phạm vi đặc tả.

**Nhóm chức năng được phép:** Theo dõi Sức khỏe (theo dõi tăng trưởng, ghi lưu ý sức khỏe và xem lịch sử), Thông báo (chỉ thông báo sự cố).

**Phạm vi dữ liệu:** dữ liệu sức khỏe/sự cố của trẻ và thông báo gửi cho chính mình. Tài liệu không đặt giới hạn theo lớp cho vai trò này, nên phạm vi là toàn trường (D43 mục 2); nhưng Y tế **không** nhận thông tin phân lớp hay điểm danh (D40 mục 3).

**Hành động được phép:**

| Mã FR | Yêu cầu | Mức hành động | Phạm vi / Điều kiện |
|---|---|---|---|
| FR-HEALTH-02 | Theo dõi chiều cao | Tạo / Xem | Không có lịch đo cố định (D40 mục 4). Người ghi nhận lấy từ phiên đăng nhập, thời điểm đo là giờ server. |
| FR-HEALTH-03 | Theo dõi cân nặng | Tạo / Xem | Như trên. Mỗi lần đo phải có ít nhất chiều cao hoặc cân nặng. |
| FR-HEALTH-04 | Xem lịch sử sức khỏe / sự cố | Xem | Gộp `incidents`, `growth_measurements`, `quick_health_statuses` (D39 mục 9). Khi chọn trẻ, kèm lưu ý sức khỏe. Mở từng sự cố để xem ảnh qua URL ký hạn 60 phút (D53); sự cố của mọi trẻ trong trường. |
| FR-HEALTH-06 | Y tế ghi lưu ý sức khỏe của trẻ | Tạo / Sửa / Xem | Mọi trẻ trong trường. Văn bản tự do ≤ 1000 ký tự, cho phép xóa trắng (D39 mục 14). Chỉ sửa `health_notes`, không sửa trường khác của hồ sơ trẻ. |
| FR-HEALTH-08 | Y tế ghi thành phần gây dị ứng của trẻ | Tạo / Sửa / Xem | Mọi trẻ trong trường; chọn trong danh mục (10 thành phần phổ biến và các mục "Khác"), thêm được mục "Khác", gửi toàn bộ danh sách (D39 mục 19). |
| FR-HEALTH-09 | Cảnh báo dị ứng theo thực đơn và giáo viên xác nhận | Xem | Cảnh báo cả tuần của toàn trường, không kèm lớp; không xác nhận thay giáo viên. Nhận thông báo khi thực đơn trùng dị ứng của trẻ. |
| FR-NOTI-02 | Y tế nhận thông báo sự cố | Xem | Chỉ thông báo gửi cho chính mình; chỉ sinh khi có sự cố mới, không sinh khi có sức khỏe nhanh (D39 mục 6). |

**Vai trò này KHÔNG được phép:**
- Xem dữ liệu điểm danh, đón về, thông tin người đón hay phân lớp (D40 mục 3, BR-PICKUP-09).
- Tạo hoặc sửa bản ghi sức khỏe nhanh hay sự cố, đính ảnh sự cố (thuộc Giáo viên); sửa số đo đã ghi (chỉ có Tạo/Xem).
- Sửa họ tên, ngày sinh, ngày nhập học (thuộc Kế toán) hay lớp của trẻ (thuộc Admin).
- Xem hóa đơn, ảnh hoạt động, thông báo gửi cho người khác, dashboard, phản ánh của phụ huynh (BR-COMPLAINT-03); quản lý người dùng.
- Mọi chức năng ngoài theo dõi chiều cao/cân nặng, ghi lưu ý sức khỏe và thành phần gây dị ứng, xem cảnh báo dị ứng, nhận thông báo sự cố và thông báo trùng dị ứng, xem lịch sử sức khỏe/sự cố.

---

## 6. Vai trò: Phụ huynh (ROLE-PARENT)

**Mô tả:** Vai trò phụ huynh/người giám hộ, xem thông tin về chính con mình, và quản lý những ai được phép đón trẻ. Phụ huynh nộp học phí cho nhà trường bằng tiền mặt, hoặc chuyển khoản vào tài khoản của trường theo thông tin chuyển khoản hệ thống cung cấp; hệ thống không giữ tiền và phụ huynh không tự đánh dấu đã thanh toán (D21).

**Trách nhiệm chính:**
- Xác minh email, tự đặt, đổi và khôi phục mật khẩu.
- Xem lịch sử điểm danh của con.
- Xem lưu ý sức khỏe, tình trạng sức khỏe nhanh và số đo chiều cao/cân nặng của con.
- Xem sự cố và ảnh sự cố của con.
- Xem ảnh hoạt động của lớp con mình.
- Nhận thông báo.
- Xem hóa đơn học phí và trạng thái thanh toán.
- Xem thông tin chuyển khoản (tài khoản của trường, số tiền, nội dung, mã QR) của hóa đơn chưa thanh toán.
- Đăng ký người đón chính và người dự phòng của con, kèm đủ thông tin để giáo viên xác minh.
- Xem thực đơn tuần của nhà trường.
- Gửi phản ánh về con tới Ban giám hiệu và theo dõi kết quả.

**Nhóm chức năng được phép:** Bảo vệ tài khoản, Lịch sử điểm danh (của con mình), Theo dõi Sức khỏe (chỉ xem, của con mình), Sự cố và ảnh sự cố (chỉ xem, của con mình), Người đón đã đăng ký, Ảnh hoạt động (chỉ xem), Thông báo, Học phí & Hóa đơn (chỉ xem, gồm thông tin chuyển khoản), Thực đơn tuần (chỉ xem). Ở môi trường Development, phụ huynh còn dùng được Ngân hàng giả lập (D57) — công cụ demo, không phải chức năng của hệ thống.

**Phạm vi dữ liệu (D39 mục 10):** chỉ **trẻ có liên kết với phụ huynh trong `child_guardians`**; ảnh hoạt động của lớp các trẻ đó; thông báo có người nhận là chính mình. Dữ liệu của trẻ khác → **404** (không phải 403, để không xác nhận bản ghi tồn tại). Việc tạo liên kết phụ huynh–trẻ không thuộc vai trò này. Ngoại lệ duy nhất là thực đơn tuần: nó áp dụng chung cho toàn trường nên không gắn với trẻ nào và không đi qua phạm vi "con mình".

**Hành động được phép:**

| Mã FR | Yêu cầu | Mức hành động | Phạm vi / Điều kiện |
|---|---|---|---|
| FR-AUTH-04 | Kích hoạt và bảo vệ tài khoản | Xác minh / Đổi | Chỉ tài khoản của mình theo BR-AUTH-08. |
| FR-ATT-02 | Phụ huynh xem lịch sử điểm danh | Xem | Con mình (căn cứ chữ "của con" — FR-ATT-02; D39 mục 10). |
| FR-PICKUP-03 | Quản lý người đón đã đăng ký | Quản lý | Con mình. Một người đón chính và tối đa một người dự phòng, mỗi người đủ họ tên, mối liên hệ, số điện thoại, số CCCD, ảnh khuôn mặt, và phải đánh dấu ô xác nhận đồng ý ở mỗi lần lưu (D24). **Ngoại lệ Xóa:** được xóa người dự phòng; người đón chính chỉ thay được (D40 mục 1). |
| FR-HEALTH-05 | Phụ huynh xem sức khỏe của con | Xem | Lưu ý sức khỏe, bản ghi sức khỏe nhanh và số đo chiều cao/cân nặng của con mình; chỉ đọc (BR-HEALTH-06). Lưu ý sai thì báo Y tế sửa. |
| FR-HEALTH-08 | Y tế ghi thành phần gây dị ứng của trẻ | Xem | Thành phần gây dị ứng của con mình, chỉ đọc, để kiểm lại thông tin đã cung cấp; sai thì báo Y tế. |
| FR-INCIDENT-03 | Phụ huynh xem sự cố của con | Xem | Bản ghi sự cố và ảnh sự cố của con mình; chỉ đọc. Ảnh mở qua URL ký hạn 60 phút do backend cấp (D53). |
| FR-MEDIA-02 | Xem ảnh hoạt động | Xem | Ảnh của lớp mà con mình đang thuộc (D39 mục 10). Chỉ ảnh, không video (D22). |
| FR-NOTI-01 | Phụ huynh nhận thông báo | Xem | Chỉ thông báo gửi cho chính mình; in-app, 7 sự kiện kích hoạt (D25 + D39 mục 6). |
| FR-TUITION-05 | Phụ huynh xem hóa đơn | Xem | Hóa đơn của con mình (D39 mục 10), kèm trạng thái `unpaid`/`paid`. |
| FR-TUITION-07 | Phụ huynh xem thông tin chuyển khoản | Xem | Hóa đơn `unpaid` của con mình; hóa đơn `paid` → 409 (D21 mục 1). |
| FR-MENU-02 | Phụ huynh xem thực đơn tuần | Xem | Thực đơn của toàn trường, chỉ đọc; không lọc theo trẻ hay theo lớp (BR-MENU-02). |
| FR-COMPLAINT-01 | Phụ huynh gửi và theo dõi phản ánh | Tạo / Xem | Con mình (D39 mục 10, 18). Nội dung ≤ 2000 ký tự; gửi xong không sửa, không xóa; xem trạng thái và kết quả, không thấy người xử lý. |

**Vai trò này KHÔNG được phép:**
- Tự tạo tài khoản, xác minh hoặc đổi thông tin đăng nhập thay người khác.
- Xem hay thao tác dữ liệu của trẻ không liên kết với mình, kể cả khi đổi id trên URL (D39 mục 10).
- Tự tạo liên kết với một trẻ.
- Xóa người đón chính, thêm người đón thứ ba, hay thêm người dự phòng khi chưa có người đón chính (D24, D40 mục 1).
- Tự đánh dấu hóa đơn đã thanh toán; hóa đơn chỉ sang đã thanh toán khi Kế toán ghi nhận hoặc giao dịch ngân hàng khớp (D21, BR-TUITION-10).
- Xem giao dịch ngân hàng hay kết quả đối soát (thuộc Kế toán — FR-TUITION-09).
- Tạo, sửa hay xóa bản ghi sức khỏe, số đo tăng trưởng, lưu ý sức khỏe, sự cố hay ảnh sự cố (chỉ được xem — BR-HEALTH-06, BR-INCIDENT-06).
- Xem lịch sử sức khỏe/sự cố của trẻ không liên kết với mình (thuộc Y tế — FR-HEALTH-04).
- Tạo, sửa hay xóa thực đơn tuần (chỉ được xem — BR-MENU-02).
- Ghi nhận điểm danh/đón về, xem thông báo của người khác.

---

## 7. Ma trận Vai trò – Quyền

Chú thích: `–` = **bị cấm** (backend trả 403). *(lớp mình)* = chỉ trẻ thuộc lớp giáo viên phụ trách (giáo viên chủ nhiệm hoặc giáo viên phụ), ngoài phạm vi trả 404. *(con mình)* = chỉ trẻ có liên kết trong `child_guardians`, ngoài phạm vi trả 404. *(tổng hợp)* = chỉ số liệu tổng hợp, không bản ghi chi tiết.

| Mã FR | Yêu cầu | ROLE-ADMIN | ROLE-TEACHER | ROLE-ACCOUNTING | ROLE-MEDICAL | ROLE-PARENT |
|---|---|---|---|---|---|---|
| FR-AUTH-01 | Đăng nhập | ✓ (nền tảng, mọi vai trò) | ✓ | ✓ | ✓ | ✓ |
| FR-AUTH-02 | Giới hạn truy cập theo vai trò | ✓ (nền tảng, mọi vai trò) | ✓ | ✓ | ✓ | ✓ |
| FR-AUTH-03 | Đăng xuất *(phiên của chính mình)* | ✓ | ✓ | ✓ | ✓ | ✓ |
| FR-AUTH-04 | Bảo vệ tài khoản đã thuộc diện tự quản (D20) | ✓ nếu tự quản | ✓ nếu tự quản | ✓ nếu tự quản | ✓ nếu tự quản | ✓ |
| FR-USER-01 | Quản lý tài khoản người dùng | Quản lý (không tự vô hiệu hóa mình) | – | – | – | – |
| FR-USER-02 | Quản lý vai trò / phân quyền | Quản lý (đổi vai trò, trừ vai trò của chính mình) | – | – | – | – |
| FR-CLASS-01 | Quản lý lớp theo nhóm tuổi | Quản lý | – | – | – | – |
| FR-CLASS-02 | Phân công giáo viên phụ cho lớp | Quản lý | – | – | – | – |
| FR-CLASS-03 | Tạo, sửa và lưu trữ lớp theo khối | Quản lý | – | – | – | – |
| FR-CLASS-04 | Sĩ số tối thiểu và tối đa của lớp | Quản lý | – | – | – | – |
| FR-STU-01 | Quản lý hồ sơ nhập học của trẻ | – | – | Quản lý | – | – |
| FR-STU-02 | Kế toán liên kết phụ huynh với trẻ | – | – | Tạo / Xem / Gỡ | – | – |
| FR-TEACHER-01 | Quản lý hồ sơ giáo viên | – | – | Tạo / Xem | – | – |
| FR-ATT-01 | Giáo viên điểm danh vào lớp | – | Tạo (lớp mình) | – | – | – |
| FR-ATT-02 | Phụ huynh xem lịch sử điểm danh | – | – | – | – | Xem (con mình) |
| FR-ATT-03 | Giáo viên xem lịch sử điểm danh lớp mình | – | Xem (lớp mình) | – | – | – |
| FR-ATT-04 | Theo dõi trẻ vắng không phép | Xem (danh sách cần xử lý) | Tạo / Xem (lớp mình) | – | – | – |
| FR-PICKUP-01 | Giáo viên điểm danh đón về | – | Tạo (lớp mình) | – | – | – |
| FR-PICKUP-02 | Hỗ trợ người đón đã đăng ký trước | – | Xem (lớp mình, xác minh) | – | – | – |
| FR-PICKUP-03 | Phụ huynh quản lý người đón đã đăng ký | – | – | – | – | Quản lý (con mình) + Xóa người dự phòng |
| FR-HEALTH-01 | Giáo viên ghi nhận sức khỏe nhanh | – | Tạo (lớp mình) | – | – | – |
| FR-HEALTH-02 | Theo dõi chiều cao | – | – | – | Tạo / Xem | – |
| FR-HEALTH-03 | Theo dõi cân nặng | – | – | – | Tạo / Xem | – |
| FR-HEALTH-04 | Xem lịch sử sức khỏe / sự cố toàn trường | – | – | – | Xem | – |
| FR-HEALTH-05 | Phụ huynh xem sức khỏe của con | – | – | – | – | Xem (con mình) |
| FR-HEALTH-06 | Y tế ghi lưu ý sức khỏe của trẻ | – | – | – | Tạo / Sửa / Xem | – |
| FR-HEALTH-07 | Giáo viên xem lưu ý sức khỏe của trẻ lớp mình | – | Xem (lớp mình) | – | – | – |
| FR-HEALTH-08 | Y tế ghi thành phần gây dị ứng của trẻ | – | Xem (lớp mình) | – | Tạo / Sửa / Xem | Xem (con mình) |
| FR-HEALTH-09 | Cảnh báo dị ứng theo thực đơn và giáo viên xác nhận | – | Tạo / Xem (lớp mình) | – | Xem (toàn trường) | – |
| FR-INCIDENT-01 | Ghi nhận sự cố / tai nạn | – | Tạo (lớp mình) | – | – | – |
| FR-INCIDENT-02 | Đính kèm ảnh sự cố | – | Tạo / đính thêm (lớp mình) | – | – | – |
| FR-INCIDENT-03 | Phụ huynh xem sự cố của con | – | – | – | – | Xem (con mình) |
| FR-MEDIA-01 | Chia sẻ ảnh hoạt động theo nhóm / lớp | – | Tạo (lớp mình) | – | – | – |
| FR-MEDIA-02 | Phụ huynh xem ảnh hoạt động | – | – | – | – | Xem (lớp của con mình) |
| FR-TUITION-01 | Quản lý biểu phí học | – | – | Quản lý | – | – |
| FR-TUITION-02 | Quản lý hóa đơn | – | – | Quản lý | – | – |
| FR-TUITION-03 | Báo cáo doanh thu | – | – | Tạo / Xem | – | – |
| FR-TUITION-04 | Xuất báo cáo (Excel/PDF) | – | – | Tạo | – | – |
| FR-TUITION-05 | Phụ huynh xem hóa đơn | – | – | – | – | Xem (con mình) |
| FR-TUITION-06 | Kế toán ghi nhận thanh toán | – | – | Tạo (hóa đơn `unpaid`) | – | – |
| FR-TUITION-07 | Phụ huynh xem thông tin chuyển khoản | – | – | – | – | Xem (con mình, hóa đơn `unpaid`) |
| FR-TUITION-08 | Tự động đối soát giao dịch ngân hàng | – | – | – | – | – |
| FR-TUITION-09 | Kế toán đối soát giao dịch ngân hàng | – | – | Xem / Sửa (giao dịch `Unmatched`) | – | – |
| FR-TUITION-10 | Lập hóa đơn hàng loạt | – | – | Tạo (kèm xem danh sách lớp đang hoạt động để chọn phạm vi) | – | – |
| FR-MENU-01 | Quản lý thực đơn tuần | – | – | Quản lý | – | – |
| FR-MENU-02 | Phụ huynh xem thực đơn tuần | – | – | – | – | Xem (toàn trường) |
| FR-MENU-03 | Kế toán gắn thành phần gây dị ứng cho thực đơn tuần | – | – | Quản lý | – | – |
| FR-NOTI-01 | Phụ huynh nhận thông báo | – | – | – | – | Xem (của chính mình) |
| FR-NOTI-02 | Y tế nhận thông báo sự cố | – | – | – | Xem (của chính mình) | – |
| FR-NOTI-03 | Kế toán phát thông báo nghỉ học | – | – | Tạo | – | – |
| FR-NOTI-04 | Ban giám hiệu nhận thông báo phản ánh mới | Xem (của chính mình) | – | – | – | – |
| FR-DASH-01 | Dashboard tổng quan | Xem (tổng hợp) | – | – | – | – |
| FR-DASH-02 | Thống kê số lượng trẻ | Xem (tổng hợp) | – | – | – | – |
| FR-DASH-03 | Thống kê điểm danh | Xem (tổng hợp) | – | – | – | – |
| FR-DASH-04 | Thống kê doanh thu | Xem (tổng hợp) | – | – | – | – |
| FR-COMPLAINT-01 | Phụ huynh gửi và theo dõi phản ánh | – | – | – | – | Tạo / Xem (con mình) |
| FR-COMPLAINT-02 | Ban giám hiệu xử lý phản ánh | Xem / Sửa | – | – | – | – |

**Không vai trò nào được:** đổi hóa đơn sang `paid` mà không tạo bản ghi thanh toán; sửa hay xóa bản ghi thanh toán hay giao dịch ngân hàng đã có.

FR-TUITION-08 không gắn với vai trò nào: webhook do ngân hàng gọi, xác thực bằng chữ ký HMAC thay vì JWT (D21 mục 2). Ngân hàng giả lập (D57) là công cụ demo chỉ có ở Development, dùng tài khoản Phụ huynh, nên không có dòng trong ma trận.

---

## 8. Quy tắc phân quyền xuyên suốt

Các quy tắc phân quyền áp dụng cho mọi vai trò và mọi chức năng:

- **AUTH-RULE-01 — Bắt buộc xác thực:** Mọi vai trò phải được xác thực (đã đăng nhập) trước khi truy cập bất kỳ chức năng riêng của vai trò nào (FR-AUTH-01). Đăng nhập, kích hoạt và khôi phục không cần phiên. Quyền tự quản của chủ tài khoản được giữ khi đổi vai trò, độc lập với quyền nghiệp vụ (D20).
- **AUTH-RULE-02 — Giới hạn theo vai trò:** Người dùng chỉ được truy cập những nhóm chức năng và hành động liệt kê cho chính vai trò của mình; không vai trò nào được thực hiện hành động thuộc vai trò khác. Sai vai trò → 403.
- **AUTH-RULE-03 — Không tự mở rộng phạm vi:** Không được mở rộng quyền của một vai trò vượt quá đặc tả nếu chưa được duyệt. Điều này được nêu chung và nêu riêng cho Y tế.
- **AUTH-RULE-04 — Phụ huynh chỉ thấy dữ liệu con mình:** Phụ huynh chỉ được xem điểm danh, sức khỏe (gồm lưu ý sức khỏe), sự cố, ảnh hoạt động, hóa đơn, và chỉ được quản lý người đón của trẻ có liên kết trong `child_guardians`; chỉ xem thông báo gửi cho chính mình. Thực đơn tuần là ngoại lệ duy nhất. Ngoài phạm vi → 404 (BR-SCOPE-01, D39 mục 10, D25).
- **AUTH-RULE-05 — Một nguồn phân quyền nhất quán (ghi chú hướng triển khai):** Quyền phải được định nghĩa theo vai trò và không hard-code rải rác nhiều nơi. Mỗi kiểu lọc phạm vi viết một lần và dùng lại (D43 mục 7).
- **AUTH-RULE-06 — Giáo viên chỉ thao tác trên lớp mình:** Mọi thao tác của giáo viên chỉ áp dụng cho trẻ thuộc lớp mà giáo viên là giáo viên chủ nhiệm (`classes.homeroom_teacher_id`) hoặc giáo viên phụ (`class_teachers`); ngoài phạm vi → 404 (D40 mục 2).
- **AUTH-RULE-07 — Không xem chéo vai trò:** Admin chỉ xem số liệu tổng hợp, trừ họ tên, ngày sinh và lớp hiện tại của trẻ khi xếp lớp (FR-CLASS-01) và phản ánh của phụ huynh (FR-COMPLAINT-02); Kế toán không xem điểm danh/sức khỏe, kể cả lưu ý sức khỏe trong hồ sơ trẻ; Y tế không xem điểm danh/phân lớp (D40 mục 3).
- **AUTH-RULE-08 — Backend kiểm tra ở mọi request (Complete Mediation):** Vai trò, trạng thái tài khoản, **phiên bản token** và phạm vi được backend kiểm tra lại ở mỗi request, bất kể request đến từ giao diện, Postman hay Swagger. Tài khoản bị vô hiệu hóa, bị đổi vai trò, đổi email đã xác minh, đổi hoặc đặt lại mật khẩu, hoặc đã đăng xuất đều mất quyền ngay ở request kế tiếp (D20, D43 mục 1, 3; D48).
- **AUTH-RULE-09 — Mặc định từ chối (Secure by Default / Fail Securely):** Không có vai trò mặc định; chức năng không được liệt kê cho vai trò nào thì không ai làm được; khi không xác định được quyền hoặc phạm vi (lỗi, thiếu dữ liệu liên kết) thì từ chối (D43 mục 4–5, D46 mục 3).
- **AUTH-RULE-10 — Ai cũng kết thúc được phiên của chính mình:** Mọi vai trò đều có quyền đăng xuất, và đăng xuất làm mọi phiên của người đó trên mọi thiết bị ngừng dùng được. Không vai trò nào — kể cả Admin — có chức năng "ép đăng xuất người khác" riêng; Admin đạt kết quả tương đương bằng cách vô hiệu hóa tài khoản hoặc đổi vai trò (D48, FR-AUTH-03).
- **AUTH-RULE-11 — Xem ảnh trẻ luôn qua một lần kiểm tra phạm vi mới:** Không vai trò nào nhận được đường dẫn cố định tới file ảnh. Mỗi lượt xem là một lần gọi API, backend kiểm tra vai trò và phạm vi rồi mới cấp đường dẫn có chữ ký, hết hiệu lực sau 60 phút (D53).
- **AUTH-RULE-12 — Danh tính lấy từ phiên đăng nhập:** Người thực hiện, người ghi nhận, người tải lên và "con mình" được xác định từ tài khoản đang đăng nhập, không từ giá trị client gửi (D44 mục 2).

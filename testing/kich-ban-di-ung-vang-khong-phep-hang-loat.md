# Kịch bản dị ứng, vắng không phép, hàng loạt

Thẻ `[Test] Kịch bản dị ứng, vắng không phép, hàng loạt`. Kiểm các AC của đợt D39 mục 19–21 theo
kịch bản người dùng (D31), lần lượt qua giao diện của Giáo viên, Y tế, Kế toán, Phụ huynh và Admin;
ca nào AC ghi "gọi thẳng API", hoặc giao diện đã chặn trước khi gửi, thì gọi API bằng token của vai
trò đó. Người chạy: Kiệt. Kiệt làm giao diện Giáo viên, Y tế, Phụ huynh, nên phần Admin và Kế toán
là phần kiểm khách quan.

## Môi trường và dữ liệu

- Chạy ngày 06/12/2026 (**Chủ nhật**), 17:44–18:10, trên `develop` `35f9c2b` (sau PR #55, #56,
  #57), backend và frontend chạy ở máy, nối database dùng chung.
- Tài khoản: Admin seed và 4 tài khoản test trong biến của Postman Collection. Giáo viên test chủ
  nhiệm Mầm 1 (6 trẻ `[TEST]`); Phụ huynh test liên kết với `[TEST] Bé Postman` (Mầm 1).
- Dữ liệu ghi chỉ dùng bản ghi `[TEST]`, không đổi được và vẫn còn trong database:
  - Điểm danh 06/12/2026 của 6 trẻ Mầm 1: Lê Chi, Phạm Dũng, Võ Hà có mặt; Nguyễn An vắng có phép;
    Postman, Trần Bình vắng không phép. Hai lần liên hệ của Postman.
  - Sức khỏe nhanh 06/12/2026 của Lê Chi (hai bản), Phạm Dũng và Postman, ghi chú bắt đầu bằng
    `[TEST]`.
  - Thành phần gây dị ứng của `[TEST] Bé Postman`: Sữa bò, Trứng.
  - Thực đơn tuần 07/09/2099 (thứ Hai, thứ Tư gắn Trứng); thực đơn `[TEST]` tuần 30/11/2026 của nhóm
    Postman được gắn thêm Sữa bò, Trứng cho thứ Năm (món là sữa tươi, bánh flan).
  - 8 hóa đơn "[TEST] Kịch bản hàng loạt 06/12", 1.000 đồng, `unpaid`.

## Kết quả theo mã AC

### Điểm danh và sức khỏe hàng loạt (Giáo viên)

| Mã AC | Đã làm | Kết quả | Đạt |
| :---- | :---- | :---- | :---: |
| AC-ATT-11 (a) | Lê Chi đã điểm danh có mặt. Màn Điểm danh vào lớp → Điểm danh cả lớp: Nguyễn An vắng có phép, Postman và Trần Bình vắng không phép, còn lại có mặt → Lưu điểm danh. Gọi thẳng `POST /api/attendances/batch` với Lê Chi | Giao diện không đưa Lê Chi vào lô. Lưu **200**, "Đã lưu điểm danh cho 5 trẻ", lớp 6/6. API trả Lê Chi `alreadyCheckedIn: true`, giữ `Present` | ✅ |
| AC-ATT-11 (b) | Gọi lô có `[TEST] Bé Hàng loạt 1` (không thuộc Mầm 1) | **404** "Không tìm thấy trẻ.", không có bản ghi của trẻ này | ✅ |
| AC-HEALTH-19 (a) | Sức khỏe nhanh và sự cố → Ghi cho cả lớp: Lê Chi, Phạm Dũng đủ tâm trạng và ghi chú → Lưu cho cả lớp. Gọi thêm lô Postman + Lê Chi | **201**, "Đã lưu tình trạng sức khỏe cho 2 trẻ."; Phụ huynh test nhận "Giáo viên vừa ghi nhận sức khỏe của bé [TEST] Bé Postman…" và thấy bản ghi ở Sức khỏe và sự cố của con | ✅ |
| AC-HEALTH-19 (b) | Để dòng Phạm Dũng thiếu ghi chú rồi lưu; gọi thẳng API lô có dòng ghi chú rỗng | Giao diện báo "Ghi chú không được để trống." ở dòng đó, không gửi request; API **400** | ✅ |
| AC-HEALTH-19 (c) | Gọi lô Postman + `Hàng loạt 1` | **404**; số bản ghi sức khỏe Phụ huynh thấy giữ nguyên | ✅ |

### Vắng không phép (Giáo viên, Phụ huynh, Admin)

| Mã AC | Đã làm | Kết quả | Đạt |
| :---- | :---- | :---- | :---: |
| AC-ATT-12 | Sau lô điểm danh, Phụ huynh test xem thông báo; Giáo viên mở Vắng không phép cần liên hệ | Phụ huynh nhận "Bé [TEST] Bé Postman được điểm danh vắng không phép ngày 06/12/2026…". Danh sách có Postman với người đón chính và dự phòng (họ tên, mối liên hệ, số điện thoại), "Chưa liên hệ", không có CCCD hay ảnh khuôn mặt | ✅ |
| AC-ATT-13 (a) | Postman → Không liên lạc được → Ghi kết quả | **201**, "Ban giám hiệu đã được báo"; Admin nhận "Giáo viên không liên lạc được với người đón của bé [TEST] Bé Postman (Mầm 1)…"; Postman vào danh sách cần xử lý của Admin | ✅ một phần |
| AC-ATT-13 (b) | Postman → Đã liên lạc được, ghi chú "Bé ốm, mẹ quên báo" | **201**; Postman rời danh sách của Admin, hai lần liên hệ vẫn hiện ở màn Giáo viên, trạng thái điểm danh vẫn `AbsentUnexcused` | ✅ |
| AC-ATT-14 (b) | Admin mở Vắng không phép cần xử lý sau 10:00 | Có Trần Bình (chưa liên hệ lần nào), mỗi dòng chỉ họ tên, lớp, các lần liên hệ; `GET /api/absence-escalations/today` không trả id trẻ | ✅ |
| AC-ATT-15 | Gọi thẳng `POST /api/attendances/{id}/follow-ups`: (a) bản của Phạm Dũng (có mặt); (b) id bản điểm danh không thuộc lớp; (c) Trần Bình, "liên lạc được" không ghi chú. Trên giao diện: bấm Ghi kết quả khi chưa nhập ghi chú | (a) **409**; (b) **404**; (c) **400**; Trần Bình vẫn chưa có lần liên hệ nào. Giao diện báo "Liên lạc được thì phải ghi chú nội dung trao đổi.", không gửi request | ✅ một phần |

### Thành phần gây dị ứng và cảnh báo (Y tế, Kế toán, Phụ huynh, Giáo viên)

| Mã AC | Đã làm | Kết quả | Đạt |
| :---- | :---- | :---- | :---: |
| AC-HEALTH-20 | Y tế → Lưu ý sức khỏe → chọn `[TEST] Bé Postman`, tick Sữa bò và Trứng → Lưu. Gọi thẳng API với [`Milk`, `Milk`] và [`Chocolate`]; Phụ huynh mở Sức khỏe và sự cố của con; Kế toán gọi `GET /api/children/{id}/allergens` | Lưu **200**; hai ca sai **400**, danh sách giữ [`Milk`, `Egg`]; Phụ huynh thấy "Sữa bò và sản phẩm từ sữa", "Trứng"; Kế toán **403** | ✅ |
| AC-MENU-04 | Kế toán → Quản lý thực đơn tuần, tuần 07/09/2099: thứ Hai cháo gà, thứ Tư trứng chiên gắn Trứng → Lưu; rồi thêm "rau cải" vào mô tả thứ Hai → Lưu | Tạo xong, Phụ huynh và Y tế mỗi người nhận "Thực đơn tuần từ 07/09/2099 có món trùng dị ứng của bé [TEST] Bé Postman: thứ Tư (Trứng)."; sửa **200**, không ai nhận thông báo mới (Phụ huynh 27, Y tế 7 trước và sau) | ✅ |
| AC-MENU-05 | Gắn Sữa bò, Trứng cho thứ Năm của thực đơn `[TEST]` tuần này; Phụ huynh mở Thực đơn tuần; gọi `GET /api/weekly-menus` với `childId` của Lê Chi (không liên kết) | (a) Thứ Năm viền đỏ, "Có Sữa bò và sản phẩm từ sữa, Trứng — con [TEST] Bé Postman dị ứng"; (b) **404** "Không tìm thấy trẻ." | ✅ |
| AC-HEALTH-21 | Giáo viên mở cảnh báo hôm nay; xác nhận cho Postman | Danh sách rỗng vì Chủ nhật không có thực đơn; xác nhận **409** "Trẻ không có cảnh báo dị ứng hôm nay nên không cần xác nhận." | ⏸ chưa chạy được |
| AC-HEALTH-22 | — | Cần thực đơn hôm nay | ⏸ chưa chạy được |
| AC-HEALTH-23 | (b) Y tế gọi `GET /api/allergy-warnings?weekStartDate=2099-09-07`; (c) Admin gọi cùng API | (b) Postman ở ngày 09/09 (thứ Tư), mã `Egg`, chưa xác nhận, không kèm lớp; (c) **403** | ✅ một phần |

### Hàng loạt (Kế toán, Admin)

| Mã AC | Đã làm | Kết quả | Đạt |
| :---- | :---- | :---- | :---: |
| AC-TUITION-28 | Học phí và hóa đơn → Lập hàng loạt, mô tả "[TEST] Kịch bản hàng loạt 06/12", 1.000 đồng: lớp `[TEST] Mầm KB` (2 trẻ) → Lập; rồi khối Mầm → Xem trước → Lập; rồi khối Mầm lần nữa | Lớp: 2 hóa đơn. Khối: xem trước "Sẽ lập 6 hóa đơn", bỏ qua Hàng loạt 1, 2; lập **201**, "Đã lập 6 hóa đơn… Bỏ qua 2 trẻ…". Lần nữa: xem trước "Không còn trẻ nào để lập", nút Lập hóa đơn khóa; gọi thẳng API **409**. 8 hóa đơn đều `unpaid`, 8 mã thanh toán khác nhau; Phụ huynh test nhận "Có hóa đơn mới cho bé [TEST] Bé Postman…" | ✅ |
| AC-TUITION-29 | Admin, Giáo viên gọi lập hàng loạt toàn trường; Kế toán gọi với lớp không tồn tại | Admin, Giáo viên **403**; Kế toán **404** "Không tìm thấy lớp."; không có hóa đơn mô tả "[TEST] KB 29" | ✅ |
| AC-TUITION-30 | Kế toán, Giáo viên, Y tế, Phụ huynh gọi `GET /api/classes`; Kế toán gọi `POST /api/classes` | Kế toán **200**, không có lớp đã lưu trữ; ba vai trò kia **403**; Kế toán tạo lớp **403** | ✅ |
| AC-CLASS-13 | `[TEST] Mầm KB` tối đa 4, đang 2 trẻ. Lớp và giáo viên → chọn Hàng loạt 3, 4, 5 → Xếp vào lớp; gọi thẳng API (c) Hàng loạt 3 + Hàng loạt khác khối (53 tháng); (b) Hàng loạt 3, 4 | (a) **409**, "Lớp không đủ chỗ cho tất cả trẻ đã chọn theo sĩ số tối đa. Không trẻ nào được xếp."; (c) **400** "Tuổi của trẻ không khớp…: [TEST] Bé Hàng loạt khác khối. Không trẻ nào được xếp.", Hàng loạt 3 vẫn chưa xếp; (b) **200**, lớp 4/4 | ✅ |

## Chưa kiểm được

- **AC-HEALTH-21, AC-HEALTH-22, AC-HEALTH-23 (a)**: cần thực đơn của **hôm nay**, mà ngày chạy là
  Chủ nhật. Chạy lại vào một ngày thứ Hai đến thứ Sáu: Kế toán tạo hoặc sửa thực đơn `[TEST]` của
  tuần đó, gắn Sữa bò cho hôm nay; Giáo viên mở Lưu ý sức khỏe của lớp, xác nhận Postman, xác nhận
  một trẻ không dị ứng (409); Kế toán đổi món hôm nay từ Sữa bò sang Trứng; Giáo viên mở lại.
- **AC-ATT-13, Admin thứ hai**: chỉ kiểm thông báo ở tài khoản Admin seed; Admin đang hoạt động còn
  lại không phải tài khoản test.
- **AC-ATT-14 (a)**: chạy sau 10:00 nên không kiểm được lúc 9:30.
- **AC-ATT-15 (b)**, **AC-HEALTH-23 (a)**: database chỉ có một Giáo viên đang hoạt động và trẻ vắng
  hôm nay đều ở Mầm 1, nên (b) dùng id bản điểm danh không tồn tại thay cho bản của lớp khác.
- **AC-ATT-11, người ghi nhận**: response điểm danh không có trường người ghi nhận, nên chưa xác
  nhận được người ghi nhận là Giáo viên test qua API.

## Lệch giữa tài liệu và code (báo Lead)

Tài liệu đổi ngày 01/12/2026 (commit `6681e30`, D39 mục 13 và 19); code trên `develop` chưa theo:

1. **Thực đơn chỉ thứ Hai đến thứ Sáu.** D39 mục 13: `day_of_week` 6, 7 phải trả 400. Hiện
   `PUT /api/weekly-menus/{id}` nhận ngày 6 (trả 200; đã gỡ lại ngay khỏi thực đơn `[TEST]`); form
   Kế toán (SCR-ACC-06) còn ô Thứ 7, màn Phụ huynh (SCR-PAR-07) còn dòng Thứ 7 và Chủ nhật.
2. **Mục "Khác" trong danh mục.** D39 mục 19: Y tế hoặc Kế toán thêm mục "Khác" (mã `Other` + id).
   Hiện `GET /api/allergens` chỉ trả 10 mục cố định, chưa có API thêm mục.
3. **Tên gọi.** Tài liệu đổi "dị nguyên" thành "thành phần gây dị ứng"; giao diện Y tế, Kế toán,
   Phụ huynh vẫn ghi "Dị nguyên".

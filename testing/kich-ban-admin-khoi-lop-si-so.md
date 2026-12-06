# Kịch bản Admin: khối, lớp, sĩ số

Thẻ `[Test] Kịch bản Admin: khối, lớp, sĩ số`. Kiểm AC-CLASS-07 … AC-CLASS-12, AC-DASH-02,
AC-DASH-03 theo kịch bản người dùng (D31), chủ yếu qua giao diện Admin; ca nào AC ghi "gọi thẳng
API" hoặc cần hai request cùng lúc thì gọi API bằng token Admin. Người chạy: Kiệt (không làm giao
diện Admin, `onboarding/onboarding-guide.md` §8.3).

## Môi trường và dữ liệu

- Chạy ngày 06/12/2026 (Chủ nhật), 17:40–18:10, trên `develop` `35f9c2b` (sau PR #51, #52, #57),
  backend và frontend chạy ở máy, nối database dùng chung.
- Máy chạy **không có** `Supabase:Url`, `Supabase:ServiceKey` nên không tải được ảnh hoạt động.
- Tài khoản: Admin seed và Giáo viên test trong biến của Postman Collection.
- Dữ liệu ghi chỉ dùng bản ghi `[TEST]` (`testing-strategy.md` §0.3). Lớp tạo để thử:
  `[TEST] Mầm KB` và `[TEST] Mầm KB 3`, cả hai đã lưu trữ khi xong. Trẻ dùng thử: `[TEST] Bé Hàng
  loạt 1` … `4`, `[TEST] Bé Claude 01` (56 tháng, khối Chồi); đã gỡ lớp hết khi xong, lớp Mầm 1, Chồi
  1, Lá 1 trở về số trẻ ban đầu (6, 0, 0).

## Kết quả theo mã AC

| Mã AC | Đã làm | Kết quả | Đạt |
| :---- | :---- | :---- | :---: |
| AC-CLASS-07 (a) | Màn Lớp và giáo viên → Tạo lớp, khối Chồi, tên "Chồi 1" (trùng lớp đang hoạt động) | **409**, hộp thoại báo "Đã có lớp mang tên này (kể cả lớp đã lưu trữ)", không có lớp mới | ✅ |
| AC-CLASS-07 (b) | Lưu trữ `[TEST] Mầm KB 3` rồi tạo lại lớp cùng tên | **409**, cùng thông báo | ✅ |
| AC-CLASS-07 (c) | Tạo `[TEST] Mầm KB`, khối Mầm, tối thiểu 2, tối đa 3 | **201**, thẻ lớp ở khối Mầm, 0 trẻ, chưa có giáo viên | ✅ |
| AC-CLASS-08 | Mầm 1 còn 6 trẻ: xem nút Lưu trữ; gọi thẳng `POST /api/classes/{id}/archive` cho `[TEST] Mầm KB` khi còn 2 trẻ | Nút Lưu trữ mờ, kèm dòng "Lưu trữ được khi lớp không còn trẻ."; API **409** "Lớp vẫn còn trẻ…", lớp vẫn hoạt động, giữ trẻ | ✅ |
| AC-CLASS-09 | `[TEST] Mầm KB 3` không có trẻ, gán Giáo viên test làm chủ nhiệm, rồi Lưu trữ trên giao diện. Sau đó (a) xem danh sách lớp; (b) xếp `[TEST] Bé Hàng loạt 4` vào lớp này qua API; (c) Giáo viên gọi `GET /api/homeroom-classes` | Lưu trữ **200**, báo "Đã lưu trữ lớp [TEST] Mầm KB 3."; (a) không còn lớp này; (b) **409** "Lớp này đã được lưu trữ…"; (c) chỉ còn Mầm 1 | ✅ một phần |
| AC-CLASS-10 | `[TEST] Mầm KB` tối đa 3, đang 2 trẻ. Gửi cùng lúc (hai luồng chờ nhau rồi bắn) xếp `Hàng loạt 3` và `Hàng loạt 4` | Một yêu cầu **200**, yêu cầu kia **409** "Lớp đã đủ sĩ số tối đa…"; lớp đúng 3/3, trẻ bị từ chối vẫn chưa xếp lớp | ✅ |
| AC-CLASS-11 | Lớp 2 trẻ, tối đa 3: Sửa lớp, đặt tối đa (a) 1; (b) 2 | (a) **409**, hộp thoại báo "Sĩ số tối đa không được nhỏ hơn số trẻ đang có trong lớp."; (b) **200**, thẻ lớp hiện "2 trẻ · tối đa 2 (đã đủ)". Xếp thêm `Hàng loạt 3` vào lớp đã đủ trên giao diện: **409** "Lớp đã đủ sĩ số tối đa, không xếp thêm trẻ." | ✅ |
| AC-CLASS-12 | Lớp có sĩ số tối thiểu: xem thẻ lớp; xếp `Hàng loạt 1` vào lúc lớp 0 trẻ, tối thiểu 2; đặt tối thiểu 5 khi lớp có 3 trẻ rồi bấm Gỡ lớp `Hàng loạt 3` | Thẻ hiện "Dưới sĩ số tối thiểu" khi ít trẻ hơn, mất cảnh báo khi đủ đúng 2 trẻ; xếp **200**, gỡ **200**; sau khi gỡ (2 trẻ, tối thiểu 5) cảnh báo vẫn hiện | ✅ |
| AC-DASH-02 | Xếp `[TEST] Bé Claude 01` vào Chồi 1 để khối Chồi có trẻ, mở Tổng quan | "9 trẻ", Mầm 8, Chồi 1, Lá 0; khớp `GET /api/dashboard/child-statistics`. Trẻ tính theo khối của lớp hiện tại | ✅ |
| AC-DASH-03 | Mở Tổng quan, đối chiếu `GET /api/dashboard/attendance-statistics` | "Điểm danh tháng 12/2026": 33,3% toàn trường, Mầm 33,3% (1 `Present` trên 3 bản ghi), Chồi và Lá "–" vì chưa có bản ghi; khớp API | ✅ |

## Chưa kiểm được

- **AC-CLASS-09, phần ảnh**: máy thiếu khóa Supabase nên không tải được ảnh vào lớp để xem ảnh còn
  sau khi lưu trữ. **Giáo viên phụ T2**: database chỉ còn một tài khoản Giáo viên đang hoạt động
  (Giáo viên test), nên chỉ kiểm được giáo viên chủ nhiệm mất lớp.
- **AC-DASH-03, bản ghi ngoài tháng**: chỉ đối chiếu số trên giao diện với API, chưa dựng bản ghi
  tháng trước để thấy nó bị loại khỏi tỷ lệ.

## Ghi chú cho người chạy lại

- **Trẻ chuyển lớp thì phụ huynh không còn thấy ảnh của lớp cũ** (D39 mục 10, FR-MEDIA-02): ảnh
  hoạt động lọc theo lớp hiện tại của con, không giữ theo lớp đã từng học. Khi máy có khóa Supabase,
  chạy thêm: Giáo viên chia sẻ một ảnh vào lớp A của `[TEST] Bé Postman` → Phụ huynh test thấy ảnh →
  Admin chuyển trẻ sang lớp B → Phụ huynh mở lại Ảnh hoạt động, ảnh của lớp A không còn.
- Gán một giáo viên làm chủ nhiệm lớp thứ hai làm Giáo viên test thấy hai lớp ở `GET
  /api/homeroom-classes`; lưu trữ lớp đó xong thì về lại một lớp. Nhớ lưu trữ lớp `[TEST]` khi xong để
  màn Giáo viên không đổi.

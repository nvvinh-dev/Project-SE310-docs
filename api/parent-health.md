# API phụ huynh xem sức khỏe của con — FR-HEALTH-05

Đã merge [PR #58](https://github.com/nvvinh-dev/Project-SE347/pull/58) vào `develop` ngày
27/10/2026. Truy vết: FR-HEALTH-05, BR-HEALTH-06, AC-HEALTH-10/11/12, UC-HEALTH-04,
D39 mục 10 và D45. Endpoint chỉ đọc, không cần migration.

## 1. Request và phạm vi

`GET /api/children/{childId}/health`

- Gửi `Authorization: Bearer <token>` của **Phụ huynh**. Admin, Kế toán, Giáo viên và Y tế
  không được gọi endpoint này.
- `childId` là Guid lấy từ `GET /api/children/mine`. Không nhận body, không có query lọc
  hoặc phân trang; `page`/`pageSize` không làm thay đổi kết quả.
- Danh tính phụ huynh lấy từ claim `sub`. Cả truy vấn trẻ, sức khỏe nhanh và số đo đều lọc
  liên kết trong `child_guardians`; không phụ thuộc trẻ có lớp hay không.
- Trẻ không liên kết và trẻ không tồn tại cùng trả 404 với cùng nội dung.

## 2. Response 200

Response theo `ApiResponse<T>`: `{ success, data, message, errors }`. `data` chỉ có ba khóa:

| Trường | Dữ liệu |
| :---- | :---- |
| `healthNotes` | Chuỗi lưu ý hiện hành; `null` nếu không có, rỗng hoặc chỉ có khoảng trắng |
| `quickHealthStatuses` | Danh sách `{ id, recordedAtUtc, mood, temperatureCelsius, notes }` |
| `growthMeasurements` | Danh sách `{ id, measuredAtUtc, heightCm, weightKg }` |

- Mỗi danh sách sắp theo thời điểm **giảm dần**, trùng thời điểm thì `id` **tăng dần**;
  trả toàn bộ, không phân trang. Loại nào chưa có bản ghi thì danh sách đó là `[]`.
- `id` của từng bản ghi là Guid. `recordedAtUtc` và `measuredAtUtc` là thời điểm UTC,
  JSON có hậu tố `Z`; frontend chuyển sang giờ địa phương khi hiển thị.
- `mood`: `Happy` (vui vẻ), `Normal` (bình thường), `Tired` (mệt), `Fussy` (quấy khóc).
  `notes` là chuỗi ghi chú của bản ghi nhanh. `temperatureCelsius` là số hoặc `null`.
- `heightCm`, `weightKg` là số hoặc `null`; một lần đo có ít nhất một giá trị. Frontend
  không đổi `null` thành 0 và không giả định mỗi bản ghi có cả chiều cao lẫn cân nặng.
- Không trả thông tin trẻ/lớp/người ghi nhận, khóa `type`, sự cố hoặc ảnh sự cố. Sự cố
  của con có route riêng (FR-INCIDENT-03, D39 mục 10): `GET /api/children/{childId}/incidents`
  cho danh sách, `GET /api/children/{childId}/incidents/{incidentId}` cho một sự cố kèm ảnh.

Ví dụ **minh họa hợp đồng**, không phải dữ liệu sức khỏe đang có trong DB chung:

```json
{
  "success": true,
  "data": {
    "healthNotes": "Dị ứng tôm, cua",
    "quickHealthStatuses": [
      {
        "id": "11111111-1111-4111-8111-111111111111",
        "recordedAtUtc": "2026-10-27T03:00:00Z",
        "mood": "Tired",
        "temperatureCelsius": 37.8,
        "notes": "Bé mệt, ăn ít"
      }
    ],
    "growthMeasurements": [
      {
        "id": "22222222-2222-4222-8222-222222222222",
        "measuredAtUtc": "2026-10-27T02:00:00Z",
        "heightCm": 98.5,
        "weightKg": null
      }
    ]
  },
  "message": null,
  "errors": null
}
```

Con mình chưa có lưu ý hay bản ghi nào vẫn trả 200:
`data = { "healthNotes": null, "quickHealthStatuses": [], "growthMeasurements": [] }`.

## 3. Mã lỗi và giới hạn chỉ đọc

| Tình huống | HTTP | Message |
| :---- | :---- | :---- |
| Thiếu token hoặc token sai | 401 | `Chưa đăng nhập hoặc token không hợp lệ.` |
| Đã xác thực nhưng sai vai trò | 403 | `Bạn không có quyền thực hiện hành động này.` |
| Guid hợp lệ nhưng trẻ không tồn tại hoặc không liên kết | 404 | `Không tìm thấy trẻ.` |
| `childId` không phải Guid, không khớp route | 404 | `Không tìm thấy đường dẫn yêu cầu.` |
| `POST`/`PUT`/`DELETE` vào route sức khỏe trên | 405 | `Phương thức HTTP không được hỗ trợ cho đường dẫn này.` |

Lỗi có `success: false`, `data: null`; message 401 có thể khác nếu token hết hạn hoặc
phiên/tài khoản bị thu hồi, theo cơ chế xác thực chung. Endpoint không có body/query cần
validator; id sai dạng được ràng buộc route chặn, không trả lỗi validation 400.

Phụ huynh gọi `POST /api/quick-health-statuses` hoặc
`POST /api/children/{childId}/growth-measurements` nhận **403**. Các route đọc số đo của
Y tế (`GET /api/children/{childId}/growth-measurements`, `GET /api/growth-measurements/{id}`)
giữ nguyên chỉ Y tế, phụ huynh gọi cũng 403. Số đo đã tạo không có chức năng sửa hoặc xóa.
Phụ huynh gọi route ghi lưu ý sức khỏe của FR-HEALTH-06
(`PUT /api/children/{childId}/health-notes`) cũng nhận **403**.

## 4. Tích hợp và kiểm thử

Frontend chọn con qua `/api/children/mine`, rồi lấy sức khỏe bằng một lần gọi. Hiện lưu ý
ở đầu trang kèm nhắc "sai hoặc thiếu thì báo Y tế"; hiển thị danh sách rỗng riêng cho từng
loại bản ghi. Chỉ đọc, không có nút tạo/sửa/xóa sức khỏe.

Kết quả thực tế và các ca còn thiếu dữ liệu được ghi tại
[hướng dẫn test §6.1](../testing/huong-dan-test-hien-tai.md). Không coi ví dụ JSON ở trên là
bằng chứng đã kiểm end-to-end với bản ghi đầy đủ.

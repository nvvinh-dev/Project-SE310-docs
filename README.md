# Tài liệu — Hệ thống quản lý nhà trẻ (SE310)

Tài liệu nội bộ của nhóm: yêu cầu chức năng, phân quyền, thiết kế dữ liệu và API. Mã nguồn nằm
ở repo [`Project-SE310`](https://github.com/nvvinh-dev/Project-SE310).

## Lấy tài liệu

Clone vào thư mục `docs/` bên trong repo mã nguồn:

```bash
cd Project-SE310
git clone https://github.com/nvvinh-dev/Project-SE310-docs.git docs
```

Repo mã nguồn bỏ qua thư mục `docs/` qua `.gitignore`, nên hai repo không đụng nhau. Nhận bản
mới bằng `git -C docs pull`.

## Cấu trúc

| Đường dẫn | Nội dung |
| :-- | :-- |
| `DECISIONS.md` | Quyết định kỹ thuật `Dxx` mà code và tài liệu trích dẫn |
| `CLAUDE.md` | Hướng dẫn cho Claude Code khi làm việc trong repo mã nguồn |
| `requirements/` | Yêu cầu chức năng (FR), yêu cầu phi chức năng (NFR), tiêu chí nghiệm thu (AC) |
| `business/` | Quy tắc nghiệp vụ (BR), use case, vai trò và ma trận quyền |
| `database/` | Thiết kế database và sơ đồ ERD |
| `architecture/` | Kiến trúc 4 lớp, xử lý lỗi, log, ranh giới lưu ảnh và thanh toán |
| `api/` | Quy ước viết API: route, status code, DTO, phân quyền; hợp đồng API `openapi.json` và ghi chú đi kèm; phần đã triển khai `da-trien-khai.md`; ghi chú kiến trúc backend `backend-notes.md` |
| `frontend/` | Màn hình (mã `SCR-*`), điều hướng theo vai trò, hành vi từng màn hình; design system; quy ước code và kiến trúc frontend |
| `onboarding/` | Hướng dẫn cài đặt, quy trình làm việc, cấu trúc board Trello |
| `testing/` | Chiến lược kiểm thử; Postman Collection dùng chung |

## Quy trình

- Chỉ nhóm trưởng sửa tài liệu; thành viên chỉ `git -C docs pull`. Thấy tài liệu sai hoặc thiếu
  thông tin để code thì báo nhóm trưởng.
- Nhóm trưởng commit thẳng lên `main`, không tạo nhánh, không mở pull request.
- Commit theo Conventional Commits, mô tả bằng tiếng Việt, ví dụ `docs: thêm danh sách yêu cầu`.
- Không ghi secret (connection string, khóa ký JWT, mật khẩu) vào tài liệu.

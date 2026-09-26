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

| Thư mục | Nội dung |
| :-- | :-- |
| `requirements/` | Danh sách yêu cầu chức năng, ma trận vai trò–quyền |

Các thư mục khác (thiết kế database, quy ước API) thêm khi cần.

## Quy trình

- Không commit thẳng lên `main`: làm trên một nhánh riêng, mở pull request, Vinh duyệt rồi
  merge bằng merge commit.
- Commit theo Conventional Commits, mô tả bằng tiếng Việt, ví dụ `docs: thêm danh sách yêu cầu`.
- Không ghi secret (connection string, khóa ký JWT, mật khẩu) vào tài liệu.

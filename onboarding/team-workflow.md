# Quy trình làm việc — từ Trello tới GitHub

Tài liệu này đi qua một vòng làm việc hoàn chỉnh cho **một thẻ Trello**: nhận thẻ, lấy code mới
nhất, code, commit, push, mở Pull Request, rồi đóng thẻ. Làm xong thẻ này thì lặp lại cho thẻ
tiếp theo.

Setup máy lần đầu (cài .NET, Node, user-secrets, chạy thử) nằm ở `onboarding-guide.md` §1–§3.
Tài liệu này giả định máy bạn đã build và chạy được dự án.

| | Địa chỉ |
| :---- | :---- |
| Repo GitHub | https://github.com/nvvinh-dev/Project-SE310 |
| Board Trello | https://trello.com/b/RSR2sAsG/project-se310 |

Mọi lệnh git trong tài liệu chạy được ở cả PowerShell lẫn Git Bash. Mỗi khối lệnh chỉ có một
lệnh, gõ lần lượt từng khối.

Nhóm trưởng và người review:

| Vai trò | GitHub | Phụ trách |
| :---- | :---- | :---- |
| Lead (nhóm trưởng) | `@nvvinh-dev` | Duyệt migration, package mới, quyết định kỹ thuật; cập nhật backend (§3.4); review PR backend và file ở gốc repo |
| Review backend | `@broccoli2609` | Review PR backend cùng Lead |
| Review frontend | `@QuangGiang06`, `@Ender-Via` | Review PR frontend; hai người duyệt PR của nhau |

Trong tài liệu này, "Lead" là nhóm trưởng.

---

## 0. Một vòng làm việc gồm 9 bước

| Bước | Làm ở đâu | Việc cần làm |
| :---- | :---- | :---- |
| 1 | Trello | Chọn thẻ của mình, kéo sang cột **Đang làm** |
| 2 | Git | Cập nhật `develop`, đưa code mới nhất vào nhánh module của mình |
| 3 | Máy của bạn | Code, tick từng mục trong checklist **Definition of Done** của thẻ |
| 4 | Git | Commit |
| 5 | Git | Push nhánh lên GitHub |
| 6 | GitHub | Mở Pull Request vào `develop`; GitHub tự gán người review theo phần code bạn sửa |
| 7 | Trello | Kéo thẻ sang **Chờ Review (PR)**, bình luận số PR vào thẻ |
| 8 | GitHub | Sửa theo góp ý của người review cho tới khi PR được duyệt |
| 9 | Trello + Git | PR được merge: kéo thẻ sang **Done**, cập nhật lại máy |

---

## 1. Đọc board Trello

### 1.1 Năm cột

| Cột | Thẻ nằm ở đây khi | Ai kéo thẻ vào |
| :---- | :---- | :---- |
| **Backlog** | Đã tạo, chưa ai bắt đầu | — |
| **Chờ quyết định** | Bị chặn quá 3 ngày, hoặc vướng một câu hỏi cần Lead trả lời | Người phụ trách thẻ |
| **Đang làm** | Đang code. Mỗi người **tối đa 2 thẻ** ở cột này | Người phụ trách thẻ |
| **Chờ Review (PR)** | Đã mở PR vào `develop`, đang chờ review | Người phụ trách thẻ |
| **Done** | PR đã được merge vào `develop` | Người phụ trách thẻ |

### 1.2 Nhãn — tìm thẻ của mình

Mỗi thẻ được gán cho đúng người phụ trách (thành viên của thẻ) và có **đúng 2 nhãn**:

- **Nhãn người:** `vinh - lead`, `Đức`, `Giang`, `Kiệt`.
- **Nhãn tầng:** `BE`, `FE`, `test`, `docs`.

Để chỉ xem thẻ của mình: gõ phím `q` (lọc thẻ được gán cho bạn), hoặc bấm **Bộ lọc** (Filter)
trên thanh đầu board rồi chọn tên hay nhãn của mình. Muốn xem mọi việc backend thì chọn nhãn
`BE`.

### 1.3 Đọc một thẻ

Mở thẻ ra sẽ thấy:

| Phần | Nội dung |
| :---- | :---- |
| **Tiêu đề** | Mã FR và mô tả ngắn, ví dụ `[FR-ATT-01] Điểm danh vào lớp`. Thẻ kỹ thuật bắt đầu bằng `[KT]`, thẻ giao diện có `[FE]`, thẻ kiểm thử có `[Test]` |
| **Ngày hạn** | 23:59 của ngày ghi trên thẻ. Thẻ chuyển vàng khi sắp tới hạn, đỏ khi quá hạn |
| **Mô tả** | Người phụ trách, tầng, hạn, mã tiêu chí nghiệm thu (AC-*), và phần **Ghi chú** nói rõ phải làm gì, bị chặn bởi thẻ nào |
| **Checklist "Definition of Done"** | Những việc phải xong trước khi được mở PR. Thẻ frontend có 9 mục, ba thẻ dashboard (cả backend lẫn giao diện) 18 mục, thẻ `[KT] Đặt bucket Storage sang private` 5 mục. Mỗi thẻ #218–#220 có 7 mục, #221 có 5 mục. Các thẻ backend còn lại không có checklist trên board này (§3.4) |

Đọc phần Ghi chú trước tiên: nếu ghi "chờ ..." hoặc "làm sau ..." thì thẻ đó đang bị một thẻ
khác chặn.

---

## 2. Bước 1 — Nhận thẻ

1. Lọc theo nhãn tên mình (mục 1.2).
2. Chọn thẻ **không bị chặn** và có **hạn gần nhất**. Khi phân vân giữa hai thẻ, ưu tiên thẻ mà
   nhiều người khác đang chờ — thứ tự ưu tiên chung ở `trello-board.md` §7.
3. Kiểm tra cột **Đang làm** đã có đủ 2 thẻ của mình chưa. Đủ rồi thì làm xong một thẻ trước.
4. Kéo thẻ sang **Đang làm**.
5. Trước khi code, mở các tài liệu mà thẻ trích:
   - mã AC-* → `docs/requirements/acceptance-criteria.md` (Cho trước / Khi / Thì);
   - mã BR-* → `docs/business/business-rules.md`;
   - mã Dxx → `docs/DECISIONS.md`;
   - thẻ backend → đọc thêm `docs/api/api-conventions.md`.

---

## 3. Bước 2 — Lấy code mới nhất

### 3.1 Nhánh nào của ai

Không ai code trực tiếp trên `develop`. Mỗi nhánh dùng cho một nhóm thẻ, suốt cả module (không
tạo nhánh mới cho từng thẻ), và **chỉ một người làm trên một nhánh**. Pull Request gồm mọi commit
của nhánh chưa có trong `develop`, nên hai người chung một nhánh thì PR của người này sẽ lẫn code
chưa xong của người kia.

| Nhánh | Người | Thẻ |
| :---- | :---- | :---- |
| `feature/fe-teacher` | Kiệt | `[FE] Layout + menu điều hướng cho vai trò Giáo viên và Y tế`, `[FE][FR-ATT-01]`, `[FE][FR-ATT-03]`, `[FE][FR-HEALTH-01, FR-INCIDENT-01/02]`, `[FE][FR-PICKUP-01/02]`, `[FE][FR-HEALTH-07]`, `[FE][FR-MEDIA-01]`, `[FE][FR-HEALTH-07] Màn hình lưu ý sức khỏe của lớp`, `[FE][FR-ATT-04] Giáo viên liên hệ trẻ vắng không phép`, `[FE] Điểm danh và sức khỏe nhanh hàng loạt`, `[FE][FR-HEALTH-09]` |
| `feature/fe-medical` | Kiệt | `[FE] Chuyển trang đăng nhập sang React Hook Form`, `[FE] Đọc fullName từ GET /api/auth/me khi khôi phục phiên`, `[FE] Bộ component dùng chung`, `[FE][FR-HEALTH-02/03]`, `[FE][FR-HEALTH-04]`, `[FE][FR-HEALTH-06, FR-NOTI-02]`, `[FE] Trang đăng nhập dùng token màu của design system`, `[FE] Gom component trùng giữa các vai trò vào src/components`, `[FE][FR-HEALTH-08] Y tế ghi dị nguyên và xem cảnh báo tuần` |
| `feature/fe-parent` | Kiệt | `[FE] Layout + menu điều hướng cho vai trò Kế toán và Phụ huynh`, `[FE][FR-ATT-02]`, `[FE][FR-MENU-02]`, `[FE][FR-HEALTH-05, FR-INCIDENT-03]`, `[FE][FR-TUITION-05]`, `[FE][FR-MEDIA-02]`, `[FE][FR-PICKUP-03, FR-NOTI-01]`, `[FE][FR-COMPLAINT-01]`, `[FE][FR-HEALTH-08] Phụ huynh xem dị nguyên và cảnh báo trên thực đơn` |
| `feature/fe-accounting` | Lead | `[FE][FR-STU-01/02]`, `[FE][FR-TEACHER-01]`, `[FE][FR-MENU-01]`, `[FE][FR-TUITION-01/02/06]`, `[FE][FR-NOTI-03]`, `[FE][FR-TUITION-03/04]`, `[FE][FR-MENU-03]`, `[FE][FR-TUITION-10]`, `[FE][FR-TUITION-09]` |
| `feature/fe-admin` | Giang | #217 [FE][FR-AUTH-04] Xác thực OTP email và bảo vệ tài khoản phụ huynh, `[FE] Layout + menu điều hướng cho vai trò Admin`, `[FE][FR-USER-01/02]`, `[FE][FR-CLASS-01]`, `[FE][FR-CLASS-02]`, `[FE][FR-COMPLAINT-02]`, `[FE] Bỏ bản trùng normalizeForSearch ở màn hình tài khoản`, `[FE][FR-CLASS-03]`, `[FE][FR-CLASS-04]`, `[FE] Khung đăng nhập mới và logo`, `[FE][FR-ATT-04] Admin xem trẻ vắng không phép cần xử lý`, `[FE] Xếp nhiều trẻ vào một lớp` |
| `feature/dashboard` | Giang | `[FR-DASH-01/02]`, `[FR-DASH-03]`, `[FR-DASH-04]`, `[FR-DASH-02/03] Thống kê theo khối` — cả backend lẫn giao diện dashboard |
| `feature/be-auth-otp` | Đức (`@broccoli2609`) | FR-AUTH-04 trong Project-SE310. #218 migration, #219 dịch vụ OTP, #220 API và phân quyền. |

**Thẻ không cần nhánh trên repo này:** các thẻ backend do Lead cập nhật theo mục 3.4,
`[KT] Đặt bucket Storage sang private` (cấu hình trên Supabase, không có code), `[KT] Gửi connection
string và khóa JWT cho nhóm` và mọi thẻ `[Test]` (Postman Collection nằm ở repo tài liệu).

Đức dùng chung nhánh `feature/be-auth-otp` cho ba thẻ. Lần đầu, khi cây làm việc sạch, chạy `git fetch origin`. Nếu nhánh chưa có trên remote và máy, chạy `git switch --no-track -c feature/be-auth-otp origin/develop` rồi `git push -u origin feature/be-auth-otp`. Nếu đã có nhánh, dùng mục 3.2. Thẻ ngoài bảng cần hỏi Lead trước khi tạo nhánh.

Riêng #217, Giang sửa luồng OTP trên trang đăng nhập, mục Tài khoản và giao diện mời phụ huynh ở `feature/fe-admin`. Phối hợp với Kiệt khi đụng phần đăng nhập dùng chung.

Frontend chia nhánh theo vai trò: màn hình của vai trò nào nằm ở nhánh của vai trò đó. Layout
Giáo viên/Y tế nằm ở `feature/fe-teacher`, layout Kế toán/Phụ huynh ở `feature/fe-parent`; trang
đăng nhập ngoài phạm vi #217, phần khôi phục phiên và bộ component dùng chung không thuộc vai trò nào nên nằm ở
`feature/fe-medical`. Ba nhóm thẻ khởi động của Kiệt nằm ở ba nhánh khác nhau, nên khi một PR đang
chờ review vẫn làm được các thẻ còn lại. Các màn hình khác cần layout và bộ component dùng chung
(Lead và Giang cũng dùng lại bộ component), nên chỉ bắt đầu sau khi các PR đó đã merge vào
`develop`.

**Thẻ phụ thuộc thẻ ở nhánh khác** chỉ bắt đầu được khi PR của thẻ kia đã merge vào `develop`. Ví
dụ màn hình Kế toán trên `feature/fe-accounting` cần layout ở `feature/fe-parent`: chờ PR đó merge,
rồi merge `develop` vào nhánh của mình (mục 3.2) là có code. Thẻ giao diện chờ backend thì nối API
được khi code backend đã vào `develop` của repo này (§3.4); trước đó làm giao diện
với dữ liệu giả (mục 10).

**Khi một nhánh đang có PR chờ review**, mọi commit push thêm lên nhánh đó sẽ tự vào PR đang mở.
Vì vậy trong lúc chờ review, làm thẻ tiếp theo ở một nhánh khác của mình.

Các ví dụ bên dưới dùng `feature/fe-teacher`; thay bằng nhánh của bạn.

### 3.2 Lệnh cập nhật — chạy mỗi lần bắt đầu làm việc

Trước tiên kiểm tra máy không còn thay đổi chưa commit:

```bash
git status
```

Phải thấy `nothing to commit, working tree clean`. Nếu còn thay đổi, commit chúng trước
(mục 4) rồi mới đổi nhánh.

Cập nhật `develop`:

```bash
git checkout develop
```

```bash
git pull
```

Cập nhật tài liệu, nhất là khi Lead báo có thay đổi (thư mục `docs/` là repo tài liệu riêng —
`onboarding-guide.md` §3.1):

```bash
git -C docs pull
```

Chuyển sang nhánh module của mình (lần đầu, lệnh này tự tạo nhánh ở máy và nối với nhánh
trên GitHub):

```bash
git fetch origin
```

```bash
git checkout feature/fe-teacher
```

Lấy phần code bạn đã push trước đó (nếu làm trên nhiều máy), rồi đưa `develop` vào nhánh:

```bash
git pull
```

```bash
git merge develop
```

Sau khi merge, build lại để chắc code của người khác không làm hỏng phần của bạn. Backend:

```bash
dotnet build backend/NhaTreManagement.slnx
```

Frontend (chạy trong thư mục `frontend`; `npm install` chỉ cần khi `package.json` thay đổi):

```bash
npm install
```

```bash
npm run build
```

### 3.3 Khi `git merge develop` báo xung đột

Git sẽ liệt kê các file bị xung đột (`CONFLICT (content): Merge conflict in ...`).

1. Mở từng file, tìm đoạn nằm giữa `<<<<<<<` và `>>>>>>>`.
2. Giữ lại phần đúng. Với `Program.cs`, xung đột thường là do hai người cùng thêm dòng đăng ký
   DI — **giữ cả hai phía**.
3. Xóa các dòng `<<<<<<<`, `=======`, `>>>>>>>`.
4. Build lại cho sạch, rồi hoàn tất merge:

```bash
git add <file đã sửa>
```

```bash
git commit
```

Không chắc nên giữ phần nào thì hủy merge và hỏi Lead:

```bash
git merge --abort
```

### 3.4 Phạm vi sửa backend và duyệt migration

Giang làm dashboard trên `feature/dashboard`. Đức được sửa `backend/` trực tiếp trong Project-SE310 trên `feature/be-auth-otp` theo đúng ba thẻ dưới đây. Cả hai mở PR vào `develop`.

| Thẻ của Đức | Phạm vi | Điều kiện bàn giao |
|---|---|---|
| [#218](https://trello.com/c/5eLqHHdX) | Trạng thái chờ kích hoạt, dữ liệu OTP và ràng buộc sự kiện D50. Chỉ thẻ này được tạo migration. | Đức sinh SQL, nêu cách giữ liên kết trẻ và xử lý tài khoản có sẵn, demo. Lead duyệt SQL trước khi merge và chạy trên Project-SE310 khi code vào `develop`. |
| [#219](https://trello.com/c/6XmEwWbx) | Dịch vụ Gmail SMTP, sinh và xác minh OTP, hạn mức D20, D54. | Dùng cấu trúc #218, giữ bí mật ngoài repo. |
| [#220](https://trello.com/c/dVM98Yzr) | API xác thực, quản lý tài khoản, giới hạn quyền Admin, liên kết trẻ, thu hồi phiên và ghi sự kiện liên quan FR-AUTH-04. | Sau #218 và #219, Đức gửi thay đổi API và ca Postman cho Lead cập nhật OpenAPI, ghi chú API và collection trong repo tài liệu. Bàn giao cho Giang tích hợp #217. |

Mỗi PR của Đức cần Lead (`@nvvinh-dev`) duyệt. Build backend 0 cảnh báo, ghi kết quả kiểm thử theo AC. Đức không tự áp dụng SQL lên DB chung. #218 chỉ sang Done khi Lead đã chạy và kiểm tra migration. #221 là thẻ kiểm thử, không cấp thêm quyền sửa backend.

- Ngoài hai phạm vi trên, Lead đưa backend vào `develop` bằng commit `chore: cập nhật backend`,
  không mở PR, không cần duyệt. Sau mỗi lần cập nhật, lấy code mới theo mục 3.2.
- Lần cập nhật có migration thì Lead chạy migration lên database ngay khi code vào `develop`, rồi
  bật RLS cho bảng mới nếu có (mọi bảng của database đều bật RLS để chặn truy cập qua Data API của
  Supabase).
- Lỗi hoặc yêu cầu ngoài phạm vi được giao thì báo Lead.
- Với thẻ do Lead cập nhật, khi code đã vào `develop` và migration liên quan đã chạy, chuyển thẻ sang **Done**
  (`trello-board.md` §3.4).

### 3.5 Nhánh `main` — bản để chấm

Thầy chấm trên nhánh `main`. Chỉ Lead đưa code vào `main`, bằng cách merge `develop` vào `main`
(merge commit, không squash) rồi push; không ai mở PR vào `main` và không ai commit thẳng lên đó.

- **Hằng tuần:** 23:59 Chủ nhật (15/11, 22/11, 29/11, 06/12, 13/12/2026), Lead merge `develop` vào
  `main` nếu `develop` build sạch (backend 0 warning, `npm run build` sạch). PR chưa merge vào
  `develop` trước giờ đó thì chờ tuần sau.
- **Bản nộp:** 23:59 Chủ nhật 20/12/2026. Hạn của thẻ cuối cùng là 04/12/2026, hai tuần còn lại để
  kiểm thử và sửa lỗi. Từ 19/12 chỉ merge PR sửa lỗi vào `develop`. Phần khắc phục quyền đặt mật khẩu thay phụ huynh được giới hạn ở FR-AUTH-04 (#217–#220), qua PR và duyệt theo mục 6.3. Không tự đưa thay đổi này lên `main`.
- Ngày nộp chính thức của môn khác mốc trên thì Lead sửa mốc ở đây và báo trong group.

---

## 4. Bước 3 và 4 — Code và commit

### 4.1 Trong lúc code

- Làm xong mục nào trong checklist **Definition of Done** thì tick mục đó trên thẻ Trello luôn,
  đừng dồn tới cuối.
- Chỉ sửa file thuộc phạm vi thẻ. Trong `Program.cs` chỉ thêm DI của module mình. Riêng #219–#220, Đức được đăng ký thêm cấu hình và chính sách giới hạn OTP theo D54, giữ nguyên chính sách đăng nhập và webhook.
- Không thêm package mới khi chưa hỏi Lead (D35).
- Chỉ Đức được tạo migration cho #218 theo mục 3.4. Lead duyệt và chạy SQL trên database chung, xem `onboarding-guide.md` mục 6.
- Dữ liệu test tạo trên database dùng chung đặt tên dễ nhận ra (ví dụ `Bé Test Đức 01`) và tự
  dọn khi xong.

### 4.2 Commit

Xem lại mình sắp commit những gì:

```bash
git status
```

```bash
git diff
```

Đưa file vào commit — nêu rõ từng file hoặc thư mục, tránh gom nhầm file không liên quan:

```bash
git add "frontend/src/app/(teacher)/teacher/attendance"
```

Kiểm tra lần cuối những gì đã được đưa vào:

```bash
git diff --staged
```

Commit:

```bash
git commit -m "feat(fe-teacher): thêm giao diện điểm danh vào lớp"
```

**Định dạng commit message:** `<loại>(<phạm vi>): <mô tả ngắn bằng tiếng Việt>`. Phần phạm vi
có thể bỏ.

| Loại | Dùng khi |
| :---- | :---- |
| `feat` | Thêm chức năng mới |
| `fix` | Sửa lỗi |
| `refactor` | Sắp xếp lại code, không đổi hành vi |
| `docs` | Sửa README hoặc chú thích |
| `chore` | Cấu hình, `.gitignore`, việc lặt vặt |

Commit nhỏ và thường xuyên: mỗi commit làm trọn một việc (một DTO, một endpoint, một màn hình)
thì khi cần tìm lỗi sẽ dễ hơn nhiều.

**Không bao giờ đưa vào commit của repo mã nguồn:** thư mục `docs/` (gồm `DECISIONS.md`), file
`.docx`, thư mục `.postman/`, `postman/`, connection string, `Jwt:Key`, service key. Các đường
dẫn tài liệu đã bị `.gitignore` chặn — đừng ép thêm bằng `git add -f`. Thư mục `docs/` là repo
tài liệu riêng, chỉ Lead commit và push vào đó; bạn chỉ pull.

---

## 5. Bước 5 — Push

```bash
git push origin feature/fe-teacher
```

Push ít nhất một lần vào cuối mỗi buổi làm việc, kể cả khi chưa xong thẻ: code chỉ thật sự an
toàn khi đã nằm trên GitHub.

**Push bị từ chối** (`rejected`, `fetch first`) nghĩa là trên GitHub đã có commit mà máy bạn
chưa có. Kéo về rồi push lại:

```bash
git pull
```

```bash
git push origin feature/fe-teacher
```

**Không bao giờ** dùng `git push --force` hay `git reset --hard` trên repo chung.

---

## 6. Bước 6 — Mở Pull Request

### 6.1 Điều kiện trước khi mở PR

- [ ] Mọi mục trong checklist **Definition of Done** của thẻ đã được tick.
- [ ] Đã merge `develop` mới nhất vào nhánh (mục 3.2) và build lại sạch.
- [ ] Backend: `dotnet build` sạch, **0 warning**. Frontend: `npm run build` sạch.
- [ ] Đã push commit cuối cùng.

### 6.2 Mở PR trên GitHub

1. Vào repo trên GitHub. Ngay sau khi push, GitHub hiện nút **Compare & pull request** — bấm
   vào. Không thấy nút thì vào tab **Pull requests** → **New pull request**.
2. Chọn **base: `develop`** ← **compare: nhánh của bạn**. Kiểm tra kỹ base là `develop`,
   **không phải `main`** — không ai được mở PR vào `main`.
3. **Tiêu đề:** giống tiêu đề thẻ Trello, ví dụ `[FE][FR-ATT-01] Giao diện điểm danh vào lớp`.
4. **Mô tả** theo mẫu:

```markdown
## Làm gì
Màn hình giáo viên điểm danh trẻ trong lớp mình cho ngày hôm nay.

## Endpoint / màn hình
- Trang /teacher/attendance (SCR-TCH-01), gọi GET /api/homeroom-children, GET /api/attendances?date=, POST /api/attendances

## Mã FR
FR-ATT-01 — tiêu chí nghiệm thu AC-ATT-01, AC-ATT-02, AC-ATT-06

## Đã test thế nào
- AC-ATT-01: bấm "Có mặt" cho một trẻ [TEST] → dòng chuyển sang đã điểm danh, có giờ ghi nhận
- AC-ATT-06: điểm danh cùng trẻ ở tab thứ hai → hiện message 409 của backend, không ghi đè
- AC-NFR-03, AC-NFR-04: đủ ba trạng thái; 375px không cuộn ngang (checklist testing-strategy.md §3.3)
- Không kiểm được: AC-ATT-02 (chưa có trẻ chưa xếp lớp trên DB dùng chung)
- npm run build: sạch

## Thẻ Trello
<dán link thẻ>
```

5. Không cần chọn người review: ô **Reviewers** bên phải được GitHub điền sẵn theo mục 6.3.
   Kiểm tra lại cho đúng người.
6. Bấm **Create pull request**.

### 6.3 Ai review PR của bạn

Người review do file `.github/CODEOWNERS` trong repo quyết định, theo thư mục mà PR sửa:

| PR sửa file trong | Người review bắt buộc |
| :---- | :---- |
| `backend/` | `@nvvinh-dev` hoặc `@broccoli2609` |
| `frontend/` | `@QuangGiang06` hoặc `@Ender-Via` |
| Mọi file khác (`README.md`, `.gitignore`, `.github/`) | `@nvvinh-dev` |

Không ai tự duyệt PR của mình: PR frontend của Kiệt do Giang duyệt, của Giang do Kiệt duyệt. PR
sửa cả `backend/` lẫn `frontend/` — ví dụ các thẻ dashboard trên nhánh `feature/dashboard` — cần
**một người review backend và một người review frontend** duyệt mới merge được. Muốn đổi người
review thì Lead sửa `CODEOWNERS`.

---

## 7. Bước 7 — Cập nhật Trello

1. Kéo thẻ sang cột **Chờ Review (PR)**.
2. Viết bình luận vào thẻ: số PR và link, ví dụ `PR #12 — <link PR>`. Số PR dùng để truy vết
   lúc làm báo cáo, nên thẻ nào cũng phải có.

---

## 8. Bước 8 — Review

- Người review để lại góp ý trên PR. Sửa **trên chính nhánh đó**, commit rồi push như bước 4–5 —
  PR tự cập nhật, không mở PR mới.
- Trả lời từng góp ý (đã sửa, hoặc giải thích vì sao giữ nguyên) để người review biết mà xem lại.
- GitHub báo PR **có xung đột với `develop`**: làm lại mục 3.2 (merge `develop` vào nhánh), sửa
  xung đột theo mục 3.3, rồi push.
- Thẻ vẫn ở cột **Chờ Review (PR)** trong suốt quá trình này.

---

## 9. Bước 9 — Sau khi PR được merge

1. Người review (mục 6.3) duyệt và merge PR vào `develop`.
2. Trên GitHub, sau khi merge sẽ hiện nút **Delete branch** — **đừng bấm**. Nhánh module còn
   dùng cho các thẻ tiếp theo.
3. Trên Trello, chuyển sang **Done** và đánh dấu hoàn thành hạn nếu có. Riêng #218 chờ Lead xác nhận migration theo mục 3.4.
4. Cập nhật máy trước khi nhận thẻ mới — chạy lại toàn bộ mục 3.2.

Thẻ `[Test]` và thẻ `[KT] Đặt bucket Storage sang private` không có code nên không có PR: ghi
kết quả vào bình luận của thẻ, báo Lead, rồi kéo thẻ sang **Done**.

---

## 10. Khi bị chặn hoặc bị kẹt

| Tình huống | Làm gì |
| :---- | :---- |
| Thẻ đang chờ một thẻ khác chưa xong | Chuyển sang thẻ khác của mình; nếu là frontend thì làm trước giao diện với dữ liệu giả, nối API sau (cách làm: `testing/testing-strategy.md` §3.2) |
| Thẻ bị chặn quá 3 ngày | Kéo sang **Chờ quyết định**, báo Lead trong group |
| Kẹt cùng một lỗi quá 30 phút | Hỏi trong group, kèm thông báo lỗi và việc đã thử |
| Không chắc một lệnh git sẽ làm gì | Hỏi trước khi Enter |
| Thấy tài liệu và code mâu thuẫn, hoặc tài liệu thiếu thông tin để code | Báo Lead, đừng tự quyết |

---

## 11. Bảng lệnh tra nhanh

| Việc | Lệnh |
| :---- | :---- |
| Xem trạng thái | `git status` |
| Đang ở nhánh nào | `git branch --show-current` |
| Cập nhật `develop` | `git checkout develop` rồi `git pull` |
| Cập nhật tài liệu | `git -C docs pull` |
| Về nhánh module | `git checkout feature/<module>` |
| Đưa `develop` vào nhánh | `git merge develop` |
| Hủy merge đang xung đột | `git merge --abort` |
| Xem thay đổi chưa commit | `git diff` |
| Xem thay đổi sắp commit | `git diff --staged` |
| Commit | `git commit -m "feat(module): mô tả"` |
| Push | `git push origin feature/<module>` |
| Xem lịch sử gọn | `git log --oneline -10` |

**Những lệnh không bao giờ chạy trên repo chung:** `git push --force`, `git reset --hard`,
`git add -f`, `dotnet ef database drop`, `dotnet ef database update` về một migration cũ.

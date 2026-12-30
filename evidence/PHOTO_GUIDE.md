# Hướng dẫn chụp ảnh minh chứng (EX06)

Tất cả ảnh chụp lưu vào thư mục:

`ex06/app/evidence/`

Mở terminal tại thư mục `ex06/app` (PowerShell hoặc Git Bash trong VS Code / Windows Terminal). Nếu đã hoàn tất refactor và muốn chụp lại các bước trước refactor (Ảnh 01–03), có thể xem lịch sử commit ban đầu (`git show HEAD~1:server/index.js` hoặc `git checkout <starting-commit>` tạm thời trên một worktree/bản sao sạch) — lưu ý không làm thay đổi trạng thái code đã kiểm tra.

---

## Ảnh 01 – `01-tests-before.png`

- **Mục đích:** Chứng minh đã chạy `npm test` trước refactor và hiển thị kết quả thực tế.
- **Mở cửa sổ nào:** Terminal đang đứng tại `ex06/app` (trước khi chỉnh sửa `server/index.js`).
- **Chạy lệnh nào:**
  ```powershell
  npm test
  ```
- **Kết quả cần thấy:** Toàn bộ 27 tests trong 3 suites (`Booking API`, `date helpers`, `Booking API safety`) hiển thị `✔`, dòng tổng kết `tests 27`, `pass 27`, `fail 0`.
- **Chụp khu vực nào:** Toàn bộ cửa sổ terminal hiển thị lệnh `npm test` và phần tổng kết `27` tests pass.
- **Lưu thành:** `ex06/app/evidence/01-tests-before.png`.

---

## Ảnh 02 – `02-before-capture.png`

- **Mục đích:** Chứng minh đã chạy script chụp baseline và tạo thành công file `before.txt`.
- **Mở cửa sổ nào:** Terminal tại `ex06/app`.
- **Chạy lệnh nào:**
  ```powershell
  node scripts/capture-responses.js before.txt
  ls before.txt
  ```
- **Kết quả cần thấy:** Dòng thông báo `Recorded 15 responses to before.txt` và thông tin file `before.txt` đã tồn tại trong thư mục `ex06/app`.
- **Chụp khu vực nào:** Terminal thấy rõ lệnh chạy, thông báo `Recorded 15 responses to before.txt` và kết quả kiểm tra file `before.txt`.
- **Lưu thành:** `ex06/app/evidence/02-before-capture.png`.

---

## Ảnh 03 – `03-original-body-handling.png`

- **Mục đích:** Chứng minh ba vị trí đọc request body ban đầu đang bị lặp trong `server/index.js`.
- **Mở cửa sổ nào:** Trình soạn thảo VS Code (hoặc IntelliJ) mở `server/index.js` ở trạng thái trước refactor (hoặc mở `git show <commit-starting-point>:server/index.js` / chế độ diff so sánh bên trái).
- **Chạy lệnh nào (nếu xem trong terminal/VS Code):**
  ```powershell
  git show HEAD~1:server/index.js
  ```
- **Kết quả cần thấy:** Rõ 3 đoạn lặp `for await (const chunk of request) raw += chunk;` kèm `JSON.parse` tại `POST /api/bookings`, `cancel`, và `reschedule`. (Nếu quá xa nhau, có thể dùng split editor hoặc Git diff view để thấy đủ 3 đoạn).
- **Chụp khu vực nào:** Khung editor/diff hiển thị tên file `server/index.js` và 3 vị trí đọc body ban đầu.
- **Lưu thành:** `ex06/app/evidence/03-original-body-handling.png`.

---

## Ảnh 04 – `04-refactored-shared-function.png`

- **Mục đích:** Chứng minh hàm đọc body dùng chung (`readJsonBody`) đã được tạo và cả ba endpoint đều sử dụng hàm này.
- **Mở cửa sổ nào:** VS Code (hoặc IntelliJ) mở `ex06/app/server/index.js` bản sau refactor (hoặc xem `git show HEAD -- server/index.js`).
- **Chạy lệnh nào (nếu xem diff rõ cả 4 chỗ trong một màn hình):**
  ```powershell
  git diff HEAD~1 HEAD -- server/index.js
  ```
- **Kết quả cần thấy:** Định nghĩa hàm `readJsonBody = async (request, {allowEmpty = false} = {}) => ...` và cả 3 lời gọi tại `POST /api/bookings` (`readJsonBody(request)`), `cancel` (`readJsonBody(request, {allowEmpty: true})`), `reschedule` (`readJsonBody(request, {allowEmpty: true})`).
- **Chụp khu vực nào:** Cửa sổ editor hoặc terminal diff thấy đủ định nghĩa hàm dùng chung và các chỗ gọi mới.
- **Lưu thành:** `ex06/app/evidence/04-refactored-shared-function.png`.

---

## Ảnh 05 – `05-tests-after.png`

- **Mục đích:** Chứng minh đã chạy lại `npm test` sau refactor và kết quả vẫn pass toàn bộ.
- **Mở cửa sổ nào:** Terminal tại `ex06/app`.
- **Chạy lệnh nào:**
  ```powershell
  npm test
  ```
- **Kết quả cần thấy:** Toàn bộ `tests 27`, `pass 27`, `fail 0` sau khi đã chỉnh `server/index.js`.
- **Chụp khu vực nào:** Terminal hiển thị lệnh `npm test` và bảng tổng kết `27/27` pass.
- **Lưu thành:** `ex06/app/evidence/05-tests-after.png`.

---

## Ảnh 06 – `06-after-capture.png`

- **Mục đích:** Chứng minh đã chạy script chụp responses sau refactor và tạo thành công `after.txt`.
- **Mở cửa sổ nào:** Terminal tại `ex06/app`.
- **Chạy lệnh nào:**
  ```powershell
  node scripts/capture-responses.js after.txt
  ls after.txt
  ```
- **Kết quả cần thấy:** Thông báo `Recorded 15 responses to after.txt` và file `after.txt` xuất hiện trong `ex06/app`.
- **Chụp khu vực nào:** Terminal thấy rõ lệnh chạy, thông báo ghi file và kết quả liệt kê `after.txt`.
- **Lưu thành:** `ex06/app/evidence/06-after-capture.png`.

---

## Ảnh 07 – `07-identical-responses.png`

- **Mục đích:** Chứng minh `before.txt` và `after.txt` giống hệt nhau, không có khác biệt.
- **Mở cửa sổ nào:** Terminal tại `ex06/app`.
- **Chạy lệnh nào:**
  ```powershell
  git diff --no-index before.txt after.txt; echo "Exit code: $LASTEXITCODE"
  ```
  (Trong Git Bash: `git diff --no-index before.txt after.txt && echo "Exit code: $?"`)
- **Kết quả cần thấy:** Không có dòng diff nào được in ra giữa hai file và hiển thị rõ `Exit code: 0`.
- **Chụp khu vực nào:** Terminal hiển thị lệnh so sánh, phần output trống (không khác biệt) và dòng `Exit code: 0`.
- **Lưu thành:** `ex06/app/evidence/07-identical-responses.png`.

---

## Ảnh 08 – `08-git-diff-review.png`

- **Mục đích:** Chứng minh phạm vi thay đổi sạch, chỉ sửa `server/index.js` (và tài liệu nộp bài), không sửa file test nào.
- **Mở cửa sổ nào:** Terminal tại `ex06/app`.
- **Chạy lệnh nào:**
  ```powershell
  git status --short
  git show --stat HEAD
  git diff HEAD~1 HEAD -- server/index.js
  ```
  (Hoặc trước khi commit: `git status --short` và `git diff -- server/index.js`).
- **Kết quả cần thấy:** Không có file nào trong `tests/` bị sửa; diff chỉ thể hiện phần tách `readJsonBody` trong `server/index.js`.
- **Chụp khu vực nào:** Terminal hiển thị kết quả `git status --short` / `git show --stat HEAD` và `git diff` của `server/index.js`.
- **Lưu thành:** `ex06/app/evidence/08-git-diff-review.png`.

---

## Ảnh 09 – `09-submission-files.png`

- **Mục đích:** Chứng minh đầy đủ bộ tài liệu nộp bài trong `ex06/app`.
- **Mở cửa sổ nào:** File Explorer / cây thư mục VS Code bên trái mở `ex06/app`, hoặc terminal tại `ex06/app`.
- **Chạy lệnh nào (nếu dùng terminal):**
  ```powershell
  ls answers.md, ai-log.md, evidence, evidence/PHOTO_GUIDE.md
  ```
- **Kết quả cần thấy:** Có đủ `answers.md`, `ai-log.md`, thư mục `evidence` và file `evidence/PHOTO_GUIDE.md`.
- **Chụp khu vực nào:** Cây thư mục dự án hoặc terminal hiển thị đầy đủ các file và thư mục trên.
- **Lưu thành:** `ex06/app/evidence/09-submission-files.png`.

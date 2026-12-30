# Báo cáo Refactor EX06 – Tách hàm đọc request body dùng chung

## A. Mục tiêu refactor

- **Vấn đề code lặp:** Trong `server/index.js`, cả ba endpoint xử lý dữ liệu JSON (`POST /api/bookings`, `PATCH|POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`) đều tự lặp lại vòng lặp đọc stream `for await (const chunk of request) raw += chunk;` và khối `try { JSON.parse(...) } catch { ... }` để trả lỗi `400 {"error":"Dữ liệu không hợp lệ"}`.
- **Lý do cần hàm đọc body dùng chung:** Gom logic đọc và phân tích JSON từ `request` về một hàm duy nhất giúp giảm code lặp, dễ đọc, dễ bảo trì, đồng thời vẫn giữ nguyên chính xác hành vi xử lý dữ liệu trống vốn khác nhau giữa ba endpoint.

## B. Phân tích trước refactor

### 1. Ba vị trí đọc body trong `server/index.js` (trước refactor)

1. **Đặt lịch (`POST /api/bookings`, dòng 108–115):**
   - Đọc `raw` bằng `for await (const chunk of request) raw += chunk;`.
   - Phân tích bằng `body = JSON.parse(raw) || {};` trong `try/catch`; nếu lỗi trả `400 {error: 'Dữ liệu không hợp lệ'}`.
2. **Hủy lịch (`PATCH` hoặc `POST /api/bookings/:id/cancel`, dòng 202–213):**
   - Đọc `raw` bằng `for await (const chunk of request) raw += chunk;`.
   - Khởi tạo `let scope = 'single';`. Chỉ khi `raw.trim()` khác rỗng mới gọi `parsed = JSON.parse(raw);` (nếu lỗi trả `400 {error: 'Dữ liệu không hợp lệ'}`), sau đó kiểm tra `if (parsed?.scope === 'following') scope = 'following';`.
3. **Đổi giờ (`PATCH /api/bookings/:id/reschedule`, dòng 252–259):**
   - Đọc `raw` bằng `for await (const chunk of request) raw += chunk;`.
   - Phân tích bằng `payload = (raw.trim() && JSON.parse(raw)) || {};` trong `try/catch`; nếu lỗi trả `400 {error: 'Dữ liệu không hợp lệ'}`.

### 2. Sự khác biệt khi body trống và các trường hợp biên

- **Body bình thường (JSON object hợp lệ):** Cả ba endpoint parse ra object và tiếp tục validate/xử lý nghiệp vụ bình thường.
- **Body rỗng (`""` hoặc chỉ khoảng trắng):**
  - *Đặt lịch:* `JSON.parse(raw)` ném `SyntaxError` -> trả `400 {"error":"Dữ liệu không hợp lệ"}`.
  - *Hủy lịch:* Bỏ qua `JSON.parse`, dùng mặc định `scope = 'single'` và tiếp tục xử lý hủy lịch (`200`, `404` hoặc `409` tùy trạng thái lịch trong DB).
  - *Đổi giờ:* Biểu thức `(raw.trim() && JSON.parse(raw)) || {}` trả về `{}` -> kiểm tra `isValidTimeRange(undefined, undefined)` thất bại -> trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}`.
- **Body JSON giá trị falsy (`"null"`, `"false"`, `"0"`):**
  - *Đặt lịch:* `JSON.parse('null') || {}` cho ra `{}` -> các trường thiếu -> trả `400 {"error":"Thông tin chưa hợp lệ"}`.
  - *Hủy lịch:* `parsed` là `null`, `parsed?.scope` là `undefined` -> `scope` giữ `'single'` -> tiếp tục xử lý hủy lịch.
  - *Đổi giờ:* `payload` là `{}` -> kiểm tra `isValidTimeRange` thất bại -> trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}`.
- **Body thiếu trường (ví dụ `{}`):**
  - *Đặt lịch:* Trả `400 {"error":"Thông tin chưa hợp lệ"}` (hoặc `400 {"error":"Số tuần lặp phải là số nguyên từ 2 đến 12"}` nếu `repeatWeekly: true` và `weeks` không hợp lệ).
  - *Hủy lịch:* `scope` mặc định `'single'` và tiếp tục xử lý hủy lịch.
  - *Đổi giờ:* Trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}`.
- **JSON không hợp lệ (ví dụ `"{bad"`):** Cả ba endpoint đều ném lỗi ở `JSON.parse` và trả `400 {"error":"Dữ liệu không hợp lệ"}`.

### 3. Bảng hành vi của ba endpoint

| Endpoint | Cách đọc body hiện tại | Cách xử lý body trống | Hành vi cần bảo toàn |
|---|---|---|---|
| Đặt lịch (`POST /api/bookings`) | Đọc `raw` qua `for await`, gọi `JSON.parse(raw) \|\| {}` trong `try/catch` | `JSON.parse('')` ném lỗi -> trả `400 {"error":"Dữ liệu không hợp lệ"}`; riêng `"null"` thành `{}` -> `400 {"error":"Thông tin chưa hợp lệ"}` | Không thay đổi |
| Hủy lịch (`PATCH`/`POST /api/bookings/:id/cancel`) | Đọc `raw` qua `for await`, chỉ `JSON.parse(raw)` khi `raw.trim()` khác rỗng, lấy `parsed?.scope` | Bỏ qua parse, giữ mặc định `scope = 'single'` và chạy tiếp logic hủy lịch (`200`/`404`/`409`) | Không thay đổi |
| Đổi giờ (`PATCH /api/bookings/:id/reschedule`) | Đọc `raw` qua `for await`, gọi `(raw.trim() && JSON.parse(raw)) \|\| {}` trong `try/catch` | Tạo `payload = {}`, sau đó `isValidTimeRange` trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Không thay đổi |

## C. Baseline

- **Thời điểm thực hiện:** 2026-12-30.
- **Kết quả `npm test` trước refactor:**
  - Tổng: `27` tests, `3` suites (`Booking API`, `date helpers`, `Booking API safety`).
  - Thành công: `27` pass, `0` fail, `0` cancelled, `0` skipped, `0` todo.
- **Kết quả tạo `before.txt`:**
  - Lệnh: `node scripts/capture-responses.js before.txt` (chạy trong `ex06/app`).
  - Output: `Recorded 15 responses to before.txt`.
  - Đường dẫn file: `ex06/app/before.txt`.

## D. Nội dung refactor

- **Hàm dùng chung được tạo (`server/index.js`, dòng 44–49):**
  ```js
  const readJsonBody = async (request, {allowEmpty = false} = {}) => {
    let raw = '';
    for await (const chunk of request) raw += chunk;
    if (allowEmpty && !raw.trim()) return {};
    return JSON.parse(raw) || {};
  };
  ```
- **Các vị trí được thay thế:**
  1. **Đặt lịch (`POST /api/bookings`, dòng 121):** Gọi `await readJsonBody(request)` (mặc định `allowEmpty = false`, nên body rỗng vẫn đi vào `JSON.parse('')` và ném lỗi để trả `400 {"error":"Dữ liệu không hợp lệ"}`).
  2. **Hủy lịch (`PATCH`/`POST /api/bookings/:id/cancel`, dòng 213–217):** Gọi `await readJsonBody(request, {allowEmpty: true})` rồi tính `const scope = parsed?.scope === 'following' ? 'following' : 'single';`.
  3. **Đổi giờ (`PATCH /api/bookings/:id/reschedule`, dòng 258):** Gọi `await readJsonBody(request, {allowEmpty: true})`.
- **Những logic riêng được giữ nguyên:**
  - Khối `try/catch` trả `400 {"error":"Dữ liệu không hợp lệ"}` khi JSON lỗi nằm tại từng endpoint.
  - Thứ tự kiểm tra dữ liệu, thông báo lỗi (`Thông tin chưa hợp lệ`, `Giờ kết thúc phải sau giờ bắt đầu`, v.v.), HTTP status, cấu trúc JSON response và toàn bộ nghiệp vụ đặt lịch/hủy lịch/đổi giờ giữ nguyên hoàn toàn.

## E. Kết quả sau refactor

- **Kết quả `npm test` sau refactor:**
  - Tổng: `27` tests, `3` suites.
  - Thành công: `27` pass, `0` fail, `0` cancelled, `0` skipped, `0` todo.
- **Kết quả tạo `after.txt`:**
  - Lệnh: `node scripts/capture-responses.js after.txt` (chạy trong `ex06/app`).
  - Output: `Recorded 15 responses to after.txt`.
  - Đường dẫn file: `ex06/app/after.txt`.
- **Kết quả `git diff --no-index before.txt after.txt`:**
  - Không có bất kỳ dòng khác biệt nào; exit code = `0` (`DIFF_EXIT_CODE=0`).

## F. Bảng đối chiếu

| Tiêu chí | Trước refactor | Sau refactor | Kết quả |
|---|---|---|---|
| Đặt lịch – body trống | `POST /api/bookings ` -> `400 {"error":"Dữ liệu không hợp lệ"}` | `POST /api/bookings ` -> `400 {"error":"Dữ liệu không hợp lệ"}` | Giống hệt |
| Hủy lịch – body trống | `PATCH /api/bookings/1/cancel ` -> `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}`; `POST /api/bookings/3/cancel ` -> `200 {"ok":true,"id":3,"status":"cancelled","cancelledIds":[3]}` | `PATCH /api/bookings/1/cancel ` -> `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}`; `POST /api/bookings/3/cancel ` -> `200 {"ok":true,"id":3,"status":"cancelled","cancelledIds":[3]}` | Giống hệt |
| Đổi giờ – body trống | `PATCH /api/bookings/4/reschedule ` -> `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `PATCH /api/bookings/4/reschedule ` -> `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Giống hệt |
| Kết quả test | 27/27 pass (`0` fail, `0` skipped) | 27/27 pass (`0` fail, `0` skipped) | Giống hệt |
| Response capture | 15 requests ghi vào `before.txt` | 15 requests ghi vào `after.txt`; `git diff --no-index before.txt after.txt` exit code `0` | Giống hệt |

## G. Kết luận

- **Giảm lặp code:** Ba vòng lặp đọc stream `request` và logic `JSON.parse` lặp lại đã được gom về một hàm `readJsonBody(request, {allowEmpty = false} = {})` duy nhất trong `server/index.js`.
- **Bảo toàn hành vi:** Thông qua tham số `allowEmpty`, các endpoint giữ nguyên chính xác cách xử lý body rỗng, `null` và JSON lỗi; toàn bộ 15 kịch bản trong `capture-responses.js` cho đầu ra giống hệt nhau từng byte (`exit code 0`).
- **Xác nhận test:** Không có bất kỳ file test nào trong `tests/` bị chỉnh sửa.

# AI Log — Nhật ký giao việc và kiểm chứng (ex05)

## Bước 1: Kiểm tra ban đầu với `TZ=UTC`
- **Yêu cầu giao cho AI:** Test chức năng đặt phòng với server ở múi giờ UTC (`$env:TZ='UTC'` và `npm run server`).
- **Kết quả:** Chạy `npm test` với `TZ=UTC` (26/26 pass lúc đầu) và gọi thử các API trên server `TZ=UTC`. Phát hiện hàm `getCurrentLocalDateTime()` trong `app/src/date.js` đọc giờ theo `TZ` của server, gây lệch khi kiểm tra hủy/đổi giờ.

## Bước 2: Giao triệu chứng & log sự cố (`app/docs/incident.md`) — Test trượt trước
- **Yêu cầu giao cho AI:**
  - Đọc `app/docs/incident.md` (`Fri Dec 11 2026 03:30:00 GMT+0000` khi ở VN là `10:30`).
  - Viết test trượt trước để tái hiện lỗi, nêu nguyên nhân kèm bằng chứng, rồi mới sửa; chạy `npm test` bình thường và với `TZ=UTC`.
- **Thực hiện & Bằng chứng test trượt:**
  - Thêm test đơn vị trong `app/tests/date.test.js` kiểm tra mốc `2026-12-11T03:30:00Z` → `2026-12-11 10:30` và mốc qua nửa đêm `2026-12-11T18:30:00Z` → `2026-12-12 01:30`.
  - Thêm test tích hợp trong `app/tests/booking.api.test.js` (`Booking API timezone independence (TZ=UTC)`), spawn server với `TZ: 'UTC'` và xác nhận hủy/đổi giờ lịch đã qua theo giờ VN phải trả `409`.
  - Tái hiện trên server `TZ=UTC` tại [evidence/01-repro-utc-server.txt](evidence/01-repro-utc-server.txt): lịch `08:56–09:26` (đã qua 1h theo giờ VN) vẫn hủy được với HTTP `200`.
  - Chạy test trước khi sửa tại [evidence/02-failing-tests-before-fix.txt](evidence/02-failing-tests-before-fix.txt):
    - `npm test`: **27 pass, 1 fail** (`200 !== 409`).
    - `$env:TZ='UTC'; npm test`: **26 pass, 2 fail** (`200 !== 409` và `time: '03:30'` thay vì `'10:30'`).

## Bước 3: Sửa lỗi & Xác minh sau sửa
- **Thay đổi:** Cập nhật `getCurrentLocalDateTime()` trong `app/src/date.js` sử dụng `VN_OFFSET_MS = 7 * 60 * 60 * 1000` và các hàm `getUTC*` để luôn trả về giờ Việt Nam (`UTC+7`) độc lập với `TZ` của server.
- **Kết quả kiểm tra sau sửa** ([evidence/03-passing-tests-after-fix.txt](evidence/03-passing-tests-after-fix.txt)):
  - `npm test` (múi giờ mặc định): **28/28 pass**.
  - `$env:TZ='UTC'; npm test`: **28/28 pass**.

## Ghi chú về lịch sử Git
- Trong `ex05/app/`, lịch sử hiện có commit `2fc8dd5 Submit homework` trên nhánh `main` (`origin/main`) đã gộp sẵn cả phần test và phần sửa.

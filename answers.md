# Giải thích bài tập ex05 — Lỗi múi giờ khi hủy / đổi giờ lịch đặt phòng

## 1. Quy tắc nghiệp vụ
- Chỉ cho phép **hủy** (`PATCH /api/bookings/:id/cancel`) hoặc **đổi giờ** (`PATCH /api/bookings/:id/reschedule`) đối với lịch **chưa bắt đầu**, tính theo **giờ Việt Nam (`UTC+7`)**.
- Máy chủ chạy ở bất kỳ múi giờ (`TZ`) nào (ví dụ `UTC` trên cloud hay `Asia/Ho_Chi_Minh` trên máy cá nhân) đều phải cho cùng một kết quả.

## 2. Tái hiện lỗi
1. Đọc báo cáo sự cố tại `app/docs/incident.md`:
   - Chị Linh bấm hủy lịch `09:00–10:00` lúc `10:30` giờ Việt Nam, nhưng hệ thống vẫn cho hủy.
   - Log máy chủ ghi nhận thời điểm đó là `Fri Dec 11 2026 03:30:00 GMT+0000`.
2. Tái hiện trên máy cá nhân bằng cách chạy server với `TZ=UTC`:
   - PowerShell: `$env:TZ='UTC'; npm run server`
   - Tạo một lịch có thời gian bắt đầu đã qua khoảng 1 giờ theo giờ Việt Nam (`08:56–09:26` khi giờ VN là `09:56`, tương ứng `02:56 UTC`).
   - Gọi `PATCH /api/bookings/:id/cancel` trên server `TZ=UTC`: server trả về **HTTP 200** (`"status": "cancelled"`) thay vì từ chối **HTTP 409**.
   - Xem log chạy thực tế tại [evidence/01-repro-utc-server.txt](evidence/01-repro-utc-server.txt).

## 3. Nguyên nhân gốc rễ
- Trong `app/src/date.js`, hàm `getCurrentLocalDateTime(now = new Date())` trước khi sửa dùng `now.getFullYear()`, `now.getMonth()`, `now.getDate()`, `now.getHours()`, `now.getMinutes()`.
- Các phương thức `get*()` này phụ thuộc trực tiếp vào biến môi trường múi giờ `TZ` của tiến trình Node.js trên máy chủ:
  - Trên máy Nam (`UTC+7`), lúc `10:30` hàm trả về `{ date: '2026-12-11', time: '10:30' }` → `isBookingNotStarted` chặn đúng.
  - Trên máy chủ chạy `TZ=UTC`, cùng thời điểm đó (`03:30 UTC`) hàm trả về `{ date: '2026-12-11', time: '03:30' }`. Khi so sánh với lịch `09:00`, điều kiện `'09:00' > '03:30'` cho kết quả `true`, dẫn tới server cho phép hủy và đổi giờ lịch đã qua.

## 4. Cách sửa & Kiểm chứng
- Sửa `getCurrentLocalDateTime(now = new Date())` trong `app/src/date.js`: luôn cộng độ lệch cố định của Việt Nam (`VN_OFFSET_MS = 7 * 60 * 60 * 1000`) vào `now.getTime()` và đọc bằng `getUTCFullYear()`, `getUTCMonth()`, `getUTCDate()`, `getUTCHours()`, `getUTCMinutes()`.
- Vì `getCurrentLocalDateTime` được dùng chung cho cả hủy lịch (`PATCH /api/bookings/:id/cancel`) và đổi giờ (`PATCH /api/bookings/:id/reschedule`), cả hai luồng đều tự động tuân theo giờ Việt Nam (`UTC+7`) bất kể `TZ` của máy chủ.
- Kiểm tra:
  - **Trước khi sửa** ([evidence/02-failing-tests-before-fix.txt](evidence/02-failing-tests-before-fix.txt)): `npm test` trượt 1 test (`200 !== 409` ở suite `Booking API timezone independence (TZ=UTC)`); `$env:TZ='UTC'; npm test` trượt 2 test.
  - **Sau khi sửa** ([evidence/03-passing-tests-after-fix.txt](evidence/03-passing-tests-after-fix.txt)): `npm test` và `$env:TZ='UTC'; npm test` đều **28/28 pass**.

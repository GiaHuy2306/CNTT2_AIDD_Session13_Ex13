# Báo cáo bài tập: Review, sửa và dọn dự án (`starter-booking-app`)

## 1. Biên bản review (giao ở hội thoại mới)

Xem chi tiết 9 phát hiện đã lập bảng trong [review-report.md](./review-report.md).

### Các phát hiện đã tự tái hiện (3 phát hiện)

1. **Phát hiện #5 (`POST /api/bookings` không `trim()` `owner` và `title` trước khi lưu):**
   - Tái hiện bằng test mới trong `tests/safety.api.test.js` (`trims owner and title before saving a booking`).
   - Kết quả trước khi sửa: test trượt với lỗi `Expected trimmed owner "Nam" to be found by ?owner=Nam`.
2. **Phát hiện #3 (`GET /api/rooms` không validate `date` và trả `200` khi `date=` rỗng hoặc `2026-02-31`):**
   - Tái hiện trực tiếp qua API (`evidence/repro-and-smoke.txt`):
     - `GET /api/rooms?date=2026-02-31` -> `200`, `bookedSlots: []`
     - `GET /api/rooms?date=` -> `200`, `has bookedSlots: false`
3. **Phát hiện #4 (`PATCH /api/bookings/:id/cancel` trả `200 OK` giả khi hủy lại lịch đã `cancelled`):**
   - Tái hiện trực tiếp qua API (`evidence/repro-and-smoke.txt`):
     - Gọi lần 1: `200 { ok: true, id: 4, status: 'cancelled', cancelledIds: [ 4 ] }`
     - Gọi lần 2: `200 { ok: true, id: 4, status: 'cancelled', cancelledIds: [] }`

---

## 2. Sửa một lỗi đã tái hiện

| Mục | Chi tiết |
|---|---|
| Lỗi chọn sửa | Phát hiện #5: `POST /api/bookings` không `trim()` `owner` và `title` trước khi lưu vào SQLite |
| Test trượt | Commit `12e00bc` (`test: add failing test for untrimmed owner and title`): thêm test case trong `tests/safety.api.test.js`, chạy `npm test` -> **27 pass, 1 fail** |
| Nguyên nhân | `server/index.js` kiểm tra `isFilled(owner)` và `isFilled(title)` bằng `.trim() !== ''`, nhưng khi `INSERT INTO bookings` (cả đặt đơn và đặt lặp tuần) lại truyền trực tiếp `owner` và `title` chưa cắt khoảng trắng |
| Bản sửa | Commit `bdfc69c` (`fix: trim owner and title before saving booking`): tạo `trimmedOwner = owner.trim()`, `trimmedTitle = title.trim()` và dùng hai giá trị này cho cả hai câu lệnh `INSERT INTO bookings` |
| Kết quả sau sửa | Chạy `npm test` -> **28/28 pass, 0 fail** |

---

## 3. Refactor một chỗ khó đọc

| Mục | Chi tiết |
|---|---|
| Đối tượng refactor | Callback `createServer` (~230 dòng) trong `server/index.js` |
| Vấn đề trước refactor | Trộn lẫn routing, đọc/parse JSON body (lặp lại 3 lần ở `POST /api/bookings`, `PATCH cancel`, `PATCH reschedule`), validate, transaction SQLite và serve static |
| Thay đổi thực hiện | Commit `844631c` (`refactor: extract readJsonBody and route handlers in server`): tách helper `readJsonBody(request, { allowEmpty })`, `isValidISODate`, `isFilledText` và 5 handler (`handleGetRooms`, `handleGetBookings`, `handleCreateBooking`, `handleCancelBooking`, `handleRescheduleBooking`). **Không sửa bất kỳ file test nào.** |
| Số test trước refactor | **28/28 pass** |
| Số test sau refactor | **28/28 pass** (`evidence/test-results.txt`) |
| Kiểm tra đường chính | Chạy `npm run build` (`evidence/build-output.txt`) thành công và chạy kịch bản đường chính (`evidence/repro-and-smoke.txt`): `GET /api/rooms` (200) -> `POST /api/bookings` (201) -> `GET /api/bookings?owner=Nam` (200) -> `PATCH /api/bookings/4/cancel` (200) |

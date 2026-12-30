# Biên bản review

Phạm vi review: Toàn bộ mã nguồn `starter-booking-app` (`server/`, `src/`, `tests/`, đối chiếu với `AGENTS.md`).
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `MyBookingsView.jsx` (dòng 33–54, 59): khi hủy lịch đã bắt đầu/đã qua, API trả `409` nhưng modal xác nhận không đóng và `<p className="feedback error">` bị che dưới `.modal-backdrop` (`z-index: 50`) | Cao | Đọc `src/MyBookingsView.jsx` và `src/styles.css` | đã xác nhận | Ghi nhận sửa ở vòng UI tiếp theo (ngoài phạm vi 1 lỗi backend chọn sửa lần này) |
| 2 | `server/index.js`: đọc body stream không giới hạn kích thước tối đa và callback `createServer` thiếu `try/catch` tổng | Cao | Đọc `server/index.js` | đã xác nhận | Ghi nhận bổ sung giới hạn byte và error boundary cho server |
| 3 | `DateField.jsx` / `RoomsView.jsx` / `GET /api/rooms`: xóa trống ngày (`?date=`) hoặc truyền ngày không tồn tại (`?date=2026-02-31`) vẫn trả `200` khiến UI hiển thị `"Còn trống cả ngày"` | Trung bình | Tự tái hiện bằng request `GET /api/rooms?date=2026-02-31` và `?date=` (xem `evidence/repro-and-smoke.txt`) | đã xác nhận | Giữ nguyên để làm bằng chứng tái hiện độc lập; sẽ bổ sung validate `date` sau |
| 4 | `PATCH /api/bookings/:id/cancel` trả `200 OK` với `cancelledIds: []` khi hủy lại lịch đã `cancelled` (khác với `reschedule` trả `409`) | Trung bình | Tự tái hiện bằng 2 lần gọi `PATCH /api/bookings/4/cancel` (xem `evidence/repro-and-smoke.txt`) | đã xác nhận | Ghi nhận để thống nhất mã trạng thái `409` với `reschedule` |
| 5 | `POST /api/bookings` kiểm tra `trim()` nhưng lưu nguyên `owner` và `title` chưa `trim()`, làm `GET /api/bookings?owner=Nam` không tìm thấy lịch có khoảng trắng thừa | Trung bình | Viết test tự động trong `tests/safety.api.test.js` -> test trượt (`Expected trimmed owner "Nam" to be found`) | đã xác nhận | **Chọn sửa ngay** trong bài này (commit test trượt -> commit sửa -> verify 28/28 pass) |
| 6 | `BookingForm.jsx`: `fetch('/api/rooms')` không kiểm tra `response.ok` / `.catch()`, và hardcode `roomId: '1'` mặc định | Trung bình | Đọc `src/BookingForm.jsx` | đã xác nhận | Ghi nhận cải thiện xử lý lỗi fetch ở frontend |
| 7 | `GET /api/bookings` và `PATCH cancel/reschedule` không kiểm tra quyền sở hữu `owner` | Trung bình | Đọc `server/index.js` và đối chiếu `AGENTS.md` mục 6 | tùy bối cảnh | Theo `AGENTS.md` mục 6 ứng dụng không có đăng nhập; chỉ cần lưu ý nếu mở rộng đa người dùng |
| 8 | `tests/booking.api.test.js` (`localIsoDate`) dùng múi giờ OS trong khi `src/date.js` cố định `UTC+7` | Thấp | Đọc `tests/booking.api.test.js` và `src/date.js` | đúng nhưng đã biết | Giữ nguyên vì không sửa file test ngoài phạm vi lỗi đã chọn |
| 9 | `server/db.js` chưa bật `PRAGMA foreign_keys = ON` và chưa có index cho bảng `bookings` | Thấp | Đọc `server/db.js` | đã xác nhận | Ghi nhận tối ưu schema ở đợt nâng cấp DB sau |

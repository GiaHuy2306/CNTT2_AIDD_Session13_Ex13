# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy review toàn bộ mã nguồn dự án starter-booking-app (bao gồm server/, src/, tests/, đối chiếu với AGENTS.md). Tìm ít nhất 6-8 vấn đề thực tế (lỗi logic, edge case đầu vào, bảo mật/an toàn, sai khác với AGENTS.md, hoặc hàm/file khó đọc cần refactor). Với mỗi phát hiện, ghi rõ: 1. Mô tả phát hiện, file và dòng liên quan. 2. Mức độ (Cao / Trung bình / Thấp). 3. Cách tái hiện hoặc kiểm chứng cụ thể. Ngoài ra, đề xuất 1 file hoặc hàm khó đọc nhất phù hợp để refactor (mà không làm đổi hành vi). Chỉ đọc và báo cáo, không sửa file.` | Báo cáo gồm 9 phát hiện (từ lỗi modal ẩn thông báo ở `MyBookingsView.jsx`, thiếu giới hạn body ở `server/index.js`, không validate `date` ở `GET /api/rooms`, double-cancel trả `200`, không `trim()` `owner`/`title` ở `POST /api/bookings`, đến thiếu index/FK ở `db.js`) và đề xuất refactor hàm `createServer` trong `server/index.js`. | Đọc trực tiếp `server/index.js` để đối chiếu số dòng và logic; tự tái hiện 3 lỗi (#5 bằng unit test trượt, #3 và #4 bằng request thật lưu ở `evidence/repro-and-smoke.txt`). |
| 2 | Thực hiện quy trình 3 commit tách biệt: (1) viết test trượt cho lỗi #5 trong `tests/safety.api.test.js`, (2) sửa lỗi `trim()` trong `server/index.js`, (3) refactor `createServer` trong `server/index.js` thành `readJsonBody` và các handler riêng mà không sửa file test. | Hoàn thành 3 commit độc lập (`12e00bc`, `bdfc69c`, `844631c`), giữ nguyên toàn bộ file test ở bước refactor. | Chạy `npm test` sau từng bước (27 pass/1 fail -> 28/28 pass -> 28/28 pass), kiểm tra `git status` và `git log`, chạy `npm run build` và kịch bản đường chính. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Khi chạy `npm install` lần đầu trên Windows, `package-lock.json` bị sửa nhẹ (working tree có thay đổi ngoài dự kiến) và PowerShell chặn `npm.ps1` do ExecutionPolicy.
- Phát hiện bằng cách nào: Quan sát lỗi `PSSecurityException` khi chạy `npm` và chạy `git status -s` trước khi commit bước refactor.
- Đã xử lý và kiểm lại ra sao: Dùng `npm.cmd` thay cho `npm`, hoàn tác `package-lock.json` bằng `git checkout -- package-lock.json` để mỗi commit chỉ chứa đúng loại việc theo quy tắc, sau đó chạy lại `npm.cmd test` (28/28 pass).

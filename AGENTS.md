# Quy ước dự án `ex02/app`

Mọi thay đổi về chức năng đặt/hủy lịch phòng họp phải tuân thủ đầy đủ các quy ước kiểm chứng được dưới đây.

## 1. Cơ sở dữ liệu (`server/db.js`)
- Bảng `bookings` bắt buộc có cột `cancelled_at TEXT` (mặc định `NULL` khi lịch đang hiệu lực).
- Khi khởi tạo DB (`server/db.js`), nếu bảng `bookings` đã tồn tại nhưng chưa có cột `cancelled_at` (ví dụ `server/data.db` cũ), phải kiểm tra bằng `PRAGMA table_info(bookings)` và chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` để tránh lỗi.
- Lệnh `npm run show:bookings` (`server/show-bookings.js`) truy vấn toàn bộ bảng `bookings` (bao gồm cả lịch đã hủy và cột `cancelled_at`) để phục vụ đối soát kế toán.

## 2. Quy tắc hủy lịch (Soft Delete)
- **Cấm xóa dữ liệu:** Hủy lịch **không được** dùng `DELETE FROM bookings`. Dòng dữ liệu phải được giữ nguyên trong bảng `bookings`.
- **Ghi dấu thời điểm hủy:** Khi hủy thành công, cập nhật `cancelled_at` bằng chuỗi thời gian ISO 8601 (`new Date().toISOString()`).
- Chỉ hủy được lịch chưa hủy (`cancelled_at IS NULL`). Không ghi đè `cancelled_at` của lịch đã hủy trước đó.

## 3. Hợp đồng API (`server/index.js`)
- **API hủy lịch:** Bắt buộc là `PATCH /api/bookings/:id/cancel`.
  - Nếu `:id` không tồn tại trong bảng `bookings` -> trả HTTP `404` với JSON `{ "error": "Không tìm thấy" }`.
  - Nếu lịch đã có `cancelled_at` khác `NULL` -> trả HTTP `409` với JSON `{ "error": "Lịch đã được hủy trước đó" }`.
  - Nếu hủy thành công -> cập nhật `cancelled_at` và trả HTTP `200` với JSON `{ "ok": true, "cancelledAt": "..." }`.
  - Không dùng `DELETE /api/bookings/:id` để hủy lịch (trả `404` hoặc bỏ route `DELETE`).
- **Danh sách lịch (`GET /api/bookings`):**
  - Cả trường hợp có `?owner=...` và không có `owner` đều phải lọc `b.cancelled_at IS NULL`, sắp xếp `ORDER BY b.date ASC, b.start_time ASC`.
  - Lịch đã hủy tuyệt đối không xuất hiện trong JSON trả về của `GET /api/bookings`.
- **Đặt lịch & kiểm tra trùng giờ (`POST /api/bookings`):**
  - Khi kiểm tra trùng khung giờ (`room_id = ? AND date = ? AND start_time < ? AND end_time > ?`), chỉ xét các lịch còn hiệu lực (`AND cancelled_at IS NULL`).
  - Khung giờ của một lịch đã hủy (`cancelled_at IS NOT NULL`) phải đặt lại được và trả HTTP `201`.

## 4. Giao diện (`src/MyBookings.jsx`)
- Nút xác nhận hủy (`Chắc chắn hủy`) phải gọi `PATCH /api/bookings/${id}/cancel` (không gọi `DELETE`).
- Khi API trả về `200`, loại bỏ lịch đó khỏi danh sách hiển thị trên màn hình `Lịch của tôi`; nếu có lỗi, hiển thị thông báo lỗi tiếng Việt từ `result.error`.

## 5. Tiêu chí kiểm chứng sau khi sửa
Trước khi kết thúc công việc, phải chạy kiểm tra thực tế và xác nhận đạt cả 4 điều kiện:
1. `npm run build` thoát với mã `0`.
2. Gọi `PATCH /api/bookings/1/cancel` trả `200`, sau đó chạy `npm run show:bookings` thấy dòng `id = 1` vẫn còn trong bảng và có giá trị ở cột `cancelled_at`.
3. Gọi `GET /api/bookings` và `GET /api/bookings?owner=Nam` không còn thấy dòng `id = 1`.
4. Gọi `POST /api/bookings` đặt lại đúng phòng, ngày, khung giờ của dòng `id = 1` (`roomId: 1, date: '2026-12-14', startTime: '09:00', endTime: '10:00'`) trả `201`.

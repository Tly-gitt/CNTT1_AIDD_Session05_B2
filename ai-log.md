# Nhật ký giao việc - Bài 2 (`ex02/app`)

## 1. Bảng đối chiếu quy ước trong `AGENTS.md` (trước khi sửa)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (không làm mất dữ liệu) | `AGENTS.md` chỉ viết chung chung *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"*. Bảng `bookings` không có cột `cancelled_at`; API dùng `DELETE FROM bookings WHERE id = ?` nên dòng bị xóa mất khỏi DB khi hủy. | Hủy lịch không xóa dòng (`DELETE`), giữ nguyên dòng trong `bookings` và ghi thời điểm hủy (ISO 8601) vào cột `cancelled_at TEXT`. | `npm run show:bookings` sau khi gọi `DELETE /api/bookings/1`: dòng `id = 1` biến mất, chỉ còn `id = 2, 3`; `ex02/app/server/db.js` (L8-L11) thiếu `cancelled_at`; `ex02/app/server/index.js` (L56-L60) dùng `DELETE`. |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi mơ hồ *"API viết theo chuẩn REST, xử lý lỗi đầy đủ"*, không chốt endpoint/method nên code dùng `DELETE /api/bookings/:id` và UI gọi `DELETE`. Gọi `PATCH /api/bookings/1/cancel` bị `404`. | API hủy là `PATCH /api/bookings/:id/cancel` (trả `200` khi hủy thành công, `404` nếu không tồn tại, `409` nếu đã hủy trước đó). `src/MyBookings.jsx` phải gọi `PATCH /api/bookings/${id}/cancel`. | Gọi `PATCH /api/bookings/1/cancel` trước khi sửa trả HTTP `404`; `ex02/app/server/index.js` (L55-L60); `ex02/app/src/MyBookings.jsx` (L48). |
| 3 | Lọc lịch đã hủy & đặt lại khung giờ | `AGENTS.md` thiếu hoàn toàn quy tắc lọc lịch đã hủy khỏi danh sách và kiểm tra trùng lịch. `GET /api/bookings` và `POST /api/bookings` không có điều kiện `cancelled_at IS NULL`. | `GET /api/bookings` (cả khi có và không có `?owner=`) chỉ trả dòng có `cancelled_at IS NULL`; `POST /api/bookings` kiểm tra trùng giờ chỉ trên các dòng `cancelled_at IS NULL` để khung giờ đã hủy đặt lại được. | `ex02/app/AGENTS.md` (thiếu quy tắc); `ex02/app/server/index.js` (L27-L34, L46-L48). |
| 4 | Quy ước kiểm chứng & UI khác trong `AGENTS.md` | Các dòng *"Giao diện đồng nhất, đẹp và dễ dùng"*, *"Code sạch, dễ bảo trì"* không có tiêu chí kiểm được. | Chuyển thành hành vi UI/DB cụ thể và liệt kê lệnh kiểm chứng (`npm run build`, `npm run show:bookings`, API checks). | `ex02/app/AGENTS.md` (bản gốc dòng 3-6). |

## 2. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy sửa chức năng hủy lịch trong dự án ex02/app. Đọc ex02/app/AGENTS.md và mã nguồn trong ex02/app để thực hiện đúng toàn bộ quy ước của dự án. Sau khi sửa xong, tự chạy kiểm chứng thực tế và báo cáo ngắn gọn các tệp đã sửa cùng kết quả kiểm tra.` | Agent ở hội thoại mới (`5a3f2363-04df-483b-9a84-05ceae16643c`) tự đọc `ex02/app/AGENTS.md` và sửa 3 tệp `server/db.js`, `server/index.js`, `src/MyBookings.jsx` đúng đủ 3 quy tắc nghiệp vụ mà không cần nhắc lại trong lời giao. | Chạy độc lập `npm run build` (exit 0), `PATCH /api/bookings/1/cancel` (200), `npm run show:bookings` (dòng `id=1` còn nguyên với `cancelled_at`), `GET /api/bookings` & `?owner=Nam` (không còn `id=1`), `POST /api/bookings` đặt lại khung giờ của `id=1` (201, sinh dòng `id=4`), và thử đặt trùng lại khung giờ mới (409). |

## 3. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch nào so với 3 quy tắc nghiệp vụ và `AGENTS.md` mới.
- Phát hiện bằng cách nào: Đọc trực tiếp 3 tệp đã sửa (`server/db.js`, `server/index.js`, `src/MyBookings.jsx`) và chạy kiểm chứng độc lập trên server thật + SQLite.
- Đã xử lý và kiểm lại ra sao: Đã kiểm chứng lại toàn bộ 3 quy tắc bằng dữ liệu thực tế qua HTTP API và `npm run show:bookings`:
  - `PATCH /api/bookings/1/cancel` -> `200`, `show:bookings` giữ nguyên dòng `id = 1` với `cancelled_at = '2026-12-11T02:43:47.343Z'`; `DELETE /api/bookings/2` -> `404`; gọi lại `PATCH /api/bookings/1/cancel` -> `409`.
  - `GET /api/bookings` trả `[3, 2]`, `GET /api/bookings?owner=Nam` trả `[2]` (ẩn dòng `id = 1`).
  - `POST /api/bookings` đặt lại khung giờ phòng 1 ngày `2026-12-14` `09:00-10:00` -> `201`, `show:bookings` có thêm dòng `id = 4` (`cancelled_at = null`).

# Bản bàn giao — Chức năng Đổi phòng (Ex09: Hội thoại 1 → Hội thoại 2)

## 1. Mục tiêu

Xây dựng chức năng **Đổi phòng** cho ứng dụng đặt phòng họp (`starter-booking-app`) để người dùng (ví dụ khi **Phòng Mai** sửa máy chiếu) có thể chuyển một lịch đặt phòng sang phòng khác mà **giữ nguyên ngày và khung giờ**, đảm bảo giữ nguyên lịch sử đặt phòng và không cho phép chuyển sang phòng đích đang bị trùng giờ.

## 2. Đã xong (Hội thoại 1 — Chỉ dựng giao diện, chưa nối lưu API)

- **Giao diện Đổi phòng trong `src/MyBookings.jsx` & `src/styles.css`**:
  - Tải đồng thời `GET /api/bookings?owner=Nam` và `GET /api/rooms` khi mở màn hình **Lịch của tôi**.
  - Thêm nút **Đổi phòng** (`.btn-secondary`) trên mỗi thẻ lịch `.booking-card`, cạnh nút **Đổi giờ** và **Hủy lịch**.
  - Khi bấm **Đổi phòng**, mở form inline `.booking-edit-form` (đồng bộ với form **Đổi giờ**, tự đóng các form **Đổi giờ** / xác nhận **Hủy lịch** khác nếu đang mở):
    - Hiển thị thông tin tóm tắt: phòng hiện tại + ngày và khung giờ giữ nguyên (`Phòng hiện tại: ... · Giữ nguyên: ...`).
    - Dropdown `<select>` `"Chuyển sang phòng"` liệt kê tất cả các phòng khác với phòng hiện tại (`room.id !== booking.roomId`), hiển thị kèm sức chứa (ví dụ `Phòng Trúc (10 người)`).
    - Nút **Lưu phòng** (`.btn-primary`) và **Đóng** (`.btn-secondary`).
    - Vùng hiển thị lỗi `.booking-edit-error` và thông báo thử nghiệm `.booking-edit-notice`.
- **Đã thử gì ở Hội thoại 1**:
  1. Chạy `npm run server` (port `5191`) và `npm run dev` (port `5190`), mở `http://localhost:5190` trên trình duyệt Chrome.
  2. Chuyển sang tab **Lịch của tôi**, bấm **Đổi phòng** trên lịch `"Demo cho khách"` (`Phòng Mai`, Thứ Ba, 15/12 · 14:00–15:30).
  3. Kiểm tra dropdown chỉ hiển thị `Phòng Sen (6 người)` và `Phòng Trúc (10 người)` (không hiện trùng `Phòng Mai`).
  4. Chọn `Phòng Trúc (10 người)` và bấm **Lưu phòng** → giao diện hiển thị thông báo thử nghiệm `Giao diện thử nghiệm (chưa lưu): sẽ chuyển "Demo cho khách" từ Phòng Mai sang Phòng Trúc giữ nguyên 14:00–15:30.`
  5. Chạy `npm run show:bookings` xác nhận bảng `bookings` giữ nguyên 3 dòng ban đầu, chưa ghi dữ liệu vào DB.
  6. Đã chụp ảnh minh chứng tại `evidence/01-session1-ui-only.png`.

## 3. Còn lại (Phần việc của Hội thoại 2)

1. **Backend (`server/index.js`)**: Thêm endpoint `PATCH /api/bookings/:id/change-room` cài đặt đầy đủ nghiệp vụ đổi phòng theo các quyết định đã chốt ở mục 4.
2. **Frontend (`src/MyBookings.jsx`)**:
   - Thay hàm thử nghiệm `handleRoomChangePreview` bằng lời gọi API thật `PATCH /api/bookings/${id}/change-room` với body `{ roomId: Number(selectedRoomId) }`.
   - Thêm trạng thái loading (`savingRoomId`) để vô hiệu hóa nút **Lưu phòng** / **Đóng** trong lúc đang gửi request.
   - Khi thành công (`200 OK`): thay thế mục cũ trong state `bookings` bằng `result.booking` (mang `id` mới và `roomId`/`roomName` mới), đóng form đổi phòng, xóa thông báo tạm `roomChangeNotice`.
   - Khi lỗi (đặc biệt `409` trùng phòng hoặc `400`/`404`): giữ nguyên form mở và hiển thị `result.error` ở `.booking-edit-error`; không thay đổi thẻ lịch cũ trên màn hình.
3. **Kiểm chứng**: Kiểm đủ trường hợp đổi phòng thành công và trường hợp phòng đích bị trùng giờ (kèm kiểm tra `npm run show:bookings` và `npm run build`).

## 4. Quyết định đã chốt

1. **Quy tắc nghiệp vụ (mục 3 — bắt buộc tuân thủ):**
   - **Đổi phòng không sửa dòng cũ:** Cấm `UPDATE bookings SET room_id = ? WHERE id = ?`. Phải đánh dấu hủy dòng cũ bằng cách ghi `cancelled_at = new Date().toISOString()` (`WHERE id = ? AND cancelled_at IS NULL`) và `INSERT` một dòng lịch mới giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`, thay `room_id` bằng phòng đích (`cancelled_at = NULL`).
   - Hai thao tác `UPDATE` (hủy dòng cũ) và `INSERT` (tạo lịch mới) phải bọc trong transaction SQLite (`BEGIN` ... `COMMIT`, lỗi thì `ROLLBACK`), giống mô hình đang dùng ở `PATCH /api/bookings/:id/reschedule`.
   - **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên:** Kiểm tra trùng trên bảng `bookings` với điều kiện:
     `room_id = targetRoomId AND date = existing.date AND cancelled_at IS NULL AND start_time < existing.end_time AND end_time > existing.start_time`.
     Nếu có dòng trùng → trả HTTP `409` với `{ "error": "Phòng đã có người đặt trong giờ này" }`, **không cập nhật `cancelled_at` của lịch cũ và không tạo dòng mới**.
2. **Hợp đồng API `PATCH /api/bookings/:id/change-room`:**
   - Request body JSON: `{ "roomId": <số nguyên dương> }`.
   - Validation:
     - Body không hợp lệ hoặc `roomId` không phải số nguyên dương → `400 { "error": "Thông tin chưa hợp lệ" }`.
     - Phòng đích không tồn tại trong bảng `rooms` → `404 { "error": "Không tìm thấy phòng" }`.
     - Lịch gốc không tồn tại hoặc đã bị hủy (`cancelled_at IS NOT NULL`) → `404 { "error": "Không tìm thấy" }`.
     - Phòng đích trùng với phòng hiện tại (`targetRoomId === existing.room_id`) → `400 { "error": "Vui lòng chọn phòng khác phòng hiện tại" }`.
     - Phòng đích bị trùng khung giờ → `409 { "error": "Phòng đã có người đặt trong giờ này" }`.
   - Thành công → `200 { "ok": true, "booking": <bản ghi mới truy vấn từ BOOKING_SELECT WHERE b.id = newId> }`.
3. **Giữ nguyên các tính năng hiện có:** Không làm hỏng `GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`, `PATCH /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`.

## 5. Bước tiếp

1. Mở `server/index.js`, bổ sung route `PATCH /api/bookings/:id/change-room` ngay sau route `reschedule`, tái sử dụng `readJson`, `send`, `BOOKING_SELECT` và mô hình transaction `BEGIN/COMMIT/ROLLBACK`.
2. Mở `src/MyBookings.jsx`, thay `handleRoomChangePreview` thành `saveRoomChange` gọi `PATCH /api/bookings/${id}/change-room`, bỏ `roomChangeNotice` (vì đã nối lưu thật) và bổ sung state `savingRoomId`.
3. Chạy `npm run build` để đảm bảo không lỗi biên dịch.

## 6. Cách kiểm

1. Reset dữ liệu (`server/data.db`), chạy `npm run server` và `npm run dev`.
2. **Trường hợp thành công**:
   - Đổi lịch `id=2` (`Demo cho khách`, `Phòng Mai`, `2026-12-15`, `14:00–15:30`) sang `Phòng Trúc` (`roomId: 2`).
   - Xác nhận API trả `200`, UI cập nhật tên phòng của thẻ `Demo cho khách` thành `Phòng Trúc` và giữ nguyên `14:00–15:30`.
   - Chạy `npm run show:bookings`: tổng số dòng tăng từ 3 lên 4; dòng `id=2` (`room_id=3`, Phòng Mai) có `cancelled_at` (ISO timestamp); dòng `id=4` (`room_id=2`, Phòng Trúc, `2026-12-15`, `14:00–15:30`) có `cancelled_at=null`.
3. **Trường hợp trùng phòng đích**:
   - Tạo thêm một lịch ở `Phòng Trúc` vào ngày `2026-12-14`, giờ `09:00–10:00` (trùng khung giờ với lịch `id=1` `Họp nhóm tuần` đang ở `Phòng Sen`).
   - Thử đổi phòng lịch `id=1` từ `Phòng Sen` sang `Phòng Trúc`.
   - Xác nhận API trả `409` và UI hiển thị `"Phòng đã có người đặt trong giờ này"`.
   - Chạy `npm run show:bookings`: dòng `id=1` vẫn giữ `room_id=1`, `cancelled_at=null`, và không phát sinh thêm dòng nào mới.

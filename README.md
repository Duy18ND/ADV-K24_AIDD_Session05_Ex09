# ADV-K24 — Session 05 Bài 09: Đổi phòng qua hai hội thoại

## Mục tiêu

Chia tính năng **Đổi phòng** (chuyển lịch sang phòng khác mà giữ nguyên ngày/giờ, phục vụ tình huống Phòng Mai sửa máy chiếu) thành **hai hội thoại độc lập** nối với nhau qua bản bàn giao `docs/handoff.md`:

- **Hội thoại 1:** Tự đề xuất và dựng giao diện **Đổi phòng** trên màn hình **Lịch của tôi** (chưa lưu vào DB), chạy thử giao diện và viết `docs/handoff.md` đầy đủ 6 mục (gồm 2 quy tắc nghiệp vụ và nhật ký những gì đã thử).
- **Hội thoại 2:** Chỉ đọc `docs/handoff.md`, cài đặt API `PATCH /api/bookings/:id/change-room` (hủy mềm dòng cũ + tạo dòng mới trong transaction SQLite; báo lỗi `409` và giữ nguyên lịch cũ khi phòng đích trùng giờ) và nối giao diện gọi API thật.

## Cách chạy và kiểm chứng

```bash
npm install
npm run server
npm run dev
```

Mở `http://localhost:5190`. Xem dữ liệu bảng `bookings` bằng:

```bash
npm run show:bookings
```

## Tài liệu & Bằng chứng

- Bản bàn giao giữa Hội thoại 1 và Hội thoại 2: [docs/handoff.md](./docs/handoff.md)
- Nhật ký giao việc theo mẫu (cả 2 hội thoại): [ai-log.md](./ai-log.md)
- Ảnh bằng chứng trong [`evidence/`](./evidence/):
  1. `01-session1-ui-only.png` — Cuối Hội thoại 1: giao diện **Đổi phòng** trên thẻ `Demo cho khách` (chỉ dựng UI, chưa lưu DB).
  2. `02-session2-change-room-success-ui.png` — Hội thoại 2: giao diện sau khi đổi phòng thành công (`Demo cho khách` chuyển từ `Phòng Mai` sang `Phòng Trúc`, giữ nguyên `14:00–15:30`).
  3. `03-session2-change-room-success-db.png` — Hội thoại 2: `npm run show:bookings` sau khi đổi phòng thành công (dòng `id=2` có `cancelled_at`, dòng mới `id=4` có `room_id=2`, `cancelled_at: null`).
  4. `04-session2-change-room-clash-ui.png` — Hội thoại 2: thử đổi phòng sang phòng đích đã có người đặt (`Phòng Trúc`, `2026-12-14`, `09:00–10:00`), UI báo lỗi `"Phòng đã có người đặt trong giờ này"`.
  5. `05-session2-change-room-clash-db.png` — Hội thoại 2: `npm run show:bookings` xác nhận sau lỗi `409`, lịch cũ `id=1` vẫn giữ nguyên `room_id=1`, `cancelled_at: null` và không sinh dòng mới.

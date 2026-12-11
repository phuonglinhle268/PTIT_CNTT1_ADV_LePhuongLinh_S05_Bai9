# Bàn giao: chức năng đổi phòng giữ nguyên giờ

## Mục tiêu
Cho phép người dùng ở màn "Lịch của tôi" chuyển một lịch họp sang phòng khác mà **giữ nguyên ngày và khung giờ** (bối cảnh: Phòng Mai sắp sửa máy chiếu, cần chuyển lịch sang phòng khác), đảm bảo giữ lịch sử và không cho phép chuyển sang phòng đã có người đặt trong khung giờ đó.

## Đã xong (Hội thoại 1 — chỉ dựng giao diện, chưa lưu)
- **`src/MyBookings.jsx`**:
  - Tải đồng thời danh sách lịch (`/api/bookings?owner=Nam`) và danh sách phòng (`/api/rooms`).
  - Thêm nút **Đổi phòng** cạnh **Đổi giờ** và **Hủy lịch** trên mỗi thẻ lịch (loại trừ lẫn nhau: mở form Đổi phòng sẽ đóng form Đổi giờ và hộp xác nhận Hủy lịch).
  - Thêm form nội tuyến chọn phòng mới hiển thị ngữ cảnh `Chuyển từ <phòng cũ> · giữ nguyên <ngày> · <từ>–<đến>`, dropdown **Phòng mới** chỉ liệt kê các phòng khác với phòng hiện tại kèm sức chứa, vùng báo lỗi (`roomChangeError`), trạng thái lưu (`changingRoomSavingId`), nút **Lưu phòng** và **Đóng**.
  - Hàm `saveRoomChange` hiện mới chỉ kiểm tra chọn phòng và hiển thị thông báo tạm (`roomChangeNotice`), **chưa gọi API và chưa lưu vào cơ sở dữ liệu**.
- **`src/styles.css`**:
  - Thêm kiểu cho `.booking-edit-hint` và `.booking-edit-notice`.
- **Đã thử gì ở Hội thoại 1**:
  - Chạy `npm run build` trong `ex09/app` → build thành công (`✓ built in 1.44s`, không lỗi cú pháp hay import).
  - Chạy `npm run show:bookings` → xác nhận chưa chỉnh sửa backend/DB (vẫn giữ nguyên 3 lịch gốc với `cancelled_at = null`).
  - Rà soát luồng UI trong `src/MyBookings.jsx`: form Đổi phòng chỉ mở cho từng lịch được chọn, tự loại phòng hiện tại khỏi danh sách chọn, không làm ảnh hưởng chức năng Đổi giờ và Hủy lịch sẵn có.

## Chưa xong (Hội thoại 2 cần làm tiếp)
1. **Backend (`server/index.js`)**:
   - Thêm endpoint `PATCH /api/bookings/:id/change-room` nhận JSON `{roomId}`.
   - Xác thực `roomId` là số nguyên dương hợp lệ và tồn tại trong bảng `rooms` (nếu không hợp lệ trả `400`, nếu không tồn tại phòng trả `404` `{error: 'Không tìm thấy phòng'}`).
   - Chạy trong một SQLite transaction (`BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK`):
     - Tìm lịch hiện tại `WHERE id = ? AND cancelled_at IS NULL` (không thấy → `404` `{error: 'Không tìm thấy lịch đặt phòng'}`).
     - Nếu `targetRoomId === existing.room_id` → `400` `{error: 'Phòng mới phải khác phòng hiện tại'}`.
     - Kiểm tra trùng lịch tại **phòng đích** trong cùng ngày và khung giờ của lịch cũ:
       `SELECT id FROM bookings WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?` với `(targetRoomId, existing.date, existing.end_time, existing.start_time)`.
       Nếu có lịch trùng → `ROLLBACK` và trả `409` `{error: 'Phòng đã có người đặt trong giờ này'}` (giữ nguyên lịch cũ, không gán `cancelled_at`, không tạo dòng mới).
     - Đánh dấu hủy lịch cũ (không sửa `room_id`, `start_time`, `end_time` của dòng cũ):
       `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`.
     - Tạo lịch mới giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time` và dùng `room_id = targetRoomId`:
       `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)`.
     - Truy vấn bản ghi mới tạo bằng `BOOKING_SELECT WHERE b.id = ?` và trả về `200` `{ok: true, booking}`.
2. **Frontend (`src/MyBookings.jsx`)**:
   - Chuyển `saveRoomChange` thành `async (event, id)` gọi `PATCH /api/bookings/${id}/change-room` với `{roomId: Number(selectedRoomId)}`.
   - Xử lý `changingRoomSavingId` (khóa nút trong lúc gọi API), xóa bỏ thông báo tạm `roomChangeNotice`.
   - Nếu API trả lỗi (ví dụ `409` phòng đích đã có người), hiển thị `result.error` vào `roomChangeError` và giữ nguyên form + danh sách lịch cũ.
   - Nếu thành công, thay phần tử có `item.id === id` trong `bookings` bằng `result.booking` (cập nhật `id` mới và `roomId`/`roomName` mới), đóng form (`setChangingRoomId(null)`).

## Quy tắc nghiệp vụ đã chốt
- **Đổi phòng không sửa dòng cũ**: đánh dấu hủy lịch cũ bằng cột `cancelled_at` (ISO timestamp) và tạo một dòng lịch mới trong bảng `bookings` với phòng mới, giữ nguyên ngày và khung giờ.
- **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên**: kiểm tra chồng lấn khung giờ trên phòng đích cùng ngày với các lịch chưa bị hủy (`cancelled_at IS NULL`); nếu trùng trả HTTP `409` và không thay đổi bất kỳ dòng nào trong DB.

## Bước tiếp
1. Triển khai endpoint `PATCH /api/bookings/:id/change-room` trong `server/index.js`.
2. Nối `saveRoomChange` trong `src/MyBookings.jsx` với endpoint mới và dọn trạng thái tạm `roomChangeNotice` (nếu không còn dùng).
3. Kiểm chứng cả **trường hợp thành công** và **trường hợp trùng phòng** kèm dữ liệu `npm run show:bookings`, và chạy `npm run build`.

## Cách kiểm
1. Reset DB sạch (xóa `server/data.db`), kiểm tra dữ liệu ban đầu bằng `npm run show:bookings` (3 lịch mẫu, trong đó `#2` là `Demo cho khách` của Nam ở `Phòng Mai` `room_id = 3`, ngày `2026-12-15`, `14:00–15:30`).
2. **Trường hợp thành công**:
   - Đổi phòng lịch `#2` từ `Phòng Mai` (`room_id = 3`) sang `Phòng Sen` (`room_id = 1`).
   - API trả HTTP `200` với `{ok: true, booking}` mang `id = 4`, `roomId = 1`, `roomName = 'Phòng Sen'`, giữ nguyên `2026-12-15` và `14:00–15:30`.
   - `npm run show:bookings` xác nhận tổng số dòng tăng từ 3 lên 4; dòng `#2` giữ nguyên `room_id = 3` và có `cancelled_at` khác `null`; dòng `#4` có `room_id = 1` và `cancelled_at = null`.
   - `GET /api/bookings?owner=Nam` hiển thị `#4` ở `Phòng Sen` và không còn `#2`.
3. **Trường hợp trùng phòng đích**:
   - Tạo thêm 1 lịch ở `Phòng Trúc` (`room_id = 2`) ngày `2026-12-15` khung `14:30–16:00` (`#5`).
   - Thử đổi phòng lịch `#4` (`2026-12-15`, `14:00–15:30`) sang `Phòng Trúc` (`room_id = 2`).
   - API trả HTTP `409` (`Phòng đã có người đặt trong giờ này`).
   - `npm run show:bookings` xác nhận lịch `#4` vẫn giữ nguyên `room_id = 1`, `cancelled_at = null`, và không có dòng mới nào được thêm.
4. Chạy `npm run build` đảm bảo build sạch.

## Kết quả hoàn thành & kiểm chứng (Hội thoại 2)
- **Đã triển khai**:
  - `server/index.js`: Thêm `PATCH /api/bookings/:id/change-room` trong transaction `BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK` đúng cả 2 quy tắc nghiệp vụ.
  - `src/MyBookings.jsx`: Nối `saveRoomChange` với `PATCH /api/bookings/:id/change-room`, quản lý `changingRoomSavingId`, hiển thị lỗi phòng trùng (`roomChangeError`), cập nhật danh sách bằng `result.booking` mới.
  - `src/styles.css`: Dọn class tạm `.booking-edit-notice`.
- **Dữ liệu kiểm chứng (`npm run show:bookings`)**:
  - **Trường hợp thành công**: Đổi `#2` (`Phòng Mai`, `room_id = 3`, `2026-12-15`, `14:00–15:30`) sang `Phòng Sen` (`room_id = 1`) → HTTP `200`, dòng `#2` giữ nguyên `room_id = 3` và có `cancelled_at = 2026-12-11T03:13:06.669Z`, tạo dòng mới `#4` với `room_id = 1`, `cancelled_at = null`, giữ nguyên `2026-12-15 14:00–15:30`.
  - **Trường hợp trùng phòng đích**: Thêm lịch `#5` ở `Phòng Trúc` (`room_id = 2`, `2026-12-15`, `14:30–16:00`), thử đổi `#4` sang `Phòng Trúc` → HTTP `409` (`Phòng đã có người đặt trong giờ này`), dòng `#4` giữ nguyên `room_id = 1`, `cancelled_at = null`, không tạo thêm dòng nào.
  - **Trường hợp biên**: trùng phòng hiện tại (`400`), phòng không tồn tại (`404`), lịch đã hủy (`404`) đều đúng.
  - **Build**: `npm run build` thành công (`✓ built in 1.30s`).


# Quy ước dự án

## 1. Quy tắc hủy lịch
- Không được xóa bản ghi lịch đặt khỏi database khi hủy.
- Khi hủy, phải cập nhật cột cancelled_at bằng thời điểm hiện tại.
- Bản ghi đã hủy phải giữ nguyên ID, phòng, người đặt, tiêu đề, ngày và giờ.

## 2. API hủy lịch
- Sử dụng PATCH /api/bookings/:id/cancel.
- Không sử dụng DELETE để hủy lịch.
- Trả về HTTP 404 nếu không tìm thấy lịch.

## 3. Danh sách lịch
- API GET /api/bookings chỉ trả về lịch có cancelled_at IS NULL.
- Áp dụng điều kiện này cả khi lọc theo owner.

## 4. Kiểm tra trùng lịch
- Chỉ kiểm tra trùng với những lịch có cancelled_at IS NULL.
- Lịch đã hủy không được chặn việc đặt lại cùng phòng, ngày và khung giờ.

## 5. Bảo toàn dữ liệu
- Khi cập nhật database phải giữ nguyên dữ liệu cũ.
- Không xóa database để thay đổi cấu trúc bảng.
- Sau khi sửa phải kiểm tra API và dữ liệu thực tế.

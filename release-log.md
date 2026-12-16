# Nhật ký bản 0.1

Link chạy:
Dịch vụ dùng: Chưa deploy
Commit gắn tag v0.1: Chưa gắn tag
Commit triển khai đã kiểm: 539735f

## Từng task trong plan

| Task | Lời giao (tóm tắt) | Bạn kiểm bằng cách | Kết quả | Chỗ agent làm lệch |
|---|---|---|---|---|
| Sản phẩm Ex05 + production | Đưa ứng dụng đổi phòng từ Ex05 vào SS8 và chạy frontend/API bằng một tiến trình Node theo `PORT`. | `npm ci`, `npm run build`, `npm start`, gọi `/` và `/api/rooms`, chạy 5 tiêu chí đổi phòng/API và xem `show:bookings`. | PASS | Không có plan đã duyệt trong ba thư mục; triển khai được tiếp tục theo lựa chọn Ex05 của người dùng. |

## Tiêu chí nghiệm thu của spec

| Tiêu chí | Ở máy | Trên mạng |
|---|---|---|
| 1. Đổi phòng giữ ngày, giờ, nội dung | PASS — API trả booking mới id 4 ở Phòng Trúc | Chưa deploy |
| 2. Phòng đích có lịch hoạt động trùng giờ bị từ chối | PASS — HTTP 409 | Chưa deploy |
| 3. Chỉ có lịch đã hủy trùng giờ thì cho phép đổi | PASS — hủy booking id 5 rồi đổi thành công | Chưa deploy |
| 4. Giữ dòng cũ đã hủy và tạo dòng mới | PASS — `show:bookings` thấy dòng cũ cancelled_at và dòng mới hoạt động | Chưa deploy |
| 5. Lịch liền kề không coi là trùng | PASS — đổi tạo booking id 8 từ Mai sang Sen với đầu mút liền kề | Chưa deploy |

## Cách quay lại bản trước

Trở về tag `v0.1`, chạy `npm ci`, `npm run build`, rồi `npm start`.

## Giới hạn người dùng thử cần biết

- SQLite trên gói Free của Render có filesystem ephemeral.
- Dữ liệu có thể mất khi sleep, restart hoặc redeploy.
- Bản 0.1 tự khởi tạo lại dữ liệu mẫu khi database chưa có dữ liệu.

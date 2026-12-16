# Hướng dẫn triển khai bản 0.1

## Kiến trúc

- Frontend React được build bằng Vite thành thư mục `dist/`.
- Backend Node.js dùng HTTP server và SQLite.
- Một tiến trình duy nhất phục vụ cả API `/api/*` và frontend tại `PORT`.
- SQLite nằm tại `server/data.db`.

## Dịch vụ đề xuất

Render Web Service gói Free là lựa chọn phù hợp vì hỗ trợ Node.js, tạo URL công khai `onrender.com` và cho phép build/start bằng npm.

## Cấu hình Render

1. Tạo Web Service mới và kết nối repository GitHub chứa tag v0.1.
2. Chọn runtime Node.
3. Build Command: `npm ci && npm run build`
4. Start Command: `npm start`
5. Không cần khai báo `PORT`; Render cấp biến môi trường `PORT`.
6. Không khai báo bí mật trong repository.

## Build và kiểm tra cục bộ

```powershell
npm ci
npm run build
$env:PORT="5192"
npm start
```

Mở `http://localhost:5192/` và kiểm tra `/api/rooms`.

## Dữ liệu

Bản 0.1 dùng SQLite. Gói Render Free/ephemeral filesystem không giữ thay đổi file sau redeploy hoặc restart; disk chỉ tồn tại với dịch vụ trả phí. Chỉ dữ liệu mẫu ban đầu nên được coi là bền vững.

Khi dữ liệu mất, ứng dụng sẽ tạo lại ba phòng và ba booking mẫu trong `server/db.js`.

## Kiểm tra sau deploy

- Mở URL gốc và kiểm tra ba màn hình.
- Gọi `/api/rooms` và `/api/bookings?owner=Nam`.
- Thử đổi phòng thành công.
- Thử đổi sang phòng đang có booking trùng giờ và xác nhận nhận HTTP 409.
- Thử đổi sang phòng chỉ có booking đã hủy và xác nhận đổi thành công.
- Kiểm tra dòng cũ hủy và dòng mới còn hoạt động bằng `npm run show:bookings`.
- Kiểm tra đường dẫn gốc sau reload.
- Kiểm tra hai API không trùng giờ và không có lỗi CORS.

## Xem log

Trong Render Dashboard, chọn Web Service rồi mở mục Logs. Chương trình ghi dòng khởi động và lỗi HTTP trên output của Node.

## Lỗi thường gặp

- 503 “Chưa xây dựng giao diện”: build chưa tạo `dist/` hoặc build command sai.
- API 404: kiểm tra đúng đường dẫn `/api/...`.
- Dữ liệu biến mất hoặc reset: đây là giới hạn ephemeral filesystem trên gói miễn phí.
- CORS: frontend và API cùng một origin nên không cần cấu hình CORS riêng.

## Cách quay lại bản trước

```powershell
git checkout v0.1
npm ci
npm run build
npm start
```

Để quay lại trên Render, chọn deploy trước đó trong phần Deploys hoặc redeploy commit/tag tương ứng.

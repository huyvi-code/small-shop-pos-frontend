# AGENTS.md — Quy tắc dành cho AI Coding Agents (`small-shop-pos-frontend`)

Khi làm việc trong repository `small-shop-pos-frontend`, mọi AI agent phải tuân thủ nghiêm ngặt các quy tắc dưới đây để không làm hỏng dự án hay xung đột với nhóm:

1. **Stack cố định (Không tự ý cài thư viện UI/State lạ):**
   - React `19`, TypeScript (`strict: true`), Vite `8`, TailwindCSS `v4` (`@tailwindcss/vite`), React Router `v7`, Axios, `lucide-react`.
   - **Không** tự ý cài thêm thư viện UI khác (MUI, AntD, Bootstrap) hoặc state manager nặng (Redux) trừ khi có yêu cầu rõ ràng.
2. **Tách biệt tầng Giao diện (Presentation Layer):**
   - Mọi lệnh gọi HTTP phải đi qua `src/services/api/` dùng Axios instance chung (đã cấu hình base URL `/api` và JWT Authorization header).
   - Mọi kiểu dữ liệu API đặt trong `src/types/` và phải khớp 100% với hợp đồng REST API của `small-shop-pos-backend` (không bịa tên endpoint/field).
   - Xử lý rõ các mã lỗi HTTP chuẩn từ Backend: `400` (validate field), `401` (hết phiên), `403` (không đủ quyền), `409 Conflict` (hết tồn kho / tranh chấp đồng thời).
3. **Hỗ trợ thiết bị quầy POS:**
   - Giữ cơ chế auto-focus cho máy quét mã vạch USB/HID (nhận chuỗi + phím `Enter`) và giữ CSS `@media print` sạch sẽ cho hóa đơn 58mm/80mm.
4. **Phạm vi chỉnh sửa & Kiểm chứng:**
   - Chỉ chỉnh sửa đúng màn hình/thư mục được yêu cầu; không sửa `nginx.conf`, `Dockerfile`, `vite.config.ts` hoặc trang của thành viên khác nếu không được yêu cầu.
   - Luôn chạy `npm run build` (`tsc -b && vite build`) sau khi sửa code để bảo đảm **0 lỗi TypeScript và Vite build thành công**.

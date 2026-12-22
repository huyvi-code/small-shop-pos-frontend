## Mô tả thay đổi
- Mã công việc trong `TODO.md`: *(VD: T5.3 - Màn hình POS bán hàng)*
- Tóm tắt ngắn gọn giao diện / API đã ghép nối:

## Loại thay đổi
- [ ] `feat` (Màn hình / Tính năng mới)
- [ ] `fix` (Sửa lỗi UI / API)
- [ ] `refactor` (Tái cấu trúc component / hook)
- [ ] `docs` / `chore` (Tài liệu / Cấu hình)

## Checklist bắt buộc trước khi gửi Review
- [ ] Nhánh tách đúng từ `dev` (hoặc `main` nếu là `hotfix`) và đã pull code mới nhất từ `dev`.
- [ ] Không sửa trái phép vào trang/module của thành viên khác và không cài thêm thư viện UI ngoài `package.json`.
- [ ] Đã chạy `npm run build` (`tsc -b && vite build`) thành công với 0 lỗi TypeScript.
- [ ] Đã kiểm tra giao diện thực tế (đăng nhập đúng vai trò, hiển thị rõ lỗi `400` / `403` / `409` nếu có).

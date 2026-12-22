# QUY ĐỊNH ĐÓNG GÓP & PHỐI HỢP NHÓM (FRONTEND REPOSITORY)

Tài liệu này quy định chuẩn làm việc chung cho toàn bộ thành viên và **công cụ AI hỗ trợ lập trình** khi phát triển giao diện trên repository `small-shop-pos-frontend` nhằm tránh xung đột Git, lệch API với Backend và lỗi build TypeScript/Vite.

---

## 1. Quy trình phân nhánh (Gitflow cho nhóm 4 người)

| Nhánh | Mục đích | Quy tắc bảo vệ |
| :--- | :--- | :--- |
| **`main`** | Bản ổn định / Nộp bài / Release | **CẤM** `git push` trực tiếp. Chỉ nhận Pull Request từ `dev` hoặc `hotfix/*`. |
| **`dev`** | Nhánh tích hợp chung toàn nhóm | **CẤM** commit thẳng khi chưa build thử; mọi code mới phải đi qua Pull Request. |
| **`feat/<ten>`** | Phát triển màn hình/tính năng mới *(tách từ `dev`)* | VD: `feat/pos-screen`, `feat/inventory-page` |
| **`fix/<ten>`** | Sửa lỗi giao diện / gọi API *(tách từ `dev`)* | VD: `fix/barcode-focus`, `fix/print-receipt-58mm` |
| **`refactor/<ten>`** | Tái cấu trúc component / hook *(tách từ `dev`)* | Chỉ dọn/tách component cho sạch, **không trộn tính năng mới** vào cùng PR. |
| **`hotfix/<ten>`** | Sửa lỗi khẩn cấp trên `main` *(tách từ `main`)* | Sau khi sửa xong phải merge vào **cả `main` và `dev`**. |

### Luồng thao tác chuẩn trước khi bắt đầu làm 1 đầu việc:
```powershell
git checkout dev
git pull origin dev
git checkout -b feat/ten-viec-cua-ban
```

---

## 2. Chuẩn thông điệp Commit (*Conventional Commits*)

Cú pháp bắt buộc: `<type>(<scope>): <mô tả ngắn gọn>`

- `feat(pos): add barcode auto-focus and 409 conflict alert`
- `fix(products): validate non-negative sale price on modal`
- `refactor(api): centralize axios error interceptor`
- `docs: update frontend setup instructions`
- `chore: update tailwind print media styles`

---

## 3. Phân vùng sở hữu để tránh xung đột Git (Frontend)

- **Thành viên 3 (Frontend Core & POS):** `src/services/api/`, `src/components/`, `src/pages/pos/`, `src/pages/customers/`
- **Thành viên 4 (Frontend Admin):** `src/pages/products/`, `src/pages/inventory/`, `src/pages/reports/`
- **Tệp dùng chung nhạy cảm** (`package.json`, `vite.config.ts`, `App.tsx`, `nginx.conf`, `src/types/`): Chỉ sửa khi thật sự cần thiết và báo ngay cho thành viên còn lại để pull sớm, tránh conflict khi merge vào `dev`.

---

## 4. Quy tắc Kiến trúc & Giao tiếp với Backend (`small-shop-pos-backend`)

1. **Tách biệt Presentation Layer:**
   - Giao diện chỉ gọi REST API thông qua `src/services/api/` (dùng Axios instance dùng chung có gắn JWT token).
   - **Không** tự tính toán hay lưu tồn kho giả định lâu dài ở Frontend làm nguồn chân lý; mọi dữ liệu tồn kho phải lấy từ Backend và xử lý rõ lỗi `400`, `401`, `403`, `409 Conflict`.
2. **Tuân thủ TypeScript Strict Mode:**
   - Không dùng kiểu `any` tràn lan; mọi DTO Request/Response khai báo rõ interface trong `src/types/` khớp với Backend.
3. **Tối ưu thiết bị quầy POS:**
   - Màn hình bán hàng phải giữ tương thích **máy quét mã vạch USB/HID** (nhập tự động + `Enter`) và mẫu in hóa đơn `@media print` (58mm/80mm).
4. **Bảo mật & Vệ sinh Repo:**
   - Không commit `.env`, `node_modules/`, `dist/`, hoặc `*.tsbuildinfo`.

---

## 5. Kiểm tra bắt buộc trước khi mở Pull Request

Trước khi `git push` và tạo Pull Request vào `dev`, bắt buộc chạy lệnh kiểm tra TypeScript + Build production tại `small-shop-pos-frontend`:
```powershell
npm run build
```
Chỉ khi `tsc -b && vite build` chạy **0 lỗi** mới được phép tạo PR. Mỗi PR cần tối thiểu **1 thành viên khác review & Approve** trước khi Merge.

---

## 6. Quy tắc bắt buộc khi dùng AI hỗ trợ code

Khi nhờ AI viết giao diện/component trong dự án này:
1. **Đọc `AGENTS.md` và hợp đồng API trước:** Bảo AI đọc `AGENTS.md` và kiểm tra endpoint/DTO từ Backend (`small-shop-pos-backend/docs/Bai_Kiem_Tra_So_3.md`) để không tự bịa URL hoặc tên trường JSON sai.
2. **Khóa Stack công nghệ:** Giữ nguyên **React 19 + TypeScript + Vite 8 + TailwindCSS v4 + Axios + React Router v7 + Lucide React**. Không cho AI tự cài thêm Redux, MUI, Ant Design hay Bootstrap gây nặng và lệch style toàn dự án.
3. **Khóa phạm vi file:** Yêu cầu AI chỉ sửa đúng thư mục trang được giao (`src/pages/pos/` hoặc `src/pages/products/`...), không tự ý viết lại `App.tsx` hoặc xóa code của bạn khác.
4. **Bắt buộc verify build:** Luôn yêu cầu AI chạy `npm run build` (`tsc -b && vite build`) để đảm bảo không có lỗi TypeScript trước khi kết thúc.

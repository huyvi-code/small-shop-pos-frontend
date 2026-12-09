# Small Shop POS & Inventory System — Frontend SPA

![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%2B%20TypeScript-61DAFB?style=flat-square)
![Build](https://img.shields.io/badge/Build-Vite%208%20%2B%20TailwindCSS%204-646CFF?style=flat-square)
![Deploy](https://img.shields.io/badge/Serve-Nginx%201.27%20SPA-009639?style=flat-square)
![RepoType](https://img.shields.io/badge/Repository-Polyrepo%20(Frontend)-00695C?style=flat-square)

Ứng dụng giao diện **Presentation Layer (Single-Page Application)** cho **Hệ thống quản lý bán hàng cho cửa hàng nhỏ**, tách độc lập hoàn toàn khỏi Backend API theo chuẩn kiến trúc **Polyrepo**.

- **Backend API & Tài liệu Kiến trúc Repository:** [`huyvi-code/small-shop-pos-backend`](https://github.com/huyvi-code/small-shop-pos-backend)

---

## 1. Vai trò trong Kiến trúc Hệ thống

- **Tách biệt hoàn toàn Giao diện – Nghiệp vụ – Dữ liệu:** Frontend chỉ đảm nhận hiển thị UI, quản lý trạng thái phiên làm việc (JWT) và gọi REST API JSON sang Backend Spring Boot; tuyệt đối không chứa logic trừ kho hay truy cập dữ liệu trực tiếp.
- **Tối ưu thao tác tại quầy thu ngân (POS):**
  - Hỗ trợ nhập nhanh bằng **máy quét mã vạch chuẩn USB/HID** (auto-focus + phím `Enter`).
  - Xử lý và cảnh báo tức thì lỗi xung đột tồn kho (`HTTP 409 Conflict`) khi nhiều quầy bán trùng mặt hàng.
  - Hỗ trợ **in hóa đơn nhiệt khổ 58mm / 80mm** trực tiếp từ trình duyệt bằng CSS `@media print`.
- **Phân quyền giao diện theo 3 vai trò:** `OWNER` (Chủ cửa hàng), `CASHIER` (Nhân viên bán hàng), `WAREHOUSE` (Nhân viên kho).

---

## 2. Công nghệ sử dụng

| Thành phần | Công nghệ |
| :--- | :--- |
| **Core UI** | React 19 + TypeScript |
| **Routing** | React Router v7 |
| **Styling** | TailwindCSS v4 + Lucide React Icons |
| **HTTP Client** | Axios (JWT Interceptor + Error Handling) |
| **Build & Dev Server** | Vite 8 |
| **Production Web Server** | Nginx 1.27 (`nginx.conf` phục vụ SPA tĩnh & proxy `/api` → Backend `:8080`) |

---

## 3. Cấu trúc mã nguồn

```text
small-shop-pos-frontend/
├── package.json
├── vite.config.ts               # Proxy /api -> http://localhost:8080 khi dev
├── nginx.conf                   # Cấu hình Nginx SPA + Reverse Proxy khi deploy
├── Dockerfile                   # Multi-stage Node 22 build -> Nginx Alpine
├── .env.example                 # VITE_API_BASE_URL=/api
└── src/
    ├── main.tsx & App.tsx
    ├── components/              # Layout, Guard phân quyền, Mẫu in bill 58/80mm
    ├── pages/
    │   ├── pos/                 # Màn hình bán hàng tại quầy & thanh toán
    │   ├── inventory/           # Nhập hàng, điều chỉnh kiểm kê & sổ cái kho
    │   ├── products/            # Quản lý danh mục & sản phẩm
    │   ├── customers/           # Quản lý khách hàng & lịch sử hóa đơn
    │   └── reports/             # Báo cáo doanh thu, cảnh báo tồn & backup
    ├── services/api/            # Axios client & các hàm gọi REST API
    └── types/                   # TypeScript DTO khớp hợp đồng API Backend
```

---

## 4. Hướng dẫn cài đặt & chạy cục bộ

1. Đảm bảo **Backend (`small-shop-pos-backend`)** đang chạy ở `http://localhost:8080`.
2. Cài đặt gói và khởi chạy Dev Server:
   ```powershell
   npm install
   npm run dev
   ```
3. Mở trình duyệt tại `http://localhost:5173`.
4. Kiểm tra build production:
   ```powershell
   npm run build
   ```

# Cloud App Quản lý Sinh viên — MERN Stack & Docker

Ứng dụng web quản lý sinh viên (CRUD) xây dựng theo kiến trúc **MERN Stack** tách biệt Frontend/Backend, lưu trữ dữ liệu trên **MongoDB Atlas**, đóng gói bằng **Docker / Docker Compose**, phát hành image lên **Docker Hub** và triển khai trên **Render**.

- **Sinh viên thực hiện:** Nguyễn Chí Dũng (MSSV: `237030` — Lớp `DH23TIN08`, ĐH Nam Cần Thơ)
- **Docker Hub Images:** `nguyenchidung5xii/mern-backend:1.0`, `nguyenchidung5xii/mern-frontend:1.0`

## Công nghệ sử dụng

- **Frontend:** React (Vite), CSS3, Nginx (serving static build trong container)
- **Backend:** Node.js, Express, Mongoose, CORS
- **Database:** MongoDB Atlas (Cloud)
- **DevOps / Cloud:** Docker, Docker Compose, Docker Hub, Render

## Chức năng chính

- Hiển thị danh sách sinh viên từ MongoDB Atlas (`GET /api/students`)
- Thêm mới sinh viên (`POST /api/students`)
- Cập nhật thông tin sinh viên (`PUT /api/students/:id`)
- Xóa sinh viên (`DELETE /api/students/:id`)

## Cấu trúc thư mục

```text
cloud-lab/
├── mern-demo/
│   ├── client/             # React (Vite) + Dockerfile (multi-stage Nginx)
│   └── server/             # Express + Mongoose REST API + Dockerfile
├── docker-compose.yml      # Build & chạy local bằng Docker Compose
├── docker-compose.hub.yml  # Chạy trực tiếp từ image Docker Hub
└── .env.example            # Mẫu biến môi trường (copy sang .env khi chạy)
```

## Hướng dẫn chạy bằng Docker Compose

1. Tạo file `.env` từ `.env.example` và điền chuỗi kết nối MongoDB Atlas của bạn:
   ```bash
   cp .env.example .env
   ```
2. Khởi chạy hệ thống:
   ```bash
   docker compose up --build
   ```
   - Frontend: `http://localhost:3000`
   - Backend API: `http://localhost:5000/api/students`

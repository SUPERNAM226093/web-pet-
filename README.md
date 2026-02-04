Hướng dẫn sử dụng
🔹 Bước 1: Cài đặt yêu cầu hệ thống
Cài đặt Docker Desktop
Cài đặt Node.js
Kiểm tra phiên bản:

node -v
npm -v
docker -v
🔹 Bước 2: Khởi chạy hệ thống
📦 Backend (API + MongoDB qua Docker)
Mở terminal, chuyển đến thư mục backend:
cd ./pet-management-server/
Khởi chạy Docker:
docker-compose up --build
✅ Hệ thống backend sẽ chạy tại: http://localhost:8080

🎨 Frontend (Next.js)
Mở terminal khác, chuyển đến thư mục frontend:
cd ./pet-management-client/
Tạo file cấu hình môi trường:
touch .env.local
Thêm dòng sau vào .env.local để cấu hình API endpoint:
NEXT_PUBLIC_API_ENDPOINT=http://localhost:8080
Cài đặt dependencies:
npm install
Build và chạy ứng dụng:
npm run build
npm run start

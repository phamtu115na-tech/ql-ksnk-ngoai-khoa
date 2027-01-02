# Quản lý công việc KSNK · Bệnh viện Ngoại khoa 115 Nghệ An

Bản triển khai PKĐU từ phanmemks01-creator/ql-ksnk-ngoai-khoa tại ce945f7bfd531e3f41906c46d8c5f0eee59a0a6e (dpl_EjTj9TBQT63XA55QkpFKFo9xpT7k). Trang chính /ngoai-khoa. Mã nội bộ general được giữ để tương thích với các hàm SQL.

Chỉ dùng Supabase jcqmcobclgpzqfncslyy. Kiểm tra hiện trạng trước khi cài. Với dự án trống, chạy lần lượt supabase/CAI_DAT.sql, supabase/preview_ngoai.sql và supabase/resource_workspace.sql. Không chạy lại bộ cài trên dữ liệu đang sử dụng.

Trên Vercel dùng Node.js 24. Cấu hình SUPABASE_URL theo .env.example, SUPABASE_SECRET_KEY của dự án đích và BOOTSTRAP_ADMIN_CODE ngẫu nhiên riêng tư. Không đưa khóa vào Git hoặc biến NEXT_PUBLIC. Đăng nhập admin lần đầu bằng mã khởi tạo, đổi mật khẩu, gỡ biến khởi tạo và triển khai lại.

Kiểm thử bằng npm ci, npm test, npm run test:preview và npm run build.

Email: đường dẫn xác minh / công việc dùng tên miền https://congviec-bv115.vercel.app. Bật KSNK_AUTH_LINKS=enabled sau khi kiểm tra cấu hình Supabase Auth. RESEND_API_KEY và KSNK_MAIL_FROM phải thuộc cấu hình gửi thư được cấp quyền riêng của dự án đích; không copy bí mật từ dự án nguồn.

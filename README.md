# QuizStudy – Website ôn tập trực tuyến

Bản khởi đầu gồm:
- Trang chủ công khai, ai có link đều có thể truy cập.
- Chọn chủ đề và làm bài trắc nghiệm 4 lựa chọn.
- Chấm điểm, xem lại đáp án và lời giải.
- Khu vực quản trị đăng nhập riêng: thêm, sửa, xóa, ẩn/hiện câu hỏi.
- Câu hỏi được lưu trên Supabase để mọi người truy cập cùng một ngân hàng câu hỏi.

## 1. Tạo cơ sở dữ liệu Supabase
1. Tạo project tại https://supabase.com/.
2. Mở **SQL Editor** trong project.
3. Sao chép toàn bộ `schema.sql`, dán vào SQL Editor và bấm Run.
4. Vào **Project Settings → API** (hoặc Connect) để lấy **Project URL** và **anon/public key**.
5. Mở `index.html`, tìm hai dòng `SUPABASE_URL` và `SUPABASE_ANON_KEY`, thay giá trị mẫu bằng thông tin project.
   - Chỉ dùng anon/public key ở trình duyệt.
   - Tuyệt đối không đưa `service_role` key vào website.

## 2. Tạo tài khoản quản trị
1. Trong Supabase, vào **Authentication → Users → Add user**.
2. Tạo tài khoản bằng email và mật khẩu của quản trị viên.
3. Mở SQL Editor, thay `admin@example.com` trong lệnh dưới đây bằng email vừa tạo rồi chạy:

```sql
insert into public.admin_users (user_id)
select id from auth.users where email = 'admin@example.com'
on conflict (user_id) do nothing;
```

Chỉ tài khoản được thêm vào `admin_users` mới được phép quản lý câu hỏi. Không bật đăng ký công khai nếu không cần tạo thêm tài khoản.

## 3. Chạy thử trên máy tính
- Mở thư mục bằng VS Code.
- Dùng tiện ích Live Server để mở `index.html` (không nên mở trực tiếp bằng `file://`).
- Khi chưa cấu hình Supabase, trang hiển thị 3 câu hỏi minh họa và không bật chức năng lưu/quản trị.

## 4. Xuất bản để có đường link Internet bằng Vercel
1. Tạo tài khoản tại https://vercel.com/.
2. Đưa các file trong thư mục này lên một repository GitHub mới.
3. Trong Vercel chọn **Add New → Project**, kết nối repository đó.
4. Vì đây là website tĩnh, không cần build command; output directory để mặc định hoặc `.` nếu Vercel yêu cầu.
5. Bấm **Deploy**. Vercel cấp một đường dẫn dạng `https://ten-du-an.vercel.app`.
6. Gửi đường dẫn đó cho người học. Mọi người có thể làm bài mà không cần tài khoản; chỉ trang quản trị yêu cầu đăng nhập.

## 5. Lưu ý
- Đường link Vercel chỉ hoạt động sau khi chính bạn hoàn tất bước Deploy trong tài khoản hosting.
- Dữ liệu câu hỏi dùng chung được lưu trong Supabase, không lưu riêng trên trình duyệt.
- Bản này chưa có chức năng lưu lịch sử điểm theo từng học sinh, nhập câu hỏi hàng loạt từ Word/Excel hoặc phân quyền nhiều giáo viên.
- Trước khi dùng chính thức, hãy thêm câu hỏi đã được kiểm tra đáp án và thử quyền truy cập bằng một cửa sổ ẩn danh.

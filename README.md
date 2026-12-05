# QuizStudy – Nền tảng ôn tập trắc nghiệm, Video AI Studio & Tài liệu

Website học tập tĩnh kết hợp **Supabase** (Database, Auth, Storage, Edge Functions) và **Vercel**, hỗ trợ:
- **Ôn tập trắc nghiệm cho HS/SV**: Tìm kiếm chủ đề, tạo đề tổng hợp ngẫu nhiên, hẹn giờ làm bài (15/30/45 phút hoặc không giới hạn), phím tắt (`A–D`/`1–4`, `←`/`→`, `F`), làm lại riêng các câu sai và lưu lịch sử tiến độ.
- **Thư viện Video học tập**: Xem video bài giảng, YouTube hoặc video slide có giọng đọc tiếng Việt và phụ đề; lưu video yêu thích và liên kết sang bộ câu hỏi.
- **Kho tài liệu**: Tải lên và chia sẻ tài liệu PDF, Word, Excel, PowerPoint, ảnh (tối đa 25MB/tệp) trên Supabase Storage.
- **Biên soạn câu hỏi AI & Thủ công**: Tạo câu hỏi từ chủ đề (kèm ảnh/tài liệu kéo thả) hoặc từ file `.pdf`, `.docx`, `.pptx` theo tỷ lệ Nhận biết / Thông hiểu / Vận dụng.
- **Video AI Studio (QTV)**: Xây dựng kịch bản phân cảnh bằng AI, duyệt xuất bản và tạo câu hỏi ôn tập sau video.

## 1. Cấu hình cơ sở dữ liệu Supabase
1. Tạo project tại [Supabase](https://supabase.com/).
2. Mở **SQL Editor → New query**, dán toàn bộ `schema.sql` và bấm **Run**.
3. Vào **Project Settings → API** để lấy **Project URL** và **anon/public key**, cập nhật vào `SUPABASE_URL` và `SUPABASE_ANON_KEY` trong `index.html` (không đưa `service_role` key vào `index.html`).

## 2. Tạo tài khoản Quản trị viên (QTV)
1. Vào **Authentication → Users → Add user** để tạo tài khoản bằng email/mật khẩu.
2. Mở **SQL Editor**, thay `admin@gmail.com` bằng email vừa tạo và chạy:
```sql
insert into public.admin_users (user_id)
select id from auth.users where email = 'admin@gmail.com'
on conflict (user_id) do nothing;
```

## 3. Triển khai 2 Supabase Edge Functions (cho AI & mã QTV)
1. Lấy khóa API tại [Google AI Studio](https://aistudio.google.com/apikey).
2. Vào **Edge Functions → Secrets** trên Supabase, thêm 2 biến:
   - `GEMINI_API_KEY`: Khóa Gemini API vừa tạo.
   - `QTV_MASTER_CODE`: Mã bí mật dùng khi đăng ký/kích hoạt quyền QTV trên web.
3. Tạo và deploy 2 Edge Function:
   - `generate-questions` ← dán nội dung file `generate-questions.ts`.
   - `generate-video-studio` ← dán nội dung file `generate-video-studio.ts`.

## 4. Xuất bản lên Internet bằng Vercel
1. Đưa các file (`index.html`, `schema.sql`, `README.md`) lên GitHub.
2. Vào [Vercel](https://vercel.com/) → **Add New → Project** → chọn repository GitHub đó → **Deploy**.
3. Sau khi deploy xong, mỗi lần cập nhật `index.html` trên GitHub, Vercel sẽ tự động cập nhật trang web.

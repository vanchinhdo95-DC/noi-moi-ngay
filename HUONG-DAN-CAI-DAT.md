# Nói Mỗi Ngày: hướng dẫn cài đặt

App luyện nói tiếng Anh chạy độc lập trên iPhone. Người dùng app không cần đăng nhập tài khoản nào.

## Thư mục gồm

| File | Tác dụng |
|---|---|
| `index.html` | Toàn bộ app: 63 chủ đề, 756 từ vựng, trò chuyện, phát âm, thẻ ghi nhớ |
| `manifest.webmanifest` | Cho iPhone biết tên và biểu tượng khi thêm ra màn hình chính |
| `sw.js` | Giúp app mở được khi không có mạng |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Biểu tượng app |

## Bước 1: Đưa app lên mạng (làm một lần trên máy tính, miễn phí)

iPhone chỉ cài được app web từ một địa chỉ `https://`. Cách đơn giản nhất là GitHub Pages:

1. Vào **github.com**, bấm **Sign up** và tạo tài khoản miễn phí. Tài khoản này chỉ dùng để đăng app, sau đó không cần đăng nhập để dùng app.
2. Bấm dấu **+** ở góc trên bên phải, chọn **New repository**.
   - Repository name: `noi-moi-ngay`
   - Chọn **Public**
   - Bấm **Create repository**
3. Trong trang vừa tạo, bấm **uploading an existing file**.
4. Kéo cả 6 file (`index.html`, `manifest.webmanifest`, `sw.js` và 3 file `.png`) vào trang, rồi bấm **Commit changes**.
5. Vào **Settings** → **Pages**. Ở mục **Branch**, chọn `main`, thư mục `/ (root)`, rồi bấm **Save**.
6. Đợi 1–2 phút rồi tải lại trang. GitHub sẽ hiện địa chỉ app dạng:
   `https://TEN-TAI-KHOAN.github.io/noi-moi-ngay/`

Muốn cập nhật app sau này, bạn chỉ cần tải file mới lên đè vào repository đó.

## Bước 2: Cài lên iPhone

1. Mở địa chỉ ở trên bằng **Safari**.
2. Bấm nút **Chia sẻ** (hình vuông có mũi tên lên).
3. Chọn **Thêm vào MH chính**, rồi bấm **Thêm**.
4. Từ giờ mở app bằng biểu tượng **Nói Mỗi Ngày**. App chạy toàn màn hình như app thường.

## Bước 3: Bật trợ lý AI để trò chuyện (tuỳ chọn)

Từ vựng, thẻ ghi nhớ, trắc nghiệm và luyện phát âm **dùng được ngay, không cần gì thêm**.
Phần trò chuyện với bạn AI, gợi ý câu, tổng kết và tạo từ mới cần một API key của Anthropic:

1. Vào **console.anthropic.com**, tạo tài khoản và đăng nhập. Việc này chỉ làm một lần để lấy key.
2. Vào **Billing** và nạp tiền, ví dụ 5 USD.
3. Vào **API Keys**, bấm **Create Key** và sao chép key (bắt đầu bằng `sk-ant-`).
4. Trong app, mở tab **Cài đặt**, dán key, chọn mô hình rồi bấm **Lưu và kiểm tra**.

Chi phí ước tính cho mỗi lượt trò chuyện:

| Mô hình | Ước tính |
|---|---|
| Claude Opus 5.5 (mặc định, thông minh nhất) | khoảng 300–500 đồng |
| Claude Sonnet 5.5 | khoảng 150–250 đồng |
| Claude Haiku 5.5 (nhanh nhất) | dưới 20 đồng |

Key chỉ lưu trên điện thoại của bạn và chỉ được gửi tới Anthropic. **Đừng đưa key cho người khác.** Ai có key đều tiêu được tiền trong tài khoản của bạn. Nếu lỡ lộ key, vào console.anthropic.com để xoá key đó và tạo key mới.

## Micro trên iPhone

- Bấm nút micro tròn. Nếu iPhone hỏi quyền dùng micro hoặc nhận dạng giọng nói, chọn **Cho phép**.
- Nếu micro trong app không chạy, app sẽ đưa con trỏ vào ô nhập. Bạn bấm micro trên bàn phím iPhone để nói.
- Nên thêm bàn phím **English (US)**: Cài đặt → Cài đặt chung → Bàn phím → Bàn phím → Thêm bàn phím mới.

## Sao lưu

Tiến độ học lưu trên điện thoại. Trước khi xoá app hoặc đổi máy, vào **Cài đặt → Tải file sao lưu**. Trên máy mới, chọn **Khôi phục từ file**.

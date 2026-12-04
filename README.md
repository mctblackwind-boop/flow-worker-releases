# flow-worker (bản phát hành)

Công cụ của **Lối Nhỏ Studio** để tạo ảnh và video hàng loạt trên **Google Flow** bằng chính cửa sổ Chrome bạn đã
đăng nhập. Repo này chỉ chứa các bản phát hành.

## Cài đặt
- **Từ Lối Nhỏ Studio:** khi bạn nhờ trợ lý tạo ảnh hay video mà máy chưa có công cụ, trợ lý sẽ hỏi bạn có muốn cài
  không. Bạn trả lời "có" là xong; không cần tài khoản GitHub.
- **Tự cài:** tải [`flow-worker.zip`](https://github.com/mctblackwind-boop/flow-worker-releases/releases/latest/download/flow-worker.zip)
  (kiểm bằng [`flow-worker.zip.sha256`](https://github.com/mctblackwind-boop/flow-worker-releases/releases/latest/download/flow-worker.zip.sha256)),
  giải nén, bấm đúp `Cai-dat.bat`.

Công cụ được cài vào `C:\Tools\flow-worker`. Thiếu Node.js, Google Chrome hay Python thì `winget` cài (Windows hỏi
đồng ý). Sau đó mở **Quản lý Flow**, bấm **Thêm tài khoản** và **tự đăng nhập** tài khoản Google của bạn trong cửa sổ
Chrome. Cập nhật: làm lại y như trên; tài khoản và các profile Chrome đã đăng nhập được giữ nguyên.

## Cần biết
- Mỗi ảnh hay video tạo ra **tiêu credit Google Flow của bạn**.
- Công cụ **không bao giờ** gõ email, mật khẩu hay giải CAPTCHA. Khi Flow cần đăng nhập hay xác minh, nó dừng và chờ bạn.
- Thêm được nhiều tài khoản của bạn; các tài khoản chia nhau job trong một lượt. **Tự chuyển nick khi hết credit**
  mặc định **tắt**: một tài khoản hết credit thì lượt chạy dừng lại. Bạn có thể bật trong Cài đặt của Quản lý Flow.
- Google có thể coi việc tạo tự động, nhất là nhiều tài khoản trên cùng một máy thay nhau tạo, là **hoạt động bất
  thường** và hạn chế tài khoản. Hãy dùng phù hợp với điều khoản sử dụng của Google Flow; bạn tự chịu trách nhiệm với
  tài khoản của mình.

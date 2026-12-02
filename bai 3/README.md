# Bài tập 3 — Tăng cường bảo mật SSH

Cấu hình SSH đã được kiểm tra trên Ubuntu 22.04.5 LTS tại WSL2. Xác thực bằng public key được bật, đăng nhập mật khẩu và đăng nhập trực tiếp bằng root bị tắt. `deploy` tiếp tục đăng nhập được bằng private key.

Các lệnh và đầu ra kiểm tra nằm trong [commands.txt](commands.txt). Public key đã cài tại `/home/deploy/.ssh/authorized_keys`; quyền thư mục là `700`, quyền file là `600`.

Kết quả thử đăng nhập root: `Permission denied (publickey).` Địa chỉ `172.28.178.205` là IP nội bộ WSL, không phải IP public của VPS cloud.

Portal yêu cầu ảnh chụp Terminal. Tôi chưa tạo ảnh chụp; hãy chạy lệnh thử root trong commands.txt trên PowerShell để chụp màn hình kết quả từ phiên terminal.

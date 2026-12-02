# Bài tập 2 — Tạo user deploy và cài Docker

Đã thực hiện trên Ubuntu 22.04.5 LTS cục bộ bằng WSL2 (phương án máy ảo local theo đề). Docker Engine và Docker Compose plugin được cài từ apt repository chính thức của Docker. Các lệnh đã thực thi có trong [commands.txt](commands.txt).

Đã tạo `deploy` với các group `sudo` và `docker`. SSH vào máy bằng public key đã dùng ở Bài 1; tài khoản được thêm vào allowlist sshd. Docker daemon đang hoạt động.

Đã xác nhận qua SSH chạy dưới user `deploy`:

```text
Docker version 29.10.1, build c48360f
Docker Compose version v5.8.1
Docker server version: 29.10.1
```

Kết nối từ PowerShell:

```powershell
ssh -i "D:\School\Extra\DevOp\homework\session_10\bai 1\id_ed25519" -p 2222 -o IdentitiesOnly=yes deploy@172.28.178.205
```

WSL IP là địa chỉ nội bộ và có thể thay đổi sau khi WSL khởi động lại. Đây không phải VPS cloud/public IP. README và danh sách lệnh không chứa khóa riêng. Đề yêu cầu ảnh chụp Terminal; hãy chụp phiên SSH sau khi đăng nhập và chạy `docker --version` nếu Portal bắt buộc ảnh minh chứng.

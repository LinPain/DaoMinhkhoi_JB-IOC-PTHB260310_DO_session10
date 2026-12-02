# Bài tập 4 — Cấu hình Firewall UFW

UFW đã được bật trên Ubuntu 22.04.5 LTS WSL2. Incoming mặc định deny; cổng 22, 2222 (SSH đang chạy), 8080 được cho phép. Docker Nginx trên 8080 trả HTTP 200 từ Windows host, còn 8081 bị chặn.

Do Docker published ports có thể bỏ qua UFW, đã thêm rule `DOCKER-USER` (IPv4/IPv6) cho 8081 và systemd unit để khôi phục rule sau khi Docker khởi động. Giải thích và lệnh đầy đủ ở [commands.txt](commands.txt).

Hai container đang chạy để có thể chụp ảnh kiểm chứng:
- `http://172.28.178.205:8080` — truy cập thành công
- `http://172.28.178.205:8081` — bị chặn/timeout

`172.28.178.205` là IP nội bộ WSL, không phải IP public. Vì đây không phải VPS cloud, kết quả chỉ chứng minh truy cập từ Windows host vào WSL. Ảnh chụp Terminal/Browser chưa được lưu; nếu Portal bắt buộc ảnh, hãy chụp `sudo ufw status verbose` và hai URL trên.

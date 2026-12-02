# Bài tập 1 — Khởi tạo và kết nối VPS

## Môi trường
- Ubuntu 22.04.5 LTS chạy cục bộ bằng WSL2 trên Windows (phương án local VM được đề bài cho phép).
- User SSH: `devops`
- SSH port: `2222`
- Địa chỉ hiện tại trong mạng WSL: `172.28.178.205` (địa chỉ nội bộ, không phải public IP; có thể đổi sau khi WSL khởi động lại).
- Xác thực bằng SSH key; máy chủ tắt đăng nhập bằng mật khẩu và root.

## Kết quả kiểm tra
Kết nối SSH thành công. Máy chủ trả về:

```text
devops
DESKTOP-0CI03I5
PRETTY_NAME="Ubuntu 22.04.5 LTS"
```

## Lệnh kết nối từ PowerShell
Thay đường dẫn key và IP nếu chúng thay đổi:

```powershell
ssh -i ".\id_ed25519" -p 2222 -o IdentitiesOnly=yes devops@172.28.178.205
```

Sau khi đăng nhập, có thể xác nhận hệ điều hành bằng:

```bash
whoami
hostname
grep PRETTY_NAME /etc/os-release
```

## Giới hạn minh chứng
Đây là máy Linux cục bộ qua WSL2, không phải VPS trên nhà cung cấp cloud và không có public IP. Vì vậy, minh chứng cấu hình cloud/public IP không áp dụng cho phương án này. Cần chụp màn hình PowerShell sau khi tự mở phiên SSH tương tác và nộp kèm README nếu Portal yêu cầu ảnh chụp.

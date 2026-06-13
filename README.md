# Tailscale + VNC

Cách cấu hình **Tailscale + VNC** để remote Raspberry Pi qua Internet.

## Trên Raspberry Pi

### Cài Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
-> Sẽ xuất hiện ra 1 đường link, hãy đăng nhập cùng tài khoản Tailscale với window
### Lấy địa chỉ IP Tailscale

```bash
tailscale ip -4
```

Ví dụ:

```text
100.101.102.103
```

## Trên Windows

### 1. Cài Tailscale

Cài Tailscale và đăng nhập bằng cùng tài khoản với Raspberry Pi.

### 2. Mở VNC Viewer

Kết nối tới:
Ví dụ:
```text
100.101.102.103:5900
```

### 3. Đăng nhập

Nhập:

- Username của Raspberry Pi
- Password của Raspberry Pi
### 3. Kiểm tra Tailscale

Mở Command Prompt với quyền Administrator và chạy:
```text
tailscale up
```
Nếu báo lỗi, thử:
```text
tailscale login
```
hoặc mở ứng dụng Tailscale từ Start Menu và đăng nhập lại bằng cùng tài khoản với Raspberry Pi.\

Kiem tra enable tailscale
```text
sudo systemctl status tailscaled
```
## Kết quả

Hai máy có thể ở bất kỳ đâu, miễn là đều có kết nối Internet.

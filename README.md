# Tailscale-VNC
Cách cấu hình Tailscale + VNC cho raspi
Trên Raspberry Pi

Cài Tailscale:
##Trên Raspberry Pi
Cài Tailscale:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
##Trên Windows
Cài Tailscale và đăng nhập cùng tài khoản.
1.Sau đó:
Xem IP Tailscale của Pi:
```bash
tailscale ip -4
```
Ví dụ:
```bash
100.101.102.103
```
2.Mở VNC Viewer trên Windows.
3.Kết nối:
```bash
100.101.102.103:5900
```
Hai máy có thể ở bất kỳ đâu miễn đều có Internet.

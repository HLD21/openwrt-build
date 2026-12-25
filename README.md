# openwrt-build
OpenWrt 25.12.7 x86/64 精简版云编译（GitHub Actions）。
无 Docker；带 PassWall（默认禁用）、rtp2httpd 5188、Argon、vlmcsd、Open-Box 依赖（kmod-tun/kmod-veth 等，Open-Box 本体刷后安装）。
旁路由预置：10.10.10.2 / 网关 10.10.10.1 / DHCP 关（files/etc/uci-defaults/99-seeker-bypass），不含订阅与密码。
触发：Actions → Build OpenWrt → Run workflow，固件在 artifact 下载。

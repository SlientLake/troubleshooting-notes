# 排障笔记

记录真实故障、当时看到的证据，以及下次可以复用的排查方法。每篇都标明实际验证到了哪一步，方便读者判断方案是否适合自己的环境。

## macOS 与网络

### [Mac 上 Codex 能聊天，为什么云端分支和 Windows 都连不上？](articles/macos-tailscale-clash-verge-codex.md)

Codex / Tailscale / Clash Verge Rev / RustDesk / DNS / TLS

用私网 IP 连远程桌面时，先看目标路由。复测中，Clash 保持全局代理和 TUN，恢复 Tailscale 组网后 RustDesk 收到了画面。文章记录了双开期间的公网超时、两种共存方案和回退方法。

[双开实测](articles/macos-tailscale-clash-verge-codex.md#retest) · [共存配置](articles/macos-tailscale-clash-verge-codex.md#coexist) · [验证清单](articles/macos-tailscale-clash-verge-codex.md#verify)

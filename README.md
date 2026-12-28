# 排障笔记

记录真实故障、当时看到的证据，以及下次可以复用的排查方法。每篇都标明实际验证到了哪一步，方便读者判断方案是否适合自己的环境。

## macOS 与网络

### [Mac 上 Codex 能聊天，为什么云端分支和 Windows 都连不上？](articles/macos-tailscale-clash-verge-codex.md)

2026-12-29 · Codex / Tailscale / Clash Verge Rev / DNS / TLS

从一张域名不匹配的证书开始，分清菜单栏退出、VPN 状态和 DNS 解析的区别。附两种私网与公网共存方案、回退命令和验证清单。

[直接看共存配置](articles/macos-tailscale-clash-verge-codex.md#coexist) · [检查两边是否都能用](articles/macos-tailscale-clash-verge-codex.md#verify)

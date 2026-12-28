# Mac 上 Codex 能聊天，为什么云端分支和 Windows 都连不上？

> 一次 Tailscale 与 Clash Verge Rev 共用时的排障记录 · macOS · 2026-12-29

手机能打开最新的云端分支，也能连到 Windows。Windows 上的 Codex 正常。只有 Mac 像是停在了过去。更奇怪的是，我还能在这台 Mac 上新开一个本地对话，问 Codex 自己出了什么问题。

最有用的线索来自一条证书错误。Mac 请求的是 `codex-cloud-backend.chatgpt.com`，对端拿出的证书却写着 `*.facebook.com`。

**如果你也遇到这个症状，先保留配对和登录状态，检查两个域名实际连到了哪里。** 如果你只想让私网和公网同时工作，可以直接看 [共存配置](#coexist) 和 [验证清单](#verify)。

## 一条证书错误，两个失效的入口

这台 Mac 使用 Clash Verge Rev，开启了系统代理、全局模式、TUN 和 Fake-IP。Tailscale 也启用了客户端 DNS 设置。故障时，不同功能的表现差别很大。

| 入口 | 当时观察到的结果 |
| --- | --- |
| Mac 本地对话 | 仍然可以发送消息并收到回复 |
| 云端分支 | 云端后端反复重连，出现 DNS 解析失败、TLS 握手中断和证书域名不匹配 |
| Mac 连接 Windows | 已存在配对，凭证刷新成功，后续连接仍在 TLS 握手时断开 |
| 手机连接 Windows | 可以查看新对话，说明当时 Windows 至少能被手机访问 |

本地能聊天只能证明这条请求成功了。OpenAI 的[网络说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)还提到，部分 Codex 功能需要安全 WebSocket 长连接。首页能打开、认证能刷新、长连接能持续工作，要分开检查。

下面是删去了标识符的错误摘录。第一种错误只告诉我连接断了，第二种才把排查方向指向了解析和转发。

```text
Client network socket disconnected before secure TLS connection was established

Hostname/IP does not match certificate's altnames
Host: codex-cloud-backend.chatgpt.com
DNS:*.facebook.com, DNS:*.facebook.net, ...
```

远程连接访问 `chatgpt.com` 时也出现过同类证书错误。证书校验在这里保护了连接。不要用 `curl -k` 跳过校验，不要安装不明证书，也不要把某个临时查到的公网 IP 写进 hosts。

## 我差点误判了“退出后还在劫持 DNS”

菜单栏里已经找不到 Tailscale。此时，macOS 的 VPN 列表还显示 Connected。如果只看这个状态，很容易得出“它还在接管 DNS”的结论。

恢复前后，我按本机时间重新排列了记录。日志里的 `Z` 表示 UTC，下表统一换算为 UTC+8。

| 时间 | 实际观察 |
| --- | --- |
| 12 月 28 日 08:08 | 云端连接成功 |
| 08:23 | WebSocket 以 1006 断开，随后出现证书域名不匹配 |
| 12 月 29 日 00:19:54 | Tailscale 后端已是 Stopped，在线状态为 false。macOS 的 VPN 项仍显示 Connected |
| 00:20:05 | 再次执行 `tailscale down` 返回 already stopped。系统 DNS 列表已看不到 Tailscale 解析器，两个域名都返回 Clash 的 Fake-IP |
| 00:20:09 | Codex 云端连接恢复。此时还没有执行系统层的 VPN 停止操作 |
| 00:20:27 | 远程电脑连接恢复。此后系统 VPN 项仍能显示 Connected |
| 00:25:33 至 00:25:37 | 云端长连接再次断开，约 4 秒后自行恢复 |

所以，**这次没有证据证明退出后的 Tailscale 仍在接管 DNS，也不能把恢复归功于第二次停止 VPN**。我们确认了错误证书和解析路径差异，观察到解析变化后两个连接都恢复过。还没有在相同节点、相同网络下反复切换单一变量来确定最初的错误应答来自哪里。

故障期间，我还做过三轮不带登录凭证的 HTTPS 探测。每个数字表示通过证书校验并收到 HTTP 响应的次数。

| 路径 | chatgpt.com | codex-cloud-backend.chatgpt.com |
| --- | ---: | ---: |
| 使用系统解析，不显式指定代理，TUN 仍开着 | 0/3 | 0/3 |
| 指定 Clash 本地 HTTP 代理，由代理处理域名 | 1/3 | 3/3 |
| 保留域名和证书校验，临时指定 Clash 返回的 Fake-IP | 1/3 | 1/3 |

显式代理也有失败，说明还要检查代理节点和上游网络。这三轮只能帮助选排查方向。云端根路径返回过 HTTP 401，这能证明 TLS 握手成功，不能证明登录成功，更不能证明对话已同步。

## Mac 上怎么查，退出后到底还剩什么？

[Tailscale 的 macOS 调试菜单](https://tailscale.com/docs/reference/debug-menu?tab=macos)有一个明确保留 VPN 的退出选项 `Quit (Leave VPN Active)`。另一方面，系统 VPN 项显示连接时，Tailscale 后端也可能已经停止。我现在会分四层看。

```bash
# 1. 组网状态。没有安装 CLI 时，先在 Tailscale 客户端查看状态
tailscale status
tailscale dns status

# 2. macOS 的 VPN 项和解析器，包括只负责特定域名的解析器
scutil --nc list
scutil --dns

# 3. 两个故障域名经过系统解析后得到什么
dscacheutil -q host -a name chatgpt.com
dscacheutil -q host -a name codex-cloud-backend.chatgpt.com

# 4. 哪些请求会先被交给系统代理
scutil --proxy
```

- **GUI 退出，后端仍在运行。** 如果确实要断开私网，可在本机执行 `tailscale down`。依赖这条私网远程操作时，先保留另一条管理通道。
- **后端 Stopped，系统里还有 VPN 项。** 继续看 `scutil --dns` 中每个 resolver 的 `domain`、`nameserver`、`if_index` 和作用范围。某个私有域后缀使用 `100.100.100.100`，不足以证明公网查询也经过它。
- **已停用客户端 DNS，公网结果仍异常。** 先保存结果，检查其他 VPN、配置描述文件、本地解析器和代理设置。等缓存过期或使用 Tailscale 调试菜单的 Flush DNS Cache 后再测。不要直接编辑系统自动生成的 `/etc/resolv.conf`。
- **系统解析已经变化，客户端仍旧报错。** 先等一次自动重连，再重开受影响的应用。检查同一时间的新日志，避免把先前的失败记录当作当前状态。

`dig @100.100.100.100 chatgpt.com` 可以在 Tailscale 运行时作为指定解析器的对照。macOS 有按域名和接口选择的解析器，`dig` 的路径未必等于实际应用的路径。TUN 也可能拦截 53 端口，向几个不同地址发送 DNS 查询得到相同结果，不能算多个独立上游给出了相同答案。

<a id="coexist"></a>

## 让 Tailscale 管私网，Clash Verge 管公网

先确定私网是否必须使用机器名。这决定了能不能关闭 Tailscale 的客户端 DNS。以下是依据官方配置整理的两种方案，尚未在这台 Mac 上完成双开长时间验证。操作前保存当前设置和排除列表，保留原有条目，每轮只改一项。

| 私网使用方式 | 建议先试 | 代价或前提 |
| --- | --- | --- |
| 通过 Tailscale IP 访问 Windows、NAS 或 SSH | 方案 A，关闭本机接受的 Tailscale DNS | 短主机名、MagicDNS 和公司内网域名可能失效 |
| 依赖主机名、证书域名或公司私有域 | 方案 B，保留 MagicDNS，按域名分配解析器 | 可能需要 tailnet 管理员配合 |

### 先处理两条路径都会经过的代理设置

1. **Tailscale 保持连接。** 如果公网出口交给 Clash，先确认没有同时选择 Tailscale 出口节点。需要出口节点的网络应单独设计和验证 DNS 策略。
2. **检查 Clash Verge 的系统代理绕过。** 把实际使用的私网目标 IP、完整主机名和所需的私有域后缀加入绕过列表。优先从一台机器开始，例如只添加该机器的具体 IP 和完整域名。应用若配置了自己的 HTTP 代理，也要检查它的排除列表。
3. **检查 Clash Verge 的 TUN 流量排除。** 使用 TUN 自动路由时，确认到私网目标的路由交给 Tailscale。有冲突再在 TUN 设置的流量排除中追加目标地址。系统代理绕过解决应用将请求交给谁，TUN 排除解决 IP 包被哪张虚拟网卡接走。两处都要验证。

只连一台机器时，IPv4 可从该地址的 `/32` 开始，IPv6 用 `/128`。若确实需要覆盖整个 Tailscale 地址范围，且确认与运营商、其他 VPN 或企业网不冲突，可参考下面的 mihomo 配置含义。

```yaml
tun:
  route-exclude-address:
    - 100.64.0.0/10
    - fd7a:115c:a1e0::/48
```

`100.64.0.0/10` 是共享地址空间。排除整段会影响其他使用这一范围的网络。通过 Tailscale 子网路由器访问的 LAN 还要单独核对实际目标网段，避免把所有私有地址一概排除。

优先在 Clash Verge 的 TUN 设置中保存并核对运行时配置。[扩展配置文档](https://www.clashverge.dev/guide/extend.html)说明，界面接管的部分 TUN 字段可能覆盖扩展里的值。使用 Global 模式时，也不要仅靠添加一条 Rule 模式的 DIRECT 规则解决问题。

### 方案 A · 保留组网，只关闭这台 Mac 接受的 Tailscale DNS

先确认用目标机器的 Tailscale IP 可以访问所需服务，再在菜单里取消勾选 **Use Tailscale DNS settings**，或运行下面的命令。

```bash
tailscale set --accept-dns=false
```

这会调整本机接受 DNS 配置的偏好，不会主动执行 `tailscale down`。公网 DNS 之后如何解析，仍取决于当前系统和 Clash 的设置。用下面的验证清单检查结果。如果需要恢复原来开启的设置，运行：

```bash
tailscale set --accept-dns=true
```

需要使用 HTTPS 私有证书时，请保持证书对应的主机名。服务依赖域名就选方案 B。

### 方案 B · 保留 MagicDNS，让私有域只走自己的解析器

1. 保持客户端 `--accept-dns=true`。检查 `tailscale dns status` 和 `scutil --dns`，确认自己的 tailnet 后缀和额外的私有域分别由谁解析。
2. 如有额外的内网域，例如 `corp.example`，由管理员在 Tailscale DNS 中为这个后缀指定受限域名服务器（Split DNS）。MagicDNS 负责 tailnet 设备名称。检查是否还配置了全局 DNS、Override DNS servers 或出口节点，避免公网请求走到不预期的上游。
3. 在 Clash 中绕过实际使用的私有主机名，并检查 TUN 是否截走发往 Tailscale DNS 和内网 DNS 的请求。若私有名称仍拿到 Clash Fake-IP，可检查 `fake-ip-filter` 和 `nameserver-policy`。前者控制是否返回虚拟地址，后者决定上游。仅过滤 Fake-IP 无法保证查询送到正确的内网 DNS。
4. 用完整私网域名和真实服务验证。私有名称无法解析时，不要把它交给公共 DNS 试错。没有管理权限时，保留组织策略，向管理员提供脱敏后的对照结果。

<a id="verify"></a>

## 怎样确认两边真的能同时用？

在 Tailscale 和 Clash 都开着时执行。把私网目标换成已有的、获准访问的设备。

```bash
# 私网：先看组网与路由，再使用平时的远程桌面、SSH 或文件共享
printf '目标机器的 Tailscale IPv4 地址：'
read -r peer
tailscale ping --c=3 "$peer"
route -n get "$peer" | grep interface

# 公网：对照系统路径与显式代理路径。将端口改成本机实际值
proxy=http://127.0.0.1:7897
for host in chatgpt.com codex-cloud-backend.chatgpt.com; do
  echo "$host"
  curl --noproxy '*' -sS -I --max-time 10 -o /dev/null \
    -w '系统路径 HTTP=%{http_code} TLS=%{time_appconnect}\n' "https://$host/"
  curl --noproxy '' -x "$proxy" -sS -I --max-time 10 -o /dev/null \
    -w '显式代理 HTTP=%{http_code} TLS=%{time_appconnect}\n' "https://$host/"
done
```

第一条 curl 仅绕过显式代理，TUN 仍可能接管它。接口名 `utunN` 会变化，两款应用也都可能使用 utun。不要凭一个接口编号就判定归属。

| 要验证什么 | 通过标准 |
| --- | --- |
| 私网 | 真实服务能打开。使用方案 B 时，原来的私有域名也能用 |
| 公网 | 多轮 TLS 校验通过，不再出现无关域名证书。若显式代理也时好时坏，单独检查代理节点 |
| Codex 云端 | 在 Mac 打开另一台设备刚刚能看到的云端分支，核对最新一条消息 |
| Codex 远程 | 从 Mac 打开 Windows 上已有的对话并读取最新内容 |
| 稳定性 | 保持连接一段时间，再经过睡眠唤醒或网络切换复测 |

本次实测到两个连接都重新进入了 `connected`，后续也观察到短时掉线重连。没有核对全部对话内容，也没有完成上述两套共存配置的长期测试。

如果还要继续定位，可以固定同一个 Wi-Fi、同一 Clash 节点和相同的 TUN 设置，按“接受 DNS 开 → 关 → 开”的顺序各测数轮。若每次只有启用后复现，再追查 Tailscale 所用的上游和域名范围。如果两边都不稳定，就保留配置，单独换节点复测。**每次只改一个变量，才知道下次故障时哪一步值得重做。**

## 参考资料

- OpenAI · [网络和 WebSocket 要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) · [远程连接与配对](https://learn.chatgpt.com/docs/remote-connections)
- Tailscale · [macOS 调试菜单](https://tailscale.com/docs/reference/debug-menu?tab=macos) · [客户端 DNS 开关](https://tailscale.com/docs/features/client/manage-preferences?tab=macos) · [DNS 与分域解析](https://tailscale.com/docs/reference/dns-in-tailscale)
- Tailscale · [与其他 VPN 共存](https://tailscale.com/docs/reference/faq/other-vpns) · [地址范围](https://tailscale.com/docs/reference/reserved-ip-addresses) · [CLI](https://tailscale.com/docs/reference/tailscale-cli)
- Clash Verge Rev · [系统代理绕过与 TUN 流量排除](https://www.clashverge.dev/guide/bypass.html) · [扩展配置的合并顺序](https://www.clashverge.dev/guide/extend.html)
- mihomo · [TUN 路由](https://wiki.metacubex.one/en/config/inbound/tun/) · [DNS 配置](https://wiki.metacubex.one/en/config/dns/)

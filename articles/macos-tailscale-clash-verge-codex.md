# Mac 上 Codex 能聊天，为什么云端分支和 Windows 都连不上？

> macOS 网络排障笔记 · Tailscale、Clash Verge Rev 与 RustDesk

Codex 能发出一条新消息，云端分支却停在旧内容，远程连接也在反复重试。更容易让人困惑的是，关掉组网工具后，公网一度恢复了，远程桌面却连不上了。

**Clash 开着全局代理和 TUN，也能用 RustDesk 通过 Tailscale 私网 IP 连接。** 复测开始时，客户端已关闭“接受 Tailscale DNS”，组网后端也处于停止状态。恢复组网后，私网流量回到 Tailscale，公网继续走 Clash，RustDesk 收到了远程画面。这次没有改 Clash 规则，也没有切换代理节点。

这解决了远程桌面的可达性问题。公网仍有间歇性超时，原先的证书异常也还没有找到唯一原因。

[看双开实测](#retest) · [选共存方案](#coexist) · [复查私网和公网](#verify)

## 一条证书错误，两个失效的入口

最有用的线索来自证书。客户端请求的是 `codex-cloud-backend.chatgpt.com`，收到的证书却只覆盖其他站点。访问 `chatgpt.com` 时也出现过类似错误。

| 入口 | 故障期间的表现 |
| --- | --- |
| 本地对话 | 能发消息并收到回复 |
| 云端分支 | 反复重连，出现 DNS 解析失败、TLS 握手中断和证书域名不匹配 |
| Codex 远程连接 | 已完成配对，凭证刷新成功，后续 TLS 握手仍会失败 |

遇到 `Hostname/IP does not match certificate's altnames`，先保留已有的登录和配对，检查解析结果、代理转发和目标证书。不要用 `curl -k` 跳过校验，也不要把临时查到的公网 IP 写进 hosts。

OpenAI 的[网络说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)提到，部分功能需要安全 WebSocket 长连接。网页能打开、凭证能刷新、长连接能持续工作，需要分别验证。

## 退出后，Tailscale 还在接管 DNS 吗？

最初排障时，Clash 的系统代理、全局模式、TUN 和 Fake-IP 同时开启，Tailscale 也接受客户端 DNS 设置。按事件发生的顺序看，恢复过程有一个容易忽略的细节。

1. 云端长连接断开，随后出现证书域名不匹配。
2. macOS 的 VPN 列表仍显示 `Connected`，但 Tailscale 后端已经是 `Stopped`。再次执行 `tailscale down` 只得到已经停止的提示。
3. 系统解析器列表里已经看不到 Tailscale，两个公网域名都返回 Clash 的 Fake-IP。
4. 在系统 VPN 项仍显示连接时，Codex 云端和远程连接先后恢复。之后云端还短暂断开过一次，随后自动重连。

只看 VPN 图标，很容易把故障归因于 DNS。上面的顺序只能说明解析路径发生过变化，**无法证明退出后的 Tailscale 还在接管公网 DNS，也无法确定最初是哪一环返回了错误证书。**

最初故障期间做过三轮不带登录凭证的 HTTPS 探测。下表统计通过证书校验并收到 HTTP 响应的次数。

| 路径 | chatgpt.com | codex-cloud-backend.chatgpt.com |
| --- | ---: | ---: |
| 使用系统解析，未显式指定代理，TUN 仍开着 | 0/3 | 0/3 |
| 指定 Clash 本地 HTTP 代理，由代理处理域名 | 1/3 | 3/3 |
| 保留域名和证书校验，临时指定 Clash 返回的 Fake-IP | 1/3 | 1/3 |

显式代理也有失败，说明还要检查代理节点和上游网络。这三轮只能帮助选排查方向。云端根路径返回过 HTTP 401，这能证明 TLS 握手成功，不能证明登录成功，更不能证明对话已同步。

<a id="retest"></a>

## 双开复测中，直接填 IP 为什么还是连不上？

RustDesk 连接的是对端的 Tailscale IP，无需先把机器名解析成 IP。此时最值得查的是操作系统会把发往这个地址的包交给谁。

| 检查项 | 恢复组网前 | 恢复组网后 |
| --- | --- | --- |
| Tailscale 后端 | 已停止 | 运行中，对端可达 |
| 接受 Tailscale DNS | 关闭 | 仍然关闭 |
| Tailscale 出口节点 | 未选择 | 未选择 |
| 私网目标的路由 | 进入 Clash TUN | 进入 Tailscale 接口 |
| 公网目标的路由 | 进入 Clash TUN | 仍然进入 Clash TUN |
| RustDesk | 多次连接被重置 | 收到首帧，数分钟后连接仍保持 |

**这次实际改变的是组网运行状态。** 恢复前后都没有接受 Tailscale DNS，因此这次对照不能单独验证关闭 DNS 的效果。复测也没有额外添加系统代理绕过或整段 TUN 排除规则。

远程桌面验证分了三步。先确认 Tailscale 能收到对端响应，再确认 RustDesk 直连端口可以建立 TCP 连接，最后检查客户端是否记录了 `Received first video frame`。只测到端口开放，还不能说明桌面已经有画面。这里验证到了画面和连接保持，未测试远程键鼠输入。

### 画面已经出来，公网为什么还会断？

组网后端停止时，显式走 Clash 的请求就出现过 TLS 握手失败。恢复组网、保持远程桌面连接时，部分失败请求又与 Clash 日志里的上游连接超时对应。这解释了为什么远程桌面有画面时，公网请求仍可能失败。

| 远程桌面连接期间的检查 | 通过证书校验并收到 HTTP 响应 |
| --- | ---: |
| 首次检查 | 2/4 |
| 随后三轮 | 6/12 |
| 对照 Clash 日志的两轮 | 6/8 |
| 最后三轮 | 11/12 |
| 合计 | **25/36** |

每轮检查上文的两个公网域名，每个域名各走一次 TUN 和一次显式 HTTP 代理。最后三轮中，TUN 通过 6/6，显式代理通过 5/6。只看最后一组会高估这段时间内的稳定性。表中没有计入连接远程桌面之前的探测，也没有混入 Clash 自带的延迟测试。

同一轮排查里，当前节点和一个备选节点的内置测试都曾通过 6/6。短时测速成功，仍可能遇到应用请求超时。抓到的上游超时可以解释部分失败，无法据此断定代理节点本身有故障，更不能倒推出早先证书异常的根因。

## Mac 上怎么查，退出后到底还剩什么？

[Tailscale 的 macOS 调试菜单](https://tailscale.com/docs/reference/debug-menu?tab=macos)有一个明确保留 VPN 的退出选项 `Quit (Leave VPN Active)`。另一方面，系统 VPN 项显示连接时，Tailscale 后端也可能已经停止。可以分四层检查。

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

先确定私网服务是否依赖机器名。方案 A 已完成上述短时双开复测，方案 B 保留为需要私有域名时的备选，尚未在这次复测中验证。操作前记下原设置，保留已有排除条目。

| 私网使用方式 | 建议先试 | 代价或前提 |
| --- | --- | --- |
| 通过 Tailscale IP 访问 Windows、NAS 或 SSH | 方案 A，关闭本机接受的 Tailscale DNS | 短主机名、MagicDNS 和公司内网域名可能失效 |
| 依赖主机名、证书域名或公司私有域 | 方案 B，保留 MagicDNS，按域名分配解析器 | 可能需要 tailnet 管理员配合 |

### 方案 A · 用私网 IP 直连，保留 Clash 公网代理

适用于允许直接输入私网 IP 的服务。使用 RustDesk 时，被控端需要允许 IP 直接访问，连接时仍需正常授权。若服务依赖私有证书，请使用证书对应的主机名，改看方案 B。

1. 保持 Clash 原有模式。确认 Tailscale 没有选用出口节点，检查后端是否正在运行。
2. 在客户端取消勾选 **Use Tailscale DNS settings**。如果已经关闭，保留现状即可。也可以用 [Tailscale CLI](https://tailscale.com/docs/reference/tailscale-cli) 单独修改这项偏好。
3. 后端已停止时，在客户端重新连接。确认私网 IP 的路由和对端可达性，再在 RustDesk 中输入对端的 Tailscale IP。

```bash
# 组网已运行，只需修改客户端 DNS 偏好时执行
tailscale set --accept-dns=false
```

若后端已经停止，且原配置本来就接受子网路由，可参考本次复测使用的启动参数。

```bash
tailscale up --accept-dns=false --accept-routes
```

`--accept-routes` 控制是否接受其他节点发布的子网路由。本次保留了这一已有设置，普通对等节点直连无需为此特意启用它。若 CLI 提醒还有其他非默认选项，先核对并保留原偏好，避免用 `--reset` 清掉已有配置。

**回退时按原设置恢复。** 如果原来接受 Tailscale DNS，可执行 `tailscale set --accept-dns=true`。如果原来是断开状态，结束远程会话后可执行 `tailscale down`。依赖当前连接进行远程操作时，先确保有其他管理通道。

### 方案 B · 保留 MagicDNS，让私有域只走自己的解析器

1. 保持客户端 `--accept-dns=true`。检查 `tailscale dns status` 和 `scutil --dns`，确认自己的 tailnet 后缀和额外的私有域分别由谁解析。
2. 如有额外的内网域，例如 `corp.example`，由管理员在 Tailscale DNS 中为这个后缀指定受限域名服务器（Split DNS）。MagicDNS 负责 tailnet 设备名称。检查是否还配置了全局 DNS、Override DNS servers 或出口节点，避免公网请求走到不预期的上游。
3. 在 Clash 中绕过实际使用的私有主机名，并检查 TUN 是否截走发往 Tailscale DNS 和内网 DNS 的请求。若私有名称仍拿到 Clash Fake-IP，可检查 `fake-ip-filter` 和 `nameserver-policy`。前者控制是否返回虚拟地址，后者决定上游。仅过滤 Fake-IP 无法保证查询送到正确的内网 DNS。
4. 用完整私网域名和真实服务验证。私有名称无法解析时，不要把它交给公共 DNS 试错。没有管理权限时，保留组织策略，向管理员提供脱敏后的对照结果。

### 私网仍然走错时，再调整 Clash

1. **先看应用有没有使用系统代理。** 如果应用将私网请求发给了 HTTP 代理，只把需要的目标 IP 或完整域名追加到代理绕过列表。应用有独立代理设置时，也要检查它的排除列表。
2. **再看目标 IP 的实际路由。** 如果组网已经恢复，目标仍进入 Clash TUN，再考虑在 TUN 流量排除中追加该目标。系统代理绕过决定应用把请求交给谁，TUN 路由决定 IP 包进入哪张虚拟网卡。

只连一台机器时，IPv4 可从该地址的 `/32` 开始，IPv6 用 `/128`。若确实需要覆盖整个 Tailscale 地址范围，且确认与运营商、其他 VPN 或企业网不冲突，可参考下面的 mihomo 配置含义。

```yaml
tun:
  route-exclude-address:
    - 100.64.0.0/10
    - fd7a:115c:a1e0::/48
```

`100.64.0.0/10` 是共享地址空间。排除整段会影响其他使用这一范围的网络。通过 Tailscale 子网路由器访问的 LAN 还要单独核对实际目标网段，避免把所有私有地址一概排除。

优先在 Clash Verge 的 TUN 设置中保存并核对运行时配置。[扩展配置文档](https://www.clashverge.dev/guide/extend.html)说明，界面接管的部分 TUN 字段可能覆盖扩展里的值。使用 Global 模式时，也不要仅靠添加一条 Rule 模式的 DIRECT 规则解决问题。

<a id="verify"></a>

## 怎样确认两边真的能同时用？

在 Tailscale 和 Clash 都开启时，选一个获准访问的私网目标。在本地按提示输入目标地址和代理端口。分享结果前，删去地址、主机名、网络标识和账号信息。

```bash
printf '输入对端的 Tailscale IPv4 地址 > '
read -r peer
tailscale ping --c=3 "$peer"
route -n get "$peer" | grep interface
tailscale ip -4
ifconfig | grep -E '^utun|[[:space:]]inet '
```

对照 `tailscale ip -4` 和接口地址，确认目标路由选中的接口确实属于 Tailscale。两款工具都可能使用 `utun`，接口编号会变。

在 RustDesk 中输入刚才的地址。若 macOS 上的 RustDesk 尚未启动，也可以在同一个终端中用刚才输入的地址发起连接。

```bash
open -a RustDesk --args --connect "$peer"
```

收到画面后保持会话打开，再执行下面的公网测试。

```bash
printf '输入 Clash 本地 HTTP 或 mixed 端口 > '
read -r port
proxy="http://localhost:$port"
for round in 1 2 3; do
  for host in chatgpt.com codex-cloud-backend.chatgpt.com; do
    echo "第 $round 轮 $host"
    curl -q --noproxy '*' -sS -I --max-time 10 -o /dev/null \
      -w '系统路径 HTTP=%{http_code} TLS=%{time_appconnect}\n' "https://$host/"
    curl -q --noproxy '' -x "$proxy" -sS -I --max-time 10 -o /dev/null \
      -w '显式代理 HTTP=%{http_code} TLS=%{time_appconnect}\n' "https://$host/"
  done
done
```

第一条 curl 只绕过显式代理，TUN 仍可能接管流量。第二条直接指定 Clash 本地代理。两条路径都保留证书校验。出现 `HTTP=000` 时结合 curl 错误和同期 Clash 日志判断失败阶段。

| 要验证什么 | 通过标准 |
| --- | --- |
| 私网 | 真实服务能打开。使用方案 B 时，原来的私有域名也能用 |
| 公网 | 多轮 TLS 校验通过，不再出现无关域名证书。若显式代理也时好时坏，单独检查代理节点 |
| Codex 云端 | 打开已知有更新的云端分支，核对最新一条消息 |
| Codex 远程 | 打开远程环境中已有的对话并读取最新内容 |
| 稳定性 | 保持连接一段时间，再经过睡眠唤醒或网络切换复测 |

**本次确认了私网远程画面与公网代理可以同时工作。** Codex 曾恢复连接，也曾短时重连。尚未逐条核对对话同步，未做睡眠唤醒、切网和长时间稳定性测试。

如果还要继续定位，可以固定同一个 Wi-Fi、同一 Clash 节点和相同的 TUN 设置，按“接受 DNS 开 → 关 → 开”的顺序各测数轮。若每次只有启用后复现，再追查 Tailscale 所用的上游和域名范围。如果两边都不稳定，就保留配置，单独换节点复测。**每次只改一个变量，才知道下次故障时哪一步值得重做。**

## 参考资料

- OpenAI · [网络和 WebSocket 要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) · [远程连接与配对](https://learn.chatgpt.com/docs/remote-connections)
- Tailscale · [macOS 调试菜单](https://tailscale.com/docs/reference/debug-menu?tab=macos) · [客户端 DNS 开关](https://tailscale.com/docs/features/client/manage-preferences?tab=macos) · [DNS 与分域解析](https://tailscale.com/docs/reference/dns-in-tailscale)
- Tailscale · [与其他 VPN 共存](https://tailscale.com/docs/reference/faq/other-vpns) · [地址范围](https://tailscale.com/docs/reference/reserved-ip-addresses) · [CLI](https://tailscale.com/docs/reference/tailscale-cli)
- Clash Verge Rev · [系统代理绕过与 TUN 流量排除](https://www.clashverge.dev/guide/bypass.html) · [扩展配置的合并顺序](https://www.clashverge.dev/guide/extend.html)
- mihomo · [TUN 路由](https://wiki.metacubex.one/en/config/inbound/tun/) · [DNS 配置](https://wiki.metacubex.one/en/config/dns/)

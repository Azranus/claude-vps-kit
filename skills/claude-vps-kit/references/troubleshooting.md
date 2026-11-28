# 常见问题与修复

先看脚本 `停止：` 后面的原因，再在这里找对应条目。修好后**重跑同一个阶段**。

## 登录阶段（connect.sh）

**密码登录失败**
- 密码输错：请到服务商后台核对或重置 root 密码。
- 服务商要求首次登录改密码（提示 `You are required to change your password`）：先在服务商后台 VNC 控制台改掉密码，再用新密码重试。
- 服务器禁止了 root 密码登录：改用服务商提供的普通用户（`--user 用户名`），需具备 `sudo` 权限。

**服务商给的密钥登录不上**
- 部分服务商需在后台把密钥绑定到实例；压缩包里有多把私钥、PuTTY `.ppk` 或带口令的私钥不支持，请换 OpenSSH 无口令私钥或改用密码方式。

**macOS 读不到“下载”文件夹里的密钥**：系统隐私保护拦截了终端，请把文件拖到桌面再给路径。

**ssh 名称已被占用**：`~/.ssh/config` 里同名条目指向了另一台服务器，换一个名称，不要改原条目。

**密码登录成功，但密钥登录报 `Permission denied (password)`**：云镜像默认在 `sshd_config` 写了 `PubkeyAuthentication no`。`connect.sh` 在 root 模式下会自动开启并备份原文件为 `sshd_config.bak-cvk-pubkey`。非 root 用户需在后台手动开启。

**重装系统后原来的 ssh 名称连不上**：重装会换主机密钥且可能换 SSH 端口。先运行 `ssh-keygen -R IP`（非 22 端口用 `ssh-keygen -R "[IP]:端口"`），端口变了则修改 `~/.ssh/config` 中对应段的 `Port`，再重跑 `connect.sh`。

## init

- **公网 IP 不是用户给的 IP**：连错了服务器或 IP 抄错，停下来核对。
- **检测到已有 3x-ui 数据库**：机器装过别的面板。如确认是空机器，请在后台重装 Ubuntu 24.04 LTS 后从 `connect` 重新开始。
- **系统不支持**：只支持 Ubuntu 22.04+ / Debian 12+。搬瓦工（KiwiVM）重装步骤：首页点 Stop 关机 → 左侧 Install new OS → 选 Ubuntu 24.04（x86_64）→ 勾选同意 → Reload → 抄下新 root 密码和 SSH 端口 → 确认状态回到 Running。

## cert：IP 证书申请失败

1. 服务商有安全组 / 防火墙面板时，确认已放行 **TCP 80**（以及 443、2443、2096、53998）。
2. 在本机测试：`curl -sS -m 10 -o /dev/null -w '%{http_code}\n' http://IP/.well-known/acme-challenge/test`，返回 404 说明 80 端口已通。
3. Let's Encrypt 对同一 IP 有频率限制，短时间多次失败后请等待一段时间再试。
4. 不要改用自签名证书，也不要关闭客户端证书校验。

## xui

- **3x-ui 面板没有在 HTTPS 53998 上响应**：执行 `journalctl -u x-ui -n 50` 排查，常见原因是证书未签发或端口被占用。
- **生成的 Xray 配置不符合预期**：重跑 `xui` 阶段，脚本会补齐缺失入口和客户端身份。

## sub

- **规则下载不完整**：服务器暂时连不上 GitHub，过几分钟重跑 `sub`（已成功下载的规则文件会保留）。
- **订阅里的规则与本机镜像不一致**：某个上游改了文件格式。按报错提示修改 `files/clash-template.yaml` 中对应规则集的 `behavior`（`domain` / `ipcidr` / `classical`），再重跑 `xui` 和 `sub`。
- **更新了脚本后想同步新规则到已部署服务器**：先 `upload`，再重跑 `sub`（只重载订阅服务，代理不断线）。

## 客户端与防泄露

**导入订阅后连不上**
1. Clash 类客户端用 **Clash 订阅**，Shadowrocket 用 **Shadowrocket 订阅**，不要混用。
2. 切换节点试试（Reality ↔ TLS）。
3. 确认客户端版本够新（Clash Verge Rev 请用最新版；旧版 Clash for Windows 不支持 Reality 和新版 Mihomo 字段）。
4. 在服务器跑 `claude-vps verify` 检查节点结构是否 PASS。

**检测网站提示 WebRTC 泄露（UDP 出口显示国内 IP）**
- 常见原因是 Clash Verge 只开了系统代理（系统代理只接管 TCP，WebRTC 的 UDP 会从本地直出）。
- 打开「虚拟网卡模式（TUN）」，Windows 再开「严格路由」，Clash 设置里的「IPv6」保持开启。不要用禁用 WebRTC 的浏览器插件替代。
- 详细排查步骤和命令行检测见 `docs/clash-verge-webrtc-fix.md`。

**检测网站提示 DNS 泄露（显示国内运营商 DNS）**
- 先更新一次订阅，确认已开启虚拟网卡模式（TUN），并关闭 Clash Verge 里的「DNS 覆写」。
- 确认电脑上没有同时运行其他 VPN、游戏加速器或代理插件。

**国内连不上（超时），国外网络正常**
- 本机测试：`curl -sS -o /dev/null -w '%{http_code}\n' --max-time 10 https://IP:2096/`。超时说明当前宽带到该 IP 路由不通，分别用手机流量和其他运营商测试；若 IP 本身被阻断，联系服务商按政策更换或退款重买。

**OpenClash 里 AI 网站很慢或解析超时**
- OpenClash 可能强制关闭 `respect-rules`，导致 AI 域名的 DoH 查询变成直连海外 DNS。可在 OpenClash 配置覆写里删掉 AI 域名的 `nameserver-policy`，只保留 `rule-set:cn-domain`。

## 反馈问题

修不好时请如实记录卡在哪一步及完整报错，到 <https://github.com/Azranus/claude-vps-kit/issues> 提 Issue（提交前务必给 IP、订阅地址、密码打码）。更多网络环境与线路选型说明见 <https://justmysockss3.net/claude-code-proxy-guide>。

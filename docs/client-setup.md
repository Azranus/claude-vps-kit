# 客户端配置与使用建议

无论你是用本仓库自建的搬瓦工独享 VPS，还是用 [Just My Socks](https://justmysockss3.net/) 托管节点，客户端这一侧的防泄露设置原则都一样：**用支持 VLESS Reality 的新版客户端 + 开启 TUN（虚拟网卡模式）+ 避免 DNS 和 WebRTC 泄露。**

各平台客户端下载地址与基础导入步骤也可参考 [Just My Socks 客户端下载与配置](https://justmysockss3.net/justmysocks-client)。

---

## 电脑端（Windows / macOS / Linux）：Clash Verge Rev（首推）

从官方发布页下载新版 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev/releases)：

1. 打开左侧 **订阅**，粘贴本机登录信息文件里的 **Clash 订阅地址**（或 Just My Socks 后台的 Mihomo / Clash.Meta YAML 订阅），点击导入并选中；
2. 代理模式选择 **规则**；
3. 打开 **虚拟网卡模式（TUN）**：
   - 首次开启会提示「TUN 模式需要服务模式，请先安装服务」，点击安装并授权（Windows 点「是」，macOS 输入开机密码）；
   - Windows 用户再点虚拟网卡模式旁边的设置，开启 **严格路由**；
4. 保持以下两项默认：**不要开启「DNS 覆写」**（订阅里已带防泄露 DNS 配置）；Clash 设置里的 **「IPv6」开关保持开启**（关掉反而可能让 IPv6 绕过虚拟网卡）。

> 为什么不能只开系统代理？系统代理只接管浏览器 TCP 流量：一来终端里的 `claude`（Claude Code）不会走代理；二来浏览器 WebRTC 的 UDP 会直接从本地网络出去，暴露真实国内 IP。

订阅节点说明（自建方案）：
- `名称-Reality`：主力节点（TCP 443）；
- `名称-TLS`：备用节点（TCP 2443）；
- `AI-人工智能`：Claude、ChatGPT、Gemini 等 AI 域名默认统一走此分组，确保登录和接口同一出口。

详细 WebRTC 排查见 [Clash Verge WebRTC 泄露修复手册](./clash-verge-webrtc-fix.md)。

---

## 电脑端备选：v2rayN 7.x（适合 Windows 用户）

如果你更习惯 v2rayN（如使用 Just My Socks 的普通订阅）：
- 请务必使用 **v2rayN 7.x**（旧版 5.x 不支持 VLESS Reality）；
- 跑 Claude Code 时，右键以**管理员身份运行** v2rayN，在底部勾选 **启用 Tun**，让终端流量一并走代理；
- 完整图文步骤见 [用 Just My Socks 访问 ChatGPT、Claude Code、Gemini](https://justmysockss3.net/justmysocks-unlock-chatgpt)。

---

## iPhone / iPad：Shadowrocket

在 Shadowrocket 中添加订阅，粘贴登录信息里的 **Shadowrocket 订阅地址**，更新后选择对应节点即可。注意不要把 Clash YAML 订阅填进 Shadowrocket，也不要把 Shadowrocket 订阅填进 Clash Verge Rev。

---

## 路由器：OpenClash

在 OpenClash 中导入 **Clash 订阅地址**。本方案的规则文件托管在你自己的 VPS 上（`https://你的IP:2096/rules/`），路由器无需直连 GitHub 即可更新规则。

> 若在 OpenClash 中遇到 AI 域名解析慢，请检查是否因 OpenClash 强制关闭 `respect-rules` 导致，处理方法见 `skills/claude-vps-kit/references/troubleshooting.md`。

---

## 导入后必做的 3 步验证

1. 浏览器打开 <https://ip.net.coffee/claude/>：确认出口 IP、DNS 出口（不在中国）、WebRTC 出口（等于代理 IP）和信任评分（建议 ≥ 70）；
2. 浏览器打开 <https://browserleaks.com/webrtc>：确认 `RTCPeerConnection` 为 ✔ 且公网 IP 为代理 IP；
3. 终端运行 `curl -s https://ipinfo.io/json`：确认 Claude Code 所在的终端出口 IP 与浏览器一致。

完整 12 项自检表见 [Claude Code / AI 账号网络环境自检清单](./claude-network-checklist.md)。

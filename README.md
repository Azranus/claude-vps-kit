# Claude VPS Kit

一套面向 **Claude Code、ChatGPT、Gemini** 重度用户的**独享 VPS 自动化部署方案 + 防 DNS/WebRTC 泄露分流规则 + 上号前自检清单**。

只需一台全新的海外 VPS（Ubuntu 22.04+ / Debian 12+），让电脑上的 AI 编程助手（Claude Code / Codex 等）读取本仓库的 Skill，十几分钟内自动完成 SSH 密钥加固、Let's Encrypt IP 证书、3x-ui（VLESS Reality 443 + TLS 2443）、AI 专属防泄露分流规则和订阅下发。

> 完整网页版选型指南（共享节点 vs 独享 VPS 怎么选、防封要点、客户端 TUN 设置）：
> **<https://justmysockss3.net/claude-code-proxy-guide>**

---

## 先选对路线：独享 VPS 还是托管代理？

不同使用强度对应不同方案，按需选择即可：

| 你的使用场景 | 推荐方案 | 优点 | 入口 |
| --- | --- | --- | --- |
| **主力跑 Claude Code / 付费会员怕封号** | **搬瓦工 VPS 独享自建**（本仓库脚本） | 独立 IP 不和陌生人共用、可跑防泄露专属规则、延迟低 | [搬瓦工官网入口](https://bandwagonhost.com/aff.php?aff=71195) · [洛杉矶 CN2 GIA 2T 季付直达](https://bandwagonhost.com/aff.php?aff=71195&a=add&pid=88&billingcycle=quarterly&configoption%5B17%5D=55) |
| **不想碰服务器 / 轻量日常访问 AI / 当备用线** | **Just My Socks 托管代理**（搬瓦工官方出品） | $5.88/月起、支付宝付款、导入订阅即用、IP 被封官方换 | [Just My Socks 官网镜像](https://justmysocks6.net/members/aff.php?aff=26082&language=chinese)（优惠码 `JMS9272283` 减 5.2%，[怎么买](https://justmysockss3.net/justmysocks-buy)） |

> 披露：以上搬瓦工 VPS 与 Just My Socks 链接包含本站推广参数，通过它下单你的价格不变（JMS 填优惠码还可享 5.2% 续费同享折扣）。套餐价格与库存以官网下单页为准。

---

## 这套部署方案包含什么

- **独享双协议节点**：VLESS Reality（TCP 443 主力，自回落到本机真实 IP 证书站点）+ VLESS TLS（TCP 2443 备用），固定经实测兼容 Shadowrocket 和 Mihomo 的版本（3x-ui `v3.8.5` + Xray `v26.7.28`）。
- **无需域名，正规 HTTPS**：自动申请 Let's Encrypt IP 证书（`shortlived`）并每 6 小时自动续期，客户端与浏览器直接信任。
- **AI 防泄露分流规则**：
  - OpenAI、Claude / Anthropic、Gemini / Google AI 统一归入 `AI-人工智能` 分组；
  - 所有 IP 规则与 `GEOIP,CN` 均加 `no-resolve`，配合 Fake-IP 与 `respect-rules` 防止国内运营商 DNS 泄露；
  - 规则文件每日自动镜像到你自己的 VPS，客户端与路由器无需直连 GitHub；
  - 已内置腾讯海外 ASN 直连（解决微信图片转圈）与国行 Google Play 缓存直连规则。
- **纯净轻量、无第三方反代**：移除了第三方 API 反代与管理面板，只开放必要端口，1 GB 内存即可轻松运行，避免个人 Claude 账号误接反代池。
- **开箱即用的安全与运维**：SSH 强制密钥登录并关闭密码登录、BBR 加速、UFW 防火墙、搬瓦工 KiwiVM 官方流量同步、每日配置备份与只读 `verify --full` 验收。

---

## 四步完成部署（支持 Claude Code / Codex）

### 1. 准备一台海外 VPS

如果你主要在国内使用，优先选择针对中国线路优化的机房（如搬瓦工洛杉矶 CN2 GIA）：

- **[搬瓦工 BandwagonHost 官网入口](https://bandwagonhost.com/aff.php?aff=71195)**
- **[搬瓦工洛杉矶 CN2 GIA 2T 季付直达链接](https://bandwagonhost.com/aff.php?aff=71195&a=add&pid=88&billingcycle=quarterly&configoption%5B17%5D=55)**（支持支付宝；如该档缺货可在官网入口看其他洛杉矶 CN2 GIA 套餐）

开通后在 KiwiVM 后台将系统重装为 **Ubuntu 24.04 LTS (x86_64)**，记下 **服务器 IP、root 密码、SSH 端口**（可选：在 KiwiVM 左侧「API」页记下 **VEID** 和 **API Key**，用于客户端精准显示官方流量）。

### 2. 让电脑上的 AI 助手按 Skill 自动部署

打开电脑上的 **Codex** 或 **Claude Code**（装在你自己电脑上，不是服务器上），把下面这段话填好发给它：

```text
请按 claude-vps-kit 方案配置我新买的服务器。

方案地址：https://github.com/Azranus/claude-vps-kit
请先把这个项目下载到本机，完整阅读 skills/claude-vps-kit/SKILL.md，
严格按里面的步骤和规则，用项目里的脚本完成部署和验收。
如果你不能在我的电脑上执行命令，请直接告诉我，不要让我一条条手动敲命令。

我的服务器：
- IP：
- 登录方式：初始密码（请弹出密码框让我自己输入，不要让我发在聊天里）
- SSH 用户名和端口：默认
- 以后想用这个名字登录：bwg
- 搬瓦工 VEID 和 API Key（可选，不是搬瓦工就删掉这行）：
```

部署耗时约 10–15 分钟。完成后桌面会生成仅本机可读的 `我的服务器-bwg-订阅和账号.md`，里面包含 Clash 订阅、Shadowrocket 订阅和 3x-ui 面板信息。

<details>
<summary>经常配服务器？可以安装成本机 Skill，后续一句话调用</summary>

```bash
git clone https://github.com/Azranus/claude-vps-kit.git
mkdir -p ~/.claude/skills ~/.codex/skills
cp -R claude-vps-kit/skills/claude-vps-kit ~/.claude/skills/
cp -R claude-vps-kit/skills/claude-vps-kit ~/.codex/skills/
```

安装后直接对 AI 说：`用 claude-vps-kit 帮我配置新买的服务器` 即可。

</details>

### 3. 客户端导入订阅并开启 TUN

- **Windows / macOS / Linux（推荐）**：安装 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev/releases) → 导入 Clash 订阅 → 选 **规则** 模式 → 开启 **虚拟网卡模式（TUN）**（Windows 再开严格路由，不要开 DNS 覆写）。
- **iPhone**：用 Shadowrocket 导入 Shadowrocket 订阅。
- **路由器**：OpenClash 导入 Clash 订阅。

详见 [客户端配置与使用建议](./docs/client-setup.md)。

### 4. 上号前跑完 12 项自检清单

部署完先别急着注册或登录 Claude，按 **[Claude Code / AI 账号网络环境自检清单](./docs/claude-network-checklist.md)** 逐项核对：

1. <https://ip.net.coffee/claude/> 检查出口 IP、DNS 出口（不在中国）、WebRTC 出口（等于服务器 IP）、信任评分（建议 ≥ 70）；
2. <https://browserleaks.com/webrtc> 确认 `RTCPeerConnection` 为 ✔ 且公网 IP 为服务器 IP；
3. 终端运行 `curl -s https://ipinfo.io/json`，确认 Claude Code 终端流量同样走了代理；
4. 关闭本机定位、系统时区与服务器所在地一致、浏览器首选语言为英文。

---

## 文档索引

- [Claude Code / AI 账号网络环境自检清单](./docs/claude-network-checklist.md)
- [客户端配置与使用建议](./docs/client-setup.md)
- [Clash Verge WebRTC 泄露修复手册](./docs/clash-verge-webrtc-fix.md)
- [部署架构与设计原理](./skills/claude-vps-kit/references/design.md)
- [部署与使用故障排查](./skills/claude-vps-kit/references/troubleshooting.md)
- 网页版教程站：[Just My Socks 中文网站](https://justmysockss3.net/) · [Claude Code 代理与防封指南](https://justmysockss3.net/claude-code-proxy-guide) · [JMS 解锁 AI 教程](https://justmysockss3.net/justmysocks-unlock-chatgpt)

---

## 致谢与开源协议

本项目采用 **MIT License**（见 [LICENSE](./LICENSE)）。

核心部署脚本、规则镜像机制与 WebRTC 排查手册基于 MIT 开源项目 [nevertoday/xiaoxiaodong-vps](https://github.com/nevertoday/xiaoxiaodong-vps) 精简与改造：移除了 CLIProxyAPI、自动更新器及独立文档站点，聚焦独享代理节点、AI 防泄露分流规则与 Claude Code 网络自检，并补充了搬瓦工 VPS 与 Just My Socks 的分层选型文档。

> 免责声明：本项目仅供网络技术学习与合规跨境开发研究使用，请遵守所在地区法律法规及各 AI 服务商的使用条款。

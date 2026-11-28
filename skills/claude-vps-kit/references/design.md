# 方案详解

这份文档解释 Claude VPS Kit 的架构和每一项取舍。部署由 `scripts/` 自动完成，改动方案前建议先通读一遍。

## 整体结构

```text
你的电脑 / 手机 / 路由器
  ├─ Clash 订阅 ─────────── HTTPS 2096 ─ Nginx ─ 订阅中间层(2097) ─ 3x-ui 订阅(2095)
  ├─ Shadowrocket 订阅 ──── HTTPS 2096 ─ 同上
  ├─ 规则文件 ───────────── HTTPS 2096 /rules/ ─ Nginx 直接读本机规则镜像
  ├─ 主力节点 Reality ────── TCP 443  ─ Xray（认证失败的连接回落到 127.0.0.1:8443）
  └─ 备用节点 TLS ───────── TCP 2443 ─ Xray

管理
  ├─ ssh 名称 ───────────── TCP 22（只允许密钥）
  └─ 3x-ui 面板 ─────────── HTTPS 53998 + 随机路径
```

只有 Nginx、Xray、3x-ui 面板直接对公网监听；订阅中间层、3x-ui 订阅上游、Reality 回落站点都只监听 `127.0.0.1`。

| 端口 | 用途 |
| ---: | --- |
| 22 | SSH（以服务商给的端口为准） |
| 80 | 只用于 Let's Encrypt 证书校验，其他路径一律 404 |
| 443 | Reality 主力节点 |
| 2443 | VLESS + TLS 备用节点 |
| 2096 | 订阅地址和规则文件 |
| 53998 | 3x-ui 面板 |

## 为什么不包含反代 / 中转层

本方案专注把“独享出口 + 防泄露分流”做好，不包含第三方 API 反代或账号池中转组件：
- 减少公网暴露端口和内存占用（1 GB 内存 VPS 即可长期轻松运行）；
- Claude / Claude Code 建议直接在原生环境下使用，避免把个人订阅账号接入第三方中转或反代触发封控。

## SSH：用名称登录，只认密钥

- 每台服务器独立一把密钥，保存在 `~/.ssh/claude-vps/名称/`。
- `~/.ssh/config` 把 `Host 名称` 写在文件最前面，带 `IdentitiesOnly yes`，避免被 `Host *` 覆盖或尝试过多密钥触发拦截。
- 确认密钥能登录后，通过 `/etc/ssh/sshd_config.d/01-claude-vps.conf` 关闭密码登录（以 `01` 开头保证优先于云镜像自带的 `50-cloud-init.conf`）。

## 证书：Let's Encrypt IP 证书，6 小时检查续期

订阅、面板、TLS 节点、Reality 回落站点共用同一张签给服务器 IP 的 Let's Encrypt `shortlived` 证书（无需买域名，有效期约 6 天，systemd timer 每 6 小时自动续期并触发 Nginx/3x-ui 重载）。

Certbot 5.x 安装在独立虚拟环境 `/opt/claude-vps/certbot` 中，不依赖系统旧版软件源；申请失败直接中止，不用自签名证书凑合。

## 3x-ui 与节点

- **固定版本**：3x-ui 固定 `v3.8.5`，Xray 内核固定 `v26.7.28`（SHA-256 校验），避免 Xray 26.9.x 导致 Shadowrocket 握手失败。
- **双入口**：TCP 443 为 VLESS Reality 主力入口（回落到本机 `127.0.0.1:8443` 的真实 IP 证书站点，不偷别人域名，`serverNames` 同时接受服务器 IP 与空 SNI，`minClientVer: 1.0.0`）；TCP 2443 为 VLESS + TLS 备用入口。
- **双身份**：`名称-openclash`（Reality 带 `xtls-rprx-vision`）供 Clash Verge Rev / OpenClash / Mihomo 使用；`名称-shadowrocket`（不带 flow）供 Shadowrocket 使用，各自独立 UUID 与订阅 ID。
- **IPv4 出站**：Xray 出站采用 `ForceIPv4` 并阻断 `::/0`，防止 IPv6 与 IPv4 出口不一致触发风控。

## 订阅与 AI 防泄露分流规则

- **订阅中间层**（`/opt/claude-vps/sub-proxy`，监听 `127.0.0.1:2097`）：只放行已知订阅路径，不记录请求 URL，通过网卡计数或搬瓦工 KiwiVM API 向客户端展示本月用量和重置日。
- **规则本机镜像**：服务器每天从 MetaCubeX、ACL4SSR、misakaio/chnroutes2 拉取最新规则到 `/var/lib/claude-vps/rules/`，通过 `https://你的IP:2096/rules/` 下发，客户端无需直连 GitHub。
- **AI 规则优先**：OpenAI、Claude / Anthropic、Gemini / Google AI 及常见海外 AI 域名优先归入 `AI-人工智能` 策略组，确保登录态与静态资源同出口。
- **防 DNS 泄露**：Fake-IP + 国内域名走阿里/腾讯 DoH + AI 域名走 Cloudflare/Google DoH 并开启 `respect-rules`；所有 IP 类规则和 `GEOIP,CN` 均带 `no-resolve`，未命中名单的海外域名直接交由服务器解析，避免泄露本地运营商 DNS。
- **日常体验修正**：腾讯海外服务器（`IP-ASN,132203`）直连解决微信图片转圈；国行手机 Google Play 国内缓存节点正则直连解决应用一直「等待中」。

## 系统与维护

- UFW 防火墙默认拒绝入站，仅放行 SSH、80、443、2443、2096、53998。
- 内核网络参数开启 BBR + fq。
- 每日自动刷新规则镜像（`claude-vps-rules.timer`）并备份核心配置到 `/var/backups/claude-vps/`（仅 root 可读，保留最近 7 份）。

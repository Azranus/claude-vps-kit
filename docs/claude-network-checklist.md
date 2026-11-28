# Claude Code / AI 账号网络环境自检清单

在注册、登录、充值 Claude（含 Claude Code）或排查异常风控前，逐项核对下面 12 项。这套清单同时适用于**独享 VPS 自建**与 **Just My Socks 等托管代理**用户；完整图文选型和原理说明见 [Claude Code 代理与防封网络环境指南](https://justmysockss3.net/claude-code-proxy-guide)。

---

## 一、线路与 IP 环境（最核心）

- [ ] **1. 明确线路定位：主力防封用独享，轻量访问用稳定托管**
  - 重度使用 Claude Code / 付费 Pro、Max 会员，优先使用**独享 IP 的海外 VPS**（如 [搬瓦工洛杉矶 CN2 GIA VPS](https://bandwagonhost.com/aff.php?aff=71195&a=add&pid=88&billingcycle=quarterly&configoption%5B17%5D=55)），避免和成百上千陌生人共用出口被连带风控。
  - 仅偶尔访问 ChatGPT / Claude / Gemini 或作为备用线路、不想维护服务器，可选搬瓦工官方托管节点 [Just My Socks](https://justmysocks6.net/members/aff.php?aff=26082&language=chinese)（结账填优惠码 `JMS9272283` 减 5.2%），使用时**固定单一美国节点**，不要频繁跨国切节点。
- [ ] **2. 不把独享线路对外分享**
  - 一台独享 VPS 只给自己使用（同一环境下建议控制账号数量，通常 1–3 个），不借给多人合租或跑批量并发任务。
- [ ] **3. 不盲信廉价“住宅 IP”**
  - 几元/一美元的廉价住宅 IP 往往高度复用甚至带黑历史；干净的独享机房 IP 配合正确防泄露配置，通常比来路不明的廉价住宅 IP 更稳。
- [ ] **4. 出口 IP 与信任评分达标**
  - 连上代理后打开 <https://ip.net.coffee/claude/>，确认：
    - 「Claude AI 出口 IP」与你的目标代理 IP 一致（不是国内家宽 IP，也不是其他代理软件的 IP）；
    - 「信任评分」建议在 **70 分以上**；新买 VPS 若刚开通就分很低，可在服务商退款期内退掉重买一台。

## 二、客户端防泄露配置（DNS / WebRTC / 终端）

- [ ] **5. 开启虚拟网卡模式（TUN），不要只开系统代理**
  - 系统代理只接管浏览器 TCP，会导致两件事：**① Claude Code 终端不走代理；② 浏览器 WebRTC 的 UDP 泄露真实国内 IP。**
  - **Clash Verge Rev**：切「规则」模式 → 开启「虚拟网卡模式（TUN）」；Windows 同时开启「严格路由」；保持「DNS 覆写」关闭。
  - **v2rayN 7.x**：以管理员权限运行 → 底部打开「启用 Tun」。
- [ ] **6. 无 DNS 泄露**
  - 在 <https://ip.net.coffee/claude/> 查看「DNS 泄露检测」：出口 DNS **不能在中国**（应为 Cloudflare、Google 等海外 DNS，或服务器侧解析）。
  - 若测出国内 DNS：先更新订阅、确认 TUN 已开、关闭「DNS 覆写」，并退出电脑上其他 VPN 或游戏加速器。
- [ ] **7. 无 WebRTC UDP 泄露（且不要禁用 WebRTC）**
  - 打开 <https://browserleaks.com/webrtc>：确认 `RTCPeerConnection` 为 **✔**，且 `Public IP Address` 是你的代理 IP。
  - 不要用浏览器扩展“禁用 WebRTC”来掩盖问题，正确修法是开启 TUN 模式；详细排查见 [Clash Verge WebRTC 泄露修复手册](./clash-verge-webrtc-fix.md)。
- [ ] **8. 验证终端出口 IP（Claude Code 必测）**
  - 在运行 `claude` 的同一个终端里执行：
    ```bash
    curl -s https://ipinfo.io/json
    ```
  - 确认终端返回的 `ip` 和 `country` 与浏览器一致（如 `US`），避免浏览器走了代理但终端直连或走了别的出口。

## 三、本机环境一致性

- [ ] **9. 关闭系统定位，时区与代理所在地区一致**
  - 例如使用洛杉矶节点，将电脑系统时区调整为 `America/Los_Angeles`（太平洋时间），并关闭系统定位服务，减少“美国 IP + 东八区 + 国内定位”的明显反差。
- [ ] **10. 浏览器首选语言设为英文**
  - 在常用访问 Claude 的浏览器里，把 English (United States) 排在首选语言第一位；无需折腾来路不明的指纹浏览器。

## 四、账号、付款与使用习惯

- [ ] **11. 在干净网络下注册，付款走正规渠道，拒绝代充**
  - 确认上述 1–10 项全部通过后再注册新号（可先测试该 IP 能否正常注册一个新 Gmail 作为参考）。
  - 优先自己经手付款（如 Google Pay 绑外币信用卡、App Store / Google Play 自行购礼品卡订阅），**不要找陌生代充或黑卡**。
  - 新号刚注册不要立刻高频重度轰炸，正常对话适应后再升级订阅；在账户隐私设置中按需关闭位置共享。
- [ ] **12. 原生模式使用，拒绝套壳反代和异常高频行为**
  - 直接通过官方客户端、网页或官方 `claude` CLI 使用；不要把个人订阅账号接进第三方反代/中转池，也不要用脚本并发刷请求。
  - 切换新 Wi-Fi（酒店、机场、咖啡馆）后，先确认代理 TUN 正常工作、无 DNS/WebRTC 泄露，再打开 Claude。

---

## 相关文档

- [一键部署搬瓦工独享 VPS（README）](../README.md)
- [客户端配置建议（Clash Verge Rev / v2rayN / Shadowrocket）](./client-setup.md)
- [Clash Verge WebRTC 泄露修复手册](./clash-verge-webrtc-fix.md)
- [Claude Code 代理选型与防封完整指南（网页版）](https://justmysockss3.net/claude-code-proxy-guide)
- [Just My Socks 解锁 ChatGPT / Claude Code / Gemini 教程](https://justmysockss3.net/justmysocks-unlock-chatgpt)

---
name: claude-vps-kit
description: 把一台全新的 Debian / Ubuntu VPS 配置成自用独享代理节点（针对 Claude Code、ChatGPT、Gemini 的防泄露分流环境）：ssh 名称免密登录、3x-ui（Reality 443 + TLS 2443）、Clash Verge Rev / OpenClash / Shadowrocket 订阅与 AI 分流、Let's Encrypt IP 证书自动续期、SSH/防火墙加固、规则每日刷新、备份与验收。用户只需提供服务器 IP、SSH 登录方式和想用的 ssh 名称。Use when the user runs /claude-vps-kit or asks to 配置独享服务器、部署搬瓦工 VPS、搭 Claude Code 代理节点、装 3x-ui、以后 ssh xxx 能登录, or to re-check / repair a server set up with claude-vps-kit.
---

# Claude VPS Kit

把用户新买的一台 VPS，配置成稳定、独享、防 DNS/WebRTC 泄露的代理节点环境（专注 Claude Code、ChatGPT、Gemini 等 AI 工具使用）。全部动作由本目录的脚本完成，你负责：问清楚信息、按顺序运行脚本、读懂报错并修复、最后把结果和自检项交给用户。

方案设计说明见 [references/design.md](references/design.md)；出错时先查 [references/troubleshooting.md](references/troubleshooting.md)。

## 语言

用户用什么语言和你说话，你就全程用那种语言交流（问问题、报进度、交付说明都是）。

保存登录信息时用 `--lang` 生成对应语言的文件：中文 `zh`（默认）、English `en`、한국어 `ko`、日本語 `ja`；其他语言用 `en`。

## 必须遵守

1. **只操作用户这次给的这台服务器。** 不登录、不读取、不修改任何其他服务器；`~/.ssh/config` 里已有的条目一律不动。
2. **不在对话里显示任何秘密。** 密码、私钥、面板密码、订阅地址都不要打印、复述或写进命令参数。登录信息只通过 `remote.sh save` 写进本机文件，你只告诉用户文件路径。
3. **每台服务器独立生成凭据。** 不复制别的服务器的数据库、UUID、Reality 密钥或订阅路径。
4. **证书必须是 Let's Encrypt 签发、浏览器信任的 IP 证书。** 申请失败就停下来解决（通常是服务商安全组没放行 TCP 80），绝不改用自签名证书继续。
5. **不改脚本里固定的版本**（3x-ui v3.8.5、Xray v26.7.28）。新版 Xray 会让 Shadowrocket 连不上，换版本必须先在测试机上用真实客户端验证。
6. 脚本报错时，按提示修复原因后**重跑同一个阶段**。每个阶段都可以重复执行，不要手工绕过检查，也不要删掉服务器重装来“解决”普通问题。

## 第一步：问用户要信息

用户常常是复制 README 里的那段话来的，消息里已经写了 IP、登录方式、名称。**已经给了的不要再问**，只补问缺的必填项；“默认”表示 root / 22；可选项没写就用默认值。如果用户提到搬瓦工或名字用的是 `bwg` 但没给第 7 项，顺带问一次 VEID 和 API Key（不给也能用，默认按 1000G 显示）。缺信息时用一条消息问齐：

```text
请告诉我这几项（服务商后台都能看到）：
1. 服务器 IP：
2. 登录方式：初始密码，或者密钥文件在电脑上的路径（zip 也可以）
3. SSH 用户名和端口：不知道就写“默认”（root / 22）
4. 以后想用什么名字登录：比如 bwg，以后输入 ssh bwg 就能进服务器

可选：
5. 机房在哪个城市（用来设时区，不填我按服务商机房判断）
6. 每月流量额度和重置日（只用于在客户端显示用量；不填默认 1000G，重置日按开通日自动推算）；商家的流量是双向还是单向计费；如果服务器之前已经用过，后台显示的本月已用量
7. 搬瓦工的机器：KiwiVM 的 VEID 和 API Key（KiwiVM 左侧菜单「API」页：页面写着 Your VEID，API Key 点页面上方按钮显示，private_ 开头）。给了的话客户端显示的用量和后台完全一致；不给也能用
```

**密码的处理：**

- 最好让用户自己输入，密码不进入对话：
  - **默认（桌面版和命令行版 AI 工具都适用）**：运行 `connect.sh … --password-dialog`，先告诉用户“马上会弹出一个密码框，请输入服务器的 root 密码”。
  - **弹不出窗口时**（无图形界面）：让用户在自己的终端运行 `bash <本skill目录>/scripts/local/connect.sh --alias 名称 --host IP --password-prompt`；Claude Code 里可在命令前加 `! `。
- 如果用户已经把密码发在对话里：先写进仅本人可读的临时文件，再用 `--password-file`（脚本用完自动删除），不要把密码直接写在命令行参数里：

  ```bash
  umask 077; d=$(mktemp -d); printf '%s' '用户给的密码' > "$d/pw"; echo "$d/pw"
  ```

- 部署完成后服务器会关闭 SSH 密码登录。提醒用户：服务商后台的 VNC/救援控制台仍可能用初始密码，建议在后台修改。

**时区：** 按机房所在地设置。常见：洛杉矶/圣何塞/美西 `America/Los_Angeles`，纽约/美东 `America/New_York`，香港 `Asia/Hong_Kong`，东京 `Asia/Tokyo`，新加坡 `Asia/Singapore`，法兰克福 `Europe/Berlin`，伦敦 `Europe/London`。搬瓦工美国 CN2 GIA 机房通常在洛杉矶（`America/Los_Angeles`）。

**ssh 名称：** 只能用字母、数字、连字符，字母开头。如果 `ssh -G 名称` 显示它已经指向别的服务器，请用户换一个。

## 第二步：建立 `ssh 名称` 免密登录

本目录记为 `$SKILL`（即 `项目目录/skills/claude-vps-kit`）。本机需要 `bash` 和 `ssh`（OpenSSH 8.4+）。所有命令都在**用户自己的电脑**上运行。

**Windows：**

1. 运行 `bash --version`，可用（Git Bash 或 WSL）就直接用。
2. 不能用时，运行 `winget install --id Git.Git -e --source winget --accept-package-agreements --accept-source-agreements` 安装 Git for Windows，并用 `"C:\Program Files\Git\bin\bash.exe"` 执行后续脚本。

```bash
# 密钥文件（OpenSSH 私钥或服务商给的 zip）
bash "$SKILL/scripts/local/connect.sh" --alias 名称 --host IP --port 端口 --user 用户名 --key 密钥路径

# 初始密码：弹出系统密码框
bash "$SKILL/scripts/local/connect.sh" --alias 名称 --host IP --port 端口 --user 用户名 --password-dialog

# 初始密码：用户已经发在对话里时，先写进临时文件（用完自动删除）
bash "$SKILL/scripts/local/connect.sh" --alias 名称 --host IP --port 端口 --user 用户名 --password-file 文件路径
```

脚本会把密钥放到 `~/.ssh/claude-vps/名称/`，并在 `~/.ssh/config` 最前面写入 Host 段（先备份原文件），验证 `ssh 名称` 免密登录。

## 第三步：部署

```bash
R="$SKILL/scripts/local/remote.sh"
bash "$R" 名称 upload
bash "$R" 名称 init --ip IP --alias 名称 --timezone 时区 [--quota-gb 1000 --reset-day 1]
bash "$R" 名称 base       # 时区、依赖、BBR、防火墙、关闭 SSH 密码登录
bash "$R" 名称 cert       # Let's Encrypt IP 证书 + 6 小时续期 + Nginx
bash "$R" 名称 xui        # 3x-ui、固定 Xray、Reality 443、TLS 2443、两套订阅身份
bash "$R" 名称 sub        # 规则镜像、订阅中间层、订阅检查
bash "$R" 名称 maint      # 规则每日刷新、每日备份
bash "$R" 名称 verify --full
```

- 搬瓦工（KiwiVM）可选：`sub` 之后跑 `bash "$R" 名称 kiwivm --veid 数字 --key-file 文件`，客户端用量直接读官方数据（`--remove` 取消）。
- 用量校准（非搬瓦工可选）：`bash "$R" 名称 traffic --used-gb 后台已用GB --count both|out|in|max`。
- 逐个阶段跑，每跑完一个用一句话汇报进度。
- 只支持 Ubuntu 22.04+ / Debian 12+。其他系统请用户在服务商后台重装为 Ubuntu 24.04 LTS。

## 第四步：交付与网络自检

1. `verify --full` 必须全部 PASS。
2. 保存登录信息到本机（不会显示在终端）：

   ```bash
   bash "$R" 名称 save --lang zh
   ```

3. 从本机测一下 HTTPS 订阅端口是否连通（返回 404 表示连通且证书正常）：

   ```bash
   curl -sS -o /dev/null -w '%{http_code}\n' --max-time 10 https://IP:2096/
   ```

4. 用简短的话告诉用户：
   - 以后用 `ssh 名称` 登录；
   - 桌面登录信息文件的路径（让用户自己打开，不要读出来）；
   - 电脑装 **Clash Verge Rev**，导入文件里的 **Clash 订阅**，选「规则」模式并开启「虚拟网卡模式（TUN）」（Windows 再开严格路由）；iPhone 用 Shadowrocket 导入 **Shadowrocket 订阅**；
   - 导入后按仓库里的 `docs/claude-network-checklist.md` 完成上号前自检：
     - 打开 `https://ip.net.coffee/claude/`：确认出口 IP 是服务器 IP、DNS 出口不在中国、WebRTC UDP 出口是服务器 IP、信任评分 ≥ 70；
     - 打开 `https://browserleaks.com/webrtc`：确认 `RTCPeerConnection` 为 ✔ 且公网 IP 为服务器 IP；
     - 系统关闭定位、时区与服务器所在地一致（例如洛杉矶）、浏览器首选语言设为英文；
   - 完整图文选型与防封说明：<https://justmysockss3.net/claude-code-proxy-guide>。

## 以后的复核和维护

- 用户说“帮我检查一下 ssh 名称 这台服务器”时：先 `bash "$R" 名称 upload`，再 `bash "$R" 名称 verify --full`，只读复核。
- 3x-ui 和 Xray **不自动升级**。
- 遇到 WebRTC 泄露（UDP 显示国内 IP）：按仓库里的 `docs/clash-verge-webrtc-fix.md` 逐步排查修复；用虚拟网卡模式（TUN），不要用禁用 WebRTC 的插件替代。
- 服务器上的工具副本在 `/opt/claude-vps/tool/`，命令 `claude-vps verify` / `claude-vps backup` 可直接在服务器上运行。

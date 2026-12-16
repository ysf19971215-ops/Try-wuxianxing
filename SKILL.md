---
name: claude-windows-notun-setup
description: Windows + v2rayN 不开 TUN 模式配置 Claude 桌面客户端与隔离浏览器防封环境的完整实战指南。适用于想在 Windows 上不使用 TUN 虚拟网卡、通过 v2rayN 本地端口 + 隔离浏览器 + Windows 防火墙断线保护（Kill-Switch）+ IPPure 环境体检来安全使用 Claude 的用户。
---

# Claude Windows + v2rayN（不开 TUN）防封环境配置指南

本 Skill 总结自实战落地的完整流程（参考视频与配套仓库 [Table-ClaudeGuide](https://github.com/duoduoler-ops/Table-ClaudeGuide)），目标是在 **Windows + v2rayN** 下实现：
- **不开 TUN**，不影响本机其他软件的正常使用；
- **单出口纯净网络 + 无 DNS/WebRTC 泄漏 + 环境分低于 30/100**；
- **按程序 Windows 防火墙断线保护（Kill-Switch）**：梯子掉线、退出、崩溃或误点原版入口时，Claude 100% 断网绝不回退国内直连；
- **可选自动链接分流**：从 Claude 客户端点出的链接自动落入隔离浏览器。

---

## 核心架构

```text
v2rayN（关 TUN + 路由设为全局 Global + 固定单一干净节点）
   ├── Claude 专用浏览器（独立用户目录 + 固定本地代理端口 + en-US）
   └── Claude 专用客户端（固定本地代理端口 + en-US + Windows 防火墙禁止非回环直连）
```

> **为什么不用 Muse 等云端浏览器代替专用浏览器？**
> 1. Windows 客户端登录授权需要回调本机 `claude://` 或 `localhost`，云端虚拟机无法回调本机客户端；
> 2. 云浏览器出口 IP 与本机代理节点 IP 不同，跨 IP + 跨系统登录反而更容易触发风控。

---

## 第一步：配置 v2rayN（不开 TUN）

1. **确认本地监听端口**：打开 v2rayN，查看最底部状态栏（v2rayN 7.x 默认为 `本地:[mixed:10808]`；6.x 的 HTTP 端口通常为 `10809`）。下文脚本均以 `10808` 为例，按实际端口替换。
2. **关闭 `启用 Tun`**。
3. **路由模式设为 `全局 (Global)`**，并**固定选定一个干净节点**（不要开自动测速/自动切换，也不要用「绕过大陆/规则模式」，防止代理内部把子域名或 DNS 回退到直连）。
4. **系统代理选择**：
   - 仅 Claude 需要走代理、希望国内软件全直连 → 设为 **`清除系统代理`**；
   - 如果电脑上同时运行其他依赖系统代理的海外软件（如 Muse 等）→ 保持 **`自动配置系统代理`** 即可，只要路由保持 `全局 (Global)` + 固定节点，对 Claude 防封零影响。

---

## 第二步：创建「Claude 专用隔离浏览器」

用独立 `--user-data-dir` 与原有浏览器彻底隔离 Cookie、历史记录与语言环境。

在普通 PowerShell 运行以下脚本（将 `$Port` 改为实际端口），一键在桌面生成 `Claude专用浏览器.lnk`：

```powershell
$Port = 10808

$BrowserExe = @(
  "$env:ProgramFiles\Google\Chrome\Application\chrome.exe",
  "${env:ProgramFiles(x86)}\Google\Chrome\Application\chrome.exe",
  "$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe",
  "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe",
  "$env:ProgramFiles\Microsoft\Edge\Application\msedge.exe"
) | Where-Object { Test-Path $_ } | Select-Object -First 1

$Wsh = New-Object -ComObject WScript.Shell
$Shortcut = $Wsh.CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\Claude专用浏览器.lnk")
$Shortcut.TargetPath = $BrowserExe
$Shortcut.Arguments = "--user-data-dir=`"C:\ClaudeBrowserProfile`" --proxy-server=`"http://127.0.0.1:$Port`" --proxy-bypass-list=`"localhost;127.0.0.1;[::1]`" --lang=en-US"
$Shortcut.Save()
Write-Host "已生成桌面快捷方式：$BrowserExe"
```

> **避坑提醒**：不要添加带空格的 `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"`，Chrome 解析截断后容易把 `127.0.0.1` 一起拦截导致 `ERR_PROXY_CONNECTION_FAILED`。走 HTTP 代理本身就会把域名交由代理端解析。

**首次打开专用浏览器的初始化**：
1. 弹出的登录 Chrome/Edge 账号、设为默认浏览器提示全部点 **不登录 / 跳过**；
2. 地址栏进入 `chrome://settings/languages`，在 **Preferred languages** 中添加 **`English (United States)`**，然后把 **`Chinese (Simplified)`** 和 **`Chinese`** 全部点 `⋮` → **Remove**。

---

## 第三步：免登录环境与 IP 纯净度体检（登录前必做）

在 **`Claude专用浏览器`** 中依次检查以下两页：

### 1. Claude 专项环境检测：`https://ippure.com/claude`
- **WebRTC**：确认显示「未发现真实 IP 泄露」；
- **DNS**：确认全部解析到节点所在海外地区的安全 DNS；
- **Claude 中文用户环境检测**（目标 **< 30/100**）：
  - `浏览器语言 (+24)` + `Intl 区域设置 (+10)` → 已通过 `--lang=en-US` 和移除中文首选语言清零；
  - `系统时区 (+30)` + `时区偏移 (+6)` → 打开 Windows **设置 → 时间和语言 → 日期和时间**，关闭「自动设置时区」，将时区改为**节点所在地时区**（例如洛杉矶节点选 `(UTC-08:00) 太平洋时间(美国和加拿大)`），保持「自动设置时间」开启。*(如需看北京时间，可在同一页添加「附加时钟」。)*
  - `已安装中文字体 (+20)` + `Emoji 渲染风格 (+3)` → Windows 正常特征，无需删字体，最终总分稳在 **`23/100`（低风险绿灯）**。

### 2. 出口 IP 纯净度：`https://ippure.com/`
- 检查 `Cloudflare / IP2Location / DB-IP / MaxMind / IPInfo` 等定位库地区是否一致（与所设时区匹配）；
- 优先选择 **原生 IP**、**IPPure 风险系数 ≤ 40%（低风险/中性绿标）** 的稳定节点；
- 可选终端复核系统时间与双域名出口一致性：
  ```powershell
  w32tm /query /status
  curl.exe -q -sS --proxy http://127.0.0.1:10808 https://claude.ai/cdn-cgi/trace
  curl.exe -q -sS --proxy http://127.0.0.1:10808 https://claude.com/cdn-cgi/trace
  ```

---

## 第四步：安装 Claude 客户端并加锁（代理 + 防火墙 Kill-Switch）

1. 用 **`Claude专用浏览器`** 打开 `https://claude.ai/download` 下载并安装 Windows 版客户端。
2. 安装完成后客户端通常会自动弹出（若未开系统代理会提示 `Claude isn't available in your region`，未登录前完全无害）。**不要点登录**，趁窗口开着，在 PowerShell 抓取精确路径并彻底关闭它：
   ```powershell
   Get-Process *claude* -ErrorAction SilentlyContinue | Select-Object -Unique Name, Path
   Stop-Process -Name "*claude*" -Force -ErrorAction SilentlyContinue
   ```
   *(常见路径：MSIX 版在 `C:\Program Files\WindowsApps\Claude_<版本号>_x64__...\app\Claude.exe`；传统安装版在 `%LOCALAPPDATA%\AnthropicClaude\app-<版本号>\claude.exe`。)*

3. 用**管理员身份打开 PowerShell**，将 `$ClaudeExe` 替换为上面查到的精确路径、`$Port` 替换为你的 v2rayN 端口，一键完成 **防火墙断线保护 + 专用快捷方式 + Claude Code 代理与关遥测**：

```powershell
$ClaudeExe = "替换为上面查到的Claude.exe精确路径"
$Port      = 10808
$RuleName  = "Claude-KillSwitch-Block-NonLoopback"

# 1. Windows 防火墙出站断线保护（仅放行 127.0.0.0/8 和 ::1，其余外网全部阻断）
Remove-NetFirewallRule -DisplayName $RuleName -ErrorAction SilentlyContinue
New-NetFirewallRule `
  -DisplayName $RuleName `
  -Direction Outbound `
  -Action Block `
  -Program $ClaudeExe `
  -Protocol Any `
  -Profile Any `
  -RemoteAddress @(
    "0.0.0.0-126.255.255.255",
    "128.0.0.0-255.255.255.255",
    "::/128",
    "::2-ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff"
  ) | Out-Null

# 2. 在桌面生成带代理和英文环境的专用快捷方式
$Wsh = New-Object -ComObject WScript.Shell
$Shortcut = $Wsh.CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\Claude专用客户端.lnk")
$Shortcut.TargetPath = $ClaudeExe
$Shortcut.Arguments = "--proxy-server=`"http://127.0.0.1:$Port`" --proxy-bypass-list=`"localhost;127.0.0.1;[::1]`" --lang=en-US"
$Shortcut.Save()

# 3. 提前配置 Claude Code 代理与关闭遥测（防止以后误点 </> 本地会话直连或上报遥测）
$ClaudeDir = "$env:USERPROFILE\.claude"
New-Item -ItemType Directory -Force -Path $ClaudeDir | Out-Null
@"
{
  "env": {
    "HTTP_PROXY": "http://127.0.0.1:$Port",
    "HTTPS_PROXY": "http://127.0.0.1:$Port",
    "NO_PROXY": "localhost,127.0.0.1,::1",
    "DISABLE_TELEMETRY": "1",
    "DISABLE_ERROR_REPORTING": "1"
  }
}
"@ | Set-Content -Path "$ClaudeDir\settings.json" -Encoding UTF8

# 4. 核对防火墙规则已生效
Get-NetFirewallRule -DisplayName $RuleName | Format-Table DisplayName, Enabled, Direction, Action, Profile
```

---

## 第五步：客户端登录避坑 & 隐私收尾

### 1. 登录客户端（防普通浏览器拦截）
双击桌面的 **`Claude专用客户端`** 启动：
- **方式 A（最省事）**：使用 **`Continue with email`** 输入同一邮箱（Google 登录与同邮箱 Email 登录互通），收 6 位验证码直接填入客户端，全程不弹普通浏览器。
- **方式 B（用 `Continue with Google` 且系统默认弹出普通浏览器时）**：
  - 如普通浏览器迅速重定向到 `unavailable` 来不及复制链接，可采用 **「断网 5 秒法」**：临时断开 Wi-Fi → 在客户端点 `Continue with Google` → 普通浏览器因断网停在原始授权链接不跳转 → 复制地址栏完整链接 → 关掉普通浏览器并恢复 Wi-Fi → 粘贴到 **`Claude专用浏览器`** 完成授权回调。

### 2. 登录后必改的客户端设置
- **`Settings → Desktop app`**：
  - 关闭 **`Run on startup`**（防止开机按无代理原版方式自启）；
  - 关闭 **`Keep Claude running in the system tray`**（点 `×` 彻底退出，不在托盘后台静默联网）。
- **`Settings → Privacy`**：
  - 关闭 **`Location metadata`**；
  - 按需关闭 **`Help improve our AI models`**。
- **Windows 位置权限**：在系统「设置 → 隐私和安全性 → 位置」中不给 Claude 定位权限。
- **界面语言与中文对话**：**不要**把客户端界面改回中文或打第三方汉化补丁（会拉高语言指纹 +34 分且破坏 MSIX 签名）；保持英文界面，在 **`Customize Claude for you`** 里写上 `默认请全程使用简体中文回复` 即可实现聊天 100% 中文。

---

## 第六步（可选）：用 BrowserPicker 自动分流外部链接

如果希望从 Claude 客户端点出的任何链接（或邮件里的 Claude 链接）自动在 **`Claude专用浏览器`** 打开，而其他软件点链接照常开普通 Chrome：

1. 安装 BrowserPicker 及其 .NET 10 桌面运行时（PowerShell）：
   ```powershell
   winget install Microsoft.DotNet.DesktopRuntime.10
   winget install mortenn.BrowserPicker
   ```
2. 在 Windows **设置 → 应用 → 默认应用** 中，将 **Browser Picker** 设为默认浏览器。
3. 打开 **Browser Picker 设置**：
   - **「浏览器」页**：添加 **`Claude专用浏览器`**，路径填 Chrome 路径，参数填 `--user-data-dir="C:\ClaudeBrowserProfile" --proxy-server="http://127.0.0.1:10808" --proxy-bypass-list="localhost;127.0.0.1;[::1]" --lang=en-US`。
   - **「默认规则」页**依次添加：
     - `Hostname` ｜ `claude.ai` ｜ *(留空)* ｜ `Claude专用浏览器`
     - `Hostname` ｜ `claude.com` ｜ *(留空)* ｜ `Claude专用浏览器`
     - `Hostname` ｜ `anthropic.com` ｜ *(留空)* ｜ `Claude专用浏览器`
     - `Regex` ｜ `.*` ｜ `claude` ｜ `Claude专用浏览器`
     - *(可选兜底)* `Regex` ｜ `.*` ｜ *(留空)* ｜ 普通 `Google Chrome`
   - 在 **「测试默认规则」** 输入 `https://claude.ai/new` 验证命中后点 **完成**。

---

## 日常使用、维护与一键回退

- **日常顺序**：先开 v2rayN（固定节点 + `全局` + 关 TUN）→ 再双击桌面 **`Claude专用客户端`**。
- **新号养号与手机端**：新号前 1–2 周建议只在配好的电脑端轻量正常使用，暂不在手机端登录；日后手机端登录必须固定同一节点、开全局、关定位权限，用完彻底杀后台再关代理。
- **客户端自动更新后**：MSIX 路径包含版本号，更新后若快捷方式失效，重新查一次 `Claude.exe` 路径并重跑第四步脚本即可同步更新快捷方式和防火墙规则。
- **一键回退（按顺序执行）**：
  1. 彻底退出 Claude 客户端和专用浏览器；
  2. 删除桌面上的 `Claude专用客户端`、`Claude专用浏览器` 快捷方式（及可选卸载 BrowserPicker、改回系统时区）；
  3. 管理员 PowerShell 删除防火墙规则：
     ```powershell
     Remove-NetFirewallRule -DisplayName "Claude-KillSwitch-Block-NonLoopback"
     ```

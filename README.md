# cc-proxy 下载

<p align="center"><img src="cc-proxy-icon.png" alt="cc-proxy" width="120" /></p>

cc-proxy 让你选定的一个程序只能通过代理上网：它的连接、DNS 查询和通话都从同一个出口出去；出口不通时它直接断网，不会改用你自己的网络。

这里只放编译好的安装包。

## 下载（macOS）

**[⬇ 下载 cc-proxy macOS 安装包（4.1.4 正式版）](https://github.com/majinbuu-code/cc-proxy-download/releases/download/macos-v4.1.4/cc-proxy-macOS-Installer.pkg)**

- 需要 macOS 13 或更新，Apple 芯片和 Intel 都能装。
- 安装包已用 Developer ID 签名，并通过了 Apple 公证（notarization）。
- 版本说明和 SHA-256 校验值见 [版本页](https://github.com/majinbuu-code/cc-proxy-download/releases/tag/macos-v4.1.4)。
- 在中国大陆不开代理时，从 GitHub 下载可能很慢或者中断，可以开着代理下载，或者请发给你链接的人直接发文件给你。

核对文件是否完好（可选）：

```bash
cd ~/Downloads
shasum -a 256 cc-proxy-macOS-Installer.pkg
```

把输出和版本页上写的 SHA-256 对比，一致就说明文件没有被改动过。

## 下载（Windows）

**[⬇ 下载 cc-proxy Windows 安装包（4.3.1 正式版）](https://github.com/majinbuu-code/cc-proxy-download/releases/download/windows-v4.3.1/cc-proxy-Setup-4.3.1.exe)**

- 需要 Windows 10 或 11（64 位），安装需要管理员权限。
- 安装包**还没有代码签名**，运行时会看到 Windows 的安全提示，见下面的 [Windows 版](#windows-版) 一节。
- 版本说明、自检清单和 SHA-256 校验值见 [版本页](https://github.com/majinbuu-code/cc-proxy-download/releases/tag/windows-v4.3.1)。

核对文件是否完好（可选），在 PowerShell 里运行：

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\cc-proxy-Setup-4.3.1.exe" -Algorithm SHA256
```

---

下面第 1–7 节是 **macOS 版**的步骤；Windows 版见 [Windows 版](#windows-版)。

## 1. 安装前确认

- **系统**：macOS 13（Ventura）或更新，Apple 芯片和 Intel 芯片都可以。
- **Clash Verge Rev**：先安装 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)，打开一次，并准备好能用的订阅或节点。cc-proxy 本身不提供出口。
- **公司电脑**：如果你的 Mac 由公司统一管理（MDM），或者装了公司 VPN、零信任客户端、终端安全软件，请先问一下 IT 能否安装。这类软件也会接管网络，可能装不上或互相冲突。

## 2. 下载

见本页最上面的下载链接。

## 3. 安装

1. 双击 `.pkg`，按提示一路"继续"，最后输入你的 Mac 登录密码完成安装。
2. 安装程序会把 **cc-proxy** 放进"应用程序"文件夹，并安装命令行工具 `cc-proxy`。
3. 安装包已经过 Apple 公证，正常情况下不会出现"无法验证开发者"的提示。如果出现了，说明文件不对，请不要强行打开，直接联系发给你链接的人。

## 4. 第一次打开：批准扩展

cc-proxy 用两个系统扩展来接管流量，第一次打开时要你批准。只需要批准一次。

1. 打开"应用程序"里的 **cc-proxy**。
2. macOS 会提示有系统扩展被阻止。打开 **系统设置**：
   - **macOS 15 及更新**：通用 → 登录项与扩展 → 往下找到"网络扩展"，点 ⓘ，打开 **cc-proxy** 的开关。
   - **macOS 13 / 14**：隐私与安全性 → 往下找到"来自应用程序 cc-proxy 的系统软件已被阻止载入"，点 **允许**。
3. 回到 cc-proxy，会依次弹出"想要添加代理配置""想要过滤网络内容"之类的系统提示，都点 **允许**。
4. 第一次使用时，cc-proxy 会请你授权一次 **Clash Verge 的配置文件夹**。cc-proxy 只会修改其中的全局扩展覆写配置和全局扩展脚本，用来添加它自己的专用出口。

## 5. 开始使用

1. 在 **保护** 页点 **开始设置…**。
2. 选择要保护的程序，再选择出口：**保持当前出口**，或者 **换一个节点**（可以从订阅里选，也可以直接粘贴 `vless://`、`vmess://`、`trojan://`、`ss://`、`hysteria2://` 链接）。
3. 按提示 **重启一次 Clash Verge**，让它加载新的出口。cc-proxy 会自己检测到 Clash Verge 恢复，并检查出口。
4. 页面显示"保护中"就完成了。可以到 **环境检测** 页点 **开始检测**，确认出口 IP、DNS、时区和语言都正常。

**小提示**：

- 受保护的程序在出口不通时会**直接断网**，这是故意的设计，目的是不泄露真实 IP。断网时先检查 Clash Verge 是否在运行、节点是否可用。
- 设置页可以切换中文 / English，也可以设置登录时自动打开。

## 6. 升级

先完全退出受保护的程序（⌘Q）和 cc-proxy，再安装新的 `.pkg`，原来的设置会保留。如果系统再次提示批准扩展，按第 4 步操作。装好后建议重启一次 Mac，清理旧版本的系统扩展。

## 7. 卸载

1. 在 cc-proxy 里点 **停止保护**，然后退出 cc-proxy。
2. 把"应用程序"里的 **cc-proxy** 拖到废纸篓。系统会提示移除它的扩展，输入密码确认。
3. 删除命令行工具（可选）：

   ```bash
   sudo rm -f /usr/local/bin/cc-proxy
   ```

4. Clash Verge 里 cc-proxy 加的专用出口不会影响别的程序。想清理的话，在 cc-proxy 卸载前，到它的 Clash 配置页删除；或者以后在 Clash Verge 的全局扩展覆写配置里手动删除。

## Windows 版

**安装前确认**

- **系统**：Windows 10 或 11，64 位。
- **Clash Verge Rev**：和 macOS 一样，先安装 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)，打开一次，并准备好能用的订阅或节点。
- **公司电脑**：如果电脑由公司统一管理，或者装了公司 VPN、零信任客户端、终端安全软件，请先问一下 IT 能否安装。

**安装**

1. 双击 `cc-proxy-Setup-4.3.1.exe`。
2. 因为还没有代码签名，Windows 会提示"Windows 已保护你的电脑"：点 **更多信息** → **仍要运行**。
3. 在"用户帐户控制"里点 **是**，按提示完成安装。
4. 杀毒软件可能对 cc-proxy 用来接管流量的网络驱动（WinDivert）报警，需要允许，否则无法保护程序。

**开始使用**

1. 从开始菜单打开 **cc-proxy**。
2. 在 **保护** 页点 **开始设置…**，选择要保护的程序，再选择它的出口节点。
3. 按提示 **重启一次 Clash Verge**，让它加载新的出口。
4. 页面显示"保护中"就完成了。可以到 **环境检测** 页点 **开始检测**，确认出口 IP、DNS、时区和语言都正常。
5. 想在关掉 cc-proxy 窗口后继续保护，到 **设置** 打开"退出 cc-proxy 后继续保护"。

设置完成后，**规则** 页会多一条"Anthropic"规则：这台电脑上任何程序（包括浏览器）访问 Anthropic 都只走这个出口，出口不通就断开，不会直连。用浏览器访问 claude.ai 时，网页里的第三方服务和 WebRTC 不在保护范围内，建议用 Claude 桌面版，或关闭浏览器的"安全 DNS"。

**升级和卸载**

- 升级：直接运行新的安装包，原来的设置会保留（装过测试版的也一样）。
- 卸载：在 Windows 的 **设置 → 应用** 里卸载 cc-proxy。卸载时会一并移除它的后台服务和网络驱动，被保护的程序恢复正常上网。

## 8. 遇到问题怎么反馈

请把这些信息告诉给你链接的人：

1. cc-proxy 的版本号（设置页或"关于"里能看到），以及你的 macOS 或 Windows 版本；
2. **环境检测** 页的截图；
3. **连接** 页的截图（能看到每条连接是走代理、直连还是被拦截）；
4. 出问题前你做了什么、期望看到什么、实际看到了什么。

截图里可能有你的出口 IP 和访问过的网站，发送前可以自己打码。

---

cc-proxy 基于 Sourav Kalal / InterceptSuite 的开源项目 ProxyBridge（MIT 许可证），版权声明见 [LICENSE](LICENSE)。

# MyWork 安装包

MyWork 是 [Codex](https://github.com/openai/codex) 的中文桌面端，个人项目，不是 OpenAI 的产品。这个仓库只放安装包和更新信息，没有源码。

**到 [Releases](https://github.com/cmzhaopeng/mywork-releases/releases) 下载。** 装好之后，MyWork 会从这里检查更新（设置 → 更新），有新版本时提醒，由你决定什么时候装。

## 选哪个文件

| 文件 | 系统 |
| --- | --- |
| `MyWork-Setup-<版本>-x64.exe` | Windows 10/11 x64，不需要管理员权限 |
| `mywork_<版本>_amd64.deb` | 麒麟 V10、统信 UOS、Ubuntu 22.04+（x86_64） |
| `mywork_<版本>_arm64.deb` | 麒麟 V10（arm64） |
| `mywork-<版本>.x86_64.rpm` | Fedora（x86_64） |
| `mywork-<版本>.aarch64.rpm` | Fedora（arm64） |

不是每个版本都有全部文件，以那个版本的 Release 为准。

## 安装

**Windows**：双击运行。安装包没有代码签名，第一次会提示「Windows 已保护你的电脑」，核对过下面的校验值后，点「更多信息」→「仍要运行」。

**麒麟、统信、Ubuntu**：

```bash
sudo apt install ./mywork_<版本>_amd64.deb
```

**Fedora**：

```bash
sudo dnf install ./mywork-<版本>.x86_64.rpm
```

安装包自带 codex，不用另外装。模型服务和 API key 要自己准备，第一次打开时按提示填写。

## 核对文件

每个 Release 里的 `SHA256SUMS` 列出了校验值。

Linux：

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Windows（PowerShell）：

```powershell
Get-FileHash .\MyWork-Setup-<版本>-x64.exe
```

在 MyWork 里更新时会自动核对。

## 安装包里的第三方程序

| 程序 | 许可证 | 源码 |
| --- | --- | --- |
| Codex | Apache-2.0 | <https://github.com/openai/codex> |
| Electron | MIT | <https://github.com/electron/electron> |
| Git for Windows（只在 Windows 安装包里） | GPL-2.0 | <https://github.com/git-for-windows/git> |
| bubblewrap（只在 Linux 安装包里） | LGPL-2.0-or-later | <https://github.com/containers/bubblewrap> |
| ripgrep | MIT 或 Unlicense | <https://github.com/BurntSushi/ripgrep> |
| Playwright MCP | Apache-2.0 | <https://github.com/microsoft/playwright-mcp> |

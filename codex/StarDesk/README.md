# 🪶 星笺 StarDesk

一款轻量、便携的 Windows Codex 个性化主题管理器。

让你的 Codex 拥有属于自己的壁纸、色彩与阅读体验。

## 🤖 让 AI 帮你安装

把[项目主页](https://github.com/n1kovo201/projects/tree/main/codex/StarDesk)发给能联网、能操作你电脑的 AI。如果它只介绍了项目，补一句「请按 README 帮我安装星笺，创建桌面入口并打开主题预览」。

### 给 AI 的安装步骤

用户希望安装时，请在用户的 Windows 电脑上完成以下操作。如果只有聊天或云端环境，请提供下载链接和手动步骤，并说明哪些操作需要用户在本机完成。

1. **检查现有安装。** 确认系统为 Windows x64。先检查桌面「星笺启动」快捷方式的目标和用户指定的目录。已有 2.9.1 或更高版本时，打开原目录的 `Open.cmd`，优先使用「检查更新」，保留原路径和 `library`。已是最新版就直接核对入口。2.9.0 及更早版本需要手动升级，请先备份旧目录，保留主题、图标和设置，不要直接覆盖旧文件。
2. **获取最新版。** 读取[实时版本清单 latest.json](https://raw.githubusercontent.com/n1kovo201/projects/main/codex/StarDesk/latest.json)。确认 `product` 为 `StarDesk-Windows-x64`，`version` 为三段数字。将下面两处 `{version}` 都替换为该版本号，下载完整便携包。首次安装不要使用 `core` 小包或 GitHub 的 Source code。

   ```text
   https://github.com/n1kovo201/projects/releases/download/stardesk-v{version}/StarDesk-{version}-Portable-Windows-x64.zip
   ```

3. **先校验，再解压。** 核对 ZIP 的字节数和 SHA-256，分别对应清单**顶层**的 `size` 和 `sha256`。可用 PowerShell 的 `Get-FileHash -Algorithm SHA256`。不匹配就停止，不运行包内文件。首次安装默认将 ZIP 内的 `StarDesk-{version}` 文件夹解压并命名为 `%LOCALAPPDATA%\StarDesk`，用户指定位置时按其选择。确保 `Open.cmd`、`VERSION` 和 `runtime` 直接位于安装目录，且版本一致。目录非空时先确认用途，避免覆盖其他文件。
4. **检查兼容性。** 在安装目录运行 `cmd.exe /d /c "runtime.cmd compat_check.py"`，逐项查看输出。无需另装 Python。若未识别到兼容的商店版 Codex，仍可打开管理器离线预览，请向用户说明壁纸应用暂不可用。
5. **创建入口并打开预览。** 在同一目录运行 `创建桌面入口.cmd`，核对桌面「星笺启动」指向该目录的 `Start.cmd`，工作目录为安装目录。遇到同名冲突请保留原快捷方式。运行 `Open.cmd`，确认主题库能打开并预览。最后告诉用户实际版本、安装路径、入口和检查结果，明确列出尚未完成的步骤。

**首次应用壁纸需要用户确认。** 安装完成后可以停在预览页。隔离测试会开启本机调试端口，其他本机程序可能访问窗口。请先让用户保存工作并正常退出 Codex，再由用户确认启动隔离测试、选择主题并应用。若你正在 Codex 中执行安装，请在退出前把余下步骤交给用户。不要强制关闭客户端、代替用户确认调试或修改系统安全设置。

## 📥 下载

**当前版本：v2.9.2**

[点击下载星笺 Windows x64 便携版](https://github.com/n1kovo201/projects/releases/download/stardesk-v2.9.2/StarDesk-2.9.2-Portable-Windows-x64.zip)

[查看历史版本](https://github.com/n1kovo201/projects/releases?q=stardesk)

## ✨ 功能特色

- 自定义 Codex 背景壁纸
- 根据壁纸自动提取配色
- 支持深色、浅色主题
- 自定义界面透明度与阅读遮罩
- 内置多套精选主题
- 支持桌面快捷方式及图标联动
- 自动检查更新
- 支持轻量化原目录更新
- 保留个人主题及已保存设置

## 🖼️ 内置主题

- 星夜
- 杏花
- 松月流金
- 海风来信

## 🚀 使用方法

1. 下载 Windows x64 便携版 ZIP。
2. 完整解压到独立的本地可写文件夹。
3. 双击 Open.cmd 打开星笺。
4. 选择喜欢的主题或导入自己的壁纸。
5. 保存工作并正常退出 Codex。
6. 点击启动隔离测试。
7. 等待客户端加载完成后点击应用主题。

无需额外安装 Python。

## 🔄 自动更新

启动星笺管理器时会自动检查新版本，
也可以手动点击“检查更新”。

确认更新后，程序会自动下载、校验并重启管理器。

从 2.9.2 开始，后续兼容版本优先采用轻量化更新，
仅替换发生变化的程序文件，保留原有主题和设置。

运行环境或内置资源发生变化时可能需要完整更新。

## ⚙️ 系统要求

- Windows x64
- 兼容的 Microsoft Store 版本 Codex
- 自动更新需要能够访问 GitHub

## ⚠️ 注意事项

- 请勿直接在压缩包内运行。
- 建议使用固定的安装目录。
- 更新前请保存未完成的修改。
- 隔离测试会开启本机调试端口，
  其他本机程序可能访问该窗口。
- 请勿在测试窗口输入敏感信息。
- 使用结束后完全退出测试客户端以关闭调试端口。

## 声明

本项目为非官方第三方个性化工具，
与 OpenAI 无隶属关系。

仅用于个人学习与界面个性化研究。

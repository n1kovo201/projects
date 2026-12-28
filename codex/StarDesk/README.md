# 星笺 StarDesk

Windows x64 上的非官方 Codex 主题管理器。支持壁纸取色、主题预览、图标和混合模式。

[下载 2.9.0 便携版](https://github.com/n1kovo201/projects/releases/download/stardesk-v2.9.0/StarDesk-2.9.0-Portable-Windows-x64.zip) · [版本记录](https://github.com/n1kovo201/projects/releases?q=stardesk)

完整解压到独立的本地可写文件夹，双击 `Open.cmd`。无需安装 Python。仅预览或复制配色时无需启动 Codex。使用壁纸需要兼容的 Windows x64 商店版 Codex。

使用隔离测试前请保存工作并正常退出 Codex。隔离模式会启用本机调试端口，其他本机进程可能访问窗口。请勿输入敏感信息，使用后完全退出测试客户端。仅关闭星笺不会关闭端口。

## 更新

2.8.2 和更早版本需手动下载一次。保留旧目录，关闭管理器后，将旧版的 `library` 复制合并进新目录即可迁移主题和设置。已有桌面快捷方式的用户请保持原安装路径。

从 2.9.0 便携版开始，打开管理器时会后台检查本目录的 `latest.json`。确认后从 GitHub Releases 下载，校验 SHA-256，保留主题库与旧版本备份。断网可继续使用。请勿分享用过的目录或备份。

仅更新星笺，不修改 Codex 安装文件。若新版 Codex 界面有变化，仍需等待适配版本。
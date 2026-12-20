# AgentWatch

macOS 菜单栏小程序，在本机监控 AI 编程智能体（Claude Code、Codex、Cursor 等）做了什么：运行的命令、读写的文件、联网，发现危险操作就提醒。所有数据只留在本机。

这个仓库只放安装包，App 里的"检查更新"也从这里下载新版本。

## 安装

1. 在 [Releases](https://github.com/seata-safe/agentwatch-releases/releases/latest) 下载 `AgentWatch-<版本>.dmg`
2. 打开 DMG，把 AgentWatch 拖到"应用程序"
3. 第一次打开会被 macOS 拦下：双击 DMG 里的"打开安全设置"，点"仍要打开"

要求：M 系列芯片的 Mac，macOS 13 或更新版本。

## 更新

0.1.2 起，菜单里有"检查更新…"，有新版本时点一下就会下载、替换并重启。

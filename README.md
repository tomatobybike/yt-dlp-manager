# yt-dlp-manager

`yt-dlp-manager`（`ydm`）是一个本地 yt-dlp 下载历史管理工具。它不替换 yt-dlp，也不改变下载习惯：继续直接执行 `yt-dlp URL`，完成的下载会自动记录到 SQLite，并通过 yt-dlp 原生 Archive 防止重复下载。

- 项目主页：https://tomatobybike.github.io/yt-dlp-manager/
- npm：https://www.npmjs.com/package/yt-dlp-manager
- 问题反馈：https://github.com/tomatobybike/yt-dlp-manager/issues

## 功能特性

- 原生优先：自动捕获 `yt-dlp` 完成事件，无需包装命令
- SQLite 历史：搜索、筛选、统计、文件校验，并支持标签管理
- Archive 去重：使用 yt-dlp 原生 `--download-archive`
- 本地 Web 控制台：Material UI 仪表盘，仅监听本机
- 中英双语：CLI、Web 控制台、API 错误提示与文档
- 更新提示：每天最多检查一次 npm 新版本，静默、不阻塞

## 快速开始

```bash
npm install -g yt-dlp-manager
ydm init
ydm init --inject-config
ydm web
```

需要 Node.js 22 或更高版本。完整命令、配置与 API 文档见 [npm 包 README](https://www.npmjs.com/package/yt-dlp-manager)。

## 关于本仓库

本仓库用于承载 `yt-dlp-manager` 的 GitHub Pages 站点。对外发布的静态文件位于 `gh-pages` 分支；`main` 分支仅用于仓库说明。

源码与 npm 发布入口位于私有仓 `yt-dlp-manager-npm`，站点源码位于私有仓 `yt-dlp-manager-web`。

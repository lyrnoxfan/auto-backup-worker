<div align="center">

# auto-backup-worker

**每天自动把 AstroPages 与 Blog-APK 仓库快照备份到 WebDAV 的 Cloudflare Worker**

![Language](https://img.shields.io/badge/language-JavaScript-f7df1e?logo=javascript&logoColor=black)
![Platform](https://img.shields.io/badge/platform-Cloudflare%20Workers-f38020?logo=cloudflare&logoColor=white)
![Runtime](https://img.shields.io/badge/runtime-wrangler-3c3c3c)
![Schedule](https://img.shields.io/badge/schedule-daily%2002%3A00%20(UTC%2B8)-2ea44f)

</div>

## 简介

`auto-backup-worker` 是一个部署在 Cloudflare Workers 上的轻量备份机器人。它按 cron 定时把 `AstroPages`（网站）与 `Blog-APK`（App）两个私有仓库的 HEAD 快照打包为 `tar.gz`，通过 WebDAV 流式上传到自建存储，并按份数轮转清理旧备份。整个流程在 Worker 内完成，无需服务器与落地磁盘。

> 仓库另附一条基于 GitHub Actions 的完整历史备份流水线（`git bundle`），适合需要保留全部提交、分支与标签的场景，详见下文。

## ✨ 功能特性

- **定时自动备份**：Cloudflare Cron 每天 02:00（北京时间，UTC+8）触发，无需人工干预。
- **快照打包上传**：拉取仓库 tarball，压缩为 `<repo>-YYYYMMDD.tar.gz` 后 PUT 到 WebDAV。
- **流式转发**：GitHub → WebDAV 边下边传，不在 Worker 内存或磁盘落盘，节省资源。
- **份数轮转**：通过 WebDAV `PROPFIND` 列出历史备份，每个仓库仅保留最近 `KEEP` 份（默认 4）。
- **手动触发**：访问 `/run?key=<TRIGGER_KEY>` 可立即执行一次备份并返回 JSON 结果。
- **按仓库容错**：单个仓库失败不影响另一个，错误在结果中按仓库记录。
- **完整历史备份（可选）**：`.github/workflows/backup.yml` 用 `git bundle --all` 备份完整 git 历史并以 gzip 上传，只增不删。

## 🧱 技术栈与架构

- **运行时**：Cloudflare Workers（ES Module，`export default { scheduled, fetch }`）
- **语言 / 工具**：JavaScript、Wrangler、Python（`deploy_worker.py` 走 Cloudflare API 部署）
- **外部依赖**：GitHub REST API（tarball 下载）、WebDAV（PUT / PROPFIND / DELETE）

```
Cloudflare Cron（0 18 * * * UTC = 02:00 北京时间）
        │  scheduled()
        ▼
GitHub API  ──►  tarball（HEAD 快照）
        │  流式转发，不落盘
        ▼
WebDAV PUT  https://p.lyrnox.com/dav/<repo>-YYYYMMDD.tar.gz
        │
        └─ PROPFIND 列旧备份 ──► 每仓库保留最近 KEEP 份
```

## 🚀 快速开始

前置：已安装 Node.js，并具备一个 Cloudflare 账号与可用的 WebDAV 凭据。

```bash
# 1) 安装 Wrangler
npm install -g wrangler

# 2) 登录 Cloudflare（或改用 CLOUDFLARE_API_TOKEN 环境变量）
wrangler login

# 3) 配置普通变量：编辑 wrangler.toml 的 [vars]
#    WEBDAV_USER = "your-user"
#    KEEP        = "4"

# 4) 写入密钥（敏感信息不要写进配置文件）
wrangler secret put GITHUB_TOKEN   # 具备两个仓库 contents:read 权限的 token
wrangler secret put WEBDAV_PASS    # WebDAV 密码
wrangler secret put TRIGGER_KEY    # 可选：手动触发口令

# 5) 部署
wrangler deploy
```

部署后：

- 定时任务每天 02:00（北京时间）自动运行。
- 手动测试：`curl "https://<worker>.<your-subdomain>.workers.dev/run?key=<TRIGGER_KEY>"`
- 也可用脚本部署：`python3 deploy_worker.py <account_id> auto-backup src/index.js`

使用 GitHub Actions 完整历史备份时，在仓库 `Settings → Secrets and variables → Actions` 配置 `BACKUP_PAT`、`WEBDAV_USER`、`WEBDAV_PASS`，随后在 Actions 页面手动 `Run workflow` 验证；默认每天 00:00 / 12:00（北京时间）运行。

## 📂 目录结构

```
auto-backup-worker/
├── src/index.js            # Cloudflare Worker 主逻辑（备份、上传、轮转）
├── wrangler.toml           # Worker 名称、入口、cron 与普通变量
├── deploy_worker.py        # 通过 Cloudflare API 部署 Worker 的脚本
├── .github/workflows/
│   └── backup.yml          # GitHub Actions：完整 git 历史 bundle 备份
└── README.md
```

## 📄 许可与致谢

本仓库当前未附带 `LICENSE` 许可证文件，版权归仓库作者所有；如需对外开源分发，请自行补充合适的许可证。感谢 Cloudflare Workers、Wrangler、GitHub Actions 与 WebDAV 生态提供的稳定基础设施。

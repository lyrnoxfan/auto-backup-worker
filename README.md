# auto-backup-worker

每天 00:00 和 12:00（北京时间）自动把两个私有仓库的**完整 git 历史**
打成 `git bundle`（再包一层 gzip），上传到 `https://p.lyrnox.com/dav/backups/`
（单独文件夹，根目录不放备份文件）。
旧备份**永不删除**，只增不减。

- 仓库：`xxxooooxxx/AstroPages`（网站）、`xxxooooxxx/Blog-APK`（App）
- 文件名：`AstroPages-20261004-1200.bundle.gz`、`Blog-APK-20261004-0000.bundle.gz`
- 方式：GitHub Actions 里 `git clone` 完整历史 → `git bundle create --all`
  → `gzip` → `curl` PUT 到 WebDAV。恢复时 `gunzip` 再 `git clone <file>.bundle`。
- 包 gzip 的原因：p.lyrnox.com 的 WebDAV PUT 会被转到图床的 HuggingFace
  上传通道，HF 对小二进制文件可能误判为文本走直接提交然后拒收；
  `.gz` 能稳定走 LFS 通道（2026-10-04 实测）。

## 架构

```
GitHub Actions（每天 00:00 / 12:00 北京时间，cron）
   │ checkout 完整历史 → git bundle → gzip → curl PUT
   ▼
https://p.lyrnox.com/dav/backups/<repo>-YYYYMMDD-HHMM.bundle.gz
```

为什么不用 Cloudflare Worker：
Worker 里跑不了 git，只能下 HEAD 快照（旧方案 `tar.gz`）。
要备份完整历史，必须在 Actions runner 里 `git clone`，
所以下载/打包/上传全部挪到 Actions 里做。

`src/index.js` 里的旧 Worker（HEAD 快照 + 只保留 4 份）已不再被触发，
留着备用，不用管；也可以在 Cloudflare Dashboard 里删掉 `auto-backup`。

## 必需的 Secrets（GitHub 仓库）

仓库页面 → Settings → Secrets and variables → Actions →
New repository secret：

| 名称 | 说明 |
|---|---|
| `BACKUP_PAT` | classic PAT，scope 勾 `repo`，用来 clone 两个私有仓库（`GITHUB_TOKEN` 跨不了仓库） |
| `WEBDAV_USER` | `p.lyrnox.com/dav` 的账号 |
| `WEBDAV_PASS` | `p.lyrnox.com/dav` 的密码 |

## 定时 workflow（需用 PAT 推送）

`.github/workflows/backup.yml` 因为 OAuth token 缺 `workflow` 权限，
用命令行推不上去，需要 classic PAT（scope 勾 `repo` + `workflow`）：

```bash
cd ~/workspace/auto-backup-worker
git push  # 用 PAT 做密码，或 GH_TOKEN=xxx git push
```

之后每天 00:00 / 12:00（北京时间）自动跑。
想立刻验证：Actions 页面 → repo-backup → Run workflow 手动跑一次，
看日志输出，并去 `https://p.lyrnox.com/dav/backups/` 确认 `.bundle.gz` 文件在。

## 存储增长提醒

AstroPages 的 bundle 约 44MB，一天两次 ≈ 88MB/天 ≈ 32GB/年，
加上 Blog-APK（很小）。按“永不删除”策略，网盘空间会持续增长，
以后空间吃紧了再考虑归档或清理。

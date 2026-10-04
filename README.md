# auto-backup-worker

每天自动把两个私有仓库的 HEAD 快照打包成 `tar.gz`，上传到
`https://p.lyrnox.com/dav/`，每个仓库只保留最近 4 份，旧的自动删除。

- 仓库：`xxxooooxxx/AstroPages`（网站）、`xxxooooxxx/Blog-APK`（App）
- 文件名：`AstroPages-20261004.tar.gz`、`Blog-APK-20261004.tar.gz`
- 方式：GitHub tarball API → Worker 流式转发 PUT 到 WebDAV，不在任何地方落盘

注意：这是 HEAD 快照备份（代码+文件），不是完整 git 历史。
完整历史的 `git bundle` 仍需在本地手动做。

## 架构

```
GitHub Actions（每天 02:00 北京时间，cron）
   │ curl /run?key=TRIGGER_KEY
   ▼
Cloudflare Worker: auto-backup（真正干活：下载→上传→清理旧备份）
   ▼
https://p.lyrnox.com/dav/<repo>-YYYYMMDD.tar.gz
```

为什么不用 Worker 自带的 cron trigger：
账号是 Workers 免费版，cron trigger 名额（5 个）已用满，
所以定时改由 GitHub Actions 触发，Worker 只负责执行。
以后升级到 Workers Paid 的话，把 `wrangler.toml` 里的 `[triggers]` 配上、
重新 `wrangler deploy` 即可切回 Worker 原生 cron。

## 必需的 Secrets

### 1. Cloudflare Worker 的 Secrets

Cloudflare Dashboard → Workers & Pages → auto-backup →
Settings → Variables and Secrets → Add secret：

| 名称 | 说明 |
|---|---|
| `GITHUB_TOKEN` | fine-grained PAT：https://github.com/settings/tokens?type=beta 新建，只勾选 `AstroPages` 和 `Blog-APK` 两个仓库，权限给 **Contents: Read-only** |
| `WEBDAV_PASS` | `p.lyrnox.com/dav` 的密码（账号 `lyrnox` 已在 vars 里配好） |
| `TRIGGER_KEY` | 手动触发/定时触发用的口令，自己定一串随机字符 |

普通变量（部署时已配好，不用动）：`WEBDAV_USER=lyrnox`、`KEEP=4`

### 2. GitHub 仓库的 Secret

仓库页面 → Settings → Secrets and variables → Actions →
New repository secret：

| 名称 | 值 |
|---|---|
| `TRIGGER_KEY` | 和上面 Worker 里设置的 **同一个值** |

## 定时 workflow（需在网页手动创建）

`.github/workflows/daily-backup.yml` 因为 OAuth token 缺 `workflow`
权限，无法用命令行推送，请在仓库网页手动创建：

1. 仓库页面 → Add file → Create new file
2. 文件名填 `.github/workflows/daily-backup.yml`
3. 内容见本仓库 `.github/workflows/daily-backup.yml`（已放在同名路径下备查）
4. Commit changes

之后每天 02:00（北京时间）自动跑。想立刻验证：
Actions 页面 → daily-backup → Run workflow 手动跑一次，看日志输出。

## 手动触发 Worker（不用等定时）

```
https://auto-backup.lyrnox.workers.dev/run?key=TRIGGER_KEY
```

返回 JSON，包含每个仓库的上传结果和清理掉的旧文件。
定时任务的执行情况也可以在 Dashboard → auto-backup → Logs 里看
（`backup done {...}` / `backup failed ...`）。

## 本地重新部署 Worker

```bash
python3 deploy_worker.py <account_id> auto-backup src/index.js
```

用的是账号上已连接的 Cloudflare 凭证，不需要在本地配 token。

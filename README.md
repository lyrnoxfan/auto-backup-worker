# auto-backup-worker

Cloudflare Worker，每天北京时间 02:00 自动把两个私有仓库的 HEAD 快照
打包成 `tar.gz`，上传到 `https://p.lyrnox.com/dav/`，每个仓库只保留最近 4 份。

- 仓库：`xxxooooxxx/AstroPages`（网站）、`xxxooooxxx/Blog-APK`（App）
- 文件名：`AstroPages-20261004.tar.gz`、`Blog-APK-20261004.tar.gz`
- 方式：GitHub tarball API → 流式转发 PUT 到 WebDAV，不在 Worker 落盘
- 旧备份：每次跑完按日期清理，只留最近 4 份

注意：这是 HEAD 快照备份（代码+文件），不是完整 git 历史。
完整历史的 `git bundle` 仍需在本地手动做。

## 必需的 Secrets

在 Cloudflare Dashboard → Workers & Pages → auto-backup → Settings →
Variables and Secrets 里添加（Add secret）：

| 名称 | 说明 |
|---|---|
| `GITHUB_TOKEN` | fine-grained PAT，只需要 `AstroPages` 和 `Blog-APK` 的 **Contents: Read-only** 权限。在 https://github.com/settings/tokens?type=beta 创建 |
| `WEBDAV_PASS` | `p.lyrnox.com/dav` 的密码（账号是 `lyrnox`，已在 vars 里配好） |
| `TRIGGER_KEY` | 可选。手动触发用的口令，随便设一串随机字符 |

普通变量（已在代码/wrangler.toml 里配好，不用动）：
`WEBDAV_USER=lyrnox`、`KEEP=4`

## 手动触发一次

```
https://auto-backup.<你的子域名>.workers.dev/run?key=TRIGGER_KEY
```

返回 JSON，包含每个仓库的上传结果和清理掉的旧文件。
cron 的执行情况也可以在 Dashboard → auto-backup → Logs 里看
（`backup done {...}` / `backup failed ...`）。

## 本地重新部署

```bash
npx wrangler deploy
```

cron 配置在 `wrangler.toml` 的 `[triggers]` 里。

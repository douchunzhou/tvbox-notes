# 闲鱼监控（ai-goofish-monitor）

在 oect 上用 Docker 跑 [Usagi-org/ai-goofish-monitor](https://github.com/Usagi-org/ai-goofish-monitor)：
Playwright + Chromium 抓闲鱼搜索结果，AI 过滤，Web UI 管理任务与通知。

## 部署位置

| 项 | 值 |
|---|---|
| 设备目录 | `/mnt/data_sda1/services/xianyu/app`（git clone 的仓库） |
| 访问地址 | `http://192.168.31.2:8000`（仅局域网） |
| 镜像 | `ghcr.io/usagi-org/ai-goofish:latest`（**amd64 + arm64 双架构**，已核实） |
| 容器名 | `ai-goofish-monitor-app` |
| 内存上限 | `mem_limit: 1500m`（Chromium 比较吃内存，RK3566/4G 必须限） |
| 账号态 | `state/` 目录（扫码登录后保存的 cookie/登录态） |

## 关键配置（`app/.env`，**只在设备上，不进仓库**）

| 变量 | 说明 |
|---|---|
| `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_MODEL_NAME` | AI 筛选用的**视觉模型**（需支持图片）。不填则没有 AI 分析，只能纯抓取 |
| `WEB_USERNAME` / `WEB_PASSWORD` | Web UI 登录密码（**别用默认 admin123**） |
| `SERVER_PORT` | 默认 8000 |
| `RUN_HEADLESS` | Docker 部署必须 `true` |

## 常用命令

```sh
cd /mnt/data_sda1/services/xianyu/app
docker compose ps
docker compose logs -f app
docker compose pull && docker compose up -d    # 升级
docker compose down                            # 停止
```

## 首次使用

1. 浏览器打开 `http://192.168.31.2:8000`，用 `.env` 里的账号密码登录
2. 「账号管理」→ 扫码登录闲鱼（手机闲鱼扫一次，登录态存 `state/`）
3. 「任务管理」→ 新建监控任务：关键词、价格区间、地区、是否包邮、Cron 频率
4. 通知：支持 ntfy / Bark / 企业微信 / Telegram / Webhook

## 注意

- **风控风险**：自动化访问闲鱼有被限流/封号的可能，建议用**小号**、降低频率、别开秒拍
- ARM64 上 Chromium 首次启动较慢（30~60 秒），属正常
- 抓取失败先看 `logs/` 与 `docker compose logs`，常见原因是登录态过期（重新扫码）
- 与 HA/nanobot 共享 4G 内存：如果内存吃紧，先 `docker compose stop` 暂停它

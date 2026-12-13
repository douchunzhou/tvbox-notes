# tvbox-hub — TVBox 接口中转站

把 TVBox 接口放 oect 上，电视里填**内网固定地址**，换源只改 oect，不用碰电视。

## 地址（三档 + 镜像是分开的）

| 档位 | 地址 | 本站点 | 特点 |
|---|---|---|---|
| **精播版**（推荐） | `http://192.168.31.2/tvbox/config-quality.json` | 25 | 只保留**今天实测能连**的站点，不加载 jar，进得去、点得开 |
| **轻量版** | `http://192.168.31.2/tvbox/config-lite.json` | 81 | 全部是不依赖 jar 的独立接口，启动最快 |
| **全量版** | `http://192.168.31.2/tvbox/config.json` | 576 | 站点最多，含 439 个需要 jar 的站点，老盒子可能慢 |
| 镜像（直播强） | `http://192.168.31.2/tvbox/inliang.json` | 126 | Inliang 原版，10 个直播分组带测速排序 |
| 状态页 | `http://192.168.31.2/tvbox/status.html` | — | 中文，5 分钟自刷新 |
| 健康报告 | `http://192.168.31.2/tvbox/health.json` | — | 机器可读：三档站点数、体检结果、源状态 |

> 家里人用就填**精播版**。站点少但都是活着的，比"592 个里一半打不开"体验好得多。

## 上游源（1 主 + 7 补）

| 源 | 贡献 |
|---|---|
| Lightconer/tvbox-ysc-config（主） | 551 站点（决定 spider） |
| Inliang/tvbox | +38 站点、9 直播 |
| longge83/tvbox-merged 极速版 | +6 站点、22 直播、15 解析 |
| hebijunge/tvbox-config 全量 | +7 站点 |
| jiusanzhou/tvbox | +6 站点、9 直播、3 解析 |
| TVboxorg/Tvbox 官方 | +2 站点、15 直播、10 解析 |
| fswws/tvbox-source | +10 直播 |
| gaotianliuyun/gao 0821 | +2 站点、15 直播、1 解析 |

> 除主源外全部走 `!http-only`：只吃独立 http 站点，不碰别人的 jar。
> 结果是 **575 站点 / 101 直播分组 / 114 解析**——直播分组偏多，需要的话可以裁。

## 每天做什么

```
04:10  cron 触发 sync.py
  ├─ 拉 sources.txt（主源，合并）+ 补源（!http-only 前缀，只取 http 站点）
  ├─ 黑名单过滤（blocklist.txt）
  ├─ 体检：所有 http 站点并发探测（10 线程，约 26s）
  │     第一层 状态码：可连 / 失效 / 连不上 / 超时
  │     第二层 内容：读 4KB 响应，分 cms / js / html / empty…
  │     只有 cms + js 算「可用」→ 才进精播档
  │     结果写入 health.json（含各分类计数）
  ├─ 用体检结果剔除补源死链（超时保留，宁留勿杀）
  ├─ 生成三档：全量 / 轻量（http-only）/ 精品（2xx·3xx 且按响应速度排序）
  ├─ 镜像 mirrors.txt（含 spider jar 本地化）
  └─ 写 status.html + health.json
```

## 文件说明

| 文件 | 作用 |
|---|---|
| `sources.txt` | 合并源（一行一个 URL；`!http-only` 前缀=只取独立 http 站点） |
| `mirrors.txt` | 镜像源（`<文件名> <URL>`，原样落地不合并） |
| `blocklist.txt` | **黑名单**：站点名 / key / 域名片段，命中即剔除 |
| `sync.py` | 全流程脚本（`--dry-run` 只测不写，`--no-check` 跳过体检） |
| `config.json` / `config-lite.json` / `config-quality.json` | 三档产物（自动生成） |
| `health.json` | 机器可读健康报告（供其他工具/页面消费） |
| `status.html` | 中文状态页（霓虹深色仪表盘，含 3 步教程） |
| `*.png` | 镜像下载的 spider jar |

## 黑名单怎么用

```
# blocklist.txt
某某采集站          ← 站点名完全匹配
abcdef1234567890     ← key 完全匹配
ad.example.com       ← api 里包含这个片段就剔
```

改完跑一次 `python3 sync.py` 生效；命中记录在 `health.json → blocked`。

## 日常操作

```sh
cd /mnt/data_sda1/services/tvbox
python3 sync.py              # 完整同步（含体检，约 30s）
python3 sync.py --no-check   # 跳过体检（不剔死链、不动精播档，仅应急）
python3 sync.py --dry-run    # 只跑不写
tail -30 sync.log
```

## 排错

- 电视打不开 → 浏览器开 `status.html`，看顶部状态灯与「今日可连」
- 站点能进但播放失败 → 该站本身挂了（尤其全量档里的 csp 站点），换精播档试
- spider 404 → 确认状态页/health.json 里 spider 是**内网地址**且能打开
- 某站天天失效 → 加进 `blocklist.txt`

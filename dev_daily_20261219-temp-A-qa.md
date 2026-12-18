# 开发者日报 A 轨 QA — 2026-12-19

- 产物：`reports/dev-daily/2026-12-19-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261219.py`
- 校验时间：2026-12-19

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全（title/content/quote/source/url/category/lang/published/uid） | 15/15 通过 |
| uid 唯一 | 15/15 唯一，且全部等于 `uuid5(NAMESPACE_URL, url)` |
| 与近 3 天 CDN/临时稿 URL 重叠 | 0（比对池 90 条） |
| URL 实测 HTTP 状态 | 15/15 为 200 |
| title ≤30 字 | 15/15 通过（最长 26） |
| content 80–200 字 | 15/15 通过（最短 127，最长 197） |
| quote 15–30 字 | 15/15 通过（最短 15，最长 18） |
| url 均来自 raw + source 与 raw 一致 | 15/15 通过 |
| category=dev / lang=zh / published=2026-12-19 | 15/15 通过 |

URL 检测方式：`curl -s -o /dev/null -L -m 15 -A "<桌面版 Chrome UA>" -w "%{http_code}" <url>`，15 秒超时，跟随重定向。

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| V2EX Share | 3 |
| 博客园 Cnblogs | 3 |
| Dev.to | 2 |
| GitHub Trending Daily | 2 |
| 合计 | 15 |

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | GPT-Live-1.2 支持全双工视频 | https://openai.com/index/introducing-gpt-live-1-2/ |
| 2 | HN Front Page | 200 | Contabo 被黑 33 天才通知用户 | https://chalmovsky.com/posts/contabo |
| 3 | HN Front Page | 200 | 5 美元 ESP32-S3 跑通 4G LTE | https://github.com/jonathanmuller/NoModem |
| 4 | HN Front Page | 200 | AI 基准测试的谎言与作弊 | https://hamel.dev/blog/posts/benchmarks/ |
| 5 | HN Front Page | 200 | Relic-Y2K：知识停在 1999 年 | https://www.gr.inc/releases/relic |
| 6 | V2EX Share | 200 | HaroMemory：单文件 SQLite 记忆引擎 | https://www.v2ex.com/t/1265833#reply0 |
| 7 | V2EX Share | 200 | 有人用 GPT 6.3 写了个手机 OS | https://www.v2ex.com/t/1265693#reply50 |
| 8 | V2EX Share | 200 | 浏览器本地跑的视频去水印工具 | https://www.v2ex.com/t/1265786#reply2 |
| 9 | 博客园 Cnblogs | 200 | PlatON 被增发 90 亿枚 LAT | https://www.cnblogs.com/ACaiGarden/p/24017374 |
| 10 | 博客园 Cnblogs | 200 | Tauri 隐藏窗口内存降到 1.8MB | https://www.cnblogs.com/ucfar/p/24013822 |
| 11 | 博客园 Cnblogs | 200 | AI 提交涨 240%，发布只涨 30% | https://www.cnblogs.com/codigger/p/24010621 |
| 12 | Dev.to | 200 | MCP 网关放行五次错误读取 | https://dev.to/danieloza/my-mcp-gateway-allowed-five-wrong-reads-a-retry-couldnt-fix-them-2jg |
| 13 | Dev.to | 200 | 一次刷新建 48 个缓存快照 | https://dev.to/ddxkalin/we-built-48-cache-snapshots-to-save-one-a-tanstack-query-case-study-16o8 |
| 14 | GitHub Trending Daily | 200 | superpowers：Agent 开发方法论 | https://github.com/obra/superpowers |
| 15 | GitHub Trending Daily | 200 | anarlog：本地优先会议笔记 | https://github.com/fastrepl/anarlog |

## 取舍说明

- 今日 raw 抓取 192 条（V2EX Tech/Share 各 50、HN Show HN 30、HN Front 20、博客园 20、Dev.to 12、GitHub Trending 10；OSChina 0，HN Show HN 原源 502 走 Algolia 兜底）。
- HN 选 5 条：GPT-Live-1.2 全双工视频、Contabo 33 天延迟通报、NoModem 用 ESP32 跑 LTE、AI 基准作弊复现、Relic-Y2K 知识截止 1999。
- GitHub Trending 剔除近 3 天已发的 `openai/plugins`、`google-gemini/gemini-skills`，选 obra/superpowers 与 anarlog，均为当日活跃仓库。
- V2EX 只选 Share 3 条：HaroMemory、Velox OS、VideoUnmark；V2EX Tech 当前流内多为 11 月旧帖，未选。
- 博客园 3 条均为当日实测/复盘：PlatON 增发漏洞、Tauri 多窗口挂起 143MB→1.8MB、NBER 论文提交/发布剪刀差。
- Dev.to 2 条偏工程事故复盘：MCP 网关放行错误读取、TanStack Query 缓存快照优化。

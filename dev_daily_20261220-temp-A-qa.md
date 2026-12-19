# 开发者日报 A 轨 QA — 2026-12-20

- 产物：`reports/dev-daily/2026-12-20-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261220.py`
- 校验时间：2026-12-20

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全（title/content/quote/source/url/category/lang/published/uid） | 15/15 通过 |
| uid 唯一 | 15/15 唯一，且全部等于 `uuid5(NAMESPACE_URL, url)` |
| 与近 3 天 CDN/临时稿 URL 重叠 | 0（比对池 89 条） |
| URL 实测 HTTP 状态 | 15/15 为 200 |
| title ≤30 字 | 15/15 通过（最长 29） |
| content 80–200 字 | 15/15 通过（最短 115，最长 192） |
| quote 15–30 字 | 15/15 通过（最短 15，最长 20） |
| url 均来自 raw + source 与 raw 一致 | 15/15 通过 |
| category=dev / lang=zh / published=2026-12-20 | 15/15 通过 |

URL 检测方式：`curl -s -o /dev/null -L -m 15 -A "<桌面版 Chrome UA>" -w "%{http_code}" <url>`，15 秒超时，跟随重定向。

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| V2EX Share | 3 |
| GitHub Trending Daily | 3 |
| 博客园 Cnblogs | 2 |
| Dev.to | 2 |
| 合计 | 15 |

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | CockroachDB 新版源码不再公开 | https://www.cockroachlabs.com/blog/source-code-protection/ |
| 2 | HN Front Page | 200 | Redis 确认 GitHub 构建链被入侵 | https://knoxcall.com/blog/article/redis-github-breach-package-signing-key |
| 3 | HN Front Page | 200 | GitLab.com 支持后量子 SSH 密钥 | https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/ |
| 4 | HN Front Page | 200 | 一张 3090 跑 95B，108 tok/s | https://github.com/V3sr/chonk.cpp |
| 5 | HN Front Page | 200 | Gemini Helium 发布，Token 省四成 | https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ |
| 6 | V2EX Share | 200 | 把 0.8B 模型压到香农极限 | https://www.v2ex.com/t/1265763#reply0 |
| 7 | V2EX Share | 200 | 对标 Rattle：极简语言 Dopant | https://www.v2ex.com/t/1265881#reply3 |
| 8 | V2EX Share | 200 | NativeWarden：原生 Bitwarden 客户端 | https://www.v2ex.com/t/1265858#reply36 |
| 9 | 博客园 Cnblogs | 200 | 独立看门狗与窗口看门狗怎么喂 | https://www.cnblogs.com/zw-awa/p/24023655 |
| 10 | 博客园 Cnblogs | 200 | MQTT 通配符：三条反直觉规则 | https://www.cnblogs.com/hugogoos/p/23960751 |
| 11 | Dev.to | 200 | 从源码编译 Rattle：5 小时 13 分 | https://dev.to/geekcoding101/building-anthropics-rattle-from-source-real-time-memory-and-cost-4l2 |
| 12 | Dev.to | 200 | 自建 n8n 的三种生产翻车 | https://dev.to/richardgrowth/3-production-failure-modes-in-self-hosted-n8n-and-how-to-fix-them-without-community-nodes-2kjf |
| 13 | GitHub Trending Daily | 200 | antirez 新作：DeepSeek 4 本地引擎 | https://github.com/antirez/ds4 |
| 14 | GitHub Trending Daily | 200 | 谷歌开源 GNM 头部 3D 参数模型 | https://github.com/google/GNM |
| 15 | GitHub Trending Daily | 200 | 35 万星的工程师 Skills 仓库 | https://github.com/mattpocock/skills |

## 取舍说明

- 今日 raw 抓取 192 条（V2EX Tech/Share 各 50、HN Show HN 30、HN Front 20、博客园 20、Dev.to 12、GitHub Trending 10；OSChina 0，HN Show HN 原源 502 走 Algolia 兜底）。
- HN 选 5 条，都是当日高分且有信息量的：CockroachDB 新版转闭源（417 分）、Redis 承认 GitHub 构建链被入侵（329 分）、GitLab.com 支持后量子 SSH（226 分）、chonk.cpp 单卡 3090 跑 95B（376 分）、Gemini Helium 发布（772 分）。
- 同日高热但未选的 HN 条目：Anna's Archive Torrent Swarm Triage（1362 分，偏版权争议）、GTA VI 在 Linux 跑 30fps（617 分，偏游戏）、Muse Glimmer 1.5（673 分，与 Helium 同为模型发布，避免同日两条）、Bongo Cat（365 分，非开发向）。
- GitHub Trending 剔除昨日已用的 `fastrepl/anarlog`，选 antirez/ds4（24.8k 星）、google/GNM（2.6k 星）、mattpocock/skills（35 万星），均为当日活跃仓库。
- V2EX 只选 Share 3 条：压缩极限算法、Dopant 语言、NativeWarden；V2EX Tech 当前流内多为 11 月旧帖，未选。Share 里另有「监控 AI 额度重置」类小工具，信息密度不足。
- 博客园 2 条均为当日实测型长文：EMQX + MQTTnet 通配符 12 组用例、IWDG/WWDG 对比。
- Dev.to 2 条：Rattle 从源码构建的完整耗材记录（5h13m、$0.44/h）、自建 n8n 三种生产失败模式（含 curl 复现）。
- 备选未用：博客园《能从太阳表面连续缩放到本星系群的三维地图》（Rust + egui + WebGPU，适合 B 轨整稿）。

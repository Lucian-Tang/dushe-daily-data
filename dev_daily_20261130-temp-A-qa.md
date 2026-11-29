# QA 报告 · 开发者日报 A 轨 2026-11-30

- 条数：15（要求 12–15）
- uid 唯一：15/15 ✅（uuid5，按 URL 规范化生成）
- 近 3 天 CDN URL 重叠：0 条 ✅（比对 15 个历史文件共 86 个 URL）
- 批内 URL 重复：0 ✅
- 字段齐全（title/content/quote/source/url/category/lang/published/uid）：✅
- content 长度（含空格，Python `len()` 实测）：161–200，均值 180.6 ✅（全部 80–200）
- quote 长度（含空格实测）：15–24 ✅（全部 15–30）
- title 长度：最长 35 ✅（≤40）
- published：全部 2026-11-30 ✅
- 语言：{'en': 7, 'zh': 8}
- 来源分布：{'HN Front Page': 4, 'V2EX Share': 4, '博客园 Cnblogs': 3, 'HN Show HN': 2, 'GitHub Trending Daily': 1, 'Dev.to': 1}
- 分类分布：{'ai': 5, 'devops': 2, 'mobile': 2, 'backend': 2, 'opensource': 1, 'tool': 1, 'compiler': 1, 'security': 1}

## URL 可用性

| # | 状态 | 来源 | URL |
|---|---|---|---|
| 1 | 200 | HN Front Page | https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias |
| 2 | 200 | HN Front Page | https://github.com/google-antigravity/antigravity-cli/issues/1890 |
| 3 | 200 | HN Front Page | https://github.com/pocketbase/pocketbase/issues/7872 |
| 4 | 200 | HN Front Page | https://adamgreenough.net/blog/wordpress-php-versions/ |
| 5 | 200 | HN Show HN | https://github.com/JustVugg/bunshin |
| 6 | 200 | HN Show HN | https://spawndroid.io/ |
| 7 | 200 | GitHub Trending Daily | https://github.com/firecrawl/firecrawl |
| 8 | 200 | V2EX Share | https://www.v2ex.com/t/1260699#reply4 |
| 9 | 200 | V2EX Share | https://www.v2ex.com/t/1260765#reply0 |
| 10 | 200 | V2EX Share | https://www.v2ex.com/t/1260773#reply3 |
| 11 | 200 | V2EX Share | https://www.v2ex.com/t/1260635#reply8 |
| 12 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/hnzhengfy/p/23793245/JsonSchema |
| 13 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/leikooo/p/23818156 |
| 14 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/Y9931666/p/23817383 |
| 15 | 200 | Dev.to | https://dev.to/jamie_duncan_3738b0805ed5/the-cobra-effect-in-autonomous-software-factories-3i60 |

全部 200，无 403/401 反爬项。

## 去重对比文件

- reports/dev-daily/2026-11-27 ~ 2026-11-29 的 temp-A / temp-B / 成品 JSON
- dushe-daily-data/dev_daily_20261127 ~ 20261129 全部 JSON

合计 15 个文件、86 个历史 URL；本批 15 条按 url（去尾斜杠）精确比对，重叠 0。

## 抓取与选源备注

- `python3 scripts/fetch_dev.py` 实跑产出 `data/raw_dev_20261130.json`，共 182 条：V2EX Tech 50、V2EX Share 50、HN Show HN 20、HN Front Page 20、博客园 20、Dev.to 12、GitHub Trending 10。
- 开源中国 OSChina 返回 0 条（RSS 空）；无超时失败源。
- V2EX Tech 多为旧帖（ID 125xxxx 及更早），本批未选，仅取 V2EX Share 新帖。
- GitHub Trending 10 条中 6 个仓库近 3 天已用，仅 firecrawl 等 4 个可用，选 1。
- Dev.to 当日多为 SEO 软文与越南语营销文，仅选 1 篇有数据支撑的工程复盘。
- 关键条目均抓原文核对数字（Hirundo 496 组对照、Antigravity 4.00×、WordPress 31%/53%、Bunshin 0.1s、Yi 170KB/4600 行、Redis 页表 20MB）。

# QA 报告 · 开发者日报 A 轨 2026-12-02

- 条数：15（要求 12–15）
- uid 唯一：15/15 ✅（uuid5，按 URL 生成）
- 近 3 天 CDN URL 重叠：0 条 ✅（比对 6 个历史文件共 75 个 URL）
- 批内 URL 重复：0 ✅
- 字段齐全（title/content/quote/source/url/category/lang/published/uid）：✅
- content 长度（Python `len()` 实测）：130–196，均值 155.8 ✅（全部 80–200）
- quote 长度：16–26 ✅（全部 15–30）
- title 长度：最长 36 ✅（≤40）
- published：全部 2026-12-02 ✅
- 语言：[('en', 11), ('zh', 4)]
- 来源分布：{'HN Front Page': 7, 'GitHub Trending Daily': 3, 'V2EX Tech': 1, 'V2EX Share': 1, 'Dev.to': 1, '博客园 Cnblogs': 2}
- 分类分布：{'security': 3, 'ai': 5, 'career': 1, 'tool': 2, 'design': 1, 'discussion': 1, 'math': 1, 'ml': 1}

## URL 可用性

| # | 状态 | 来源 | URL |
|---|---|---|---|
| 1 | 200 | HN Front Page | https://cirg.org/statements/1/ |
| 2 | 200 | HN Front Page | https://www.crowdgpt.net/ |
| 3 | 200 | HN Front Page | https://www.hetzner.com/ai/inference-api/ |
| 4 | 200 | HN Front Page | https://lucumr.pocoo.org/2026/11/28/bob/ |
| 5 | 200 | HN Front Page | https://usb2shell.com/ |
| 6 | 200 | HN Front Page | https://blog.cloudflare.com/open-clairic/ |
| 7 | 200 | HN Front Page | https://bel.belfortlabs.com/ |
| 8 | 200 | GitHub Trending Daily | https://github.com/elementalsouls/Claude-BugHunter |
| 9 | 200 | GitHub Trending Daily | https://github.com/cursor/plugins |
| 10 | 200 | GitHub Trending Daily | https://github.com/cathrynlavery/diagram-design |
| 11 | 200 | V2EX Tech | https://www.v2ex.com/t/1257008 |
| 12 | 200 | V2EX Share | https://www.v2ex.com/t/1261361 |
| 13 | 200 | Dev.to | https://dev.to/korayyalcin/agentsmd-is-the-new-readme-thats-a-win-and-a-warning-1g6o |
| 14 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/somefuture/p/23840018 |
| 15 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/choicesages/p/23835706 |

- 说明：15/15 全部返回 200，无 403/401 反爬拦截。
- 注：HN Front Page 今日 hnrss 源超时，已改用 HN Algolia front_page API 补采 30 条，raw 文件已合并（172 条）。

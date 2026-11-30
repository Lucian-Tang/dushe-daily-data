# QA 报告 · 开发者日报 A 轨 2026-12-01

- 条数：15（要求 12–15）
- uid 唯一：15/15 ✅（uuid5，按 URL 规范化生成）
- 近 3 天 CDN URL 重叠：0 条 ✅（比对 9 个历史文件共 85 个 URL）
- 批内 URL 重复：0 ✅
- 字段齐全（title/content/quote/source/url/category/lang/published/uid）：✅
- content 长度（Python `len()` 实测）：127–200，均值 170.2 ✅（全部 80–200）
- quote 长度（含空格实测）：15–24 ✅（全部 15–30）
- title 长度：最长 37 ✅（≤40）
- published：全部 2026-12-01 ✅
- 语言：{'en': 8, 'zh': 7}
- 来源分布：{'HN Front Page': 4, 'GitHub Trending Daily': 3, 'Dev.to': 3, '博客园 Cnblogs': 3, 'V2EX Share': 2}
- 分类分布：{'ai': 6, 'compiler': 1, 'opensource': 1, 'devops': 1, 'tool': 1, 'security': 1, 'frontend': 1, 'backend': 1, 'mobile': 1, 'database': 1}

## URL 可用性

| # | 状态 | 来源 | URL |
|---|---|---|---|
| 1 | 200 | HN Front Page | https://rtfeldman.com/roc-0.1.0 |
| 2 | 200 | HN Front Page | https://github.com/QuixiAI/nvdriver |
| 3 | 200 | HN Front Page | https://www.cdn77.com/blog/debugging-nginx-linux-contribution |
| 4 | 200 | HN Front Page | https://kudmitry.com/articles/self-hosted-software-development-factory/ |
| 5 | 200 | GitHub Trending Daily | https://github.com/obra/superpowers |
| 6 | 200 | GitHub Trending Daily | https://github.com/HKUDS/CLI-Anything |
| 7 | 200 | GitHub Trending Daily | https://github.com/jingyaogong/minimind |
| 8 | 200 | Dev.to | https://dev.to/gitguardian/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials-54kn |
| 9 | 200 | Dev.to | https://dev.to/okutan/ad-blockers-hid-half-my-page-because-my-css-classes-started-with-ad--11c9 |
| 10 | 200 | Dev.to | https://dev.to/yottacode/code-mode-why-ai-agents-are-writing-code-instead-of-calling-514g |
| 11 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/dawudexiaowu/p/23827821 |
| 12 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/sdcb/p/23817355/20261128-simdpaddleocr-2-2 |
| 13 | 200 | 博客园 Cnblogs | https://www.cnblogs.com/codigger/p/23824602 |
| 14 | 200 | V2EX Share | https://www.v2ex.com/t/1260961 |
| 15 | 200 | V2EX Share | https://www.v2ex.com/t/1260905 |

全部 200，无 403/401 反爬项。

## 备注

- 原始数据 `data/raw_dev_20261201.json` 共 162 条（V2EX Tech 50 / V2EX Share 50 / HN 20 / 博客园 20 / Dev.to 12 / GitHub Trending 10）。
- 已剔除近 3 天用过的 URL、2025 年旧帖（如 Manus 被收购）及正文 404 的 Dev.to 链接（veriql USDT 分析）。
- 来源覆盖 5 个渠道，AI 占比 40%，兼顾编译器、数据库、安全、前端与移动端。

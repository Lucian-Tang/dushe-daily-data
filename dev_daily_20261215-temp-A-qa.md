# A 轨 QA 报告 2026-12-15

## 结论：通过

| 检查项 | 结果 |
|---|---|
| 条数 | 15 条（要求 12-15） |
| uid 唯一性 | 15/15 唯一（uuid5，命名空间固定，按 url 生成） |
| 近 3 天 CDN 重叠 | 0（已比对 2026-12-12 / 12-13 / 12-14 发布 JSON 全部 URL） |
| URL 可访问 | 15/15 HTTP 200 |
| 字段完整性 | title / content / quote / source / url / published / uid 全齐 |
| content 长度 | 全部 80-200 字（136-199） |
| quote 长度 | 全部 15-30 字（15-21） |

## 来源分布

- HN Front Page：5
- GitHub Trending Daily：3
- V2EX Share：3
- Dev.to：2
- 博客园 Cnblogs：2

## URL 明细

| # | 来源 | 状态 | URL |
|---|---|---|---|
| 1 | HN Front Page | 200 | https://smarterarticles.co.uk/politeness-is-a-security-risk-why-every-reply-feeds-the-profiling-machine |
| 2 | HN Front Page | 200 | https://bbodi.github.io/pomarlang/ |
| 3 | HN Front Page | 200 | https://github.com/zach0028/oxil/blob/main/docs/ARCHITECTURE.md |
| 4 | HN Front Page | 200 | https://github.com/rafaelfranca/rails-formal |
| 5 | HN Front Page | 200 | https://slissner.com/posts/has-the-tech-industry-just-gone-mad/ |
| 6 | GitHub Trending Daily | 200 | https://github.com/openai/skills |
| 7 | GitHub Trending Daily | 200 | https://github.com/abhinavxd/libredesk |
| 8 | GitHub Trending Daily | 200 | https://github.com/heygen-com/hyperframes |
| 9 | V2EX Share | 200 | https://www.v2ex.com/t/1264458 |
| 10 | V2EX Share | 200 | https://www.v2ex.com/t/1264599 |
| 11 | V2EX Share | 200 | https://www.v2ex.com/t/1264633 |
| 12 | Dev.to | 200 | https://dev.to/cdbuckner/we-audited-claudemd-and-agentsmd-across-76-top-github-repos-2aim |
| 13 | Dev.to | 200 | https://dev.to/korayyalcin/287-gb-for-a-25-mb-log-the-quadratic-bug-hiding-in-just-write-the-whole-file-4lkn |
| 14 | 博客园 Cnblogs | 200 | https://www.cnblogs.com/smilexmr/p/23972724 |
| 15 | 博客园 Cnblogs | 200 | https://www.cnblogs.com/leikooo/p/23972201 |

## 备注

- 剔除近 3 天已用：GitHub Trending 的 llmfit / shannon / hermes-agent（12-14 用）、context-mode（12-11 用）。
- HN Show HN 兜底源仍以 2012-2026 老帖为主，全部未采用；V2EX Tech 节点多为旧帖，仅取 V2EX Share 当日新帖。
- 所有摘要均抓取原文核对，非 RSS 摘要直译。

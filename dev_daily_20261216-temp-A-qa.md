# A 轨 QA 报告 2026-12-16

## 结论：通过

| 检查项 | 结果 |
|---|---|
| 条数 | 15 条（要求 12-15） |
| uid 唯一性 | 15/15 唯一（uuid5，命名空间固定，按 url 生成） |
| 近 3 天 CDN 重叠 | 0（已比对 2026-12-13 / 12-14 / 12-15 发布 JSON 全部 URL） |
| URL 可访问 | 15/15 HTTP 200 |
| 字段完整性 | title / content / quote / source / url / published / uid 全齐 |
| content 长度 | 全部 80-200 字（155-200） |
| quote 长度 | 全部 15-30 字（15-19） |

## 来源分布

- HN Front Page：5
- GitHub Trending Daily：3
- V2EX Share：3
- Dev.to：2
- 博客园 Cnblogs：2

## URL 明细

| # | 来源 | 状态 | URL |
|---|---|---|---|
| 1 | HN Front Page | 200 | https://github.com/lostfnm/hotd0g |
| 2 | HN Front Page | 200 | https://github.com/ds-kimi/keytremor |
| 3 | HN Front Page | 200 | https://math.mit.edu/~drew/alpoge-anon-claude/index.html |
| 4 | HN Front Page | 200 | https://news.ycombinator.com/item?id=50906074 |
| 5 | HN Front Page | 200 | https://openai.com/index/meet-skydive/ |
| 6 | GitHub Trending Daily | 200 | https://github.com/BitterSecurity/Decepticon |
| 7 | GitHub Trending Daily | 200 | https://github.com/mksglu/context-mode |
| 8 | GitHub Trending Daily | 200 | https://github.com/shiyu-coder/Kronos |
| 9 | V2EX Share | 200 | https://www.v2ex.com/t/1265000 |
| 10 | V2EX Share | 200 | https://www.v2ex.com/t/1264868 |
| 11 | V2EX Share | 200 | https://www.v2ex.com/t/1264858 |
| 12 | Dev.to | 200 | https://dev.to/faidterence/i-built-26-pdf-and-image-tools-that-never-upload-your-files-and-tests-that-prove-it-4lim |
| 13 | Dev.to | 200 | https://dev.to/dsg319/global-privacy-control-safari-what-developers-should-do-now-35hi |
| 14 | 博客园 Cnblogs | 200 | https://www.cnblogs.com/badhope/p/23981524/deepseek-v4-1-flash-1214-terminal-bench-61 |
| 15 | 博客园 Cnblogs | 200 | https://www.cnblogs.com/atom-of-galaxy/p/23982957 |

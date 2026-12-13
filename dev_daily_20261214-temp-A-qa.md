# A 轨 QA 报告 2026-12-14

## 结论：通过

| 检查项 | 结果 |
|---|---|
| 条数 | 15 条（要求 12-15） |
| uid 唯一性 | 15/15 唯一（uuid5，命名空间固定，按 url 生成） |
| 近 3 天 CDN 重叠 | 0（已比对 2026-12-11 / 12-13 已发布 JSON 全部 URL） |
| URL 可访问 | 15/15 HTTP 200 |
| 字段完整性 | title / content / quote / source / url / published / uid 全齐 |
| content 长度 | 全部 80-200 中文字 |
| quote 长度 | 全部 15-30 字 |

## 来源分布

- HN Front Page：5
- GitHub Trending Daily：3
- V2EX Share：3
- Dev.to：2
- 博客园 Cnblogs：2

## URL 明细

| # | 来源 | 状态 | URL |
|---|---|---|---|
| 1 | HN | 200 | https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf |
| 2 | HN | 200 | https://science.caseyhandmer.com/alzheimers/ |
| 3 | HN | 200 | https://www.openwall.com/lists/oss-security/2026/12/12/5 |
| 4 | HN | 200 | https://safe-c-project.github.io/ |
| 5 | HN | 200 | https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md |
| 6 | GH | 200 | https://github.com/NousResearch/hermes-agent |
| 7 | GH | 200 | https://github.com/KeygraphHQ/shannon |
| 8 | GH | 200 | https://github.com/AlexsJones/llmfit |
| 9 | V2EX | 200 | https://www.v2ex.com/t/1264263 |
| 10 | V2EX | 200 | https://www.v2ex.com/t/1264297 |
| 11 | V2EX | 200 | https://www.v2ex.com/t/1264333 |
| 12 | Dev.to | 200 | https://dev.to/mikao_zhao_8253a39fc2a76c/how-to-reduce-mcp-tool-token-usage-in-claude-code-measured-99331-387-tokensturn-2d31 |
| 13 | Dev.to | 200 | https://dev.to/mohamedfares/your-whatsapp-order-notification-never-arrived-a-four-query-trace-1ai0 |
| 14 | 博客园 | 200 | https://www.cnblogs.com/shanyou/p/23960044 |
| 15 | 博客园 | 200 | https://www.cnblogs.com/leikooo/p/23958284 |

## 备注

- #5（BoschSmartHome）首次批量校验返回 429，为 GitHub 限流；单条重试 20 秒后返回 200，判定有效。
- 剔除项：HN Show HN 兜底源（Algolia）多为 2019-2024 年老帖（Meteor、redbean、typelit 等），全部未采用，避免旧闻混入。
- V2EX Tech 节点多为数月前旧帖（t/117xxxxx–1261xxx），未采用；只取 Share 节点当日新帖（t/1264xxx）。
- 素材中 HN 原文抓取为文章正文（非 RSS 摘要），摘要与数字均来自原文核验。

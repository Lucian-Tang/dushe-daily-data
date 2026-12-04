# QA 报告 · 开发者日报 A 轨 2026-12-05

- 条目数：15
- UID 唯一性：15/15 唯一（uuid5, NAMESPACE_URL）
- 近 3 天（12-02～12-04）CDN 已用 URL 重叠：0
- URL 可访问性：14/15 返回 200；1 条 403（Reddit 反爬，可保留）
- 字段完整性：title / content / quote / source / url / published / uid 全部齐全
- content 长度：102～149 字（要求 80-200）
- quote 长度：15～21 字（要求 15-30）
- published：全部 2026-12-05

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| V2EX Share | 2 |
| V2EX Tech | 1 |
| Dev.to | 3 |
| 博客园 Cnblogs | 2 |
| GitHub Trending Daily | 2 |

## URL 状态

| 状态 | URL |
|---|---|
| 200 | https://an.dywa.ng/ecc.html |
| 403（Reddit 反爬） | https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/ |
| 200 | https://www.timdbg.com/posts/dbgos-actor-model/ |
| 200 | https://www.noemamag.com/intellectual-debt-after-generative-ai/ |
| 200 | https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html |
| 200 | https://www.v2ex.com/t/1262315 |
| 200 | https://www.v2ex.com/t/1262292 |
| 200 | https://www.v2ex.com/t/1261746 |
| 200 | https://dev.to/signalmatrixai/will-it-run-exact-llm-vram-cheat-sheet-8gb-vs-16gb-vs-24gb-gpus-12b4 |
| 200 | https://dev.to/thinkiac/vibe-coding-and-drop-code-were-coding-with-machines-but-still-thinking-like-humans-4a6e |
| 200 | https://dev.to/gabrielsdg/i-audited-12-top-saas-homepages-for-wcag-22-eu-ai-act-art-50-owasp-heres-the-deterministic-p6k |
| 200 | https://www.cnblogs.com/Qiniu-developer/p/23873201 |
| 200 | https://www.cnblogs.com/Zhengxue/p/23872139 |
| 200 | https://github.com/mattpocock/skills |
| 200 | https://github.com/ChromeDevTools/chrome-devtools-mcp |

## 剔除记录

- 剔除 CDN 近 3 天已用：v2ex.com/t/1257008（12-04 已用）
- 剔除 HN Show HN 旧闻：Algolia 兜底返回多条 2012–2019 年旧帖（Meteor、Homebrew 6.0.0 等）
- 剔除 Dev.to 短链 404：feed 原始 slug 被截断，已回源修正为完整 slug

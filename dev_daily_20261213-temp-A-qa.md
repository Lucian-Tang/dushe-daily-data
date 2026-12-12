# 2026-12-13 开发者日报 A 轨 — QA 报告

数据文件：`reports/dev-daily/2026-12-13-temp-A.json`（15 条）

## 1. 结构与字段

| 检查项 | 结果 | 明细 |
|---|---|---|
| 条数 12–15 | **PASS** | 15 条 |
| 9 字段全非空 | **PASS** | title/content/quote/source/url/category/lang/published/uid 全部有值 |
| category/lang/published | **PASS** | 全部 `dev` / `zh` / `2026-12-13` |
| title 15–40 字符 | **PASS** | 最短 18，最长 38 |
| content 80–200 字符 | **PASS** | 最短 144，最长 200 |
| quote 15–30 字符 | **PASS** | 最短 15，最长 21 |
| uid 唯一 | **PASS** | 15 个 uuid5 互不重复（NAMESPACE_URL，title+url） |

## 2. 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| GitHub Trending Daily | 3 |
| V2EX Share | 3 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| 合计 | 15 |

选题覆盖：AI 研究可信度、文档格式、跨平台 C 运行时、Clojure 原生方言、科研图片打假、AI 安全测试、全球态势数据、自托管 Bot、AI 产品营收、家庭网络安全、本地全文检索、LLM 推理内存、ORM 翻译器 Bug、Agent 运行时并发、工作流引擎设计。

## 3. URL 溯源

| 检查项 | 结果 | 明细 |
|---|---|---|
| URL 全部命中候选池 | **PASS** | 15/15 逐字命中 `/tmp/cands_1213.json`，0 条自造 |
| 近 3 天 CDN 重叠 | **PASS** | 与 dushe-daily-data 中 1210/1211/1212 的 dev_daily*.json 归一化 URL 并集比对，重叠 0 条 |

## 4. URL 存活实测

命令：`curl -s -o /dev/null -w "%{http_code}" -L --max-time 20 -A "Mozilla/5.0" <url>`

| # | 状态码 | URL |
|---|---|---|
| 1 | 200 | https://www.danshapiro.com/blog/2026/12/search-smuggling/ |
| 2 | 200 | https://portablemarkdown.com |
| 3 | 200 | https://github.com/jart/cosmopolitan/releases/tag/5.0.0 |
| 4 | 200 | https://jank-lang.org/blog/2026-12-11-clojurenative/ |
| 5 | 200 | https://moreisdifferent.blog/p/detecting-random-number-generator |
| 6 | 200 | https://github.com/BaaRai/ARTEX |
| 7 | 200 | https://github.com/koala73/worldmonitor |
| 8 | 200 | https://github.com/CopilotKit/OpenBot |
| 9 | 200 | https://www.v2ex.com/t/1264208#reply0 |
| 10 | 200 | https://www.v2ex.com/t/1264175#reply3 |
| 11 | 200 | https://www.v2ex.com/t/1264127#reply0 |
| 12 | 200 | https://dev.to/theaicommit/how-grouped-query-and-latent-attention-shrink-an-llms-kv-cache-4m23 |
| 13 | 200 | https://dev.to/harsh_varudkar/why-ef-cores-sqlite-provider-skipped-the-first-four-characters-of-abcdef-1l8n |
| 14 | 200 | https://www.cnblogs.com/smilexmr/p/23954514 |
| 15 | 200 | https://www.cnblogs.com/sleveen/p/23954282 |

存活率 15/15 = 100%，无反爬拦截项。

## 5. 结论

**总体 PASS**，无失败项，15 条可直接进入合并流程。

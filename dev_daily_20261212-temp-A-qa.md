# 2026-12-12 开发者日报 A 轨 — QA 报告

数据文件：`reports/dev-daily/2026-12-12-temp-A.json`（14 条）
校验脚本：Python + curl（逐条实测）

## 1. 结构与字段

| 检查项 | 结果 | 明细 |
|---|---|---|
| 条数 12–15 | **PASS** | 14 条 |
| 9 字段全非空 | **PASS** | title/content/quote/source/url/category/lang/published/uid 全部有值 |
| category/lang/published | **PASS** | 全部 `dev` / `zh` / `2026-12-12` |
| title 15–40 字符 | **PASS** | 最短 22，最长 40（Minecraft 那篇刚好 40） |
| content 80–200 字符 | **PASS** | 最短 138，最长 200（HAProxy 那篇刚好 200） |
| quote 15–30 字符 | **PASS** | 最短 16，最长 22 |
| source 取值合规 | **PASS** | 仅使用池内原始值：HN Front Page / GitHub Trending Daily / V2EX Share / Dev.to / 博客园 Cnblogs |
| uid 唯一 | **PASS** | 14 个 uuid5 互不重复，按 `uuid5(NAMESPACE_DNS, lower(title+'|'+url))` 生成 |

## 2. 来源分布

| 来源 | 条数 | 目标 |
|---|---|---|
| HN Front Page | 4 | 4–5 ✅ |
| GitHub Trending Daily | 3 | 3 ✅ |
| V2EX Share | 3 | 2–3 ✅ |
| Dev.to | 2 | 2 ✅ |
| 博客园 Cnblogs | 2 | 2 ✅ |
| 合计 | 14 | — |

选题全部为开发相关内容：安全审计/漏洞研究、AI Agent 架构与工具、编码 Agent 运行时、时序数据库、K8s 运维、自托管基础设施。无商业八卦、无招聘、无纯求助贴。

## 3. URL 逐字一致（对 `/tmp/cands_1212.json` 集合比对）

| 检查项 | 结果 | 明细 |
|---|---|---|
| URL 全部命中候选池 | **PASS** | 14/14 逐字命中，0 条自造或改写；集合差集为 0 |
| 标题/内容可溯源 | **PASS** | 标题与摘要均由池内条目 + 原文正文提炼，未编造事实 |

## 4. 近 3 天 CDN 去重

对比文件：`dushe-daily-data/dev_daily_20261209.json`(16)、`20261210.json`(23)、`20261211.json`(24)、以及三者 `-temp-A.json`(15/15/15) 的 url 集合。

| 检查项 | 结果 | 明细 |
|---|---|---|
| 与前 3 天 URL 重叠 | **PASS** | 重叠 0 条（已用 6 个文件的 url 并集比对） |

## 5. URL 存活实测

命令：`curl -s -o /dev/null -w "%{http_code}" -L --max-time 15 -A "Mozilla/5.0" <url>`

| # | 状态码 | 结果 | URL |
|---|---|---|---|
| 1 | 200 | PASS | https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/ |
| 2 | 200 | PASS | https://eaton-works.com/2026/12/10/god-mode-at-the-border/ |
| 3 | 200 | PASS | https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html |
| 4 | 200 | PASS | https://alignment.anthropic.com/2026/pretraining-misalignment/ |
| 5 | 200 | PASS | https://github.com/cloudflare/security-audit-skill |
| 6 | 200 | PASS | https://github.com/DietrichGebert/ponytail |
| 7 | 200 | PASS | https://github.com/MiniMax-AI/minimax-code |
| 8 | 200 | PASS | https://www.v2ex.com/t/1263991#reply0 |
| 9 | 200 | PASS | https://www.v2ex.com/t/1263889#reply0 |
| 10 | 200 | PASS | https://www.v2ex.com/t/1263931#reply0 |
| 11 | 200 | PASS | https://dev.to/phantomvps/minecraft-server-on-a-vps-paper-java-25-systemd-rcon-and-safe-backups-3e7e |
| 12 | 200 | PASS | https://dev.to/bqzh/4-guardrails-for-running-claude-desktop-cowork-on-real-folders-plus-8-mit-workflows-skillmd-1k5c |
| 13 | 200 | PASS | https://www.cnblogs.com/smilexmr/p/23946497 |
| 14 | 200 | PASS | https://www.cnblogs.com/yaqiangliu/p/23943932 |

存活率 14/14 = 100%，无反爬拦截项需要注明。

## 6. 结论

**总体 PASS**，无失败项，无替换项。14 条可直接进入合并流程。

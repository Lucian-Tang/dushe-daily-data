# 开发者日报 A 轨 QA — 2026-12-17

- 产物：`reports/dev-daily/2026-12-17-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261217.py`（生成本文件的数据来源）
- 校验时间：2026-12-17

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全（title/content/quote/source/url/category/lang/published/uid） | 15/15 通过 |
| uid 唯一 | 15/15 唯一，且全部等于 `uuid5(NAMESPACE_URL, url)` |
| 与近 3 天 CDN/临时稿 URL 重叠 | 0（比对池 92 条） |
| URL 实测 HTTP 状态 | 15/15 均为 200 |
| title ≤30 字 | 15/15 通过（最长 30） |
| content 80–200 字 | 15/15 通过（最短 156，最长 200） |
| quote 15–30 字 | 15/15 通过（最短 15，最长 23） |
| url 均来自 raw + source 与 raw 一致 | 15/15 通过 |
| category=dev / lang=zh / published=2026-12-17 | 15/15 通过 |

URL 检测方式：`curl -s -o /dev/null -L -m 10 -A "<桌面版 Chrome UA>" -w "%{http_code}" <url>`，10 秒超时，跟随重定向。本轮无 401/403，无需注明例外。

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 4 |
| V2EX Share | 4 |
| GitHub Trending Daily | 3 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| 合计 | 15 |

## 重叠检查明细

比对范围：
- `dushe-daily-data/dev_daily_20261214.json`、`20261215.json`、`20261216.json`
- `reports/dev-daily/2026-12-14-temp-A/-temp-B`、`2026-12-15-temp-A/-temp-B`、`2026-12-16-temp-A/-temp-B`

去重后 URL 池 92 条，本批 15 条命中 0 条。

raw 内部已剔除的近 3 天重复项（未入选）：
- `https://github.com/heygen-com/hyperframes`（GitHub Trending Daily，12-16 已发）
- `https://github.com/BitterSecurity/Decepticon`（GitHub Trending Daily，12-16 已发）

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | 开源界集体上书国会：下载模型不是犯罪 | https://openintelligence.foundation/protect-open-models/ |
| 2 | HN Front Page | 200 | AI 攻击工具正在给技术债开追缴单 | https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/ |
| 3 | HN Front Page | 200 | 纯 WebGL 2 实时渲染体积云，浏览器里就能飞 | https://cloud-lab-lovis.vercel.app |
| 4 | HN Front Page | 200 | Ueyama 把 Unix 动态链接器从 libc 里拆出来 | https://arxiv.org/abs/2612.23815 |
| 5 | GitHub Trending Daily | 200 | OpenAI 官方开源 Codex 插件示例集 | https://github.com/openai/plugins |
| 6 | GitHub Trending Daily | 200 | 免费 C# IDE「Passenger」：自带调试器与热重载 | https://github.com/Zaneris/passenger |
| 7 | GitHub Trending Daily | 200 | Rust 重写 Minecraft 26.3，能进老存档 | https://github.com/horizon-rust/horizon |
| 8 | V2EX Share | 200 | 3 MB 的 Mac 清理工具：2 秒扫完，还开源 | https://www.v2ex.com/t/1265320#reply0 |
| 9 | V2EX Share | 200 | DevTools 扩展 NetSnap：抓包导出还能自动脱敏 | https://www.v2ex.com/t/1265270#reply0 |
| 10 | V2EX Share | 200 | Capy：让多个 AI 共享你看过的屏幕 | https://www.v2ex.com/t/1265137#reply2 |
| 11 | V2EX Share | 200 | 永不切中文模式的输入法：拼音直接喂给 AI | https://www.v2ex.com/t/1265068#reply46 |
| 12 | Dev.to | 200 | Claude Code 并行开会话的隔离方案 | https://dev.to/techpulsedaily92/claude-code-subagents-git-worktrees-running-parallel-sessions-without-colliding-2026-14h3 |
| 13 | Dev.to | 200 | 删了 .env，AI agent 照样从 git 翻出来 | https://dev.to/kozerkarol/you-deleted-env-your-ai-agent-can-still-read-it-from-git-5coa |
| 14 | 博客园 Cnblogs | 200 | 聊天记录不算完成证明：Temporal 的答案 | https://www.cnblogs.com/shanyou/p/23994366 |
| 15 | 博客园 Cnblogs | 200 | MQTT 5.0 的 27 个属性，谁偷了 traceId | https://www.cnblogs.com/hugogoos/p/23900231 |

## 取舍说明

- 未选 V2EX Tech：近 50 条为 12-02 及更早的旧帖，且多为 AI 账号/额度/灌水内容，时效与质量不达标。
- 未选 HN Show HN：分页结果里多为 2012–2025 年旧项目，非当日新事。
- GitHub Trending 每日 10 条中有 2 条与 12-16 已发重合，已剔除；`mattpocock/skills`（34.9 万 star）与 `openai/plugins` 同属 agent skill/插件生态，避免同质化只留一条，另两条选了 C# IDE 与 Rust 版 Minecraft，保证技术面分散。
- Dev.to 的 `Agentic Attack Tools Are Calling In Tech Debt...` 与 HN 的 Krebs 原文是同一议题，只保留信息量更完整的 Krebs 一篇。
- 摘要中数字/机制均来自 raw 原文或对应页面正文（HN 分数与评论数取自 raw 的 Points/Comments 字段；GitHub star 数取自仓库元数据；V2EX/博客园/Dev.to 细节取自正文），未做推测性补充。

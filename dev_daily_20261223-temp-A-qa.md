# 开发者日报 A 轨 QA — 2026-12-23

- 产物：`reports/dev-daily/2026-12-23-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261223.py`
- 校验时间：2026-12-23

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全 | 通过 |
| uid 唯一且等于 uuid5(NAMESPACE_URL,url) | 通过 |
| 与近 3 天临时稿 URL 重叠 | 0（比对池 87 条） |
| title≤30 / content 80–200 / quote 15–30 | 通过 |
| 均来自当日 raw | 通过 |
| URL 实测 HTTP 200 | 15/15 |

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| GitHub Trending Daily | 4 |
| V2EX Share | 2 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| 合计 | 15 |

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | Aurora 发布苹果芯片 Linux 测试版 | https://aurorasilicon.org/ |
| 2 | HN Front Page | 200 | OpenWrt 修复 uHTTPd 严重漏洞 | https://lwn.net/Articles/1115634/ |
| 3 | HN Front Page | 200 | 200 个智能体手搓大模型 | https://www.vals.ai/research/hand-built-language-model |
| 4 | HN Front Page | 200 | Claude 5.6 Sonnet 与 Opus 发布 | https://simonwillison.net/2026/Dec/21/claude-5-6/ |
| 5 | HN Front Page | 200 | Kimi K3.2 Flash 主打低成本 | https://www.kimi.ai/blog/kimi-k3-2-flash |
| 6 | GitHub Trending Daily | 200 | 英伟达开源电脑操作 Agent | https://github.com/NVIDIA/NOCA |
| 7 | GitHub Trending Daily | 200 | DeepSeek 开源分布式文件系统 | https://github.com/deepseek-ai/3FS |
| 8 | GitHub Trending Daily | 200 | 谷歌开源官方 Agent Skills | https://github.com/google/skills |
| 9 | GitHub Trending Daily | 200 | 阿里开源混合代码审查工具 | https://github.com/alibaba/open-code-review |
| 10 | V2EX Share | 200 | Linker：AI 时代代理客户端 | https://www.v2ex.com/t/1266522#reply143 |
| 11 | V2EX Share | 200 | 开源 Mac 工具查 AI 缓存占用 | https://www.v2ex.com/t/1266748#reply1 |
| 12 | Dev.to | 200 | 抓取内存从 4GB 降到 256MB | https://dev.to/ivmalinov/ditching-playwright-for-ai-agents-how-we-cut-scraping-ram-from-4-gb-to-256-mb-sub-second-mcp-3o7 |
| 13 | Dev.to | 200 | 无 LLM 记忆检索拿到 99.1% | https://dev.to/icegaming/991-on-longmemeval-no-llm-no-re-ranker-no-gpu-beat-that-ok8 |
| 14 | 博客园 Cnblogs | 200 | AI 写代码后，程序员学什么 | https://www.cnblogs.com/codigger/p/24045116 |
| 15 | 博客园 Cnblogs | 200 | 2026 年 AI Coding 最佳实践 | https://www.cnblogs.com/12lisu/p/24043152 |

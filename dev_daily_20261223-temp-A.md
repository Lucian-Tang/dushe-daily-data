# 开发者日报 A 轨候选 2026-12-23

## 1. Aurora 发布苹果芯片 Linux 测试版

Aurora Silicon 发布测试版，为 M1 到 M6 及 MacBook Neo 提供 Linux 安装器，可选 Fedora、Arch、Debian、NixOS 等发行版，并适配屏幕、GPU、音频、Wi-Fi 驱动；官方同时推进 Windows 直装驱动。

> 苹果硬件，这次让 Linux 来接管

- 来源：HN Front Page
- 链接：https://aurorasilicon.org/

## 2. OpenWrt 修复 uHTTPd 严重漏洞

OpenWrt 发布 25.12.7，修复 uHTTPd 网页服务器严重漏洞：能访问管理界面的人可无认证以 root 执行命令。默认防火墙挡住 WAN，但 LAN 或已放行网段仍可被利用，官方强烈建议尽快升级。

> 路由器不升级，等于把 root 送人

- 来源：HN Front Page
- 链接：https://lwn.net/Articles/1115634/

## 3. 200 个智能体手搓大模型

Vals AI 用 200 个智能体纯手工搭出一个 1024 层 Transformer，全程不训练，直接跑 enwik8 和标准基准，报告还公开了规则、分数与权重形态，像是在验证单靠结构设计能走多远。

> 不训练也能跑，这是工程流派的浪漫

- 来源：HN Front Page
- 链接：https://www.vals.ai/research/hand-built-language-model

## 4. Claude 5.6 Sonnet 与 Opus 发布

Anthropic 推出 Claude Sonnet 5.6 和 Opus 5.6，定价与前代相同但能力提升明显，订阅用户假期可享两倍额度。发布被新使用限制的争议盖过：官方称从下一代 Opus 起将封锁 LLM 预训练研究。

> 模型更强了，可你能问的问题更少了

- 来源：HN Front Page
- 链接：https://simonwillison.net/2026/Dec/21/claude-5-6/

## 5. Kimi K3.2 Flash 主打低成本

月之暗面发布 Kimi K3.2 Flash，官方称是首款面向日常工作的 Flash 模型，支持 100 万上下文与原生图像、视频输入，主打编码、推理和 Agent 任务的速度与成本平衡。

> 百万上下文很香，价格才是杀手锏

- 来源：HN Front Page
- 链接：https://www.kimi.ai/blog/kimi-k3-2-flash

## 6. 英伟达开源电脑操作 Agent

NVIDIA 开源 NOCA（Open Computer Agent），提供电脑操作智能体及命令行工具，可在隔离的目标机器上执行桌面、浏览器和终端工作流，目前约 7900 Star。

> 让 Agent 上手干活，隔离先做好

- 来源：GitHub Trending Daily
- 链接：https://github.com/NVIDIA/NOCA

## 7. DeepSeek 开源分布式文件系统

DeepSeek 开源 3FS，高性能分布式文件系统，面向 AI 训练与推理负载设计，解决大规模数据吞吐和随机读瓶颈，目前约 1.2 万 Star，适合自建算力集群参考。

> 训练卡已经够贵，存储别再拖后腿

- 来源：GitHub Trending Daily
- 链接：https://github.com/deepseek-ai/3FS

## 8. 谷歌开源官方 Agent Skills

谷歌在 GitHub 开源 google/skills，为自家产品和技术提供标准化 Agent Skills，方便编码代理按需加载官方技能文档与操作流程，已有约 2.66 万 Star。

> 官方技能包一出，社区又要跟风抄

- 来源：GitHub Trending Daily
- 链接：https://github.com/google/skills

## 9. 阿里开源混合代码审查工具

阿里开源 open-code-review，采用确定性流水线加 LLM Agent 的混合架构，支持行级评论和多语言规则集，覆盖空指针、线程安全、XSS、SQL 注入，兼容 OpenAI 与 Anthropic 接口，约 6 万 Star。

> 规则加模型，代码审查才算双保险

- 来源：GitHub Trending Daily
- 链接：https://github.com/alibaba/open-code-review

## 10. Linker：AI 时代代理客户端

V2EX 作者开源代理客户端 Linker，基于 sing-box 内核，交互参考 Surge，主打让普通用户点几下就能切线路，出问题直接定位，而不是翻日志改配置，GPL-3.0 协议，帖子已有 140 多条回复。

> 代理软件，终于不用考配置功底了

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1266522#reply143

## 11. 开源 Mac 工具查 AI 缓存占用

作者用 Rust 和 Tauri 写了开源 Mac 清理工具，专门扫描 Cursor、Codex、Claude、Windsurf 等 AI 编程工具留下的缓存和会话数据，自查相关文件接近 70GB，并强调按目录说明内容而非只按大小排序。

> AI 写代码很爽，缓存也很实在

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1266748#reply1

## 12. 抓取内存从 4GB 降到 256MB

Dev.to 文章介绍为 AI Agent 替换 Playwright 的方案：把网页抓取改成更轻量的 MCP 服务，内存占用从 4GB 降到 256MB，响应进入亚秒级，适合 Claude Desktop、Cursor、n8n 等工具调用场景。

> 给 Agent 省内存，比堆模型实在

- 来源：Dev.to
- 链接：https://dev.to/ivmalinov/ditching-playwright-for-ai-agents-how-we-cut-scraping-ram-from-4-gb-to-256-mb-sub-second-mcp-3o7

## 13. 无 LLM 记忆检索拿到 99.1%

Dev.to 作者宣称在 LongMemEval S 上拿到 99.1%，不使用 LLM、重排器或 GPU，超过常被引用的 96.6%。该基准把答案藏在约 50 段历史对话中，考验长期记忆检索，具体方法仍待社区复现。

> 不靠大模型，先把老本行做到极致

- 来源：Dev.to
- 链接：https://dev.to/icegaming/991-on-longmemeval-no-llm-no-re-ranker-no-gpu-beat-that-ok8

## 14. AI 写代码后，程序员学什么

博客园文章反驳「程序员失业」论调，引用招聘数据：Java 后端 30 天新增岗位十几万仍居首，2026 上半年 IT 技术岗同比增 16%，AI 复合开发岗增幅达 42%，认为重点转向驾驭 AI 与业务。

> 岗位没消失，只是换了个能力要求

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/codigger/p/24045116

## 15. 2026 年 AI Coding 最佳实践

博客园文章复盘 AI 编程工具从补全到自主 Agent 的演变，讨论 Cursor、Claude Code、Codex 等工具在真实项目中的分工、上下文管理、验证与审查流程，给出 2026 年的落地建议。

> 工具越强，验证的流程就越是不能省

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/12lisu/p/24043152


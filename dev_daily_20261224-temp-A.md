# 开发者日报 A 轨候选 2026-12-24

## 1. GLM-5.4 开源权重，主打 Loop 架构

智谱开源 GLM-5.4 权重，称是首个基于 Loop Transformer 架构的旗舰模型，能力对标 2T–3T 参数级别，主打「广义编码」，支持 SGLang、vLLM 本地部署，HN 上拿到 167 分。

> 架构换一代，参数才敢对标 3T

- 来源：HN Front Page
- 链接：https://huggingface.co/zai-org/GLM-5.4

## 2. Rust 写推理引擎，95B MoE 塞进 23G

开发者用 Rust 加 Metal 4.1 写了 Apple Silicon 推理与服务引擎 Inferrax，宣称 95B MoE 模型可在约 23GiB 内存里跑起来，HN 拿到 133 分，仓库刚开源不久。

> Mac 的统一内存，终于被榨干

- 来源：HN Front Page
- 链接：https://github.com/erfanzar/inferrex

## 3. Claude 5.6 不再保证 JSON 输出

Anthropic 更新文档称，Claude 5.5 之后的模型可能不按 schema 返回，失败时只在返回体里塞 schema_enforcement_failed 标记，费用照收；官方 SDK 也不会自动重试或明确提示。

> 失败照样收费，SDK 还不提示

- 来源：HN Front Page
- 链接：https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html

## 4. HN 那些没写进文档的玩法

minimaxir 整理了一份 Hacker News 未记录规则清单，涵盖投票权重、排名机制、账号限制与各种隐藏行为，帖子拿到 318 分、98 条讨论，被当成理解社区运作的野史读本。

> 排名不公开，全靠老用户口口相传

- 来源：HN Front Page
- 链接：https://github.com/minimaxir/hacker-news-undocumented

## 5. 微软 14 亿栋建筑足迹数据

微软 GlobalMLBuildingFootprints 用卫星航拍影像加机器学习提取全球建筑轮廓，作者拆解其覆盖率与质量：OSM 约 6.6 亿栋、Overture 约 25 亿栋，离全球 27.5 亿栋仍有缺口。

> 地球还没建完模，GIS 先忙起来

- 来源：HN Front Page
- 链接：https://tech.marksblogg.com/ms-buildings-2026-11.html

## 6. 零成本给静态站接服务端统计

作者把工具站放在 GitHub Pages，GA4 常被广告拦截漏记又受爬虫干扰，于是用 Cloudflare Workers 加 D1 在免费额度内做服务端统计：先返回页面再落库、出错直接回源、IP 加日盐哈希不留 cookie。

> 不落 cookie，不花钱，也能看统计

- 来源：Dev.to
- 链接：https://dev.to/taehyuk_lee/building-zero-cost-server-side-analytics-with-cloudflare-workers-and-d1-2n0d

## 7. 谷歌开源递归 Agent 框架

google-research 开源 Harness²，做「递归 Agent Harnessing」：模型权重不动，只优化提示、工具、记忆与编排层，应对训练时没见过的开放任务，Apache-2.0，约 3.3 万 Star。

> 不动模型权重，只改壳子也能长本事

- 来源：GitHub Trending Daily
- 链接：https://github.com/google-research/harness2

## 8. 设计师开源一批 Agent Skills

DesignCode 作者 MengTo 开源自己落地页、游戏和影片里用的 Agent Skills，按网页设计、3D、游戏开发分类，交给 Codex、Claude Code、Cursor 直接调用，约 1.35 万 Star。

> 技能包从模板演示，变成真生产力

- 来源：GitHub Trending Daily
- 链接：https://github.com/MengTo/Skills

## 9. Rust 写了个轻量堡垒机 HopFort

作者用 Rust + React 自写开源堡垒机 HopFort，单二进制支持 Web SSH/RDP 与原生 SSH 网关，带复合命令防绕过、终端录像关键词跳转，Apache-2.0，刚发 v0.1.0。

> 堡垒机卷了这么多年，终于有人做减法

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267090#reply0

## 10. 说句需求就能写 App 测试

开源工具 turtle 做移动端 E2E 测试：跟 coding agent 说一句要测什么，它在设备上走一遍并产出 Markdown 用例和 TypeScript 测试，之后 turtle run 只跑代码不再调模型，MIT 协议。

> 用例你审，代码它写，模型只跑一次

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267043#reply0

## 11. Rust 多仓 Git 客户端 GitHalo

作者用 Rust + GPUI 写开源多仓 Git 客户端 GitHalo，针对同时开十几个仓库、并行跑多个 coding agent 的场景，支持交互式 rebase、三方冲突与多仓切换，Apache-2.0。

> 同时开十几个仓库，客户端先别崩

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1266977#reply5

## 12. 五种图表引擎实测 12 个任务

作者用同一 Docker 环境、同样 12 个工程图（89 节点、113 条边）对比 Mermaid、D2、Graphviz、PlantUML 和自研 Archify，公开原始报告，还主动列出自家输掉的指标。

> 敢公开自曝短板的基准，才有人信

- 来源：Dev.to
- 链接：https://dev.to/tta1i/we-benchmarked-5-diagram-as-code-engines-across-12-engineering-tasks-mermaid-vs-d2-vs-graphviz-vs-g5

## 13. 点两次，出了两张账单

小面板的支付按钮没做幂等保护，用户见页面没反应就刷新重按，于是生成两张相隔 4 秒的发票；文章从这条路由讲起，讨论支付按钮的本质是幂等键、状态机与对账，而非一次跳转。

> 支付按钮不是跳转，是份幂等承诺

- 来源：Dev.to
- 链接：https://dev.to/mamalubitlal/two-clicks-made-two-invoices-what-a-pay-button-really-is-4gff

## 14. 给 Agent 上下文压缩算笔账

博客园文章按 1:50:200 的缓存命中、未命中、输出计费权重，推导 live-compact 压缩的盈亏平衡点：重写前缀会触发缓存重算，吃掉的成本可能超过省下的钱。

> 省下的 token，全赔进缓存重算

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/learnhow/p/24060238

## 15. C# 15 三个实用新特性

博客园文章介绍 C# 15 的联合类型、集合表达式参数与带标签的 break/continue：联合类型让多结果返回更清晰，集合参数简化调用，标记跳转优化嵌套循环，作者认为联合类型最值得升级。

> 语法糖不多，但每颗都打在痛点上

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/shenchuanchao/p/24059136/csharp-15-three-awesome-features


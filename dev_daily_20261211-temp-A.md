# 开发者日报 A 轨候选 2026-12-11

## 1. AlphaFold Kinome：预测激酶如何拨动细胞开关

DeepMind 发布 AlphaFold Kinome，基于 AlphaFold 3 预测激酶如何给蛋白质打上磷酸标签，从而控制细胞的信号网络。它与 EMBL-EBI 一起在 AlphaFold 数据库开放 1.5 亿条激酶信号预测，覆盖人类和五种模式生物，并配套 Antigravity 的科研技能。目前已知磷酸化位点里超过 95% 仍不清楚由哪个激酶负责，这个模型想补上这块空白。

> 蛋白开关谁按的？现在终于能猜了。

- 来源：HN Front Page
- 链接：https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/

## 2. Qwen-SVG：用同一份 SVG 代码生成图像、文字和声音

Qwen 团队提出 Qwen-SVG：用同一份 SVG 代码同时生成图像、文字和音频。图形靠 path 与渐变绘制，文字用 text 排布，声音则把量化余弦系数写进 cosine 标签，再用 JavaScript 解码还原语音和音乐。一个文件里就能放下画面、字幕和配音，让视觉、语言、音频共享同一套可解释的符号表示，而不是各自映射到难以解读的隐空间。

> 万物皆可 SVG，连声音都不放过。

- 来源：HN Front Page
- 链接：https://github.com/QwenLM/Qwen-SVG

## 3. orjson 曝未修复严重漏洞：可任意代码执行，维护者不回应

Trail of Bits 与 OpenAI 各自在 orjson 中发现严重漏洞：序列化不可信数据可导致任意代码执行，反序列化时则可能被篡改读取结果。约 3000 个包直接依赖、17000 个间接依赖，日下载约 800 万次。自 8 月起多次联系维护者，CERT 与 PSF 也介入，但上游始终未修，最新 3.13.0 仍受影响。建议改用标准库 json 或 pydantic_core。

> 日下载八百万的库，维护者装死。

- 来源：HN Front Page
- 链接：https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/

## 4. GitHub Sponsors 把 1000 美元捐款抽成了 1000 美元手续费

OpenFreeMap 作者发现 GitHub Sponsors 从未支付一次性赞助：一笔 1000 美元的捐款，到账只有 60 美元。查交易记录才明白，GitHub 把「捐款金额」和「6% 手续费」两个字段搞反了，组织账户的每笔一次性赞助都只结算了手续费那部分。项目两年做到月访 2.19 亿、月流量 2PB，靠订阅勉强自负盈亏，这笔静默消失的钱显得格外讽刺。

> 1000 刀抽成 6%，抽成了 940。

- 来源：HN Front Page
- 链接：https://hyperknot.com/blog/github-sponsors-fee-bug/

## 5. Cloudflare 被迫在比利时下线 1.1.1.1：每天不屏蔽就罚 10 万欧

比利时法语商业法院应 DAZN 等版权方要求，命令 Cloudflare、Google、Cisco 通过公共 DNS 解析器屏蔽被指侵权的网站，违者每天罚 10 万欧元。Cloudflare 认为在 1.1.1.1 上做网站级屏蔽既不可行也不合理，宣布 2027 年 1 月 2 日起在比利时停止提供 1.1.1.1 服务。当地用户如果不换 DNS，将直接无法上网，而且不会收到任何解释。

> 版权方赢了官司，比利时人没了网。

- 来源：HN Front Page
- 链接：https://blog.cloudflare.com/1111-withdrawal-from-belgium/

## 6. LangBot：一套代码把智能机器人铺到十几个 IM 平台

LangBot 是生产级多平台智能机器人开发平台，支持 Discord、Slack、LINE、Telegram、企业微信、公众号、飞书、钉钉、QQ 等十余个 IM 渠道，内置工作流、Agent、知识库编排和插件系统。可接 ChatGPT、DeepSeek、Dify、n8n、Coze、Claude、Gemini、Ollama 等后端，并提供 Docker 部署和 Web 管理面板。

> 接十个平台，省十次重复造轮子。

- 来源：GitHub Trending
- 链接：https://github.com/langbot-app/LangBot

## 7. context-mode：把工具输出赶出编码 Agent 的上下文窗口

context-mode 是免费的本地插件，面向 Claude Code、Codex、Gemini CLI、OpenCode 等 11 种编码 Agent，把工具输出挡在上下文窗口之外：内容落到沙箱与 SQLite FTS5 索引，需要时再检索，官方称上下文字节数最多减少 99%。数据全留本机，零遥测，已有 35K stars。另有付费 Gateway，把思路扩展到整段会话与跨工具记忆。

> 上下文不是垃圾桶，别什么都往里塞。

- 来源：GitHub Trending
- 链接：https://github.com/mksglu/context-mode

## 8. Zed 开源 GPUI：Rust 写的 GPU 加速 UI 框架

GPUI 是 Zed 团队开源的 Rust GPU 加速 UI 框架，原生运行在 macOS、Windows、Linux，也能通过 WebAssembly 跑在浏览器里。布局用 Flexbox，样式写成类似 Tailwind 的 Rust 方法调用，视图从状态构建元素树再重绘，没有虚拟 DOM 和 hooks。Zed 与 Delta 已在生产使用，但仍是 pre-1.0，API 会破坏性变更。

> Rust 写界面，终于不用再忍 Electron。

- 来源：GitHub Trending
- 链接：https://github.com/zed-industries/gpui

## 9. 百度网盘上传文件，会改掉本地文件夹的修改时间

V2EX 用户发现，在 Windows 上用百度网盘上传某个文件后，该文件上级文件夹的「最后修改时间」会被改掉，导致本地目录时间戳失真。他用百度和夸克分别备份同一批文件做对照，夸克没有这个问题。对靠修改时间做同步、备份增量判断或归档排序的人来说，这种副作用很隐蔽：文件内容没变，但目录元数据被悄悄动了。

> 备份工具顺手把你的时间线也改了。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263700

## 10. 把「陀山鹦鹉濡羽救火」做成 iOS 小游戏，还上了两套画风

作者把「陀山鹦鹉濡羽救火」的典故做成了 iOS 小游戏 Drops of Devotion：轻点振翅消耗一滴羽水灭火，长按俯冲，松手滑翔，碰障碍掉体力，漏火三次也扣血。美术提供青绿山水与敦煌高饱和两套风格，关卡按章回展开，第三章是无限飞行。因为国区需要版号，只上了海外 App Store，目前限免两周。

> 一只鹦鹉扑火，做成游戏还挺上头。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263751

## 11. LLMWorth：给 AI 套餐做实时比价，价格必须带官方出处

开发者被各家 AI 套餐价格绕晕，做了 LLMWorth：一个免登录的实时比价站，覆盖 72 个套餐、25 个官方活动，价格必须附官方出处和核验日期，查不到就标「未公开」，不靠模型记忆瞎填。同时开源零 Key MCP，可在 Claude Code、Cursor 里直接查价。上线后还发现 OpenRouter 宣称 25+ 免费模型，实际 474 个模型里双零定价只有 14 个。

> 比价站一上线，先打脸 OpenRouter。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263722

## 12. Structured Outputs 的严格模式，也治不了模型瞎编日期

作者用 46 段合成对话测模型填「截止日期」：在没有日期的 84 次机会里，强制要求日期的提示词让模型凭空编了 80 次。换成允许 null 的 schema 后，Groq 严格模式把胡编降到 5 次；但仅仅允许 null、提示词仍要求日期时，模型依旧会猜。结论很直接：schema 能约束格式，不能替模型承认「我不知道」，提示词里必须明确允许留空。

> JSON 格式再严，也治不了它瞎编。

- 来源：Dev.to
- 链接：https://dev.to/sayam_jain/your-structured-outputs-are-lying-to-you-84-of-84-times-50f6

## 13. 零 CVE 不是安全，只是扫描器没看见

作者参与 Docker Hardened Images 时刻意没把「零 CVE」当目标。镜像去掉 shell、包管理器和部分系统工具后，扫描器仍能靠包清单识别软件；如果把清单也删掉，漏洞数会变好看，但软件本身没变安全。零 CVE 只说明扫描器没看见，不说明没有漏洞。真正该问的是漏洞能否被利用、有没有修复、改动是否真的降低了风险。

> 零漏洞不是安全，是扫描器没看见。

- 来源：Dev.to
- 链接：https://dev.to/iamenr0s/why-zero-cves-is-the-wrong-container-security-metric-3k5i

## 14. A2A 被做成「全员微信群」：多智能体网络的拓扑克制

作者认为 A2A 被做坏了：很多「虚拟团队」把十几个 Agent 丢进无约束网络，一个节点搞不定就全网广播，五六个节点同时烧 token 给出互相矛盾的建议，再陷入三十轮礼貌扯皮，业务意图被稀释。根因是把技术连通等同于组织任意沟通。A2A 网络应是架构师意志的物化：节点内部保留推理自治，节点之间用拓扑和契约约束通信，而不是靠提示词劝它们高效。

> 十几个 Agent 开会，不如一个想清楚。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/learnhow/p/23934768

## 15. 多 Agent 为什么会集体翻车：丢失更新与跨文件语义冲突

七牛开发者用商品列表改造举例，拆解多 Agent 协作的两类翻车：一是丢失更新，两个 Agent 都基于版本 3 修改同一份接口文档，后写回的人覆盖了对方的改动；二是语义冲突，两个 Agent 改不同文件、合并无文本冲突，但一个把页码改成从 0 开始，另一个仍按从 1 开始调用，组合后 page=1 返回了第二页。解法是版本校验、worktree 隔离、接口约定与集成检查。

> 文件合并不冲突，逻辑早就打起来了。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/Qiniu-developer/p/23931842

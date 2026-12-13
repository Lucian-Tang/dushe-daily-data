# 开发者日报 A 轨候选 2026-12-14

## 1. OpenAI 挂出 82 页预印本：声称给出 abc 猜想的显式证明

OpenAI 在 GitHub 发布预印本，声称证明 abc 猜想：对任意 ε>0，可显式计算 c ≤ K·rad(abc)^(1+ε) 的阈值，并称在任意固定数域上成立，工具是有效截断 Vojta 不等式与其在 0、1、∞ 三点标记直线上的数值化。HN 上 555 条评论吵成一片，数学家还在验算。

> AI 把卷子交了，阅卷老师还没睡醒

- 来源：HN Front Page
- 链接：https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf

## 2. 用 AI 查论文图片复用，顺手掀了阿尔茨海默领域的桌子

Casey Handmer 把自研的论文查重引擎从天体物理转向阿尔茨海默研究，花了不到 100 美元的 token，在被引最高的 200 个课题组里找出 17 个存在明显图片重复。他估算约 90% 的科研错误至今没被发现——而这是一个几十年砸下巨额经费、治疗进展却近乎为零的领域。

> 查重一开，学术圈的体面就剩滤镜了

- 来源：HN Front Page
- 链接：https://science.caseyhandmer.com/alzheimers/

## 3. MediaTek mt_wifi 驱动爆出认证绕过与密钥恢复

oss-security 披露 MediaTek 闭源 AP 驱动 mt_wifi 的一系列漏洞：WPA2/WPA3 认证绕过、SAE 密钥恢复、预认证 DoS 等。影响面覆盖大量采用 MediaTek 方案的路由器与 AP，修补只能等厂商发新固件，而这类设备的固件更新周期历来以年计。

> 买路由器送后门，售后还装作不知道

- 来源：HN Front Page
- 链接：https://www.openwall.com/lists/oss-security/2026/12/12/5

## 4. Safe C/C++：把内存安全挪到编译期检查

Safe C/C++ 基于 Clang 做静态分析，只接受可验证的 ISO C/C++ 子集：new/delete、指针算术、悬垂引用一律拒绝，并提示等价的安全写法。它不替换现有工具链，跑 -fsyntax-only 只吐错误清单、不生成产物，可以按自己的节奏一条条改。HN 272 分、169 条评论，照例吵翻。

> C++ 的坑终于有人拿尺子量了一遍

- 来源：HN Front Page
- 链接：https://safe-c-project.github.io/

## 5. 电磁故障注入：把博世智能家居的固件抠出来

作者对博世卷帘控制器里的 EFM32 单片机做电磁故障注入：二手 Langer EFT 脉冲发生器加磁场探头，在芯片启动读取 flash 锁位的瞬间打一记脉冲，让调试接口重新打开，从而完整 dump 固件。该手法 2021 年已被 LimitedResults 公开，厂商五年没修。

> 不用撬锁，抖一下就自己开了，妙

- 来源：HN Front Page
- 链接：https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md

## 6. hermes-agent 冲上 trending：又一只要接管你终端的 agent

Nous Research 的 hermes-agent 冲上 GitHub trending，Python 实现，可切换 OpenAI、Claude、Codex 等模型后端，带工具调用、子 agent 与长期记忆，主打「随你一起长大」。中文社区已经拿它跟各家 agent 框架逐个对比，star 数仍在快速上涨。

> 每个 agent 都说要取代键盘，键盘还在

- 来源：GitHub Trending Daily
- 链接：https://github.com/NousResearch/hermes-agent

## 7. Shannon：让 AI 先把你的应用黑一遍再上线

KeygraphHQ 的 Shannon 是开源 AI 渗透测试工具：读源码找攻击面，然后真的执行利用来证明漏洞可利用，输出 SARIF 报告可直接接进 CI。TypeScript 编写，5.3 万 star，定位很直接——上线之前，先让 AI 把自己黑一遍。

> 自己先捅一刀，比审计报告诚实多了

- 来源：GitHub Trending Daily
- 链接：https://github.com/KeygraphHQ/shannon

## 8. llmfit：一条命令告诉你这台机器能跑哪些模型

llmfit 收录数百个模型与推理后端（llama.cpp、MLX、unsloth 等），按显存、内存和量化档位筛出本机真正跑得动的清单，一条命令出结果。Rust 编写，4 万 star，专治「下完 40GB 权重才发现 OOM」这种经典事故。

> 先量显存再谈理想，这才叫工程师

- 来源：GitHub Trending Daily
- 链接：https://github.com/AlexsJones/llmfit

## 9. menshen：本地优先的 AI 网关，密钥只存本机

V 友开源 menshen：上游密钥只放在本地 config.toml，不经第三方云代理，客户端只见到网关 token；用 glob 把模型路由到带权重的主备 provider，遇错误或 429 自动重试并做请求对冲，在你察觉之前完成切换，还支持多 agent 会话同步。适合一堆客户端共用一个号池的人。

> 密钥自己不藏好，早晚给别人打工

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264263

## 10. 有人用 Blender 按 1:1 比例把海口湾搬进了浏览器

作者在 Blender 5.3 里按真实比例重建海口湾：坐标对齐 WGS-84/UTM 49N，1 个单位就是 1 米，建筑轮廓取自 OSM 后逐栋清洗校准，云洞图书馆、天空之山、世纪大桥（176 根拉索）做成手工精模，浏览器里可以直接飞。AI Agent + Three.js + Blender 这条流水线，第一次看着不太像玩具。

> 别人用 AI 画图，他把整座城搬进浏览器

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264297

## 11. 中文 AI 引用信源数据集开源，附 robots.txt 自查工具

有人用固定题库连续几个月跑中文 AI 搜索，把回答实际引用的域名原始数据以 CC BY 4.0 开源，连同踩坑写出的匹配脚本一起放出，另附纯前端 robots.txt 核验工具，可自查站点是否对 AI 爬虫放行。做 GEO、AI 可见性监测的可以拿去当基线，省得再从零试错。

> GEO 这门玄学，终于有了一点数据

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264333

## 12. Claude Code 里 99,331 个 token 是怎么被工具描述吃掉的

作者实测：5 个 MCP server、193 个工具，光 JSON schema 就占 99,331 个 token，且每轮都随请求发出去。除了烧钱，工具名太相似还会让模型选错。四步优化压到 387 token：按项目作用域挂 server、删掉从不调用的工具、加白名单、最后按需加载。

> 一百多个工具摆着，模型挑了最错的那个

- 来源：Dev.to
- 链接：https://dev.to/mikao_zhao_8253a39fc2a76c/how-to-reduce-mcp-tool-token-usage-in-claude-code-measured-99331-387-tokensturn-2d31

## 13. 订单通知显示已发送，客户却没收到：四步 SQL 追查

后台写着「已通知」，客户还是在问货在哪——九成情况是 provider 收下了消息但没送达，而你的服务只要返回 200 就记成成功。作者给了一套按序执行的查询：先看同一订单事件是否重复发送，再查 provider 侧状态码与回调，最后核对手机号与模板审核状态。原则只有一条：信消息日志，别信订单状态。

> 200 只证明你收下了，不代表送到了

- 来源：Dev.to
- 链接：https://dev.to/mohamedfares/your-whatsapp-order-notification-never-arrived-a-four-query-trace-1ai0

## 14. C# 在 TIOBE 上接近腰斩，但不等于 .NET 退场

TIOBE 十二月榜单里 C# 评分跌到 2.99%，同比少了 4.27 个百分点，看着像腰斩。作者提醒该指数只统计公开搜索热度，并不等于开发者人数：GitHub 数据显示 C# 在 AI 工作流中渗透偏慢，但 NuGet 周下载量仍在增长。结论需要交叉验证，别拿一张榜单当判决书。

> 榜单塌了，代码还在跑，别急着转行

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/shanyou/p/23960044

## 15. AI Agent 的记忆系统到底怎么工作：四种架构与评测

整理自斯坦福 CS329Z 第七讲：记忆如何分类（工作、情景、语义、程序性）、存在哪里（上下文窗口、向量库、文件、参数），MemGPT 的分层换页思路，以及怎么评测一套记忆系统。想给自家 agent 加长期记忆又不想啃论文的，看这一篇基本够用。

> 记忆不是把上下文塞满，是知道该忘什么

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/leikooo/p/23958284

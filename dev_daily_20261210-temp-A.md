# 开发者日报 A 轨候选 2026-12-10

## 1. Hetzner 威胁关停 1000+ 台服务器，Better Stack 干脆自己做了云

Better Stack 从 2021 年起把上千台服务器放在 Hetzner，年支出七位数美元。今年 2 月，Hetzner 网络部门把他们的服务器判为「netscan」并锁机，周五晚 7 点德国没人接电话，客服只回一句「没把你全部服务器锁掉已经是通融」。创始人忍无可忍，索性自建云厂商，主打有 SLA、有人接电话的生产环境。

> 省钱省到最后，省出一个云厂商。

- 来源：HN Front Page
- 链接：https://betterstack.com/blog/hetzner-locks-our-servers/

## 2. 拆开 Intel 8087：对数指令的微代码比想象中复杂得多

1980 年随 8086 问世的 8087 浮点协处理器，把浮点运算提速约 100 倍，其中对数指令是最慢、最复杂的一条。作者用凿子撬开金属盖、在金相显微镜下拍出芯片高清图，逐行分析 1648 条微指令：算法以 CORDIC 为核心，再叠有理多项式逼近提升精度，历史还能追到 1617 年。

> 四十年前的微代码，今天看仍然头皮发麻。

- 来源：HN Front Page
- 链接：http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html

## 3. Google 开源 Anneal：用 Lean 4 形式化验证 Rust 程序

Rust 只保证 safe 代码的内存安全，unsafe 部分和更广义的正确性仍要靠人。Anneal 要求你提供程序、行为规格和证明三样东西，再逐项校验，输出一份人可读的「回执」：哪些已证明、哪些是假设、哪些不成立。项目目前是 alpha，官方措辞很诚实——还不是可信的正确性神谕，但已能当找 bug 的 oracle。

> 「能编译就能跑」这句话，终于有人来较真了。

- 来源：HN Front Page
- 链接：https://github.com/google/anneal

## 4. 有人把 Android 1.6 到 4.4 塞进了第七代 iPod Nano

GitHub 项目 OSoniPodNano 让第七代 iPod Nano 跑起 Android：1.6 流畅得离谱，4.4 反而比 4.0/4.2 更稳。作者没公布太多细节，但从演示看触屏、界面都能用。这类「把不可能塞进不可能」的折腾，价值不在实用，而在于证明老硬件的边界比厂商文档写的宽。

> 苹果不给的更新，社区自己刷进去。

- 来源：HN Show HN
- 链接：https://github.com/Shimku/OSoniPodNano

## 5. PQScan：一条命令扫出会被量子计算机打穿的加密

Ethoic 开源的 Rust 单文件工具，扫描仓库里的 RSA/ECC 密钥交换、ECDSA/EdDSA 签名、证书、配置，以及仍在协商经典密钥交换的在线 TLS 端点；顺带标出 RSA 小于 2048 位、DES/3DES/RC4、TLS 1.0/1.1、MD5、SHA-1 等当下就弱的口子。支持 CLI 和 GitHub Action，输出 text/JSON/SARIF，数据不出本地。

> 现在录走的流量，等量子计算机上线再解密。

- 来源：HN Show HN
- 链接：https://github.com/ethoic-inc/pqscan

## 6. 0.6B 小模型读完一遍上下文，直接分叉出五个并行头

rev0 认为 subagent 很浪费：主模型要把理解写成文字简报，每个子代理还要把同一份上下文再读一遍，五个子代理问一篇 4000 token 文档就要读 2 万 token。他们的做法是让模型「分叉」：共享上下文只处理一次，再在同一份 KV cache 上并行解出多个头。用 Qwen3 0.6B + LoRA 在笔记本上复现，150 道 SQuAD 上精度不降，五题里四题完全正确。

> 子代理开会，不如让模型自己分头干活。

- 来源：HN Show HN
- 链接：https://rev0.codes/research/subagents-are-inefficient

## 7. Hindsight：68k Star 的 Agent 记忆库，主打「会学习」

多数 Agent 记忆系统解决的是「把聊天记录捞回来」，Hindsight 想做的是让 Agent 随时间变聪明。它声称绕开了 RAG 和知识图谱的短板，在长期记忆任务上达到 SOTA；提供 server、Python 内嵌、MCP、LLM wrapper 等多种接入方式，MIT 协议。项目原名叫 Vectorize，公司现在直接改名叫 Hindsight AI。

> 记住不等于学会，这话说到点子上了。

- 来源：GitHub Trending
- 链接：https://github.com/hindsightai/hindsight

## 8. ruflo：83k Star 的「原版 Agent Harness」，主打多智能体蜂群

ruflo 把自己定位成 agent harness：部署多智能体蜂群、编排自治工作流、搭对话式 AI 系统。卖点包括自适应记忆、自学习、联邦协作、向量 RAG，以及原生接入 Claude Code、Codex、Hermes 等编码代理。TypeScript 写的，去年 6 月创建，已经攒到 8.3 万 Star，属于这波 agent 基础设施里热度最猛的一档。

> harness 越做越厚，模型反倒越来越像插件。

- 来源：GitHub Trending
- 链接：https://github.com/ruvnet/ruflo

## 9. Casdoor v4.35.0：JWT 令牌开始用 ML-DSA 抗量子签名

Casdoor 新版本让证书选 ML-DSA-44/65/87，令牌签名算法跟着选同一个，JWKS 按 RFC 9964 以 AKP 类型发布公钥。还支持 ML-DSA 配 ECDSA/Ed25519 的混合签名，两个都对才算有效。代价是令牌变大：实测 RS256 约 2.5KB，ML-DSA-65-ES256 约 6.7KB，ML-DSA-87 约 8.3KB，Cookie 放不下。

> 抗量子先抗上了，代价是 Header 变胖。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263461

## 10. 重维护 6 万 Star 的 MarkText：AI 让 PR 变多，审核却更难

作者今年 5 月重新接手沉寂数年的 MarkText，本想验证一个人能否低成本长期维护成熟项目。结果发现 AI 把「提交代码」的门槛打到极低：有人把 Issue 丢给 AI 就生成 PR，自己都解释不清改了什么；Review 一个 PR 有时比亲手修还贵。他的对策是改贡献指南——不反对用 AI，但提交者必须理解、能解释、做过测试，否则直接拒。

> AI 降低了写代码的成本，没降低背锅的成本。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263348

## 11. 香港全境像素志大更新：中环尖沙咀 3D 实景 + 120 条行山径

作者在浏览器里做了个免登录、免下载的香港 3D 地图：中环和尖沙咀用香港地政总署开放实景模型，Draco 分块流式加载加 Three.js 实时渲染，支持白昼、日落、维港夜景切换；120 条官方行山径配 5 米高程 DTM 和正射航拍地形，点「沿途飞越」镜头会沿海拔自动调整俯仰，左下角实时显示坡度、难度和累计爬升。

> 别人做地图，他直接把香港搬进浏览器。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263451

## 12. Nanbeige4.3-3B 的 GGUF 版：2.6 GiB 的 Agent 模型，缓存才是大头

南贝 12 月 8 日发布 Apache 2.0 的 Nanbeige4.3-3B，官方 GGUF 从 2.60 GiB 到 7.77 GiB（BF16）。它是 Looped Transformer，22 层跑两遍且各留一份 KV，f16 每 token 缓存 176 KiB，32K 上下文光缓存就 5.5 GiB。模型卡称 Terminal-Bench 2.1 得 68.57，远高于同尺寸对手。

> 权重 2.6G，缓存 5.5G，这账得先算清。

- 来源：Dev.to
- 链接：https://dev.to/ginigen_ai_010d9180cbbdb1/nanbeige43-3b-gguf-on-your-own-device-a-260-gib-agent-model-a-176-kib-per-token-cache-and-17i6

## 13. 给 Agent 做浏览器工具，别让它闭着眼睛点坐标

Loop 团队总结了浏览器自动化的三个坑：页面在两次调用之间就变了、坐标极脆、误点有真实副作用。他们的做法是把所有网页交互收进一个带 action 枚举的工具，共 23 个动作，每个动作都走同一条「校验、落地、可批准」管线：点击前先定位到具体元素和语义，UI 生成的批准文案能精确到「点击 Billed monthly 标签」，而不是笼统的「使用浏览器」。

> 让 Agent 点按钮，先让它知道自己在点啥。

- 来源：Dev.to
- 链接：https://dev.to/di_dev_1024/how-we-built-a-browser-tool-for-ai-agents-without-letting-them-click-blindly-40e6

## 14. 14B 模型 1.5 秒加载完：fal 开源 FlashPack 重排权重布局

模型加载慢，往往不是带宽不够，而是 PyTorch 逐个 Tensor 分配、读取、拷贝，几千个小操作累加成分钟级。fal 的 FlashPack 在保存时按大小和 dtype 把 Tensor 重排成少量连续宏块，索引放文件末尾；加载时只需几次大块读取，再配多线程并行 I/O、异步 GPU 传输和按需绕过 Page Cache。生产环境 H100 冷缓存下，加载从数分钟降到十几秒。

> 不是磁盘慢，是你把一次读取切成了几千刀。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/JuiceData/p/23921042

## 15. .NET 10 插件热插拔：五个坑，个个能把线上打挂

动态加载 DLL 的 Demo 只要 20 行，做成生产可用的热插拔要连撞五堵墙：Windows 锁住 DLL 无法覆盖、宿主与插件各加载一份接口导致 InvalidCastException、旧插件在途请求被强杀、静态字典缓存 Type 让 ALC 永远卸不掉。文章用 CollectibleAssemblyLoadContext 逐个拆解：契约程序集交回 Default 加载，私有依赖走内存流。

> Demo 只要二十行，生产要撞五堵墙。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/fits/p/23917457

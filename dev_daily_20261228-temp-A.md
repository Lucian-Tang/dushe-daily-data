# 开发者日报 A 轨候选 2026-12-28

## 1. SHA-512 的 37/38 步碰撞成了

清华团队把 37、38 步 SHA-512 的标准 IV 碰撞从理论推进到实际可行，39 步攻击复杂度降到约 2^101 次压缩。做法是新的消息差分结构，加上 SAT 驱动的特征搜索、早期中止过滤和缓存分组匹配。完整 80 步 SHA-512 暂无实质威胁，但安全余量正被一格格啃掉。

> 哈希还没破，只是门锁松了两圈而已

- 来源：HN Front Page
- 链接：https://eprint.iacr.org/2026/3595

## 2. Asahi Linux 7.4：M5 能点亮了

Asahi Linux 发布对齐 Linux 7.4 的进度报告：M5 设备树已提交、能启动到 framebuffer，M3 的 CPU 频率与能耗模型进入上游；音频侧解除 48kHz 限制，扬声器支持到 96kHz、耳机口 192kHz，减少重采样延迟和 CPU 占用。AVD 显示、macaudio 和 M3 USB 支持仍在推进。

> M5 刚发布就被开源补丁盯上了

- 来源：HN Front Page
- 链接：https://asahilinux.org/2026/12/progress-report-7-4/

## 3. 伪造人类鼠标花了四天

作者自动化一个网站时被反爬拦住，花四天研究「像人一样移动鼠标」。他发现站点不只看轨迹形状，还看 pointermove 频率、每次事件的位置数、点击时长与压力值：无头浏览器点击耗时 0ms、pressure 固定 0.5，曲线再完美也露馅。修好这些浏览器层信号后，问题才真正解决。

> 曲线仿得再像，点击 0 毫秒就露馅

- 来源：HN Front Page
- 链接：https://sylvestre.dev/blog/human-mouse-movement

## 4. Rust 的 LLM 政策为何失效

作者认为 Rust 的 LLM 政策基本是象征性的：它只是把「不请自来的 AI 补丁会被忽略」写成条文，既没让反对者满意，也没让支持者拿到明确路径，AI 代码照样走熟人评审混进来。根源在于政策靠维护者的判断与精力执行，评审者成了事实上的法官，写多少条款都替代不了人要不要看。

> 政策写得再好，评审不想看就是废纸

- 来源：HN Front Page
- 链接：https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/

## 5. 日本年度词：被 AI ギュられ

日本三省堂把「ギュられる」选为 2026 年度词：由 singularity 的头音节加被动后缀构成，意为「被 AI 碾压、淘汰」。词典编辑给的例句直白得扎心：再怎么学编程，最后也会被 AI ギュられ。连选词的编辑都承认，AI 吞掉海量用例，这份工作本身也受威胁。

> 年度词不是热梗，是一份裁员预告

- 来源：HN Front Page
- 链接：https://www.nippon.com/en/articles/-/58275

## 6. Agent-Reach：给 Agent 配眼睛

Agent-Reach 给 AI agent 装上「看全网」的能力：一个 CLI、零 API 费用，就能读和搜 Twitter/X、Reddit、YouTube、GitHub、B 站、小红书，输出结构化文本。支持接入 Claude Code、Cursor 等工具，也可当 MCP 或爬虫用，GitHub 已获 12.6 万星，适合做情报搜集和内容调研。

> 给 Agent 配了双不花钱的眼睛

- 来源：GitHub Trending Daily
- 链接：https://github.com/Panniantong/Agent-Reach

## 7. lusor：云端真机跑手机 Agent

lusor 想把 agent 带到手机上：云端批量部署真机 iPhone 和安卓设备，让模型直接操作手机完成流程。TypeScript 实现，主打 phone-use / mobile-automation 方向，支持 iOS 与 Android 自动化，提供设备编排与远程控制。适合做 App 自动化测试、手机端 Agent 实验。

> Agent 终于不用困在命令行里了

- 来源：GitHub Trending Daily
- 链接：https://github.com/lusor-ai/lusor

## 8. everything：开源重写全世界软件

HeyPuter 发起「everything」项目，要用开源方式从零重写全世界的软件：Photoshop、CAD、Office、电子表格等 SaaS 都在清单上。JavaScript 实现，已获 1.3 万星，社区按模块认领重写。野心极大，但目前更像一份路线图和早期原型集合，成色如何得逐个看。

> 开源重写全世界，先从 README 开始

- 来源：GitHub Trending Daily
- 链接：https://github.com/HeyPuter/everything

## 9. 给微信补一套个人开发者 API

开发者做了 chatvault-mcp：不改微信客户端、不碰协议逆向，把聊天记录、撤回消息、引用、合并转发、朋友圈、收藏、联系人等统一成结构化数据，支持 OCR 与语音转文字索引，240 万条消息联合搜索 0.2–1.6 秒。提供 MCP/REST/CLI 和事件驱动，还能接实时通话让 agent 旁听并对话。

> 微信终于有了一扇给 Agent 开的门

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267998

## 10. Rust OCI Runtime 让 AMD 跑 CUDA

作者用 Rust 写了个 OCI runtime，把 CUDA 兼容放到容器边界：启动容器前挂载兼容库、暴露 AMD GPU，运行时用 ZLUDA 和 hook 接管调用，还做了部分 SM80 SASS 到 PTX 的恢复。已有 golden tests 和真机测试，R9700 上跑通了几个端到端 AI 负载，MPL-2.0 开源。

> 不换显卡，先换掉容器的臭脾气吧

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267949

## 11. 16GB 手机跑 31GB 的 35B 模型

作者在 16GB 内存的安卓手机上跑起 31GB 的 Qwen4-35B-A3B：MoE 每次只激活 8 个专家，专家压到 2bit 存外存，常驻的放缓存；自写 C++/Vulkan 引擎让密集层跑 GPU、专家从存储流式读入，还做投机解码。Snapdragon 8 Gen 3 上读取峰值约 83 token/s、生成 9–13 token/s，离线就能自己写并装一个安卓小应用。

> 16G 内存跑 31G 模型，手机没炸

- 来源：Dev.to
- 链接：https://dev.to/ghorbelhamdi/how-i-fit-a-31-gb-model-on-my-android-phone-for-an-offline-ai-agent-2gn8

## 12. 11 次调用全 ok，Agent 却放弃了

作者问自家 agent「为什么面包变硬、饼干变软」，35 秒后它放弃了，但 Sentry 里 7 次模型调用、4 次工具调用全标 ok。于是他重做追踪，让 Director 调度 7 个各司其职的 agent，模型只说要什么、由代码决定调哪个工具，并把失败原因写进 trace，同样的问题现在能生成一段带配音的纸片剧解答。

> 链路全绿，问题没答上来，太经典

- 来源：Dev.to
- 链接：https://dev.to/hamdanesmail/why-does-bread-go-hard-but-biscuits-go-soft-11-calls-said-ok-and-my-agents-gave-up-43ll

## 13. 568 篇论文的 ADE 全景合集

有人整理了 Awesome ADE：智能体开发环境全景合集，截至 12 月 26 日收录 568 篇论文、347 个开源项目，每条都读过原文再写中英双语摘要。数据挺有意思：论文最热的是评测（133 篇）和 agent 回路；项目最大品类是编排器与交互界面，192 个项目围绕 Claude Code；94% 的项目没有配套论文。

> 论文和项目各玩各的，94% 互不相认

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/skyseraph/p/24091539

## 14. 人人都在造软件，却没人用

HN 帖「人人都在造东西，没人在用东西」拿到 1588 分。文章用数据串起来：2026 上半年 App Store 新上架约 56 万个翻倍，下载量只涨 2%；今年 Steam 新游戏 3.5 万款，六成评测不足 10 条；习惯打卡仓库两年涨 6 倍，九成以上 0 星。造一个比挑一个便宜，于是到处都是没人用的成品。

> 造的成本归零，用的理由也一起归零

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/leikooo/p/24091319

## 15. 28 年前烂尾的坦克游戏在终端复活

1998 年 Crack dot Com 倒闭前把未完成的坦克 RTS《Golgotha》源码放了出来，28 年后有人把它在终端里复活成《Calvary》：完整战役、过场、地图编辑器，还带 MOD 工具，能自己堆山放火山再按 F5 从驾驶位看效果。Rust 写的 ASCII 游戏，支持 Linux/macOS/Windows，MIT 开源。

> 28 年前的烂尾游戏，在终端里结案

- 来源：HN Show HN
- 链接：https://theasciiverse.github.io/calvary/


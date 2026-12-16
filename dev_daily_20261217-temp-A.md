# 开发者日报 A 轨候选 2026-12-17

## 1. 开源界集体上书国会：下载模型不是犯罪

开放智能基金会发起致美国国会的公开信，反对把开源与开放权重 AI 当违禁品。信中点名 Ban Artificial Superintelligence Act、SAFE AI Act、MONITOR Act、RSI Safety Act 与新提的 TRACE Act（H.R. 11301），后者要求平台记录下载外国模型者的身份。信中引 Bernstein、Junger 等判例论证代码属言论。

> 把下载模型当走私，码农先不答应

- 来源：HN Front Page
- 链接：https://openintelligence.foundation/protect-open-models/

## 2. AI 攻击工具正在给技术债开追缴单

Krebs 报道：ARTEX 这类 AI 自主渗透工具让数据泄露激增。ARTEX 于 2026 年 7 月上线 GitHub，10 月被作者下架，但代码已被 fork 出 CyberStrikeAI、Cairn 等数十个变种。FBI 警告它专打外围系统：合作方门户、移动后端、员工应用、销售支持、遗留服务，靠串联低危配置错误与泄露凭证取得管理员权限。HN 393 分、242 评论。

> 不是零日变多，是烂账终于被翻了

- 来源：HN Front Page
- 链接：https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/

## 3. 纯 WebGL 2 实时渲染体积云，浏览器里就能飞

Cloud Lab 上线一个纯 WebGL 2 的体积云实验：云层在浏览器里实时渲染，可拖拽太阳改光照，调密度与风场，支持 WASD 飞行、预设镜头、随机种子和 12 秒录屏，还能按当前画幅导出干净 PNG。页面注明需要 JavaScript 与 WebGL 2，另提供引擎下载。HN 331 分、60 条评论。

> 显卡：谢谢，我本来还想休息一下

- 来源：HN Front Page
- 链接：https://cloud-lab-lovis.vercel.app

## 4. Ueyama 把 Unix 动态链接器从 libc 里拆出来

Rui Ueyama 与 Takahiro Shinagawa 的论文在 loader 与 libc 间定义一层小接口：loader 只管加载、链接和 TLS，其余归 libc。团队据此重排 glibc、musl 与 FreeBSD libc（不改 ABI），还从头写了新 loader，可配这三家 libc，并加加载期全程序分析强化控制流保护。

> 折腾 libc 的日子，终于可以收尾了

- 来源：HN Front Page
- 链接：https://arxiv.org/abs/2612.23815

## 5. OpenAI 官方开源 Codex 插件示例集

openai/plugins 是 Codex 插件示例集：每个插件放在 plugins/<name>/，必须带 .codex-plugin/plugin.json 清单，可附 skills/、.mcp.json、agents/ 等。示例有 figma、notion、iOS/macOS 构建、expo、netlify 等，市场文件在 .agents/plugins/marketplace.json。

> 插件协议先立规矩，生态慢慢收网

- 来源：GitHub Trending Daily
- 链接：https://github.com/openai/plugins

## 6. 免费 C# IDE「Passenger」：自带调试器与热重载

Zaneris 开源的 Passenger 是跨平台 C#/.NET IDE（Windows、macOS、Linux），基于 Avalonia，构建于 .NET 11、支持 C# 15。内置 Roslyn 编辑器与自家调试器，可从断点 Step Back 回看来路，还有 Hot Reload、CPU/内存 profiler、XAML 预览和给 coding agent 用的 MCP server。

> 免费还带 profiler，付费 IDE 沉默

- 来源：GitHub Trending Daily
- 链接：https://github.com/Zaneris/passenger

## 7. Rust 重写 Minecraft 26.3，能进老存档

horizon-rust/horizon 号称从零用 Rust 重写 Minecraft 26.3，可直接打开已有世界、连现有服务器，Java 版 26.3 客户端也能进其官方 SMP。项目提供三平台启动器，但仍需自备 Minecraft: Java Edition；README 强调只从 playhorizon.dev 或仓库 Releases 下载。现已 14.6k star。

> 用 Rust 重造方块世界，先别谈性能

- 来源：GitHub Trending Daily
- 链接：https://github.com/horizon-rust/horizon

## 8. 3 MB 的 Mac 清理工具：2 秒扫完，还开源

V2EX 用户开源的 Whisk（轻扫清理）用 Swift + SwiftUI 写，安装包 3 MB 多，自测扫一遍不到 2 秒。清理范围含应用缓存、日志、旧安装包，以及 DerivedData、npm、pip、Homebrew 等开发垃圾，拿不准的标「需确认」不默认勾选。卸载会连配置、缓存、容器一起找；AI 解读可选，只发路径与大小。GPL-3.0，需 macOS 26+、Apple 芯片。

> 三家清理软件收订阅，人家 3 MB 搞定

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265320#reply0

## 9. DevTools 扩展 NetSnap：抓包导出还能自动脱敏

NetSnap 是基于 Manifest V3 的 Chrome/Edge DevTools 扩展，无外部依赖。打开面板执行业务操作即可按会话记录请求，查看请求头、Payload、响应头与正文；支持按 URL、方法、状态码过滤，只导出勾选请求或当前筛选。能一键复制可读文本，或导出 TXT/JSON/HAR，分享前可对认证头、Cookie 打码。

> 发 HAR 之前，先把里头密钥打码

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265270#reply0

## 10. Capy：让多个 AI 共享你看过的屏幕

Capy 是 Rust + Swift 写的 macOS 本地工具：后台记录你允许采集的前台窗口文字，再通过本地 MCP 供 Claude Code、Codex、Antigravity、Cursor 按需查询，省得在几个 AI 间反复粘贴背景。要求 Apple Silicon + macOS 14+，需屏幕录制与辅助功能权限；全本地无遥测，SQLCipher + 钥匙串加密。

> 换窗口补上下文的苦，终于有人管了

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265137#reply2

## 11. 永不切中文模式的输入法：拼音直接喂给 AI

UnimeType 的思路是全程停在英文模式：要打中文就把拼音当英文敲完，再交给 AI 转成中文，从此不再手动切输入法。作者称上线两个月已替换掉自己的默认输入法，日常首次转换接受率 90% 以上，延迟约 500ms，vscode、终端、微信、figma 乃至游戏里都不用切换。支持 BYOK 免费用，推荐 DeepSeek、GLM、Kimi 等模型。

> 治了二十年中英切换，答案是别切

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265068#reply46

## 12. Claude Code 并行开会话的隔离方案

文章讲清 Claude Code 的两种隔离：subagent 在同一会话内分活，各有独立上下文窗口、只回报摘要；git worktree 给每个会话独立检出与分支。二者可叠加：subagent frontmatter 写 isolation: worktree，改完自动删。坑也点了：worktree 从默认分支而非 HEAD 拉出，.env 需靠 .worktreeinclude 带入。

> 并行改同一个仓库，先学会做隔离

- 来源：Dev.to
- 链接：https://dev.to/techpulsedaily92/claude-code-subagents-git-worktrees-running-parallel-sessions-without-colliding-2026-14h3

## 13. 删了 .env，AI agent 照样从 git 翻出来

文章提醒：.env 只要曾经 commit 过，删文件加进 .gitignore 都没用，它仍在历史里，能跑 shell 的 AI agent 一句 git show <commit>:.env 就读出密钥。作者给了自检命令 git log --all --full-history --oneline --name-status -- '*.env*'，只列提交与文件名，一分钟能查完。

> gitignore 不是删除键，历史照样卖你

- 来源：Dev.to
- 链接：https://dev.to/kozerkarol/you-deleted-env-your-ai-agent-can-still-read-it-from-git-5coa

## 14. 聊天记录不算完成证明：Temporal 的答案

张善友对照两条持久化 Agent 路线：Microsoft Agent Framework 的 Durable 扩展用 Entity 快照，Schema 2.0.0 把 completionReceipts、terminalResults 等控制状态与 conversationHistory 拆开；Temporal 走事件溯源，Event History 本身就是完成证明，完成后重放不再执行。

> 光有聊天记录，重启后谁知道干到哪

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/shanyou/p/23994366

## 15. MQTT 5.0 的 27 个属性，谁偷了 traceId

一篇把 MQTT 5.0 属性段讲透的长文：从订单消息里 traceId 在 UserProperties 中消失切入，列出五种互不相干的原因——对端是 3.1.1 没有属性段、属性挂在 CONNECT 上、挂错报文、CONNECT 的 0x17 关了诊断、桥接或规则引擎没透传。文中强调「不认识的属性可以忽略」是误读，标识符不合法即 Malformed Packet。

> traceId 丢了别猜，先看对端版本

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/hugogoos/p/23900231

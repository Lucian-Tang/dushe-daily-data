# 开发者日报 A 轨候选 2026-12-16

## 1. 苹果迟迟不回，研究员直接公开 iOS 沙盒逃逸零日

安全研究员 lostfnm 公开 hotd0g：影响 iOS 15.0 至 27.3 RC 的沙盒逃逸，从 siriactionsd 的 XPC 接口入手、串联 PhotosFileProvider 缺陷，可读写 /private/var/mobile 下容器、媒体与 Library 目录（不含 Keychain 与 TCC）。作者称报告后长期无回应才公开，GitHub 附完整分析。

> 等不到回应，那就让全世界一起看

- 来源：HN Front Page
- 链接：https://github.com/lostfnm/hotd0g

## 2. 不用麦克风：MacBook 靠加速度计 800Hz 读出你敲了什么

项目 keytremor 利用 Apple Silicon MacBook 内置加速度计和陀螺仪，在 macOS 26/27 上无需授权、没有提示就能每秒采样 800 次。每个按键都会让机身产生位置各异的微小震动，把 130ms 波形喂给小神经网络即可还原字符；演示里模型逐字读出了训练时没见过的《独立宣言》片段。仓库另附浏览器小游戏和防御方案。

> 没权限也没弹窗，键盘自己就招了

- 来源：HN Front Page
- 链接：https://github.com/ds-kimi/keytremor

## 3. 15 个项目、1458 万行 Lean：匿名 Claude 证明被独立验完

Alpöge 12 月 7 日公开 41 条 Lean 命题后，收到 15 份匿名提交的证明工程。MIT 的 Andrew Sutherland 用 Claude Code 在沙箱中逐一构建、比对原始命题，并用多个独立证明检查器复核。15 个项目合计 100,327 个模块、14,577,554 行 Lean 代码，输入与日志均做了 RFC 3161 时间戳。结果页显示所有检查已完成。

> 一千多万行证明，最终只认检查器

- 来源：HN Front Page
- 链接：https://math.mit.edu/~drew/alpoge-anon-claude/index.html

## 4. Ask HN：初级开发用 AI 写到飞起，怎么避免自己变笨？

一位初级开发者发帖说，AI 让生产力暴涨，但他担心自己只是 agent 的人肉代理：日志一滑而过，新知识留不住，真正的工程能力没长。他问怎样在提效的同时保持学习和成长。评论区围绕「先自己想再问模型」「把 AI 当 reviewer 而非代笔」「刻意做不带 AI 的练习」展开争论，也有人承认自己已经离不开补全。

> 别最后只会给 Agent 递键盘

- 来源：HN Front Page
- 链接：https://news.ycombinator.com/item?id=50906074

## 5. OpenAI 发布 Skydive：动嘴操作电脑，速度号称快 10 倍

OpenAI 推出 Skydive，一个跑在 ChatGPT macOS 桌面端里的电脑控制界面：说话或打字下指令，看它实时点击、输入、切换应用，中途还能插话改方向。官方称速度比现有 computer use 快 10 倍以上，并为此重做了安全栈，目前有明确使用限制。HN 上拿到 1588 分、1359 条评论，讨论集中在权限边界与失控风险。

> 嘴比手快十倍，翻车大概也快十倍

- 来源：HN Front Page
- 链接：https://openai.com/index/meet-skydive/

## 6. Decepticon：15k star 的自治红队 Agent，正整体改写 Rust

BitterSecurity 开源的 Decepticon 定位自治红队/渗透测试 Agent，用 Python 编写、基于 LangChain 和 LangGraph，可自行规划侦察、验证利用并输出报告。项目已有 15.2k star，README 自嘲「又一个 AI 黑客？大概又是跑个 nmap 写报告」，但强调做的是完整攻击链。团队正在把全部代码迁往 Rust，并开发三端桌面应用。

> AI 黑客满地走，能跑通链路才稀有

- 来源：GitHub Trending Daily
- 链接：https://github.com/BitterSecurity/Decepticon

## 7. context-mode：把工具输出踢出上下文，号称省 99% 字节

mksglu 开源的 context-mode 是本地插件，支持 Claude Code、Codex、Cursor 等 11 种 coding agent。它把命令输出放进沙箱并用 SQLite FTS5 建索引，需要时再检索，避免大段日志灌满上下文；README 称可减少 99% 上下文字节，零遥测。项目已获 40.9k star、npm 下载 120 万次。

> 上下文不是垃圾桶，别啥都往里倒

- 来源：GitHub Trending Daily
- 链接：https://github.com/mksglu/context-mode

## 8. Kronos：把 K 线当语言的开源金融基础模型，45 家交易所训练

Kronos 号称首个开源的金融 K 线（蜡烛图）基础模型，训练数据来自全球 45 个以上交易所，把 OHLCV 序列当作一种语言来建模，可用于走势预测与下游微调。仓库同时放出模型权重、推理代码和在线 demo，已获 49.3k star。对量化研究和金融时序 AI 来说，它补上了通用时序模型之外的一块专用底座。

> K 线也配大模型，量化研究员先冲

- 来源：GitHub Trending Daily
- 链接：https://github.com/shiyu-coder/Kronos

## 9. 被 region not supported 逼疯，他给几百同事写了局部代理

作者团队用 Google Antigravity 时常踩坑：共享代理开了仍提示地区不可用，Electron 桌面端配代理后黑屏转圈，终端里的 agy CLI 又不走系统代理。他用 Go 标准库写了只监听 127.0.0.1 的局部转发工具，只接管 Antigravity 流量，不改全局代理、免管理员权限；新版补了 Wails 深色界面、Linux 支持和两跳前置中转，已在 GitHub 免费发布。

> 只拦一个 App，别绑架整台电脑

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265000

## 10. 半天用 Rust + GPUI 复刻 JetBrains Git 面板，专治 AI Diff 难审

开发者用 Rust 和 GPUI 写了个原生 macOS 小工具 Gitty，复刻 JetBrains 风格的 Git 管理体验，主打配合 AI Agent 审 diff：终端里执行一行 gitty 就能拉起当前仓库的变更视图，不用为了看 diff 再开一个重型 IDE。项目刚发布 v0.0.1，作者坦言是自用随手写的，稳定性未知，后续边用边改。

> 看个 diff 而已，别逼我开 IDE

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264868

## 11. GEO 踩坑记：NOARCHIVE 会让 Bing Copilot 不给你链接

作者做 GEO 时踩到两个隐蔽坑：Bing 文档写明 noarchive 会让页面「不在 Chat 和 Copilot 中给链接」，微软还将在 2027 年更换标签体系；另外 robots.txt 一刀切封 AI 爬虫会把训练和检索一起封死，正确做法是只拦训练 UA、放行搜索 UA。为此他开源只读工具 dsh-geo，65 条规则覆盖五个维度，还能当 CI 门禁。

> 别把 AI 流量和爬虫一起埋了

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264858

## 12. 26 个 PDF/图片工具全在浏览器跑，上传？不存在的

开发者做出 Rondel：26 个文档和图片工具全部在浏览器标签页里用 WebAssembly 完成，文件不上传服务器。功能覆盖 PDF 压缩、合并、签名、涂黑、去元数据，图片压缩、转格式、去 EXIF 定位，以及 Word 预览、文档对比和证件安全副本。作者认为「我们不上传文件」不能只写在落地页，于是把断网检查写进构建测试来证明。

> 敏感合同别上传，让浏览器自己干

- 来源：Dev.to
- 链接：https://dev.to/faidterence/i-built-26-pdf-and-image-tools-that-never-upload-your-files-and-tests-that-prove-it-4lim

## 13. Safari 开始发 Sec-GPC 请求头，网站这下必须表态了

苹果在 iOS、iPadOS、macOS 和 visionOS 27.3 中加入 Global Privacy Control 开关。用户开启后，Safari 会在每个 HTTP 请求里带上 Sec-GPC: 1，按 W3C 草案表达「不要出售或共享我的数据」的偏好。文章梳理了服务端如何检测该请求头、如何与现有隐私合规流程对接，以及前端如何展示和测试开关，提醒开发者这类流量很快就会出现。

> 用户说别卖，代码就别装作看不见

- 来源：Dev.to
- 链接：https://dev.to/dsg319/global-privacy-control-safari-what-developers-should-do-now-35hi

## 14. DeepSeek 悄悄换 checkpoint：Terminal-Bench 从 39 涨到 61

DeepSeek 没改模型名也没调价，直接切换 API 背后的 checkpoint 到 V4.1-Flash-1214。同评测脚本下 Terminal-Bench 4.1 从 38.9 升到 61.1，Science 子项从 11.3 到 46.5。文章称底模未换，提升主要来自后训练与并行工具调用；官方称用英伟达 GPU 与昇腾 950DT 联合训练。

> 名字没变价没变，分数却偷偷涨了

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/badhope/p/23981524/deepseek-v4-1-flash-1214-terminal-bench-61

## 15. 8GB 显存跑 Qwen4-35B-A3B：双路线实测 30+ tok/s

一台 RTX 4060 Ti 8GB、32GB 内存的机器实测阿里 Qwen4-35B-A3B 超稀疏 MoE：总参数约 57B、每 token 只激活约 3B、原生 1M 上下文。用 Strata 的显存/内存/SSD 三层方案，把专家放内存、n-gram 表放 SSD，最快 50+ tok/s，日常端到端约 30 tok/s，128K 上下文加载约 15 秒；作者还对比了 GGUF 路线。

> 8G 显存也敢碰 57B，分层救场

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/atom-of-galaxy/p/23982957

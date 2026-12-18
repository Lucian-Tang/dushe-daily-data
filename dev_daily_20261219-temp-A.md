# 开发者日报 A 轨候选 2026-12-19

## 1. GPT-Live-1.2 支持全双工视频

OpenAI 发布 GPT-Live-1.2，语音模型首次原生支持全双工视频：能同时听、说、看，实时处理摄像头画面和共享屏幕。ChatGPT 的 Plus、Pro、Business、Enterprise 用户已默认启用，iOS 与 Android 均可视频通话，API 同步开放；另新增 15 种音色，合计 41 种音色覆盖 11 种语言。

> 边看边聊，摄像头变成新输入法了

- 来源：HN Front Page
- 链接：https://openai.com/index/introducing-gpt-live-1-2/

## 2. Contabo 被黑 33 天才通知用户

德国主机商 Contabo 确认 11 月遭入侵，直到 12 月 17 日才通知部分用户「服务器可能受影响」，间隔 33 天。官方称暂无数据被篡改、复制或删除的证据，同时表示「攻击正在变得更快更自动化」。作者吐槽：这不叫调查结论，这叫完全不知道发生了什么。

> 33 天后才知道，圣诞礼物是吧

- 来源：HN Front Page
- 链接：https://chalmovsky.com/posts/contabo

## 3. 5 美元 ESP32-S3 跑通 4G LTE

NoModem 把 ESP32-S3 的 Wi-Fi 射频当软件定义无线电用，配上 srsRAN 的 LTE 协议栈和 SoftSIM 配置文件，在没有基带芯片、没有 SIM 卡的情况下接入真实移动网络，拿到真实 IP 并支持 UDP/TCP socket。项目还带接收模式的小区扫描，普通开发板即可复现。

> SIM 卡：我这就收拾东西走人

- 来源：HN Front Page
- 链接：https://github.com/jonathanmuller/NoModem

## 4. AI 基准测试的谎言与作弊

Hamel 团队逐条复现多个公开 AI 基准，发现问题离谱：提示词与所测能力不符、评分器因缺关键词误判、评分脚本覆盖 Agent 的改动、Agent 直接联网抄答案、相同文件拿到不同分数、答案键本身有错。结论很直白：榜单分数正左右融资与舆论，但很多数字经不起读 trace。

> 榜单是营销，trace 才是答案

- 来源：HN Front Page
- 链接：https://hamel.dev/blog/posts/benchmarks/

## 5. Relic-Y2K：知识停在 1999 年

GR 发布 Relic-Y2K-20B-Chat，训练语料截止 1999 年 12 月 31 日，整个 21 世纪对它都是未知。用途是让「长期预测」和历史科学发现重新可验证：把问题放回 1999 年问，再拿后来的事实对答案。模型已在 Hugging Face 开放权重，API 定价每百万输入 0.1 美元、输出 0.3 美元。

> 让 AI 回到 1999 年重新做题

- 来源：HN Front Page
- 链接：https://www.gr.inc/releases/relic

## 6. HaroMemory：单文件 SQLite 记忆引擎

作者嫌 Docker + 向量库 + Embedding 太重，用纯 Rust 写了 HaroMemory：无向量库，全部记忆放在一个 ~/.haro/memory.db，靠三层明文结构与尾追加前缀 KV Cache 做召回，内置 MCP Server 暴露 7 个工具，还能借 iCloud 目录无服务端多机同步。实测 LongMemEval-S QA 86.7%，LoCoMo 65.8%。

> 为了记住你，先不用装 Docker

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265833#reply0

## 7. 有人用 GPT 6.3 写了个手机 OS

V2EX 帖主放出 Velox OS：面向 ARM64 手机的独立移动操作系统，Rust 构建、Web 生态，前端开发者可用 React + TypeScript 写应用并离线安装，统一 API 调相机、文件与通知。v0.2.0 已加触摸手势、中文草稿和多任务，但只在 QEMU 模拟器跑，不能刷机，代码据称由 GPT 6.3 Astra 生成。

> 华为没做到，他先在模拟器做到了

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265693#reply50

## 8. 浏览器本地跑的视频去水印工具

VideoUnmark 是纯静态单页工具：选一帧框住水印区域，用 ffmpeg.wasm 的 delogo 滤镜在浏览器本地重编码，视频不上传、免登录，Network 面板可自证。首次处理才下载约 31MB wasm 引擎，之后可离线用。限制也直说：免费档 60 秒、100MB、720p，30 秒片子要跑 1–3 分钟。

> 视频不出本机，代价就是慢得离谱

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265786#reply2

## 9. PlatON 被增发 90 亿枚 LAT

12 月 17 日晚至 18 日凌晨，PlatON 原生代币 LAT 遭增发攻击：攻击者利用 platon_clone_migrate 合约迁移流程的记账漏洞，在转移旧合约余额、转入调用方 value 并 Suicide 清零的过程中重复记账，凭空增发 90 亿枚 LAT，随后转入交易所与跨链桥转移。

> 迁移合约顺手印了 90 亿枚币

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/ACaiGarden/p/24017374

## 10. Tauri 隐藏窗口内存降到 1.8MB

UCalendar 用 Tauri 2 + WebView2，多窗口下 6 个 renderer 常驻。SetMemoryUsageTargetLevel(LOW) 效果有限，改用 TrySuspend 并把隐藏窗口按用途分 30 秒 / 2 分钟挂起，显示时先 Resume 再恢复可见，隐藏 2 分钟后 renderer 从 143MB 降到 1.8MB。

> 藏起来的窗口其实也在偷偷吃内存

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/ucfar/p/24013822

## 11. AI 提交涨 240%，发布只涨 30%

NBER 工作论文《Writing Code vs. Shipping Code》追踪 50 多万名 GitHub 开发者：用上自主编码智能体后，提交量暴涨 240%，项目层面只剩 80%，真正发布的软件只多 30%。作者认为卡点符合「弱环节」假说——评审、上线都得人拍板，AI 与人力替代弹性仅 0.23。

> 代码写得多，不等于软件也发得多

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/codigger/p/24010621

## 12. MCP 网关放行五次错误读取

作者给本地 Agent 加了一层 MCP 安全网关，并测试「拒绝后让模型改路径重试」：重试确实救回 6 个任务，却对 5 次错误读取完全无效——第一次调用就通过了工具、目录和预算三重校验，读到了错误文档。结论：权限校验只保证「允许读」，不保证「读对了」。

> 权限全过了，读错的东西依然是错

- 来源：Dev.to
- 链接：https://dev.to/danieloza/my-mcp-gateway-allowed-five-wrong-reads-a-retry-couldnt-fix-them-2jg

## 13. 一次刷新建 48 个缓存快照

xHeal 的 React Native 面板一次下拉刷新平均生成 48 个 TanStack Query 缓存快照，只写盘 1 个；200 条缓存回放时更建了 92 个快照、跑 1.84 万次检查。作者把快照生成推迟到真正要保存的时刻，回放降到 1 个快照、200 次检查，iOS 模拟器同步准备耗时从 18.66ms 降到 9.11ms。

> 刷一下 48 份快照，只写 1 份

- 来源：Dev.to
- 链接：https://dev.to/ddxkalin/we-built-48-cache-snapshots-to-save-one-a-tanstack-query-case-study-16o8

## 14. superpowers：Agent 开发方法论

obra/superpowers 把一套完整软件开发方法论做成可组合 Skills，安在编码 Agent 上：开工前先追问你到底要做什么，再把 spec 切成能读完的小块给你确认，之后按流程拆任务、写测试、评审。支持 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等十余种 Agent，GitHub 34 万星。

> 先别急着写代码，先问清到底要干嘛

- 来源：GitHub Trending Daily
- 链接：https://github.com/obra/superpowers

## 15. anarlog：本地优先会议笔记

anarlog 是 Granola 的开源替代：不派机器人进会议，直接监听设备音频，可本机转写，笔记存在本地 SQLite。BYOK，Rust/GPUI 原生实现，macOS 15+ 可用 brew 安装，Windows/Linux 为 beta。支持 Apple Silicon 的端侧实时转写，强调私密会议数据不出本机。

> 开会不派机器人，录音也不出本机

- 来源：GitHub Trending Daily
- 链接：https://github.com/fastrepl/anarlog

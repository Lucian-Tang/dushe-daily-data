# 开发者日报 A 轨候选 2026-12-15

## 1. 礼貌回复成了攻击面：六个字就能摸清你的邮箱底细

安全公司 IRONSCALES 记录了一起针对律所的攻击：邮件正文只有「收到我上一封邮件了吗」，无链接无附件，连 References 头都伪造了历史会话，SPF/DMARC 全过。真正的载荷是收件人的回复——回一句就确认了邮箱活跃、有人值守、会搭理陌生人以及响应速度，四个情报点零成本到手。在 AI 画像时代，礼貌本身成了可采集的数据。

> 回一句礼貌的，情报就自己送上门了

- 来源：HN Front Page
- 链接：https://smarterarticles.co.uk/politeness-is-a-security-risk-why-every-reply-feeds-the-profiling-machine

## 2. Pomar：5 万行代码 48 毫秒编译完的小众系统语言

Pomar v0.1.0 是个用 C99 写的单二进制编译器，50k 行代码调试构建约 48ms、峰值内存 48MB，没有借用检查器也不依赖 LLVM，代码生成用 tinygen 并行。它把副作用都印在调用点：set、&mut、own、#alloc、#unsafe、orelse 这些标记一眼可查，整个语言指南不到 1000 行，明摆着是给人和 AI Agent 一起读的。

> 编译快到没时间摸鱼，副作用还全写脸上

- 来源：HN Front Page
- 链接：https://bbodi.github.io/pomarlang/

## 3. OXIL：64GB M1 Max 上冷启动近百万 token 上下文只要 24 秒

开源推理引擎 OXIL 用 Rust + C++20 基于 libmlx 写了手搓 Metal kernel，把约 98.6 万 token 的活跃上下文塞进 43.2GB 内存，服务器重启后从 NVMe 恢复冷缓存仅 24.1 秒；解码 102–135 tok/s，prefill 717 tok/s。目标很明确：让 64GB 的 Mac 本地也能跑长上下文 coding agent。

> 本地 Agent 的续命丸，苹果硅用户先吃

- 来源：HN Front Page
- 链接：https://github.com/zach0028/oxil/blob/main/docs/ARCHITECTURE.md

## 4. Rails 核心成员把并发设计搬进 TLA+：rails-formal 开源

Rafael França 开源 rails-formal，给 Ruby on Rails 的并发设计建 TLA+ 形式化模型，用模型检验器把竞态、死锁这类只在线上偶发的问题提前算出来。项目目前 59 star，属于探索性质，但它把「形式化验证」从航天和数据库圈子往日常 Web 框架里拽了一步，评论区照例在吵值不值得。

> 与其线上抓鬼，不如先让模型把鬼算出来

- 来源：HN Front Page
- 链接：https://github.com/rafaelfranca/rails-formal

## 5. 有了 LLM 就扔掉五十年工程经验？这位开发者开骂了

Samuel Lissner 发文质疑当下的 AI 开发狂潮：代码变便宜是好事，但很多公司没拿它还技术债，而是加速生产没人维护的「大泥球」。他认为 agent 舰队、自动 code review 本身没问题，问题在于用盲目速度和表演式生产力取代质量、工艺和人的判断，说这是「让熵机器摧毁系统质量」。

> 代码产量上去了，技术债也跟着涨停

- 来源：HN Front Page
- 链接：https://slissner.com/posts/has-the-tech-industry-just-gone-mad/

## 6. OpenAI 开源 Codex Skill 目录，29.7k star 却挂着弃用告示

openai/skills 仓库把 Codex 可用的 Agent Skills 按 .system、.curated、.experimental 三档开放，装完重启 Codex 即可复现团队能力，已揽 29.7k star。README 顶上却写着「本仓库已弃用」，让人迁去 openai/plugins。一边是 Skills 标准的号召力，一边是 OpenAI 换招牌的速度。

> 仓库还热乎，官方已经让你搬家了

- 来源：GitHub Trending Daily
- 链接：https://github.com/openai/skills

## 7. LibreDesk：单二进制自托管的开源客服工单系统

LibreDesk 是 Zerodha 团队开源的客服系统，支持邮件、在线聊天和 WhatsApp 渠道，主打单二进制部署、自托管，功能覆盖收件箱、渠道接入和会话管理。想替换 Zendesk 又不想被按坐席月付拿捏的团队可以看看，今天登上 GitHub Trending。

> 客服系统自己部署，账单也自己扛

- 来源：GitHub Trending Daily
- 链接：https://github.com/abhinavxd/libredesk

## 8. HeyGen 开源 HyperFrames：写 HTML 就能渲染视频

HeyGen 把自家 AI 视频编辑器开源了，项目用 Apache 2.0，核心思路是「写 HTML、渲染 MP4」：可以让 Claude Code、Codex 直接改画面，也能用免费 Studio 应用做重剪和复刻。仓库目前 98 个 issue、184 个 PR，迭代非常滚烫，定位是给 agent 用的视频编辑基础设施，而不只是又一个剪辑 GUI。

> 前端终于把饭碗端到视频剪辑桌上

- 来源：GitHub Trending Daily
- 链接：https://github.com/heygen-com/hyperframes

## 9. 不换证书 2027 年 3 月网站可能直接红屏，有人做了检测工具

V2EX 用户 Disgg 开源 UpdateTLS，检测后量子混合密钥交换 ML-KEM、Chrome 2027 ECDSA 证书链停信风险、100 天短周期证书和国密 TLCP 1.1。他测了 1500 个站点：全球样本 PQC 支持率 65.1%，国内仅 10.1%；国内 25.3% 仍用一年期证书。工具还提供只读本地探针，可离线出 CBOM 报告并支持 MCP。

> 证书到期不可怕，可怕的是没人管它

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264458

## 10. Chrome 插件 DSQuick 加入网页 Agent：能自己改页面了

这个开源 Chrome 插件新增了个网页 Agent：先读当前 DOM 结构，再生成一段脚本，用户可以在聊天里看代码、试跑、撤销，满意后保存并开启自动运行。典型场景是隐藏广告元素并收起留白、加暗色模式、展开评论后按时间筛选作者回复。插件也提醒：网页内容会发给所配的模型服务，密码验证码自己填。

> 广告块能藏了，广告请求假装没看见

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264599

## 11. 安卓离线 TTS Bellbird：手机 NPU 本地跑 2B 语音模型

开源项目 Bellbird 把 VoxCPM2 这个 2B 语音模型直接放到手机 NPU 上运行，没有 INTERNET 权限，设为系统默认 TTS 后可在 Legado、静读天下里熄屏听书，支持本地克隆音色。首版只适配骁龙 8 至尊版，模型 1.59GB，小米 15 熄屏实测连续 2.3 小时、功耗 3.6–4.4W；作者在征集更多机型数据。

> 听书不联网，隐私和电量总得选一个

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264633

## 12. 审计 76 个头部仓库：AGENTS.md 已经赢了 CLAUDE.md

作者扫描了 GitHub 218 个高星活跃非 fork 仓库，85 个（39%）提交了 CLAUDE.md 或 AGENTS.md，剔除 9 个技能包后审计 76 个生产项目。AGENTS.md 占 93.4%，只有 5 个仓库单独用 CLAUDE.md，23.7% 两者都有并用 symlink 或一行 @AGENTS.md 指向彼此。起因是自家 CLAUDE.md 膨胀到 10.7 万字符。

> 规范文件也内卷，最后赢的是能互相@的

- 来源：Dev.to
- 链接：https://dev.to/cdbuckner/we-audited-claudemd-and-agentsmd-across-76-top-github-repos-2aim

## 13. 25MB 日志写掉 287GB 磁盘：AI 命令行的二次方 bug

google-antigravity/antigravity-cli 的 issue #1641 称：agent 起了个常驻后台测试进程，每秒重绘状态块，模型回合结束后没人取消也没人读输出，CLI 于是每秒清空并从头重写日志文件。日志按每秒约 1KB 涨到 25MB，3.5 小时写掉 287GB 磁盘。作者没复现，只借这个旧瓶装新酒的 O(n²) 错误讨论 AI 工具的基础工程。

> AI 写代码很快，写日志更是快到离谱

- 来源：Dev.to
- 链接：https://dev.to/korayyalcin/287-gb-for-a-25-mb-log-the-quadratic-bug-hiding-in-just-write-the-whole-file-4lkn

## 14. 给 Agent 上牢笼：WSL2 Docker 沙箱与 MCP 密钥隔离实战

博客园作者拆解 Kith 项目如何让 Agent 安全执行真实工作流：WslDockerSandbox 用只读容器、cap-drop=ALL 和 realpathSync 防路径穿越；ExternalMcpManager 按轨道隔离浏览器、发信、数据库 MCP 的密钥；登录环节用无感探活加哨兵 Cookie 防串号，再由 CdpLiveView 让人接管；外部写入靠幂等台账防重复发布。

> 不放提示词里祈祷，拿代码把边界焊死

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/smilexmr/p/23972724

## 15. ARTS 1213：滑动窗口、偷 AI 密钥的漏洞链和失效的 Agent 规则

本周 ARTS 先讲最长无重复子串的滑动窗口写法，重点是用 HashMap 记录字符最近位置、left 取 max 防止回退；Review 环节复盘 PostHog 安全事件：攻击者把 MCP server 漏洞、废弃接口 SQL 注入等小问题串成链，拿走 329 个第三方 AI 厂商 key；最后聊为什么给 Agent 堆规则会越加越失效。

> 算法题帮你面试，漏洞链教你做人

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/leikooo/p/23972201

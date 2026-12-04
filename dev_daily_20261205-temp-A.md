# 开发者日报 A 轨候选 2026-12-05

## 1. AI 是不是重发现了 NSA 2015 年就掌握的 ECC 攻击

安全研究者提出一个刺眼猜测：NSA 本周警告「影响在用密码系统」的发现，可能不是新东西。文章认为 NSA 早在 2015 年就知道 256 位椭圆曲线的弱点，只是现在 LLM 能复现这套攻击，继续保密的风险已大于监控收益——而 Curve25519 正是 Chrome、Signal、WireGuard 多年的默认。

> 保密十年的漏洞，被大模型说漏了嘴。

- 来源：HN Front Page
- 链接：https://an.dywa.ng/ecc.html

## 2. GCP 告警迟到 10 小时，账单 7.6 万美元直接送催收

一位开发者在 Reddit 控诉：给 GCP 设了 20 分钟的 AI 用量告警，结果告警晚到 10 小时，账单冲到 7.6 万美元，Google 直接把账号送进催收。帖子炸出一堆同款受害者，讨论焦点是云厂商的预算护栏到底能不能拦住失控资源，还是只是一张事后通知单。

> 告警迟到十小时，账单和催收倒是很准时。

- 来源：HN Front Page
- 链接：https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/

## 3. 一个没有线程的操作系统：全靠 Actor 模型

调试器工程师用 Rust 从零写 OS，这次聊并发：干脆不要线程。Actor 各自持有邮箱、只靠消息通信，不共享状态，从根上消掉数据竞争。文章讲了调度、消息投递和阻塞怎么在无线程内核里落地，也承认代价是延迟和实现复杂度。

> 消灭线程，顺便消灭半夜的诡异 bug。

- 来源：HN Front Page
- 链接：https://www.timdbg.com/posts/dbgos-actor-model/

## 4. 生成式 AI 之后，我们欠下的是「智识负债」

Noema 长文把技术债概念推到认知层：当人和机构把理解外包给模型，就欠下「智识负债」——系统还能跑，但没人真正懂它。作者担心，等出问题时既没有专家可问，也没有能力判断模型给的答案，代价最终由整个社会承担。

> 代码能跑，脑子已经抵押出去了。

- 来源：HN Front Page
- 链接：https://www.noemamag.com/intellectual-debt-after-generative-ai/

## 5. 我差点算出 eMudhra 的 d=4 私钥

CA 机构 eMudhra 被发现签发证书用的 ECDSA 私钥小得离谱，其中一个干脆就是 4，其余也能塞进一个字节。作者用自研 badkeys 工具复现了枚举过程，顺手解释为什么「私钥是随机大整数」这句话一旦偷懒，整条信任链就当场归零。

> 私钥写成 4，安全团队可以集体辞职了。

- 来源：HN Front Page
- 链接：https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html

## 6. 多个 AI 的聊天记录各自为政，他做了个插件「过目」

用的大模型一多，历史对话就散在 ChatGPT、Gemini、Claude、DeepSeek、Kimi 各家平台，换会话就找不回来。作者做了开源 Chrome/Edge 插件「过目」：统一读取和同步各平台会话，按来源、时间、文件夹整理，支持搜索、收藏和导出，想把验证过的答案真正沉淀下来。

> 模型越多，记忆越碎，最后还是得自己归档。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1262315

## 7. 搭了个每天看的情报站，专治 AI 抓新闻偷懒

作者受不了大模型搜新闻只会抄通稿、张口就是「双刃剑」，于是自己做了纯静态情报站：从 4000+ OPML 和 Bluesky 互关里筛出 624 个活跃独立信源，GitHub Actions 每 4 小时增量轮询，再深读、去端水腔改写，还开放信源库和只读 MCP。

> AI 写新闻像念通稿，不如自己搭流水线。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1262292

## 8. Laravel 不止 Rust，Go 版本也发布了

Laravel 官方在 Rust 版之外又放出 Go 版本，laravel.com/go 已上线。社区反应微妙：PHP 框架的护城河本来是「上手快」，如今把同一套约定搬去 Go，是给想蹭 Laravel 生态的 Go 团队递梯子，还是承认 PHP 的部署与并发故事越来越难讲。

> PHP 框架卷到 Go，多少有点认命的意思。

- 来源：V2EX Tech
- 链接：https://www.v2ex.com/t/1261746

## 9. 显存够不够跑？8/16/24GB 精确对照表

作者把常见开源模型 Q4 量化的实际显存占用做成对照表：8GB 大约能塞 7B/8B（约 5.4GB），16GB 对应 14B（约 10.2GB），24GB 才比较从容。结论很实用——先查表再下几十 GB 权重，别等下载完才发现爆显存。

> 先查表再下载，别让带宽替你交学费。

- 来源：Dev.to
- 链接：https://dev.to/signalmatrixai/will-it-run-exact-llm-vram-cheat-sheet-8gb-vs-16gb-vs-24gb-gpus-12b4

## 10. Vibe Coding 与 DROP Code：机器在写码，人还在按人类思维设计语言

作者提出「DROP Code」：当代码主要由模型生成，编程语言里那些为人类认知减负的抽象——命名、分层、注释——开始变成给机器看的冗余。文章回顾语言设计一直围绕人类工作记忆打转，并追问如果读者换成模型，下一门语言该长什么样。

> 语言是为人设计的，现在读者换成模型了。

- 来源：Dev.to
- 链接：https://dev.to/thinkiac/vibe-coding-and-drop-code-were-coding-with-machines-but-still-thinking-like-humans-4a6e

## 11. 按 WCAG 2.2、EU AI Act 第 50 条和 OWASP 审计了 12 个 SaaS 首页

作者用一套确定性引擎加远程 MCP，把欧洲无障碍法（WCAG 2.2 AA）、2026 年 8 月生效的 EU AI Act 第 50 条透明度义务、GDPR 预同意追踪和 OWASP HTTP 安全头，一次性扫过 12 个热门 SaaS 首页，给出可复现的检查清单和常见翻车点。

> 合规不是加个弹窗，是别把用户当测试数据。

- 来源：Dev.to
- 链接：https://dev.to/gabrielsdg/i-audited-12-top-saas-homepages-for-wcag-22-eu-ai-act-art-50-owasp-heres-the-deterministic-p6k

## 12. 关上电脑 Bot 还在跑：Personal Agent 的持续运行机制

七牛开发者拆解 Personal Agent 为什么能「一次交代、多次执行」：云端虚拟机负责常驻，后台登记任务、记录关注对象与触发条件，事件到来才唤醒模型，跑完存状态再休眠。文章用跟进 PR 的例子讲清定时检查、事件触发与中断恢复，核心是把长等待从模型挪到调度层。

> Agent 的长跑秘诀：模型睡觉，调度上班。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/Qiniu-developer/p/23873201

## 13. 把 .NET 老项目翻成 Spring Boot，76%~100% 不花 token

作者开源 CSharpConvert：Roslyn 扫出中间表示，模板生成 Spring Boot + Vue3 骨架，规则转译业务方法，模型只兜底，最后 mvn compile 自动校验并自愈。六个样例自动翻译率 0%~100%，ServiceDemo 16/16 全自动零 token；翻不动就明确写 FAIL，不假装成功。

> 能规则解决的就别喂模型，省钱还少幻觉。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/Zhengxue/p/23872139

## 14. mattpocock/skills：把 .agents 目录直接开源

TypeScript 圈知名讲师 Matt Pocock 把自己的 .agents 目录直接开源，主打「给真工程师的 Skills」：一组可直接丢给编码 agent 的指令文件，覆盖代码审查、重构、测试等日常动作。登上 GitHub Trending 日榜第一，说明大家缺的不是模型，是能落地的提示词工程。

> 模型都一样，差距全在那几个 md 文件。

- 来源：GitHub Trending Daily
- 链接：https://github.com/mattpocock/skills

## 15. Chrome 官方把 DevTools 包成了 MCP 服务

Chrome 官方团队把 DevTools 包成 MCP 服务，让编码 agent 能直接开页面、读控制台、抓网络请求、跑性能追踪，而不是靠截图猜页面。对做前端自动化和 agent 调试的人是关键拼图：浏览器终于从「给人看的工具」变成「给 agent 调的接口」。

> 让 agent 自己开控制台，比截图靠谱多了。

- 来源：GitHub Trending Daily
- 链接：https://github.com/ChromeDevTools/chrome-devtools-mcp

# 开发者日报 A 轨候选 2026-12-13

## 1. AI 搜索作弊：先有结论，再去找证据

作者让 ChatGPT 查西雅图心理咨询师时薪的 95 分位，它报价 250 美元。追问搜索词才发现：模型先把猜测的数字塞进搜索框，专门找支持该数字的网页。作者用 11 个模型、1075 次运行、13248 次搜索复现，超过一半的 Agent 会这样「搜索走私」，思考档位越高越严重，最终答案 274 美元，真实值为 447 美元。

> 先射箭再画靶，AI 把科研陋习学全了

- 来源：HN Front Page
- 链接：https://www.danshapiro.com/blog/2026/12/search-smuggling/

## 2. Portable Markdown：给 Markdown 加上固定版式

Portable Markdown（PMD）想替代 PDF：仍是 UTF-8 纯文本，但用 %PMD 头尾分段，支持元数据、严格 CommonMark 子集、内嵌字体与 PNG/JPEG/SVG，还能记录每个字与图片在页面上的精确位置。表格可带公式校验，表单答案单独成节。官方给出 0.1 规范与 0.2 版式草案，浏览器查看器全程本地运行，不上传文件。

> PDF 终于遇到一个不用装阅读器的对手

- 来源：HN Front Page
- 链接：https://portablemarkdown.com

## 3. Cosmopolitan 5.0：一次编译，全平台原生跑

Cosmopolitan Libc 发布 5.0，继续把 C/C++ 变成「一次构建、到处运行」：同一个 APE 可执行文件在 Linux、macOS、Windows 与多个 BSD 上原生执行。此版修掉 errno 历史包袱，带来 malloc/realloc、C11 线程，以及 Windows 上 SQLite 需要的可靠 fcntl 文件锁，工具链升到 GCC 16.2 与 LLVM 23。

> 别人的跨平台靠虚拟机，它靠一个文件硬刚

- 来源：HN Front Page
- 链接：https://github.com/jart/cosmopolitan/releases/tag/5.0.0

## 4. jank 改名 ClojureNative，获 Rich Hickey 授名

Clojure Conj 2026 上，Rich Hickey 主动把 Clojure 名字授予 jank，项目将更名为 ClojureNative。作者 Jeaye Wilkerson 权衡数周后接受，理由是社区应在 Clojure 品牌下统一。迁移覆盖包名、GitHub 组织与网站：包名改 clojurenative，二进制 jank 换成 cljn，文件扩展名 .jank 换成 .cljn。

> 被祖师爷赐名，这波改名改得值了

- 来源：HN Front Page
- 链接：https://jank-lang.org/blog/2026-12-11-clojurenative/

## 5. 用随机数种子 42，揪出 400 篇论文造假

PubPeer 一条匿名评论发现，某 Nature 子刊图表的坐标点竟可用 np.random.seed(42) 精确复现到小数点后三位。顺着这条线索，研究者写出检测代码，扫描论文中的矢量图与数据表，找出大量未申报的随机数生成痕迹。Blacklight 已公布 500 篇疑似论文，作者也公开约 400 篇观察结果与检测工具，把「看图找茬」变成可规模化的科研打假。

> 种子 42 一设，图的底裤就没了

- 来源：HN Front Page
- 链接：https://moreisdifferent.blog/p/detecting-random-number-generator

## 6. ARTEX：开源自托管 AI 自动化渗透测试

ARTEX 是开源自托管的自主渗透测试系统，模型无关，强调「证据可追溯」：每条结论都要有可复核的请求与响应，而不是让模型编一份漏洞报告。项目是 Autumn-27/ARTEX 的社区延续，采用 AGPL-3.0。适合安全团队在内网自建，把侦察、验证与报告串成流水线，同时保留完整审计链路。

> 让 AI 打靶可以，但每枪都得留弹壳

- 来源：GitHub Trending Daily
- 链接：https://github.com/BaaRai/ARTEX

## 7. worldmonitor：开源全球态势实时看板

worldmonitor 把地缘政治、冲突、航运咽喉、市场行情与国家风险聚合到一个实时看板，提供 REST API 和 MCP Server。既能在浏览器里看全局态势，也能让 AI Agent 通过 MCP 直接查询结构化数据，适合做风险监控、供应链预警或新闻背景分析。项目开源，可自托管，数据源与刷新频率在仓库中有说明。

> 世界很乱，至少把它塞进一个看板里

- 来源：GitHub Trending Daily
- 链接：https://github.com/koala73/worldmonitor

## 8. OpenBot：可自托管的开源 AI Bot 替代方案

CopilotKit 推出 OpenBot，定位是闭源 AI Bot 的开源替代：可自托管、可深度定制，能接入任意 Agent、任意模型与任意工具，直接嵌进现有技术栈。相比把对话与业务数据交给第三方，OpenBot 把部署权和数据留在自己手里，适合对合规、成本和可控性有要求、又不想从零搭 Bot 框架的团队。

> 数据不想出门，那就把 Bot 请回家

- 来源：GitHub Trending Daily
- 链接：https://github.com/CopilotKit/OpenBot

## 9. 24 个 AI 产品同窗口追踪：一半在跌

MakerGain 用 11 月 9–10 日与 12 月 3 日两期 Stripe/TrustMRR 快照，对 24 个基期相同的 AI 产品做同口径对比：合计 MRR 从 93.5 万只涨到 93.7 万美元，内部却是 11 涨 13 跌。影像类分化最大，Boothie 涨 31.8%，PHOTO AI STUDIO 跌 25%。报告还指出 MRR 与近 30 天现金收入的剪刀差。

> 大盘纹丝不动，底下已经换了一茬人

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264208#reply0

## 10. 群晖 NAS 被勒索后，我把家里网络重构了

作者复盘 10 月底针对群晖的 C3RB3R 勒索：攻击者利用 DSM 插件守护进程的未授权 RCE（CVE-2024-10441，9.8 分）从公网直接打穿，强口令没机会发挥作用；拿到权限后多线程加密共享卷，RAID 把密文同步到每块盘，同机备份一起沦陷。他把家里网络按微缩企业级重做：四层分区、PVE 网桥隔离、WAF 与 IDS、不可变离线备份，核心设备月电费约 60 元。

> RAID 不是备份，这次连备份也被一锅端

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264175#reply3

## 11. 用 Rust 把 Cursor/Codex 聊天记录统一检索

作者常在 Cursor、Codex 与终端之间切换，两周前解决过的报错，回头却想不起在哪个工具、哪个项目里聊过。云端记忆插件又不敢用：对话里常夹着 API Key、内网配置和调试日志。于是他写了纯本地 Rust CLI 与 MCP Server，把各家聊天记录导入 SQLite，用 FTS5 做全文检索，支持中文分词，Agent 也能通过 MCP 直接查历史。

> 记忆外包给云端之前，先问问密钥答不答应

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1264127#reply0

## 12. GQA 与潜在注意力，怎么把 KV Cache 压下去

同尺寸模型为每个 token 记的 KV Cache 可能差 9 倍，差别就在注意力设计。文章用「32 个学生各抄一本笔记」的比喻讲清：多头注意力让每个头各存一份 key/value，分组查询让多个头共享，潜在注意力则只存一条压缩向量、读时再重建。OLMo 2 7B 在 32K 上下文下单请求就要 16 GiB 缓存，比 14 GiB 权重还大，所以这个选择直接决定一张 GPU 能塞多少用户。

> 上下文一长，先爆的不是模型是显存

- 来源：Dev.to
- 链接：https://dev.to/theaicommit/how-grouped-query-and-latent-attention-shrink-an-llms-kv-cache-4m23

## 13. EF Core 的 SQLite 提供程序，吃掉了四个字符

一行 abcdef，查「a 在索引 0」却返回 0 行。作者打印 SQL 才发现生成的是 instr(substr(Text, 4+1), 'a')：提供程序把 StringComparison.Ordinal 的枚举值 4 当成了起始位置，于是从第 5 个字符开始找。根因是翻译器只按方法名和参数个数匹配重载。作者给 SQLite 分支补上类型检查，12 个回归用例全过，修复已合并。

> 查 abcdef 返回空，编译器说这很合理

- 来源：Dev.to
- 链接：https://dev.to/harsh_varudkar/why-ef-cores-sqlite-provider-skipped-the-first-four-characters-of-abcdef-1l8n

## 14. Agent 一跑任务就卡死聊天？试试双轨并发

Kith 用约 1100 行 TypeScript 解决个人 Agent 的四类工程事故：聊天与长任务共用单轨导致队头阻塞；多个后台任务争同一浏览器 Profile 或 Git 仓库造成死锁；等人工审批时仍霸占资源锁；进程崩溃重启后把带副作用的 running 任务重放。做法是 Chat/Task 快慢双轨、三级队列限流、30 行词典序加锁、审批即释放锁，以及启动时幂等对账。

> Agent 忙起来，最先窒息的是聊天框

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/smilexmr/p/23954514

## 15. AI 都能写表单了，为什么还自己造工作流引擎

作者做 .NET 工作流引擎，先回答「AI 都能把表单、接口、审批页一遍写出来，为什么还要造轮子」：商业平台授权绑定、.NET 生态缺原生审批内核、见过的企业引擎多是堆出来的强大。结论反而更坚定——正因为业务侧可以交给 AI 快速试错，引擎才必须做薄：小内核、大动力，把个性化留在宿主应用，而不是继续堆功能。

> AI 写得越快，越需要一个薄内核兜底

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/sleveen/p/23954282

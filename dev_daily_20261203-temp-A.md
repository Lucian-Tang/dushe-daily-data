# 开发者日报 A 轨候选 2026-12-03

## 1. NSA 发话：立刻迁后量子密码，别再等了

美国国家安全局发布公告，建议国家安全系统立即启动向后量子密码（PQC）迁移，而不是继续观望。公告给出了时间表和落地建议：先盘点依赖公钥密码的资产，优先保护长期敏感数据，按 NIST 已标准化的 ML-KEM、ML-DSA 等算法分批替换，并提醒别把「等量子计算机成熟再说」当策略。

> 等量子计算机来了再换，等于等火烧到眉毛才买灭火器。

- 来源：HN Front Page
- 链接：https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/

## 2. 苦涩教训吃掉了你的 AI 工厂

作者认为，围绕模型搭的各种工作流——提示工程、spec-driven、Ralph loop、软件工厂——都会被下一代更大更聪明的模型直接碾平。他列举 o1 让 few-shot/CoT 失效、Sonnet 3.7 让精雕提示词作废、GPT-5.4 不需要 plan mode 等例子，并引用测试显示：不给额外指令的 agent 反而比流行 skill 表现更好。

> 你精心搭的流水线，只是下一版模型的垫脚石。

- 来源：HN Front Page
- 链接：https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/

## 3. ATProto 的私密数据协议 Spaces 公测

AT Protocol 推出 Spaces 公测，让开发者构建「只分享给指定人群」的应用：小到个人日记，大到百万级社区。它延续 atproto 的可选性与互操作理念，Bluesky、Eurosky、Blacksky 等已接入，发布 24 小时内有 1300 多个 PDS 开启支持。官方同步放出 Spaces 指南与数据教程。

> 去中心化社交终于想起：人也有不想公开的一面。

- 来源：HN Front Page
- 链接：https://atproto.com/blog/the-spaces-public-beta-is-now-live

## 4. 让模型写代码画图，比文生图更好改

Simon Willison 观察到 2026 下半年 frontier 模型在视觉推理和设计上明显变强：让它用 SVG/代码生成插图，往往比文生图更实用。因为产物是可读代码，后续能精确改文字、调布局、换配色，而不必靠反复抽卡。他以 Gemini 4 Neon 做考拉保护海报为例，展示了多轮局部修改的过程。

> 文生图靠抽卡，代码画图靠改 bug，后者至少能复现。

- 来源：HN Front Page
- 链接：https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/

## 5. 自己把光猫的 PPPoE 账号密码挖出来

作者搬家后被迫研究如何绕过运营商光猫：先找到 PPPoE 用户名密码，再把自家路由器直接拨号，从而拿回公网 IP、端口转发和完整控制权。文章记录了从光猫管理页、配置文件到页面注入的排查过程，也吐槽了「光纤」营销背后的非对称 VDSL 限速。适合想摆脱运营商设备绑架的人。

> 运营商把密码藏得比自家 Wi-Fi 还严实。

- 来源：HN Front Page
- 链接：https://xetera.dev/article/finding-your-isp-routers-credentials

## 6. nginx 官方源码仓库搬上 GitHub

NGINX 开源版有了官方 GitHub 仓库 nginx/nginx，C 语言实现，已积累 3.4 万 star，最近一次推送在 11 月 27 日。此前 nginx 源码主要通过 Mercurial 与邮件列表分发，迁移到 GitHub 后 issue、PR 和版本对比都顺手得多，也方便下游发行版与贡献者跟踪主线变更。

> 迟到十几年的搬家，总算不用再对着 tarball 猜改动了。

- 来源：GitHub Trending
- 链接：https://github.com/nginx/nginx

## 7. last30days-skill：让 agent 跨平台做主题调研

一个开源的 agent skill，能把 Reddit、X、YouTube、Hacker News、Polymarket 和普通网页上的近 30 天讨论抓到一起，再去重、交叉验证，最后合成一份有出处的摘要。项目用 Python 实现，已在 GitHub 拿下近 8 万 star，适合做选品、舆情或技术趋势的快速摸底。

> 把全网吵架记录熬成一碗汤，还告诉你谁在带节奏。

- 来源：GitHub Trending
- 链接：https://github.com/mvanhorn/last30days-skill

## 8. Astral 的 ty 1.0 发布：Rust 写的 Python 类型检查器

Astral（uv、Ruff 背后的公司）发布 ty 1.0，用 Rust 实现 Python 类型检查器和语言服务器，目标替代 mypy、Pyright、Pyrefly。它主打速度与编辑器体验，已被 OpenAI 在内部广泛部署；Astral 今年 3 月被 OpenAI 收购后，这套工具链正逐步并入 Codex 生态。

> Rust 重写 Python 类型检查，mypy 该退休了。

- 来源：开源中国
- 链接：https://www.oschina.net/news/503991/astral-ty-1-0

## 9. 百度开源 0.5B 模型，把图片重画成可编辑 SVG

百度文心多模态团队开源 Unlimited SVG，参数只有 0.5B。它不是沿像素轮廓描点，而是像画师临摹一样逐笔生成结构化 SVG，输出可分层、可改色、可继续编辑的矢量代码。相比传统矢量化，文字和图形不会被糊成一团，适合 logo、插画和界面素材的二次加工。

> 矢量化工具描了二十年边，不如模型直接学会画画。

- 来源：开源中国
- 链接：https://www.oschina.net/news/504000

## 10. DeepSeek 开源昇腾推理代码，主打低延迟与成本

DeepSeek 开源了 DeepInfer 在华为昇腾平台上的生产级适配版本，针对核心算子、通信、内存管理、推理流程和任务调度做了系统优化。官方强调这不是 demo，而是跑在真实业务流量上的版本，并给出了线上延迟与成本数据，给想用国产算力跑大模型的团队一份可参考的工程样本。

> 英伟达之外的第二条路，终于有人把坑填平了一段。

- 来源：开源中国
- 链接：https://www.oschina.net/news/503972

## 11. cospan：让 Codex、Claude Code、Antigravity 互相派活

开源项目 cospan 做了一层跨 Coding Agent 的异步编排：在 Codex、Claude Code、Antigravity 和 DeepSeek Harness 之间互派任务，不反代 API、不另建控制台，直接调用各家官方 headless CLI。子任务在后台跑，只回传有限进度快照，避免把探索噪音塞回主上下文。适合已经多订阅并用的人。

> 一个 agent 不够用，那就让四个互相甩锅。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1261728#reply0

## 12. NearSide：把 Personal Agent 整个塞进手机

Nova 团队发布 NearSide，主打「纯手机本地闭环」：shell、文件、浏览器和记忆都跑在手机上，iOS 用 iSH 跑 Alpine，Android 用 PRoot，端侧可选 Qwen3.5、MiniCPM-V 等小模型，断网也能用。登录和支付环节交还用户，记忆可追溯到原始出处并一键遗忘。不上架 App Store，走 TestFlight 和 APK。

> 云厂商卖你算力，它直接把手机变成机房。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1261717#reply0

## 13. 4300 万请求零崩溃：JuiceFS 撑住 WordPress 突发流量

日本托管商 ELEGELA 把 WordPress 的静态缓存从 PHP 链路里剥出来：Apache 的 mod_lua 在入口判断缓存，Redis 维护索引，JuiceFS 作为多节点共享的缓存文件层。一篇帖子在 X 上爆量后，9 天里前端处理 4300 万次请求未崩溃；局域网 100 并发实测 810 QPS、105 MB/s，接近千兆网卡上限。

> 缓存做对了，WordPress 也能扛住热搜。

- 来源：博客园
- 链接：https://www.cnblogs.com/JuiceData/p/23852972

## 14. 纯内存 RAG 补上同义召回，增量倒排提速 175 倍

作者被读者指出两个短板后重写了本地知识库检索：用独立低权重的同义词通道，按触发源词做 DisMax 聚合，避免同义词「团伙膨胀」把精确匹配挤下去；热更新改成只重算变更文件的增量倒排，1000 篇文档改一个字从 1.6 秒降到 9.4 毫秒。全程零向量库、零 Embedding，体积仍约 40MB。

> 不装向量库也能查得准，前提是你真懂 BM25。

- 来源：博客园
- 链接：https://www.cnblogs.com/xxyw/p/23850465

## 15. 用原生 @media print 做四个免登录打印工具

很多「在线打印」工具一按 Ctrl+P 就露馅：导航、Cookie 弹窗、深色背景全被塞进纸里。作者用原生 @media print 做了四个零登录小工具，核心是给打印单独写一套样式：隐藏交互元素、强制白底黑字、按纸张尺寸排版，不依赖任何前端框架，也不需要后端。

> 打印样式写不好，Ctrl+P 就是产品照妖镜。

- 来源：Dev.to
- 链接：https://dev.to/zhen_lin_48fd767bafcac458/how-i-built-4-zero-login-printable-utilities-using-native-media-print-css-4jeg

---

注：NSA 链接对命令行 curl 返回 403（CDN 反爬），浏览器可直接访问；其余链接均返回 200。

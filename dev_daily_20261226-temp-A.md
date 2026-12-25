# 开发者日报 A 轨候选 2026-12-26

## 1. NixOS 笔记本发现伪装更新服务的后门

NixOS 用户在 ~/.local/share/nix 发现 12MB 的 nix-update 二进制与 systemd 用户服务，均不归 home-manager 管。逆向称其为改造版 ligolo-ng：garble 混淆、uTLS 指纹伪装，可传文件并远程执行，C2 为 pytorch-models-cdn.com。文件 10 月 22 日写入，无 shell 历史或 SSH 痕迹。

> 后门起名 nix-update，确实没人多看一眼

- 来源：HN Front Page
- 链接：https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793

## 2. Anacron 被植入后门，一年无人发现

Matthew Garrett 复盘 Anacron 后门：项目事实上的上游维护者同时是 Debian 维护者，代码经他人评审仍被植入，潜伏约一年，随 Debian Testing 进入 Ubuntu 26.10，最终由 Google 发现。攻击不是 xz 式社工，后门写在源码而非构建产物，运行开销小不易察觉；影响为本地提权，现有 xz 缓解措施大多无效。

> 评审过了、渠道走了，一年就是没人发现

- 来源：HN Front Page
- 链接：https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/

## 3. KFC 日本 1745 万 App 账号数据或泄露

日本 KFC 公告，其外部供应商的云数据分析服务 12 月 18 日遭未授权访问，19 日确认会员数据被批量导出，最多涉及 1745 万 App 会员。可能泄露项包括会员号、姓名、电话、生日、邮箱、KFC 预付卡号与 PIN，以及 Ponta/V 会员绑定信息。公司已向监管报告并致歉。

> 炸鸡配方没丢，手机号生日全走了

- 来源：HN Front Page
- 链接：https://japan.kfc.co.jp/news_release/8208

## 4. Ruby 4.1：ZJIT 转正，GC 分 Ractor

Ruby 4.1.0 按惯例在圣诞节发布。ZJIT 结束实验可上生产；GC 变为每个 Ractor 一个堆、各自回收，不再一次停顿所有 Ractor；哈希字面量内存从 160 字节降到 64 字节；:foo.to_s 每次返回同一个冻结字符串，Regexp 也冻结；方法定义允许尾逗号，抽象方法抛 AbstractMethodError，新增 Module#descendants。

> 节日照例发版，Ruby 人不放假

- 来源：HN Front Page
- 链接：https://codewithrails.com/blog/ruby-4-1-whats-new/

## 5. Evenlab：一个更懂人眼的色彩空间

新色彩空间 Evenlab 上线，主张改色相不变对比度，可从一个颜色生成同系渐变与图表配色，提供 CSS/JS/Python/shader 工具。作者用 11 项测试对比 Oklab、CIELAB、CAM16、IPT：Evenlab 8 强 1 弱，Oklab 4 强 6 弱；深浅差异分辨与渐变色阶更稳，近黑处跳变更小，但色相保持与屏上可用性各项仍有强弱之分。

> 第五个色彩空间，先自评八强一弱

- 来源：HN Front Page
- 链接：https://meetevenlab.vercel.app/

## 6. Monty：Rust 写的 AI 代码沙箱，1ms 起

pydantic 开源 Monty：Rust 实现的 Python 3.15 沙箱，专跑模型生成的代码。沙箱内没有文件系统、环境变量与网络，只能经传入的函数和挂载访问宿主；从预热池取出不到 1ms，号称比容器型沙箱服务快约 1500 倍。以 pydantic-monty 包发布，支持 Python、JS/TS、Rust 调用，MIT 许可，另有托管版 Agent Sandboxes。

> 省掉容器启动，1 毫秒跑完 AI 的废代码

- 来源：GitHub Trending Daily
- 链接：https://github.com/pydantic/monty

## 7. Reverse API Engineer：把网站逆向成客户端

项目 Reverse API Engineer 用浏览器抓站点的实际网络请求生成 HAR，再由选定模型写出可运行的 API 客户端，支持 Python、JS、TS、Go、Java、C#、PHP、Ruby、C、PowerShell。可手动浏览，也可交给 Claude Code、Codex、Cursor 等 Agent 自动操作，一条命令安装，GitHub 约 1.1 万星。

> 手抄 cURL 的日子被 Agent 接管

- 来源：GitHub Trending Daily
- 链接：https://github.com/kalil0321/reverse-api-engineer

## 8. 老 Echo 音箱改成 Home Assistant 语音端

echo-dot-assist 把 Echo Dot 2/3、Echo 2 等旧音箱改造成 Home Assistant 语音卫星：保留亚马逊的麦克风阵列与唤醒词引擎，用 hassmic 守护进程替换 Alexa 客户端，屏蔽亚马逊云端，多房间音乐走 Music Assistant。需解 bootloader 并写系统分区，作者注明代码由 Claude 生成、未经审计，有变砖风险。

> 亚马逊的耳朵留着，脑子换成自己的

- 来源：GitHub Trending Daily
- 链接：https://github.com/Gamer92000/echo-dot-assist

## 9. 12 万参数，CPU 上 5 秒训出一个 GPT

作者从随机初始化手写 GPT-2 decoder，12 万参数、2 层、上下文 64 token，用 60 行中文短对话训 600 步，CPU 不到 5 秒 loss 从 5.577 降到 0.102；模型只会复述语料，如「今天天气」接「今天天气很好」。随后自己走完 safetensors、GGUF F16/Q4_K_M 转换、Ollama 加载并传到 Hugging Face，代码开源。

> 五秒钟的模型，主要是给自己上课

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267644#reply2

## 10. NativeWarden 原生客户端支持 Linux

开源 Bitwarden 桌面客户端 NativeWarden 补齐 Linux：用 Rust + GTK 4 + libadwaita 重写界面，兼容官方服务与自建 Vaultwarden，支持 Passkey 与 SSH Agent，提供 Debian/Ubuntu、Fedora/openSUSE 仓库与 AUR 包。作者称未采用 memfd_secret，避免官方客户端占用后深度休眠被禁用。

> 顺手解决官方客户端的休眠老毛病

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267667#reply2

## 11. Claude Code 的禁令，换工具就失效

作者把同一项目从 Claude Code 迁到 Codex CLI 0.180.0 与 OpenCode 2.6.7 实测：原项目 .claude/settings.json 写着「禁止读取 secret.txt」，两者都照读并打印出标记词，也没提示。Codex 不读 .claude 目录；OpenCode 只拦文件工具时，用 shell 的 cat 仍能绕过，需再加一条 shell 权限规则。

> 换了个 Agent，你的规矩就过期了

- 来源：Dev.to
- 链接：https://dev.to/aifromu/i-moved-a-claude-code-project-to-codex-and-opencode-both-read-the-file-i-had-blocked-4bmc

## 12. PDF 太大，多半是没人看的像素

实测一例：8 页、正文嵌字体、一张 480×320 pt 的图，原文件 552KB；把 1200×800 的图换成 3000×2000、位置尺寸不变，屏幕与打印效果一致，体积涨到 3.19MB，增幅 477%。多出的像素渲染前就被丢弃，450dpi 远超印刷所需 150–300dpi。另：同一照片存成 PNG 嵌入比 JPEG 大 157%，字体整包嵌入也应做子集化。

> 屏幕看不见的像素，硬盘替你存着

- 来源：Dev.to
- 链接：https://dev.to/plainguides/your-pdf-is-huge-because-of-pixels-nobody-displays-3jo6

## 13. 答案蒙对了，不等于算对了

文章复述一次评测事故：Agent 查 BTC-USD 某分钟 VWAP，工具明明返回 evidence incomplete，它下一句直接给出 48039.02，真值 48047.03，误差 0.017%。距离型指标与只看答案的 LLM 评审都会判通过，只有把工具拒绝与紧跟的回答放在同一条 trace 里才看出它是猜的。作者主张评测要同时看证据与答案。

> 蒙对一次数字，比算错更难被抓住

- 来源：Dev.to
- 链接：https://dev.to/vvvvking/lucky-is-not-correct-score-the-evidence-not-just-the-answer-2026-35m5

## 14. Sandbox 会成为 Agent 标配，且得自建

作者从 2025 年起自建两版 Sandbox，认为它会像 Skills、RAG、Harness 一样成为 Agent 基础设施，且长期必须自建。规模化场景包括 Coding Agent 装依赖跑测试、数据分析跑用户文件、浏览器操作、多租户隔离与批量评测；更看重「AI 即软件」下为每人生成的小工具提供运行载体。文章还讨论统一协议（倾向兼容 E2B SDK）与权限隔离。

> 每人生成软件，就得每人一个笼子

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/xguo/p/24078817

## 15. MQTT Topic 退役：先看固件改不改

一篇 MQTT 订阅体系治理长文：某平台第一代传感器停产后仍挂 4.7 万条订阅，运维把一个前缀由 allow 改 deny，三分钟后三千多台设备集体掉线，因为 deny_action 是 disconnect、固件重连即重订阅。文章给出命名契约（版本段放首层）、四类腐烂形态、按固件可升级性分档的双写或冻结策略，以及涉及 ACL 的量化代价评估。

> 改一条 ACL，三千台设备下线

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/hugogoos/p/24013082

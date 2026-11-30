# 开发者日报 A 轨候选 2026-12-01

## 1. Roc 语言八年磨出 0.1.0：首个正式版本发布

Roc 语言在历时八年后发布首个编号版本 0.1.0：可编译为独立二进制或 WebAssembly，自带热重载，结合 Hindley-Milner 类型推断、纯度推断与静态派发，并用 platform/application 机制在复用底层语言时不破坏保证。作者 2018 年设计、2019 年写下首个提交，2025 年重写编译器，HN 243 分。

> 八年磨出个 0.1，起码没改名跑路。

- 来源：HN Front Page
- 链接：https://rtfeldman.com/roc-0.1.0

## 2. 开源 Rust 驱动 nvdriver 撬开英伟达硬件锁

QuixiAI 发布 nvdriver：clean-room、no_std 的 Rust 英伟达 Linux 内核驱动，可直接搭配未修改的 CUDA、PyTorch、nvidia-smi 与官方 uvm/modeset 模块。它解开消费级 P2P、默认 ReBAR、NVENC 会话数等限制，并把 V100 的 HBM2 频率拉到 1107MHz，带宽提升 26.2%，HN 274 分。

> 官方锁着的性能，被开源驱动撬开了。

- 来源：HN Front Page
- 链接：https://github.com/QuixiAI/nvdriver

## 3. Linux 内核里的隐形 TCP 限速：cgroup 背锅

CDN77 排查随机掉速：只在 nginx 回源未命中时触发。bpftrace 发现 rcv_ssthresh 卡在 4×MSS，因为 tcp_under_memory_pressure() 还会看 socket 所属 cgroup；systemd 加载 memory controller 后，2MB 窗口内回收效率低于 40% 就给整个 cgroup 的 socket 打一秒压制，哪怕内存充足。

> 内存明明够用，内核说你在缺氧。

- 来源：HN Front Page
- 链接：https://www.cdn77.com/blog/debugging-nginx-linux-contribution

## 4. 把 agent 农场搬回家：一套自托管开发流水线

作者把笔记本上的 vibe coding 搬到家里：一台二手 Dell Optiplex Micro（i5-13500T、32GB）跑 Proxmox，每个项目一台 VM，里面跑 Claude Code 等 agent harness，通过 VPN 远程接入，Git、CI/CD 全部自托管，不依赖任何 SaaS。他坚持不用现成 agent 面板，因为多半是 vibe 出来的或 VC 催熟的。

> 自己的 agent 农场，自己当农场主。

- 来源：HN Front Page
- 链接：https://kudmitry.com/articles/self-hosted-software-development-factory/

## 5. superpowers：给编码 agent 一套开发方法论

obra/superpowers 是一套给编码 agent 用的技能框架与开发方法论：把可组合的 skills 加上初始指令，确保 agent 按流程走。仓库为 Claude Code、Codex、Cursor、Gemini CLI、Copilot 等分别提供插件，GitHub 约 33 万星，今日仍居趋势榜前列。

> 给 agent 立规矩，比给它加工具更难。

- 来源：GitHub Trending Daily
- 链接：https://github.com/obra/superpowers

## 6. CLI-Anything：让所有软件变成 agent 原生

港大 HKUDS 的 CLI-Anything 主张让所有软件变成 agent 原生：为 Blender、QGIS、Audacity、Calibre、ComfyUI 等几十个应用各做一个 agent harness，agent 通过 CLI 操作而非截图点坐标。项目提供 CLI-Hub 入口，GitHub 约 6.87 万星。

> 别再教 AI 点鼠标，给它一条命令行。

- 来源：GitHub Trending Daily
- 链接：https://github.com/HKUDS/CLI-Anything

## 7. MiniMind：三块钱、两小时训出 64M 小模型

MiniMind 用约 3 元 GPU 租金、2 小时在单张 3090 上从零训练一个 64M 小模型，体积约为 GPT-3 的 1/2700。仓库用原生 PyTorch 实现预训练、SFT、LoRA、DPO、PPO/GRPO、Tool Use、Agentic RL 与蒸馏全链路，还扩展出视觉、多模态与扩散语言模型，GitHub 约 7.35 万星。

> 三块钱训个模型，比一杯奶茶便宜。

- 来源：GitHub Trending Daily
- 链接：https://github.com/jingyaogong/minimind

## 8. wfx-loot：借被盗凭证投毒的 CI 密钥窃取器

GitGuardian 披露 wfx-loot：攻击者用被盗 GitHub 凭证向公开仓库推恶意 workflow 窃取 CI 密钥。11 月 10 日起出现 66,001 个 docs: dependency audit notes 探测 PR、28,148 个 build cache 刷新提交，涉及 2,367 个账号；GitHub 冻结 workflow 表单仍被 npm hook 绕过。

> CI 的密钥，最后败给了一个 npm hook。

- 来源：Dev.to
- 链接：https://dev.to/gitguardian/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials-54kn

## 9. 类名以 ad- 开头，被广告拦截器干掉半页

作者给广告页的类名全用 ad- 前缀（.ad-hero、.ad-box），上线后首屏两块内容消失。排查发现页面样式表里没有 display:none，是广告拦截器的外观过滤规则从外部注入，把像广告容器的类名隐藏了；而且只命中部分类名，localhost 又不触发，极像布局 bug。改名 lsk- 后恢复。

> 防广告防到自己人，类名也是原罪。

- 来源：Dev.to
- 链接：https://dev.to/okutan/ad-blockers-hid-half-my-page-because-my-css-classes-started-with-ad--11c9

## 10. Code Mode：让 agent 写代码，而不是逐个调工具

Cloudflare API 有 2500 多个端点，若每个都注册成 MCP 工具，光工具定义就超过 200 万 token。Code Mode 改为让模型写代码调用 API，而不是逐个调用工具，从而绕开上下文爆炸。文章解释这种模式为何正在成为 agent 工具集成的新默认。

> 工具多到装不下，就让它自己写代码。

- 来源：Dev.to
- 链接：https://dev.to/yottacode/code-mode-why-ai-agents-are-writing-code-instead-of-calling-514g

## 11. Tokenizer 静默截断：模型只看到你以为的三分之二

博客园实测 Tokenizer 静默截断：98 个 token 的文档在 max_length=64、truncation=True 下只保留 64 个，34 个被直接丢弃，结尾硬补结束符，语义断裂却没有 error 或 warning。作者建议长文本分块加重叠，并记录每次截断量，生产环境必须显式验收，别让模型只看三分之二。

> 日志干干净净，数据悄悄少了一半。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/dawudexiaowu/p/23827821

## 12. SimdPaddleOCR 2.2：删掉五万行后反而更快

SimdPaddleOCR 2.2 从 2.0 起新增 5784 行、删除 50492 行，CPU 上 small 模型各平台反而快了 22%–42%。它是纯 C# 的 PP-OCRv6 推理库，不依赖 Paddle Inference、ONNX Runtime 或 OpenCV，CPU 用手写 SIMD，GPU 支持 Vulkan/Metal，还能编译成 WebAssembly 在浏览器本地跑。

> 删五万行代码，性能才好意思抬头。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/sdcb/p/23817355/20261128-simdpaddleocr-2-2

## 13. 手动 ACK 防不住重复消费：五层幂等防线

文章拆解手动 ACK 的盲区：业务已执行、ACK 未提交时服务宕机，Broker 会重投，扣款逻辑跑两次而日志只有一次成功 ACK。作者公司用五层防线：业务分级、以全局唯一业务 ID 做幂等、状态机校验、去重表与最终对账，并强调不是所有消费都值得加幂等。

> ACK 只保证收到，不保证只做一次。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/codigger/p/23824602

## 14. TypeFree v3.9.6：给 AI Agent 的输入法矢量协议

TypeFree v3.9.6 把安卓输入法扩展做成面向 AI Agent 的声明式沙盒：自定义 TF2:/TFL2: 无损二维码承载矢量皮肤与 2D 配列，不传服务器、离线扫码上机；配套 .scel 词库转换 Skill，按 Spec 约束→Agent 生成→CLI 门禁自检的流程，三分钟能跑通。

> 输入法皮肤，也开始给 agent 写说明书。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1260961

## 15. pg_prism：给 PostgreSQL 挂一个 DuckDB 列存镜像

pg_prism 是 PostgreSQL 插件，为业务表建本地 DuckDB 列式镜像，数据从 WAL 后台同步，报表 SQL 可原样下推执行，无需另建分析库。作者在 M1 Max 上用 5000 万行 ClickBench 测试，26 条结果一致的查询总耗时从 372 秒降到 3.45 秒，并支持物理复制高可用。

> 不改 SQL，只把慢查询偷偷搬去 DuckDB。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1260905

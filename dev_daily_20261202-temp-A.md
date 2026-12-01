# 开发者日报 A 轨候选 2026-12-02

## 1. CIRG 初评 Anthropic 的格密码结果：标准还站得住

密码学事件审查组对 Anthropic 11 月 16 日提交的格密码结果给出初步评估：最受关注的是针对 module-lattice（部分 Ring-/Module-LWE）的量子准多项式时间算法，但落到 NIST 的 ML-KEM、ML-DSA 上，所需算力远超既有攻击，属「银河级」，只是渐近安全裕度缩水；非结构化格与经典攻击均无改进。

> 量子计算机还没造出来，论文先替它算好了账。

- 来源：HN Front Page
- 链接：https://cirg.org/statements/1/

## 2. CrowdGPT：把百万张游戏显卡拼成一台 AI

CrowdGPT 想让个人电脑上的闲置 GPU 一起训练一个共享模型：客户端从 HuggingFace 公开数据集拉 10MB 分片本地训练，只上传模型更新，服务端校验尺寸、NaN 与范数后再由同行交叉验证；支持 CUDA、ROCm、MPS、XPU 与纯 CPU，权重免费开源，号称零数据中心。

> 电费你出，模型大家分，这波很共产主义。

- 来源：HN Front Page
- 链接：https://www.crowdgpt.net/

## 3. Hetzner 上线推理 API：欧盟托管、零数据留存

Hetzner 推出 OpenAI 兼容的 Inference API，主打开源权重模型、按量计费无订阅、提示缓存降价、用量上限自控；模型全部跑在自家欧洲机房，承诺不存对话与生成内容、不用于训练，符合 GDPR 与 ISO 27001，明显是冲着数据合规敏感的欧洲团队去的。

> 美国云在吵架，德国人默默把机房钥匙攥紧了。

- 来源：HN Front Page
- 链接：https://www.hetzner.com/ai/inference-api/

## 4. Bob 的公司：老板 vibe coding，工程师只剩审 PR

Armin Ronacher 写了个寓言：57 岁的小软件公司老板 Bob 迷上 Claude 和 Codex，周末对着 agent 口述需求，周一工程师醒来面对满屏 PR；他裁到只剩三名最好的工程师专门 review。可他赖以立足的小众领域知识已被模型掌握，能替他工程师的工具，同样能替掉他的公司。

> 他以为在建造，其实在给自己挖坑。

- 来源：HN Front Page
- 链接：https://lucumr.pocoo.org/2026/11/28/bob/

## 5. usb2shell：插个 U 盘就能拿 Linux root

CVE-2026-98232 出在 Linux SCSI 核心的 scsi_cdl_enable()：恶意 USB 存储设备插入后，内核自动扫描时触发栈越界，可读 64 字节内核栈并覆写 1 字节。研究者在开启 KASLR 的 Debian 上实现了真实 USB 端口的 root 命令执行，6.5 起受影响，已在 6.6.158、6.12.112、6.18.54、7.2.8、7.3 修复。

> 物理接触即 root，机箱锁终于有了正当用途。

- 来源：HN Front Page
- 链接：https://usb2shell.com/

## 6. Cloudflare 开源 Clairic：专攻文档抽取的 9B 小模型

Cloudflare 把 Clairic 与轻量版 Clairic-flash（9B）开放权重，放上 Hugging Face 与 Workers AI。新版重做架构，对文本数字字段改用并行 slot 自回归生成，每个字段按已写 token 决定下一个 token、到自己的结束符即停，提升图片、PDF、表格、列表与日期的抽取与溯源能力。

> 不卷通用大模型，专治 PDF 里那些破表格。

- 来源：HN Front Page
- 链接：https://blog.cloudflare.com/open-clairic/

## 7. Bel-0：在全同态加密下跑 Llama 3.1 8B

Belfort 推出 Bel-0，宣称是首个完全在同态加密数据上运行的 LLM：Llama 3.1 8B 在密文上推理，问题在设备端加密，只有本人能读到答案，速度约 1.7 token/s。目前是研究预览，官方明确提示不要提交真实敏感数据，页面需 JavaScript 在浏览器本地完成加密。

> 1.7 token/s，保密性拉满，耐心也得拉满。

- 来源：HN Front Page
- 链接：https://bel.belfortlabs.com/

## 8. Claude-BugHunter：85 个技能的漏洞挖掘包

这个 Claude Code 技能包面向漏洞挖掘与外部红队：85 个 skills、16 个 slash 命令、681 条已披露报告模式（608 条单独标注出处），覆盖 24 类核心漏洞，另附企业身份与基础设施攻击矩阵、项目目录脚手架和 Burp MCP 集成，已在授权红队与公开靶场中打磨。GitHub 约 3.1 万星。

> 把渗透测试的野路子，整理成了 agent 的题库。

- 来源：GitHub Trending Daily
- 链接：https://github.com/elementalsouls/Claude-BugHunter

## 9. cursor/plugins：Cursor 官方插件规范落地

Cursor 开放官方插件仓库与规范：每个插件是根目录下的独立文件夹，靠 .cursor-plugin/plugin.json 声明清单，覆盖教学、开发工具与 SaaS 集成等类别，等于把「agent 能装什么、怎么装」标准化。仓库已收录官方维护的 teaching 等插件，GitHub 约 2 万星。

> 编辑器也开始搞应用商店，历史果然是个圈。

- 来源：GitHub Trending Daily
- 链接：https://github.com/cursor/plugins

## 10. diagram-design：52 种图表，拒绝 Mermaid 味

给 coding agent 用的图表技能：输出单文件 HTML + SVG，自带品牌配色，支持 52 种图表类型，明确「不要阴影、不要 Mermaid 那股流水线味」。适配 Claude Code、Codex、GitHub Copilot、Cursor、Factory Droid 等，成品可直接嵌网页，GitHub 约 7.7 万星。

> 终于有人管管那些一眼 AI 的流程图了。

- 来源：GitHub Trending Daily
- 链接：https://github.com/cathrynlavery/diagram-design

## 11. 排了一整晚的 agent 任务，被 Windows 更新杀了

楼主睡前给 agent 排了一整晚的全自动任务，期待醒来看到项目上线，结果被 Windows 登录页迎接——自动更新重启把整夜进度清零。帖子下不少人有同款经历：消费级系统默认重启策略与长任务天然冲突，要么关自动更新，要么把活扔进 Linux 服务器或容器里跑。

> AI 再能干，也干不过 Windows 的强制重启。

- 来源：V2EX Tech
- 链接：https://www.v2ex.com/t/1257008

## 12. Token 年鉴：一年和 AI 聊掉 225.56 亿 token

作者做了个「Token 年鉴」，把自己的 AI 使用记录做成年度报告：截至 12 月 1 日共消耗 225.56 亿 token，按 API 单价折算约 20,811.88 美元，页面直接换算成「一辆小汽车」。作者强调金额是按 API 价折算、并非实际账单，主要图一乐，也顺带暴露了重度用户的真实用量。

> 车没开上，token 先跑了一辆车的钱。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1261361

## 13. AGENTS.md 正在变成新 README：胜利也是警告

作者把两件事放在一起看：华盛顿大学博士生统计 agent 指令文件正指数增长，而 AGENTS.md 已成事实标准。好处是项目终于有地方写「给 agent 的规矩」；警告是它没版本约束、没校验，容易变成复制粘贴的许愿池，agent 读了半懂，维护者也不知道哪条还有效。

> README 骗同事，AGENTS.md 骗全公司。

- 来源：Dev.to
- 链接：https://dev.to/korayyalcin/agentsmd-is-the-new-readme-thats-a-win-and-a-warning-1g6o

## 14. Lean 4 是什么：机器帮数学挑错的基建

文章借 11 月 20 日 Anthropic 的 Levent Alpöge 与 Claude 用 Lean 公开黎曼猜想证明形式化一事，解释 Lean 4：1737 万行、17.5 万个文件，次日 Lean FRO 与 Mathlib 认定命题表述与推导正确，社区两天压到 30 万行。核心不是「AI 证明了猜想」，而是证明检查器把每一步都变成了可机器验证的命题。

> 数学界第一次有了编译器，报错比审稿人还狠。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/somefuture/p/23840018

## 15. 报精度前先报分母：6.0% 还是 3.4% 由你定

两级分类跑完，524 条评论里判定 18 条为设计缺陷：分母取召回集是 6.0%，取全量是 3.4%，同一个结果两种说法。6.0% 的 Wilson 95% 置信区间为 3.85%–9.34%，宽 5.5 个百分点。作者强调分母、置信区间、样本量三样缺一，这个精度数字就不能用。

> 分母一换结论就变，这不叫统计，叫话术。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/choicesages/p/23835706

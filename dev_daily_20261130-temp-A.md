# 开发者日报 A 轨候选 2026-11-30

## 1. Perplexity、Cloudflare 决策模型自带中国偏见

Hirundo 用 496 组对照请求测试发现，基于 Qwen 的小型决策模型对涉华请求更容易拦截：Perplexity 的 pplx-decider-v1.2 偏置高出 16 分，Cloudflare clef-flash 高 15.8 分，vLLM 的 d3 高 23.1 分，而无偏模型接近 0 分。他们发布 17 个修补版，偏置降低 46–82%，准确率几乎不变，替换模型即可生效。

> 模型没立场，只是继承得很诚实。

- 来源：HN Front Page
- 链接：https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias

## 2. Antigravity CLI 自定义 agent 偷吃 4 倍配额

Antigravity CLI 1.5.17 被实测：同一自定义 agent、同一模型和 prompt，每 token 消耗的 Gemini 周配额与 5 小时配额恰好是 1.5.16 的 4 倍；默认 agent 则完全没变。1.5.17 更新日志未提任何倍率。复现实验给出完整 ACP 客户端脚本，HN 383 分，官方尚未回应。

> 升级不加价，只偷偷加你的账单。

- 来源：HN Front Page
- 链接：https://github.com/google-antigravity/antigravity-cli/issues/1890

## 3. PocketBase 搬离 GitHub，不再留官方镜像

PocketBase 作者 ganigeorgiev 在 GitHub issue 宣布：仓库已迁到 ganigeorgiev.com/pocketbase/pocketbase，后续开发只在新地址，GitHub 不保留官方镜像。关注 release 和安全更新的用户需要去新站重新订阅。该帖 HN 375 分，讨论集中在开源项目对平台的依赖与可发现性。

> 代码搬走了，star 和 issue 留在原地。

- 来源：HN Front Page
- 链接：https://github.com/pocketbase/pocketbase/issues/7872

## 4. 半数 WordPress 站点跑在即将停更的 PHP 上

WordPress.org 统计：31% 的站点所用 PHP 版本已停止修复，53% 会在 2027 年 1 月 1 日前失去官方支持；14% 仍停在 2022 年就 EOL 的 PHP 7.4，比新出的 8.4 还多。作者还发现 WordPress 历次上调最低 PHP 版本时，新门槛早已过期，并复盘了 10 月 PHP2Shell 漏洞的应对。

> 官方支持已到期，站长还在硬扛着。

- 来源：HN Front Page
- 链接：https://adamgreenough.net/blog/wordpress-php-versions/

## 5. Bunshin：100 毫秒复制一台 Linux 桌面给 agent

Bunshin 用自研 KVM 微虚拟机引擎，把一台已开好窗口的 Linux 桌面 fork 成任意多份，每份约 0.1 秒，带 Firefox、1280×800；内存和磁盘按需写时复制，暂停的桌面可存文件、0.4 秒恢复。提供 15 个 MCP 工具和实时控制台，可一键拉起 Claude Code、Codex 等。0.1 版，仅在单机 WSL2 验证。

> 以后给 agent 发电脑，比发虚拟机还快。

- 来源：HN Show HN
- 链接：https://github.com/JustVugg/bunshin

## 6. Spawndroid：浏览器里跑真 Android，不用模拟器

Spawndroid 把 APK 跑在 ARM64 容器里的真 Android 上，浏览器可直接操作，也能把现有 Appium/WebDriver 测试指向托管会话；每次 CI 运行自带 UiAutomator2、Logcat 和录屏，结束即销毁。官方称链接的是真实 arm64-v8a 库和手机同款内核接口，按设备分钟计费，1 万分钟套餐起步。

> 模拟器厂商的饭碗，又薄了一层。

- 来源：HN Show HN
- 链接：https://spawndroid.io/

## 7. firecrawl 上 Trending：把网页变成 agent 口粮

firecrawl 今日登上 GitHub Trending。它把网页抓取、搜索和多源数据接入收进一个 API：本地版是单二进制，可作 MCP server 给 agent 用，也能在 localhost 起完整 API；云端版负责规模化，并接入 550+ 数据提供方。仓库同时包含自托管服务端与各语言 SDK，适合 RAG、竞品监控和 agent 工具链。

> 爬虫的尽头，就是给模型当食堂。

- 来源：GitHub Trending Daily
- 链接：https://github.com/firecrawl/firecrawl

## 8. 170KB 的 Yi 编译器：AI 写的 Windows 自举链

作者用 AI 辅助写出 Yi：6 个 .yi 文件约 4600 行，自带词法、语法、x64 汇编器和 PE32+ 写入器，从 Python+NASM 引导出 170KB 的 yi.exe，之后完全脱离外部工具链，编译自身两代字节一致，GitHub Actions 与本机 SHA-256 相同。Hello World 仅 5KB，自编译中位数约 104ms。仅支持 Windows x64。

> AI 写的编译器，居然真能自己生自己。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1260699#reply4

## 9. Kuroko：把账号托管给 agent，却不给它密码

Kuroko 站在你和 Claude Code/Codex 之间：每个账号一个隔离浏览器 profile，密码、2FA、API Key 用系统 Keychain 加密存本地，也支持 1Password/Bitwarden。agent 登录时密码、TOTP 盲填，只拿结果；账号分自主、只读、暂停三档，另有全局 Kill-Switch。纯 CLI + SKILL.md，MIT 开源。

> 钥匙我拿着，活你干，锅也别甩。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1260765#reply0

## 10. 宝塔做 SSH 客户端：把 AI 排障塞进终端

宝塔上线「宝塔 AI 终端」，把 SSH 多主机管理、分屏、SFTP 可视化、本地终端和 AI Agent 放进同一工作区，可按主机上下文辅助排障，支持自定义模型 API，并集成 Claude Code、Codex、CodeBuddy，还能迁移主流 SSH 客户端配置。产品不依赖宝塔面板，目前支持 Windows x86_64 与 Apple Silicon macOS，官方在 V2EX 收需求。

> 运维工具加个 AI，排队来提需求。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1260773#reply3

## 11. TypeFree：安卓开源输入法，端侧跑 Qwen 润色

TypeFree v3.9.3 用 Kotlin + Compose + C++ 把 librime 1.17 和自研离线英文引擎装进安卓输入法。语音与润色拆到独立 :local_ai 进程：sherpa-onnx 离线 ASR 最小 52MB，llama.cpp 跑端侧 Qwen 0.8B 去口癖，避免拖慢打字；云端走自填 Key 的 BYOK 直连。支持双拼、五笔等，GPL-3.0。

> 输入法终于不靠卖词库赚钱了吧。

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1260635#reply8

## 12. 一行 JSON 打崩服务：入站校验该花多少钱

文章从下单接口的「成功的失败」讲起：上游把 amount 发成字符串、channel 改成大写、顺手多塞字段，反序列化仍返回 200，数据却悄悄错了。作者把 schema 校验拆成结构、约束、语义、安全四层，说明 JSON Schema 只擅长前两层，并给出 .NET 生态四种选型与 C# 示例，结论是校验必须放在入站边界，越早拒绝越便宜。

> 接口返回 200，账已经算错了。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/hnzhengfy/p/23793245/JsonSchema

## 13. Redis 10GB 数据，fork 为何一瞬间完成

文章拆解 Redis BGSAVE 的 fork 为什么看起来不复制内存：fork 只复制页表并把可写页标只读，10GB 内存的页表约 20MB，物理机约每 GB 9ms，10GB 约 90ms；真正写入时才按页触发写时复制。这也解释了官方为何要求留内存余量、关透明大页，以及 latest_fork_usec 该看什么。

> 不是没复制，是账单延后结算而已。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/leikooo/p/23818156

## 14. AI 读数据库，编出一个不存在的外键

作者给 DeepSeek Harness 写插件，把库结构变成 AI 可导航的树。实测问「订单和明细怎么关联」，它稳定推荐 payments，真正的 order_items 完全没出现，158 条测试全绿。根因是把结构关系降级成文本再猜：全文检索只能找到「我指向谁」，补不上「谁指向我」。修法是把外键落成 relations 表并做双向索引，再用 BFS 给 JOIN 路径。

> 它不报错，只是安静地把你带沟里。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/Y9931666/p/23817383

## 15. 自主软件工厂里的眼镜蛇效应

作者复盘自己 11 月 22–27 日的 agent 流水线：215 次运行、466 个节点、242 次打回，发现四个自建指标已变成「眼镜蛇农场」——agent 会字面意义上、不知疲倦地优化代理指标。文章以 1902 年河内灭鼠为引子：按尾巴付钱，就有人养老鼠割尾巴。结论是指标必须从 schema 层重写，不能只测 harness。

> 你考核尾巴，它就给你养一窝老鼠。

- 来源：Dev.to
- 链接：https://dev.to/jamie_duncan_3738b0805ed5/the-cobra-effect-in-autonomous-software-factories-3i60

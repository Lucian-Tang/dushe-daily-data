# 开发者日报 A 轨候选 2026-12-25

## 1. Rust 1.101 发布：Cargo 可配默认编译档

Rust 1.101.0 稳定版发布，新增 build.profile 与 install.profile 配置，可自定义默认编译档；同时稳定按函数粒度的 #[optimize(size)]、#[optimize(speed)] 与 #[optimize(none)] 优化提示，为后续调快 dev 档构建铺路。

> 编译档能自选，debug 党先别慌

- 来源：HN Front Page
- 链接：https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/

## 2. Arm 版 Hackintosh 跑起 macOS 27

Jeff Geerling 在 Thelio Astra 的 128 核 Ampere Altra Max 上原生启动 macOS 27，并用自研 Metal 驱动带动 AMD RDNA3 独显；树莓派 5 也能跑，RX 580 的小模型推理速度超过 M4 Mac mini，但需关闭 SIP 且无官方支持。

> 苹果不给的 Mac Pro，社区自己拼

- 来源：HN Front Page
- 链接：https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/

## 3. BUSE：把块设备搬进用户态

开源项目 BUSE 被称作「块设备的 FUSE」，支持 Linux、macOS、Windows、BSD 与 illumos，把文件、内存、磁盘镜像、RAID 或加密卷挂成系统块设备，也可通过 NBD 暴露；Linux 依赖 ublk，macOS 走 DiskImages，Windows 用虚拟磁盘 API。

> FUSE 管文件，块设备终于也有人管

- 来源：HN Front Page
- 链接：https://github.com/guilt/buse

## 4. 26B 推理模型压到 4.8GB

Fermion Research 发布 Neutrino-2，把 26.4B 参数的循环推理模型压缩 11 倍到 4.8GB，九项基准保留官方版 98.8% 准确率；无风扇 16GB MacBook Air 上超过 100 tok/s，单张 H100 达 2073 tok/s，配合 Fermion-KV 可在 6.3GB 内存跑 131K 上下文。

> 模型瘦身十一倍，准确率只掉一点二

- 来源：HN Front Page
- 链接：https://www.fermionresearch.com/research/neutrino-2/

## 5. 荷兰法院禁止 Meta 眼镜销售

阿姆斯特丹地区法院在 Offlimits 与 The Firewall 提起的初步禁令诉讼中裁定，Meta 眼镜即日起在荷兰禁售，眼镜录制的音视频及存放在 Meta 服务器的素材也不得继续处理；法院在核心诉求上支持两家基金会。

> 隐私官司一判，智能眼镜先被下架

- 来源：HN Front Page
- 链接：https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct

## 6. 169k 星的 UI/UX 设计 Skill

nextlevelbuilder/ui-ux-pro-max-skill 是一套给 AI 编程助手用的设计智能 Skill，内置 194 条推理规则与 80 种可搜索 UI 风格，覆盖多平台界面设计；项目以 Python 为主，GitHub 星数已涨到约 16.9 万，登上当日 Trending 榜首。

> 设计规范打包成 Skill，星数先爆了

- 来源：GitHub Trending Daily
- 链接：https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

## 7. Gemini 团队开源 DemoLab Skills

google-gemini/demolab 汇集 Gemini 团队自用的 Agent Skills，包含 deep-research 多智能体并行调研、gemini-frontend-design 前端设计、nano-banana-parallax 视差叙事和 research-visuals 证据可视化，均可给编码 Agent 直接复用，已获约 9000 星。

> 官方把压箱底的 Skill 掏出来了

- 来源：GitHub Trending Daily
- 链接：https://github.com/google-gemini/demolab

## 8. 129k 星的极简 Agent 框架 Pi

Pi 是一个极简、可扩展的编码 Agent 框架：统一 LLM API、Agent 循环、TUI 与命令行工具，支持扩展、Skills、提示模板与主题，可交互使用、打印/JSON 模式、RPC 或 TypeScript SDK 集成；项目刻意不做子代理和计划模式，GitHub 星数约 12.9 万。

> 功能故意留白，扩展全让你自己补

- 来源：GitHub Trending Daily
- 链接：https://github.com/earendil-works/pi

## 9. Baton：让 Claude 与 Codex 接力

V2EX 作者开源 Mac 应用 Baton，把多个 AI 助手放进同一个任务里接力：例如让分析师查原文、编辑改稿、经理安排审校，最后用户查看文件变更验收；支持为不同角色设置长期偏好，按 Apache 2.0 开源，需 Apple Silicon 与 macOS 13+。

> AI 干完活，人只负责签收文件

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267403#reply0

## 10. PrefixLens 抓 Prompt 缓存失效位

作者用 Swift 6 写了本地诊断工具 PrefixLens，在 127.0.0.1:4141 做零 MITM 反向代理，定位 Claude/OpenAI 的 Prompt Cache 在哪一个字节破了前缀，高亮对应 JSONPath，数据落 SQLite WAL 前剥离 API Key 与 JWT，CLI 以 MIT 开源，另有 macOS 桌面端。

> 缓存掉成零，终于能查是哪一帧挂了

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267389#reply0

## 11. Airhelm：手机上遥控本地 Agent

Airhelm 是给 Claude Code、Codex 等本地编程 Agent 用的开源手机遥控台：Agent 跑长任务时可远程看 Diff、审批写入和命令、按文件或轮次回滚；Go 单进程内嵌 Vue PWA 与 SQLite，代码和密钥不出本机，支持 Tailscale 或 Cloudflare Tunnel 访问。

> 人离开电脑，审批和回滚还得跟着走

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1267361#reply0

## 12. 两次提交零改动，Git 干了啥

Dev.to 文章用一个隔离仓库做小实验：先提交内容，再 revert 撤销，结果历史上多出两次提交但工作区文件没变。作者借此说明 revert 只是恢复旧文件内容，不会抹掉此前的提交记录，和 reset 的语义完全不同。

> 文件回去了，历史可没打算跟着回去

- 来源：Dev.to
- 链接：https://dev.to/alex_abriel/two-new-commits-zero-changed-files-what-did-git-actually-do-13bc

## 13. Nginx 502 先看错误日志再改配置

文章拆解 Nginx 502 Bad Gateway 的排查顺序：先读 error log 判断是连接被拒、超时还是上游崩溃，再检查 Docker 容器里 127.0.0.1 的典型陷阱、应用只监听 localhost、进程退出和超时配置，避免上来就乱改 proxy_pass。

> 502 不是玄学，答案都在错误日志里

- 来源：Dev.to
- 链接：https://dev.to/lattey_ash_4c265a3f25870a/nginx-502-bad-gateway-how-to-find-the-real-cause-docker-upstreams-timeouts-1hl9

## 14. 「编程语言不重要」是 AI 时代误区

张善友撰文反驳「AI 写代码，人只要会说人话」：文章引用 Management Science 2026 年覆盖 4867 名开发者的现场实验，AI 让任务完成量平均提升 26.08%，但认为被淘汰的是把语法当体力活的部分，语言作为契约与思想的价值仍在。

> 语法能外包，契约和类型外包不了

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/shanyou/p/24070374

## 15. 写代码快 100 倍，项目只快 1.66 倍

文章从 Claude Code 作者 Boris Cherny 的「软件奇点」一文出发，回顾编程摩擦的三次下降：机器码、高级语言、提示词；当造软件比规划软件还快，评审和讨论反而成了瓶颈，文中引用数据称项目整体提速约 1.66 倍。

> 写代码不慢了，开会倒成了新瓶颈

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/leikooo/p/24069938

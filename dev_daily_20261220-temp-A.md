# 开发者日报 A 轨候选 2026-12-20

## 1. CockroachDB 新版源码不再公开

Cockroach Labs 宣布新版 CockroachDB 源码不再公开，存储引擎 Pebble 同步转私有开发，老仓库原地保留但不再维护。理由写得很直白：AI 能批量挖出公开代码的攻击面，AI 复刻代码的法律边界又不清楚，还点名此前 Mythos 事件。许可证不改，只是不给你看源码了。

> 开源这么多年，最后败在提示词手里

- 来源：HN Front Page
- 链接：https://www.cockroachlabs.com/blog/source-code-protection/

## 2. Redis 确认 GitHub 构建链被入侵

Redis 确认 12 月 16 日遭攻击：凭据从第三方测试结果服务泄露，攻击者用两名工程师的 GitHub 账号在至少 9 个公开仓库推了 27 次提交，塞进窃密 CI workflow，摸到 apt 仓库签名私钥。26 个入门级客户库的 8.4MB 备份也被拷走，签名密钥已轮换。

> apt 签名私钥放 CI，心真大

- 来源：HN Front Page
- 链接：https://knoxcall.com/blog/article/redis-github-breach-package-signing-key

## 3. GitLab.com 支持后量子 SSH 密钥

GitLab.com 上线后量子 SSH：OpenSSH 10.6+ 下密钥交换用 mlkem768x25519，主机密钥和用户密钥用 ssh-mldsa44-ed25519，全是混合算法。GitLab 19.7 起各版本可用，能推送、能签提交、能当群组 CA；macOS 自带 OpenSSH 太老，得用 Homebrew 另装。

> 量子机还没造出来，RSA 先退役

- 来源：HN Front Page
- 链接：https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/

## 4. 一张 3090 跑 95B，108 tok/s

chonk.cpp 给 llama.cpp 加了 CUDA 扩展：热点 MoE 专家缓存进显存，PCIe 搬运与计算重叠，再配 MTP-2 投机解码。24GB 的 RTX 3090 跑 49.7GiB 的 95B-A7B，4K 长文解码 108 tok/s；12GB 的 3060 也有 18 tok/s，代价是要 64GB 以上内存。

> 显存不够就拿内存凑，速度还挺能打

- 来源：HN Front Page
- 链接：https://github.com/V3sr/chonk.cpp

## 5. Gemini Helium 发布，Token 省四成

Google 发布 Gemini Helium，主打高吞吐：默认思考档与 Hydrogen 顶配同分，输出 token 少用 40%；medium 档内部编码成本降两到三成，xhigh 档编码回合快一倍。Zapier AutomationBench 得 52.0%，AA 智能指数 xhigh 55 分，开发者回退率降四成。

> 省 40% token，账单才肯低头

- 来源：HN Front Page
- 链接：https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/

## 6. 把 0.8B 模型压到香农极限

V 友给 wq3.5 0.8B 写了套压缩算法：无损从 1505MB 压到 1049MB，逼近香农熵 10.70/16bit 对应的理论上限 1.49×；若容忍 1.3%~3.0% 逐层相对误差，4-bit 可到 306~423MB，即 3.6×~4.9×，误差还比裸压更小。

> 香农说再小一字节，信息就得丢了

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265763#reply0

## 7. 对标 Rattle：极简语言 Dopant

Anthropic 开源 Rattle 后，V 友晒出另一条路线 Dopant：不堆依赖类型和证明助手，把语言压到极简，内置 x86-64 汇编器子集，单文件约 1MB，直接产 PE32+ 与静态 ELF，还能自举到逐字节不动点。作者自曝 AES-GCM 吞吐只有 Go 的 24%。

> 证明很酷，但我只想安安静静写汇编

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265881#reply3

## 8. NativeWarden：原生 Bitwarden 客户端

NativeWarden 是开源 Bitwarden 原生客户端：macOS 用 Swift 与 AppKit，Windows 用 C++ 和 WinUI 3，核心逻辑 Rust，接 Touch ID、Apple Watch 与 Windows Hello，支持 Passkey、SSH Agent 和自建 Vaultwarden。浏览器扩展不做解密，只连本地客户端，号称不拖慢页面。

> 一个密码管理器，硬写三套技术栈

- 来源：V2EX Share
- 链接：https://www.v2ex.com/t/1265858#reply36

## 9. 独立看门狗与窗口看门狗怎么喂

独立看门狗走独立低速 RC 时钟，主时钟挂了照样计数，12 位递减、0.1ms~26.2s，只问「你还活着吗」；窗口看门狗用 APB1 分频，7 位计数器，必须在窗口内喂，喂太早也复位，专查「节奏对不对」。喂在定时中断里等于白装。

> 喂早了也复位，这狗脾气真不小啊

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/zw-awa/p/24023655

## 10. MQTT 通配符：三条反直觉规则

博客园用 EMQX 5.0.26 加 MQTTnet 实测通配符：# 会把父层级算进去，+ 能吃一个空层但吃不到「不存在的那层」，首层写成通配符就匹配不到 $ 开头主题；写 a/#/b 更狠，订阅可能成功但一条消息都不来。12 组用例 9 命中 3 不中。

> 订阅成功却收不到消息，先数层数

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/hugogoos/p/23960751

## 11. 从源码编译 Rattle：5 小时 13 分

没有预编译包，只能自己 bootstrap。作者租了台 8 vCPU、$0.44/小时的 RunPod，钉在初始提交 3237c14 上跑，5 小时 13 分通过，平均只吃到 4 核、407% CPU，最大单进程 7.3GiB，build 目录 7.4GB，收尾还自检生成的两版编译器逐字节相等。

> 五小时编译，换来一个未审计预览版

- 来源：Dev.to
- 链接：https://dev.to/geekcoding101/building-anthropics-rattle-from-source-real-time-memory-and-cost-4l2

## 12. 自建 n8n 的三种生产翻车

n8n 1.123.111 实测三种翻车：Webhook 重试导致重复处理，得自己用 staticData 或 Redis 加幂等键，重复请求要回 200 否则越重试越多；外部 API 抖动要么整条挂要么盲目重试，应只对 408/425/429/5xx 退避，其余直接死信；报错要么没人知要么一次炸两百条。

> Webhook 不会帮你做幂等

- 来源：Dev.to
- 链接：https://dev.to/richardgrowth/3-production-failure-modes-in-self-hosted-n8n-and-how-to-fix-them-without-community-nodes-2kjf

## 13. antirez 新作：DeepSeek 4 本地引擎

antirez 的 DwarfStar（ds4）是个刻意做窄的本地推理引擎，用 C 写成，覆盖 Metal/CUDA/ROCm，首批支持 DeepSeek V4 Flash 与 V4.1 Flash，还带 Mistral 5 Nano、GLM 5.3、Qwen4-35B-A3B。目标很朴素：让普通人真正拥有的消费级硬件跑得动前沿大模型。

> 老 C 手艺人，专啃消费级显卡

- 来源：GitHub Trending Daily
- 链接：https://github.com/antirez/ds4

## 14. 谷歌开源 GNM 头部 3D 参数模型

谷歌开源 GNM 生态，首个组件 GNM Head 是高保真头部 3D 统计参数模型，配套 GNM Prediction 做单目拟合，Apache 2.0 可商用，路线图里还有更多人体参数模型。GNM 读作 genome，摆明了想当 3DMM 领域的参考实现。

> 3DMM 终于有人认真做开源了

- 来源：GitHub Trending Daily
- 链接：https://github.com/google/GNM

## 15. 35 万星的工程师 Skills 仓库

Matt Pocock 把自家 .agents 目录开源：技能文件主张小而可改、可组合，明确反对 GSD、BMAD、Spec-Kit 那种把流程攥在手里的做法，宣称任意模型都能用，可装插件也可用 skills.sh 拷贝。仓库 35 万星，作者 newsletter 还有 6 万订户。

> 35 万星，全是 Markdown 文件

- 来源：GitHub Trending Daily
- 链接：https://github.com/mattpocock/skills

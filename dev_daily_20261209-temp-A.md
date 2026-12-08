# 开发者日报 A 轨候选 2026-12-09

## 1. Anthropic 掏了 11 亿英镑，给「用盗版书训练」买单

Anthropic 与《哈利·波特》出版社 Bloomsbury 的 15 亿美元版权集体诉讼和解开始付款，Bloomsbury 已收到首笔 720 万英镑。案件由小说家 Andrea Bartz 等作者发起，指控 Anthropic 下载盗版书训练 Claude。这是美国史上金额最大的版权赔偿，也是针对 AI 公司数十起诉讼中第一个重大和解，覆盖的 48.2 万部作品已有 91% 被认领。

> 训练时免费拿书，赔钱时按本结账。

- 来源：HN Front Page
- 链接：https://www.independent.co.uk/bulletin/news/harry-potter-bloomsbury-anthropic-lawsuit-b3098686.html

## 2. Cloudflare R2 宣布 2027 涨价 23%，但出网依然免费

R2 标准存储从每 GB-月 0.015 美元涨到 0.0185 美元，涨幅约 23%，理由是硬件成本全球上涨。2027 年 1 月 1 日起新订阅直接按新价，老用户可维持原价到 3 月 15 日；合约客户到续约为止不变。出网流量继续免费，其余费率不动，同时新增 100Gbps 起跳的专用带宽选项，给需要高吞吐的摄入和分发场景。

> 出网还是免费，涨价只是换个地方收。

- 来源：HN Front Page
- 链接：https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/

## 3. Donald Knuth 的圣诞讲座：Claude 与程序设计艺术

Knuth 今年的圣诞讲座题为《Claude and The Art of Computer Programming》，作者去现场听完整场。TAOCP 从 1962 年写到现在，TeX 这个著名的「跑题副产品」都成了基础设施，而第五、六、七卷仍未动笔。作者感慨：能真正读懂他的人太少，但想读懂他的人极多，这既是诅咒也是祝福。

> 书还在写，读者还在假装读得懂。

- 来源：HN Front Page
- 链接：https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end

## 4. HashiCorp 的 CI 系统被入侵，紧急限制新版本发布

HashiCorp 披露 12 月 5 日在其持续集成系统中发现可疑活动，已启动调查并做隔离处置。重点排查构建、签名、分发环节使用的凭证是否被未授权访问，以及已发布版本是否受影响。目前未发现社区版或企业版发行包被篡改的证据，但公司已主动限制新软件发布，并开始轮换受影响凭证。

> 供应链最脆的一环，永远是签名那一步。

- 来源：HN Front Page
- 链接：https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844

## 5. 靠泄露军事机密出名的 War Thunder 论坛，要关了

Gaijin 宣布关闭 War Thunder 官方论坛，理由是玩家沟通早已转向社交平台和社区渠道，独立论坛完成了历史使命。这个论坛最出名的不是游戏讨论，而是玩家为了「证明游戏数据不对」，反复上传各国坦克、战机、直升机的涉密手册，多次惊动国防部门，成了军事泄密史上的奇观。

> 泄密泄到官方扛不住，这论坛也算传奇。

- 来源：HN Front Page
- 链接：https://warthunder.com/en/news/10366-the-war-thunder-forum-closure-en

## 6. 人工四天挖出 Zoom 零日 RCE，漏洞至今未修

作者看到有人用 AI 在 24 小时内挖到 Zoom 零日，决定用人肉方式复现并计时，结果连干四天、约 60 到 70 小时。300MB 的 Linux 二进制在 IDA 里加载了 3 小时、识别出 50 万个函数，他转而比对 Windows、macOS、Android 版本，从 148 个文件导出的 7 万个符号反推模块职责，最终在 Zoom 自研视频编解码里找到可远程执行代码的漏洞。

> 人肉挖了四天，AI 只用了 24 小时。

- 来源：HN Front Page
- 链接：https://mrbruh.com/zoom/

## 7. Linux 内核 21 年老洞：非特权用户能劫持别人的 TCP 端口

内核 bind 的快速路径为性能缓存了一个已通过检查的 socket，后续同用户、地址相似的绑定直接跳过冲突检查，导致任意非特权用户或沙箱应用可以抢占别人正在监听的 TCP 端口，并接管所有新连接。被抢的进程不会收到任何错误，客户端只是悄悄换了谈话对象。4.11 到 7.4-rc3 全受影响，只监听 IPv4 未监听 IPv6 的服务最危险。

> 端口写着别人的名字，流量进了你的口袋。

- 来源：HN Front Page
- 链接：https://agus.red/writeups/tcp-port-hijack/

## 8. Cohere 开源 Transcribe 2：450M 参数也能跑在边缘

Cohere 发布开源权重语音识别模型 Transcribe 2，Apache 2.0 授权、权重上 Hugging Face，官方称在 Open ASR Leaderboard 上是最准的开源模型，并覆盖多种真实场景口音与噪声条件。同时推出 450M 参数的 Nano 版本面向边缘设备，原生支持词级时间戳、自动语种检测、逐字或清洗转写，vLLM 上吞吐也做到 SOTA。

> 语音识别卷到 450M，边缘设备先受益。

- 来源：HN Front Page
- 链接：https://cohere.com/blog/transcribe-2

## 9. Chrome DevTools 出了 MCP：让编码 agent 直接开你的浏览器

Chrome DevTools 团队发布 chrome-devtools-mcp，把 DevTools 能力封装成 MCP server，编码 agent 可直接控制真实 Chrome：抓性能 trace、看网络请求、截图、读带 source map 的 console 堆栈、自动等待结果。官方提醒浏览器内容会暴露给 MCP 客户端，别放敏感数据。

> 给 agent 一双眼睛，也顺手给了它 cookie。

- 来源：GitHub Trending Daily
- 链接：https://github.com/ChromeDevTools/chrome-devtools-mcp

## 10. 542 节课从零手写 AI 工程：不调框架，先自己写一遍

这个 MIT 开源课程拆成 20 个阶段、542 节课，覆盖 Python、TypeScript、Rust、Julia、Go，要求先手写模型内部、检索管线和 agent runtime 的小号版本并跑通，再对照生产工具看它们怎么做同样的事。作者的逻辑很直接：框架一调用就把出错的部分藏起来了，只有写过小版本的人，才知道 loss 变 NaN、agent 反复调同一个工具时该去哪找。

> 框架帮你藏错，手写才让你认错。

- 来源：GitHub Trending Daily
- 链接：https://github.com/rohitg00/ai-engineering-from-scratch

## 11. 睡前挂了一晚 agent，醒来被 Windows 更新重启杀了

楼主睡前安排好整晚的 agent 全自动任务，期待早上看到上线页面，结果被 Windows 登录界面迎接。帖子下面一片共鸣：有人建议开发机直接上 Ubuntu，装完第一件事就是禁用更新和 Defender；有人说换成 Arch 之后 AI 跑命令都顺了；也有人吐槽 Windows 的更新服务会被另一个服务自动重新打开，根本关不干净。

> 机器没累，Windows 先替你重启了。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1257008#reply33

## 12. 文件会悄悄损坏：大小没变，内容已经不是原来的了

楼主科普静默数据损坏：闪存电荷会漂移、磁盘磁化状态会被干扰、光盘会老化，出问题时设备和操作系统全都察觉不到，文件大小和修改时间不变，内容却已经变了，可能只是 password 变成 pbssword。更麻烦的是普通备份救不了，源文件坏了再 rsync 一次，坏数据会覆盖好数据。他自己写了带哈希和 AB 双份的备份工具，评论区推荐 btrfs scrub 和 zfs copies。

> 多一份备份，也可能只是多一份错误。

- 来源：V2EX
- 链接：https://www.v2ex.com/t/1263100#reply27

## 13. Reasoning token 怎么计费：agent 账单里最隐蔽的一项

推理模型在回答前会写一段内部笔记，API 不返回这些文字，但它们占用上下文窗口、消耗输出预算、并按 output token 计费。文章指出这对 agent 影响最大：一个用户问题会触发多次模型调用，每次都要重新思考一遍，费用随之翻倍，而聊天界面只调用一次、把成本藏了起来。文中按 2026 年 12 月的公开价目，算了三类真实 agent 负载的实际账单。

> 想得越多账单越厚，关键是你看不见。

- 来源：Dev.to
- 链接：https://dev.to/rabayid/reasoning-tokens-billing-cost-explained-hidden-ai-agent-expenses-3kdo

## 14. 别让 LLM 决定一个 switch 该走哪支

作者认为大部分被叫「agentic」的系统，只是穿了马甲的确定性流水线。某体育媒体把赛事转录叙事管线从 LangGraph 换回 asyncio.gather 加一个有界信号量：因为能控制每次提示词的拼装，最贵的那段比赛上下文只写一次缓存、其余八次调用按十分之一价格读回，成本降了，凌晨三点也能从头读到尾。结论是只在控制流真正不可预测的地方用 agent。

> 流水线穿上 agent 马甲，迟早要还的。

- 来源：Dev.to
- 链接：https://dev.to/marcin_wylot/stop-letting-an-llm-decide-what-a-switch-statement-should-58g2

## 15. 模型越强，harness 越该少管：微软 Freehand 的实验

微软等团队的论文《Freehand》验证：预设的工具规则和提示词会随模型变强，从帮助变成束缚。Terminal-Bench 4 的 63 项任务中，Sonnet 配 Claude Code 领先 6.7 个百分点，换 Opus 后 Freehand 反超 7 个百分点；GPT-6 Sol 下 Freehand 得分 29.2%、成本 0.97 美元，Codex 为 34.9%、2.42 美元。

> 规则写得越细，模型越没机会变聪明。

- 来源：博客园 Cnblogs
- 链接：https://www.cnblogs.com/Qiniu-developer/p/23906157

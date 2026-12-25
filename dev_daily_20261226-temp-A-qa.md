# 开发者日报 A 轨 QA — 2026-12-26

- 产物：`reports/dev-daily/2026-12-26-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261226.py`
- 校验时间：2026-12-26

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全 | 通过 |
| uid 唯一且等于 uuid5(NAMESPACE_URL,url) | 通过 |
| 与近 3 天临时稿 URL 重叠 | 0（比对池 85 条） |
| 与去重池 /tmp/used_urls.txt 重叠 | 0（比对池 85 条） |
| title≤30 / content 80–200 / quote 15–30 | 通过 |
| 均来自当日 raw | 通过 |
| URL 实测 HTTP 200 | 15/15 |

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| GitHub Trending Daily | 3 |
| Dev.to | 3 |
| V2EX Share | 2 |
| 博客园 Cnblogs | 2 |
| 合计 | 15 |

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | NixOS 笔记本发现伪装更新服务的后门 | https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793 |
| 2 | HN Front Page | 200 | Anacron 被植入后门，一年无人发现 | https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/ |
| 3 | HN Front Page | 200 | KFC 日本 1745 万 App 账号数据或泄露 | https://japan.kfc.co.jp/news_release/8208 |
| 4 | HN Front Page | 200 | Ruby 4.1：ZJIT 转正，GC 分 Ractor | https://codewithrails.com/blog/ruby-4-1-whats-new/ |
| 5 | HN Front Page | 200 | Evenlab：一个更懂人眼的色彩空间 | https://meetevenlab.vercel.app/ |
| 6 | GitHub Trending Daily | 200 | Monty：Rust 写的 AI 代码沙箱，1ms 起 | https://github.com/pydantic/monty |
| 7 | GitHub Trending Daily | 200 | Reverse API Engineer：把网站逆向成客户端 | https://github.com/kalil0321/reverse-api-engineer |
| 8 | GitHub Trending Daily | 200 | 老 Echo 音箱改成 Home Assistant 语音端 | https://github.com/Gamer92000/echo-dot-assist |
| 9 | V2EX Share | 200 | 12 万参数，CPU 上 5 秒训出一个 GPT | https://www.v2ex.com/t/1267644#reply2 |
| 10 | V2EX Share | 200 | NativeWarden 原生客户端支持 Linux | https://www.v2ex.com/t/1267667#reply2 |
| 11 | Dev.to | 200 | Claude Code 的禁令，换工具就失效 | https://dev.to/aifromu/i-moved-a-claude-code-project-to-codex-and-opencode-both-read-the-file-i-had-blocked-4bmc |
| 12 | Dev.to | 200 | PDF 太大，多半是没人看的像素 | https://dev.to/plainguides/your-pdf-is-huge-because-of-pixels-nobody-displays-3jo6 |
| 13 | Dev.to | 200 | 答案蒙对了，不等于算对了 | https://dev.to/vvvvking/lucky-is-not-correct-score-the-evidence-not-just-the-answer-2026-35m5 |
| 14 | 博客园 Cnblogs | 200 | Sandbox 会成为 Agent 标配，且得自建 | https://www.cnblogs.com/xguo/p/24078817 |
| 15 | 博客园 Cnblogs | 200 | MQTT Topic 退役：先看固件改不改 | https://www.cnblogs.com/hugogoos/p/24013082 |

## 非 200 URL 说明

无，全部返回 200。

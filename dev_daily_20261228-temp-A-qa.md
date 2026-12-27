# 开发者日报 A 轨 QA — 2026-12-28

- 产物：`reports/dev-daily/2026-12-28-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261228.py`
- 校验时间：2026-12-28

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全 | 通过 |
| uid 唯一且等于 uuid5(NAMESPACE_URL,url) | 通过 |
| 与近 3 天 CDN/临时稿 URL 重叠 | 0（比对池 86 条） |
| 与去重池 /tmp/used_urls.txt 重叠 | 0（比对池 99 条） |
| title≤30 / content 80–200 / quote 15–30 | 通过 |
| 均来自当日 raw | 通过 |
| URL 实测 HTTP 200 | 15/15 |

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| GitHub Trending Daily | 3 |
| V2EX Share | 2 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| HN Show HN | 1 |
| 合计 | 15 |

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | SHA-512 的 37/38 步碰撞成了 | https://eprint.iacr.org/2026/3595 |
| 2 | HN Front Page | 200 | Asahi Linux 7.4：M5 能点亮了 | https://asahilinux.org/2026/12/progress-report-7-4/ |
| 3 | HN Front Page | 200 | 伪造人类鼠标花了四天 | https://sylvestre.dev/blog/human-mouse-movement |
| 4 | HN Front Page | 200 | Rust 的 LLM 政策为何失效 | https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/ |
| 5 | HN Front Page | 200 | 日本年度词：被 AI ギュられ | https://www.nippon.com/en/articles/-/58275 |
| 6 | GitHub Trending Daily | 200 | Agent-Reach：给 Agent 配眼睛 | https://github.com/Panniantong/Agent-Reach |
| 7 | GitHub Trending Daily | 200 | lusor：云端真机跑手机 Agent | https://github.com/lusor-ai/lusor |
| 8 | GitHub Trending Daily | 200 | everything：开源重写全世界软件 | https://github.com/HeyPuter/everything |
| 9 | V2EX Share | 200 | 给微信补一套个人开发者 API | https://www.v2ex.com/t/1267998 |
| 10 | V2EX Share | 200 | Rust OCI Runtime 让 AMD 跑 CUDA | https://www.v2ex.com/t/1267949 |
| 11 | Dev.to | 200 | 16GB 手机跑 31GB 的 35B 模型 | https://dev.to/ghorbelhamdi/how-i-fit-a-31-gb-model-on-my-android-phone-for-an-offline-ai-agent-2gn8 |
| 12 | Dev.to | 200 | 11 次调用全 ok，Agent 却放弃了 | https://dev.to/hamdanesmail/why-does-bread-go-hard-but-biscuits-go-soft-11-calls-said-ok-and-my-agents-gave-up-43ll |
| 13 | 博客园 Cnblogs | 200 | 568 篇论文的 ADE 全景合集 | https://www.cnblogs.com/skyseraph/p/24091539 |
| 14 | 博客园 Cnblogs | 200 | 人人都在造软件，却没人用 | https://www.cnblogs.com/leikooo/p/24091319 |
| 15 | HN Show HN | 200 | 28 年前烂尾的坦克游戏在终端复活 | https://theasciiverse.github.io/calvary/ |

## 非 200 URL 说明

无，全部返回 200。

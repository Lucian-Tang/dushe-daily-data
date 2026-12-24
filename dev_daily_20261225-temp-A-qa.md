# 开发者日报 A 轨 QA — 2026-12-25

- 产物：`reports/dev-daily/2026-12-25-temp-A.json`（纯 list，15 条）
- 校验脚本：`scripts/qa_dev_a_20261225.py`
- 校验时间：2026-12-25

## 结论

| 检查项 | 结果 |
|---|---|
| 条数 | 15 |
| 字段齐全 | 通过 |
| uid 唯一且等于 uuid5(NAMESPACE_URL,url) | 通过 |
| 与近 3 天临时稿 URL 重叠 | 0（比对池 85 条） |
| title≤30 / content 80–200 / quote 15–30 | 通过 |
| 均来自当日 raw | 通过 |
| URL 实测 HTTP 200 | 15/15 |

## 来源分布

| 来源 | 条数 |
|---|---|
| HN Front Page | 5 |
| GitHub Trending Daily | 3 |
| V2EX Share | 3 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| 合计 | 15 |

## URL 明细表

| # | 来源 | 状态 | 标题 | URL |
|---|---|---|---|---|
| 1 | HN Front Page | 200 | Rust 1.101 发布：Cargo 可配默认编译档 | https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/ |
| 2 | HN Front Page | 200 | Arm 版 Hackintosh 跑起 macOS 27 | https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/ |
| 3 | HN Front Page | 200 | BUSE：把块设备搬进用户态 | https://github.com/guilt/buse |
| 4 | HN Front Page | 200 | 26B 推理模型压到 4.8GB | https://www.fermionresearch.com/research/neutrino-2/ |
| 5 | HN Front Page | 200 | 荷兰法院禁止 Meta 眼镜销售 | https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct |
| 6 | GitHub Trending Daily | 200 | 169k 星的 UI/UX 设计 Skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| 7 | GitHub Trending Daily | 200 | Gemini 团队开源 DemoLab Skills | https://github.com/google-gemini/demolab |
| 8 | GitHub Trending Daily | 200 | 129k 星的极简 Agent 框架 Pi | https://github.com/earendil-works/pi |
| 9 | V2EX Share | 200 | Baton：让 Claude 与 Codex 接力 | https://www.v2ex.com/t/1267403#reply0 |
| 10 | V2EX Share | 200 | PrefixLens 抓 Prompt 缓存失效位 | https://www.v2ex.com/t/1267389#reply0 |
| 11 | V2EX Share | 200 | Airhelm：手机上遥控本地 Agent | https://www.v2ex.com/t/1267361#reply0 |
| 12 | Dev.to | 200 | 两次提交零改动，Git 干了啥 | https://dev.to/alex_abriel/two-new-commits-zero-changed-files-what-did-git-actually-do-13bc |
| 13 | Dev.to | 200 | Nginx 502 先看错误日志再改配置 | https://dev.to/lattey_ash_4c265a3f25870a/nginx-502-bad-gateway-how-to-find-the-real-cause-docker-upstreams-timeouts-1hl9 |
| 14 | 博客园 Cnblogs | 200 | 「编程语言不重要」是 AI 时代误区 | https://www.cnblogs.com/shanyou/p/24070374 |
| 15 | 博客园 Cnblogs | 200 | 写代码快 100 倍，项目只快 1.66 倍 | https://www.cnblogs.com/leikooo/p/24069938 |

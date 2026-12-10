# 2026-12-11 temp-A 素材 QA 报告

- 检查时间：2026-12-11 00:40（提交前）
- 素材文件：`reports/dev-daily/2026-12-11-temp-A.json`
- 原始数据：`data/raw_dev_20261211.json`（fetch_dev.py，192 条）
- 条数：**15**（要求 12-15）
- 总结论：**PASS ✅**

## 1. 字段完整性 / 长度

- 9 个字段全部非空 ✅
- content 151-198 字（要求 80-200）
- quote 15-25 字（要求 15-30）
- category=dev、lang=zh、published=2026-12-11 全部一致

## 2. 来源分布

| 来源 | 条数 |
| --- | --- |
| HN Front Page | 5 |
| GitHub Trending | 3 |
| V2EX | 3 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| **合计** | **15** |

## 3. uid 唯一性

- 共 15 个 uid，唯一 15 个 → 无重复 ✅
- 生成方式：uuid5(NAMESPACE_DNS, lower(title|url)) ✅

## 4. 近 3 天 CDN 去重

对比 `dev_daily_20261208.json`、`20261209.json`、`20261209-temp-A.json`、`20261210.json`、`20261210-temp-A.json`（合计 73 个 URL）：

- URL 重叠：**0** ✅
- uid 重叠：**0** ✅

## 5. URL 可访问性（GET 实测）

| # | 状态 | 链接 |
| --- | --- | --- |
| 1 | 200 | https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the |
| 2 | 200 | https://github.com/QwenLM/Qwen-SVG |
| 3 | 200 | https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-or |
| 4 | 200 | https://hyperknot.com/blog/github-sponsors-fee-bug/ |
| 5 | 200 | https://blog.cloudflare.com/1111-withdrawal-from-belgium/ |
| 6 | 200 | https://github.com/langbot-app/LangBot |
| 7 | 200 | https://github.com/mksglu/context-mode |
| 8 | 200 | https://github.com/zed-industries/gpui |
| 9 | 200 | https://www.v2ex.com/t/1263700 |
| 10 | 200 | https://www.v2ex.com/t/1263751 |
| 11 | 200 | https://www.v2ex.com/t/1263722 |
| 12 | 200 | https://dev.to/sayam_jain/your-structured-outputs-are-lying-to-you-84-of-84-time |
| 13 | 200 | https://dev.to/iamenr0s/why-zero-cves-is-the-wrong-container-security-metric-3k5 |
| 14 | 200 | https://www.cnblogs.com/learnhow/p/23934768 |
| 15 | 200 | https://www.cnblogs.com/Qiniu-developer/p/23931842 |

# 2026-12-10 temp-A 素材 QA 报告

- 检查时间：2026-12-10 00:35（提交前）
- 素材文件：`reports/dev-daily/2026-12-10-temp-A.json`
- 原始数据：`data/raw_dev_20261210.json`（fetch_dev.py，182 条）
- 条数：**15**（要求 12-15）
- 总结论：**PASS ✅**

## 1. 字段完整性 / 长度

- 9 个字段（title/source/category/lang/url/content/quote/published/uid）全部非空、无占位符 ✅
- content 145-200 字（要求 80-200）✅
- quote 15-24 字（要求 15-30）✅
- category=dev、lang=zh、published=2026-12-10 全部一致 ✅
- 中文摘要基于原文正文抓取后改写，非标题直译 ✅

## 2. 来源分布

| 来源 | 条数 |
| --- | --- |
| HN Front Page | 3 |
| HN Show HN | 3 |
| GitHub Trending | 2 |
| V2EX | 3 |
| Dev.to | 2 |
| 博客园 Cnblogs | 2 |
| **合计** | **15** |

## 3. uid 唯一性

- 共 15 个 uid，唯一 15 个 → **无重复 ✅**
- 生成方式：uuid5(NAMESPACE_DNS, lower(title|url)) ✅

## 4. 近 3 天 CDN 去重

对比 `dev_daily_20261207.json`、`20261208.json`、`20261209.json`、`20261209-temp-A.json`（合计 72 个 URL）：

- URL 重叠：**0** ✅
- uid 重叠：**0** ✅

## 5. URL 可访问性

- 15/15 返回 HTTP 200 ✅
- 无 403/401 反爬拦截
- 检查方式：curl -L，浏览器 UA，25s 超时

## 6. 备注

- HN Show HN 的 PQScan、rev0 fork heads 为当日新项目，GitHub/V2EX 正文已逐篇抓取核对。
- GitHub Trending 两项（hindsight、ruflo）通过 GitHub API 补全描述与 Star 数。

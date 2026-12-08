# 2026-12-09 temp-A 素材 QA 报告

- 检查时间：2026-12-09 00:45（提交前）
- 素材文件：`reports/dev-daily/2026-12-09-temp-A.json`
- 条数：**15**（要求 12-15）
- 总结论：**PASS ✅**

## 1. 字段完整性 / 长度

- 9 个字段（title/source/category/lang/url/content/quote/published/uid）全部非空、无占位符 ✅
- content 136-198 字（要求 80-200）✅
- quote 15-27 字（要求 15-30）✅
- category=dev、lang=zh、published=2026-12-09 全部一致 ✅
- 中文摘要均基于原文正文抓取后改写，非标题直译 ✅

## 2. 来源分布

| 来源 | 条数 |
| --- | --- |
| HN Front Page | 8 |
| GitHub Trending Daily | 2 |
| V2EX | 2 |
| Dev.to | 2 |
| 博客园 Cnblogs | 1 |
| **合计** | **15** |

## 3. uid 唯一性

- 共 15 个 uid，唯一 15 个 → **无重复 ✅**
- 生成方式：uuid5(NAMESPACE_DNS, lower(title|url)) ✅

## 4. 近 3 天 CDN 重叠

- 黑名单池：2026-12-06～08 的 temp-A/B 全部 URL + `/tmp/dev_used_urls.txt`，共 145 条
- 归一化（去 #fragment / ?query / 末尾斜杠、域名小写）后比较：**重叠 0 条 ✅**
- 内部 URL 去重：**重复 0 条 ✅**
- 标题级旧闻比对（近 3 天 87 条标题）：无重复选题 ✅

## 5. HTTP 可达性（curl -L，UA 伪装，超时 25s）

| 状态 | 数量 |
| --- | --- |
| 200 | 15 |
| 403 | 0 |
| 401 | 0 |
| 其他 | 0 |

### 明细

- `200` https://www.independent.co.uk/bulletin/news/harry-potter-bloomsbury-anthropic-lawsuit-b3098686.html
- `200` https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/
- `200` https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end
- `200` https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844
- `200` https://warthunder.com/en/news/10366-the-war-thunder-forum-closure-en
- `200` https://mrbruh.com/zoom/
- `200` https://agus.red/writeups/tcp-port-hijack/
- `200` https://cohere.com/blog/transcribe-2
- `200` https://github.com/ChromeDevTools/chrome-devtools-mcp
- `200` https://github.com/rohitg00/ai-engineering-from-scratch
- `200` https://www.v2ex.com/t/1257008#reply33
- `200` https://www.v2ex.com/t/1263100#reply27
- `200` https://dev.to/rabayid/reasoning-tokens-billing-cost-explained-hidden-ai-agent-expenses-3kdo
- `200` https://dev.to/marcin_wylot/stop-letting-an-llm-decide-what-a-switch-statement-should-58g2
- `200` https://www.cnblogs.com/Qiniu-developer/p/23906157

## 6. 剔除说明

- 已剔除：Netflix 广告归因（netflixtechblog 403 + Cloudflare 拦截，可用但正文不可核）、Show HN 多条 2012-2024 年旧帖、V2EX 低 ID 旧帖（<1263000）、开源中国 0 条。
- 保留候选：HN Show HN 兜底 Algolia 结果普遍为历史高分旧文，全部排除。

---
name: brandgeo-report-writer
description: 用 BrandGEO API 把一个品牌的 GEO+SEO+PR 数据拉齐、按标准结构写成一份「AI 搜索可见度诊断报告」。当用户要为某品牌写平台诊断报告、或问「某品牌在 AI 搜索里表现如何、该怎么优化」时使用。依赖 brandgeo-api skill（需要一把 bg_sk_ API Key）。
---

# BrandGEO 平台报告撰写 skill

这是「怎么写一份 BrandGEO 诊断报告」的**单一事实源**。改这里的「## 报告结构（怎么写）」= 改我们所有报告的写法。配 [`brandgeo-api`](../brandgeo-api/SKILL.md) 使用：那个 skill 讲**怎么调数据**，这个 skill 讲**调哪些数据、怎么组织成报告**。

## 前置
- 需要一把 BrandGEO API Key（`Authorization: Bearer bg_sk_…`），付费用户在 `https://brandgeo.xyz/developers` 自助建。
- 韩国品牌能力最全（含 Naver 生态）；其它市场 GEO/SEO/PR 通用。

## 流程

### 第 1 步 · 确认数据是否齐（先查再写，不臆造）
```bash
export BG_API_KEY=bg_sk_…
H="Authorization: Bearer $BG_API_KEY"
# 品牌资产在不在
curl -s -H "$H" https://brandgeo.xyz/v1/brands | jq '.brands[] | select(.brand|test("目标品牌";"i"))'
# 关键词 / GEO 问题词表
curl -s -H "$H" --get https://brandgeo.xyz/v1/keywords --data-urlencode "brand=目标品牌" --data-urlencode "market=韩国" | jq '{seo:(.channels.seo.keywords|length), geo:(.channels.geo.questions|length), markets}'
# GEO / SEO / PR 报告有没有（拿 id）→ /v1/jobs 或站内列表
```
判断：GEO 报告 `run.status=="done"`、SEO/PR 报告存在、关键词词表非空 → **数据齐，直接写**。缺哪块就 POST 触发（扣 credit、异步，轮询 `/v1/jobs` 到 done）——非必要不重复触发。

### 第 2 步 · 拉数据（按报告结构取字段）
| 报告板块 | 接口 | 取的字段 |
|---|---|---|
| AI 可见度 | `GET /v1/geo/report?id=` | `kpi`(mentionRate/sov/citedRate)、`brandPerEngine`(各引擎)、`brandRates`(竞品排位) |
| 品类占位(去 bias) | `GET /v1/geo/report?id=` | `promptMatrix`/`blindspots`（品牌无关的品类问题——衡量品类可见度用这个，别用带品牌词的） |
| 引用生态/有利渠道 | 同上 + `GET /v1/channels/recommend` | `topDomains`、`sourceWhitespace`(白空间)、`sourceTypes` |
| SEO | `GET /v1/seo/report?id=&part=core` | `bluesea.keywords`(蓝海/机会词+量+ratio)、`gap`(排名差距) |
| Naver 舆情(韩国) | `GET /v1/naver/search-stats`、`/v1/naver/ecosystem`、`/v1/naver/ai-briefing?run=` | `rows`(月量/문서수/机会)、曝光/舆情、AI브리핑 SOV |
| PR | `GET /v1/pr/report?id=&part=core` | `score`(健康分)、`stats`(news/videos/videoViews/recent90)、`verdict` |

### 第 3 步 · 按下面结构成文。

---

## 报告结构（怎么写）— 改这里即改写法

> 这一节是可编辑的「comment/规范」。每次我们调整报告写法，就改这里，skill 自动同步。

**总原则**：结论先行、数据说话、给可执行建议。不堆砌指标；每个数字都要落到「所以品牌该做什么」。专业严谨、克制，不夸大。

1. **一页结论（Executive Summary）**：3-4 个 KPI 卡 + 一句核心判断。核心判断通常是「品类占位缺口」——品牌『被问到时能见（品牌问题命中率高），但品类问题里几乎不在场』。
2. **AI 可见度（维度①）**：各引擎品牌提及率（Gemini/Perplexity/OpenAI/CLOVA）。
3. **品类竞争 SOV（维度②，去 bias 铁律）**：**只用品牌无关的品类问题**（不含品牌名，如「가성비 좋은 전기차 추천?」）算竞品占位率——否则品牌词会把自家官网带出来造成 bias。展示竞品排位 + 品牌所在梯队。
4. **引用来源生态 + 有利渠道（维度③）**：AI 实际引用了哪些来源（`topDomains`）；哪些是白空间（`sourceWhitespace`）；按「可争取性」分层给行动地图（汽车垂媒/经济媒体/Naver KOL/百科门户/自有阵地；剔除竞品自有域名）。
5. **SEO 关键词 + 供需机会（维度④）**：核心词月搜索量 + 「机会词」（需求高供给少、`ratio` 低=可竞争）。
6. **Naver 舆情 + 搜索趋势（维度⑤，仅韩国）**：曝光/문서수、搜索趋势、品牌真实月搜量。
7. **PR 媒体足迹（维度⑥）**：健康分、报道量/视频播放、近 90 天热度。
8. **给 CMO 的行动建议**：4 条左右，每条=一个杠杆点 + 具体动作。核心是「把品牌力转成品类占位」。

**度量铁律**：① 品类可见度用品牌无关问题（去 bias）；② 「最近 N 次 query」用绝对计数不做归一化外推；③ 所有对外数字带样本/口径。

---

## 已跑通的工作示例：ZEEKR（极氪/지커）韩国

**数据齐全性（第 1 步实测）**：品牌资产✅（韩国/香港/日本/台湾）、65 SEO 词 + 42 GEO 问题✅、GEO 报告 #420 done✅、SEO 报告 5 份✅、PR 报告 3 份✅ → 数据齐，直接写。

**拉到的真实数据（第 2 步，run#420 等）**：
- AI 可见度：品牌提及率 13%、SOV 7%；各引擎 Gemini 24% / Perplexity 14% / OpenAI 0%（本切片）。
- 品类竞品排位：테슬라 37% > 현대 24% > 기아 22% > BMW 21% > **ZEEKR 13%(第 5)**（去 bias 品类问题口径下 Zeekr≈8%）。
- 白空间渠道：youtube · blog.naver · getcha.kr · v.daum · tistory；来源类型 新闻 114 / 博客 77 / 视频 27。
- SEO 蓝海/机会词：지커 9x（蓝海·月 2400）、지커 자동차（机会·320）、지커（12100）、지커 7x（12100）。
- PR：健康分 100；34 篇新闻 · 15 条视频（1650 万播放）· 27 web · 近 90 天 30 条。

**成文核心判断**：Zeekr「被问到即见 ~50%」但「品类问题只占 8%」= 品类占位缺口。杠杆=在有利渠道（汽车垂媒 겟차/오토뷰/다나와 + 경제매체 + Naver 汽车 KOL）按 GEO 友好结构「被写进」电动车品类内容，把品类占位从 8% 拉到 20%+。

> 完整成品见 `研究报告/…/品牌研究与品牌诊断/Zeekr/`（中韩双语 11 页 deck）。以后调报告写法时，就拿 Zeekr 重跑一遍这个流程做回归。

## 维护约定
- 本 skill 的「## 报告结构（怎么写）」是报告规范的唯一事实源；改写法只改这里。
- 每次改完，用 ZEEKR 例子重跑第 1-2 步，确认接口/字段没变、示例数字能复现。

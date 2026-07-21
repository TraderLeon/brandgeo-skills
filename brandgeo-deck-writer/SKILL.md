---
name: brandgeo-deck-writer
description: 用 BrandGEO API 拉齐一个品牌的 GEO+SEO+PR+Naver 数据，生成一份专业的 CMO 诊断 PPT（浅色风、pptxgenjs）。当用户要为某品牌做 AI 搜索可见度诊断演示/deck 时使用。取数走 brandgeo-api skill；pptx 生成用 agent 自身能力（pptxgenjs）。
---

# BrandGEO 诊断 PPT 生成 skill

「怎么把一个品牌的数据做成 CMO 汇报 PPT」的单一事实源。分工：
- **取数** = [`brandgeo-api`](../brandgeo-api/SKILL.md)（拿 key 调 /v1/*，用 `fields=` 省 token）。
- **生成 pptx** = agent 自己用 **pptxgenjs**（不走后端，Copilot 能力）。
- **写法/结构** = 本 skill（改这里即改所有 deck 的写法）。

## ⚠️ 语言要求（必读）

**API 返回的数据是中文**（关键词/问题除外，那是本地语）。生成 PPT 前**必须先和用户确认目标语言**（中文 / 한국어 / English / 双语），然后：
1. 把要写进 deck 的结论、维度标题、建议**翻译成目标语言**（保持专业严谨的本地表达，不要机翻腔；韩语要 native 商务语域）。
2. 品牌名、竞品名、渠道域名、关键词等**专有名词保留原文**（如 지커/ZEEKR、getcha.kr、환경부 전기차 카드）。
3. 需要多语就为每种语言各出一套（文件名带语言后缀），共用同一份数据。

> 若用户没指定，**默认先问一句**要哪种语言，别擅自决定。

## 流程

1. **确认数据齐**（同 brandgeo-report-writer 第 1 步）：`GET /v1/brands`、`/v1/keywords`，确认 GEO/SEO/PR 报告存在（`run.status=="done"`）。缺就 POST 触发再轮询 `/v1/jobs`。
   - **PR 铁律**：PR 查询用**干净的本地品牌名**（如 `지커`/`ZEEKR`），别用多语拼接串（如「극氪 지커 ZEEKR」），否则实体过滤会把真实报道全剔掉（score=0、entityExcluded 很高）。
2. **拉数据**（用 `fields=` 只取要的）：
   ```bash
   H="Authorization: Bearer $BG_API_KEY"
   # AI 可见度 + 竞品 + 白空间（一次到位，~2KB）
   curl -s -H "$H" "https://brandgeo.xyz/v1/geo/report?id=<geoId>&fields=kpi,brandRates,perEngine,sourceWhitespace,topDomains,promptMatrix"
   curl -s -H "$H" "https://brandgeo.xyz/v1/seo/report?id=<seoId>&part=core"   # bluesea 蓝海/机会词
   curl -s -H "$H" "https://brandgeo.xyz/v1/pr/report?id=<prId>&part=core"     # score/stats（用干净名跑的那份）
   curl -s -H "$H" --get "https://brandgeo.xyz/v1/naver/search-stats" --data-urlencode "brand=지커" --data-urlencode "category=전기차"
   ```
3. **算「品类占位」去 bias**：竞品 SOV 只用**品牌无关的品类问题**（promptMatrix 里不含品牌名的题），别用带品牌词的（会把自家官网带出来）。
4. **写进 data.json → 跑 pptxgenjs 生成器**。参考模板：`gen-zeekr-cmo.js`（浅色专业风、10-11 页、原生折线图、双语字典）。

## Deck 结构（怎么写）— 改这里即改写法

浅色、专业、结论先行、每个数字落到「该做什么」。10-11 页：

1. **封面** — 品牌 · AI 时代可见度诊断 · BrandGEO → CMO。
2. **一页结论** — 3-4 KPI 卡 + 核心判断（通常=「品类占位缺口」：品牌『被问到时能见、品类问题里几乎不在场』）。
3. **AI 可见度（引擎）** — 各引擎品牌提及率（Gemini/Perplexity/OpenAI/CLOVA）。
4. **品类竞争 SOV（去 bias）** — 品牌无关品类问题下的竞品占位率 + 品牌梯队。
5. **引用来源生态** — topDomains + sourceWhitespace（白空间）。
6. **有利渠道行动地图** — 按可争取性分层（垂媒/经济媒体/KOL/百科/自有；剔竞品自有），每层给动作。
7. **SEO 关键词 + 供需机会** — 核心词量 + 机会词（ratio 低=可竞争）。
8. **Naver 舆情 + 趋势**（仅韩国）— 曝光/문서수、搜索趋势、品牌月搜量。
9. **PR 媒体足迹** — 健康分、报道量/视频播放、近 90 天热度。
10. **给 CMO 的行动建议** — 4 条，每条=杠杆点 + 具体动作。核心「把品牌力转成品类占位」。

**度量铁律**：品类可见度用品牌无关问题；「最近 N 次 query」用绝对计数不外推；对外数字带样本/口径。

## 工作示例 ①：ZEEKR（极氪/지커）韩国

- **取数（全走 skill）**：GEO #421（提及 14%/SOV 8%）、SEO #157（蓝海词 환경부 전기차 카드 3.1万）、PR（**用 지커 干净名重跑**，避免 entityExcluded=0 陷阱）、Naver search-stats。
- **核心判断**：Zeekr「被问到即见 ~50%」但「品类问题只占 ~8%、稳定第 5、被特斯拉主导」= 品类占位缺口；官网被引率 0%。
- **有利渠道**：汽车垂媒 겟차/오토뷰/다나와 + 경제매체 + Naver 汽车 KOL + 나무위키 + 自有 zeekrlife.com。
- **产出**：中/韩双语各一套（`ZEEKR-…-中文/한국어`），生成器 `gen-zeekr-cmo.js` + `data.json`。

## 维护约定
- 改 deck 写法只改本 skill 的「## Deck 结构」；改完用 Zeekr 重跑取数 + 生成一遍做回归。
- 每次迭代 Zeekr deck（按用户 feedback），**同步更新本 skill**（结构/示例数字/语言处理），保持单一事实源。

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

**API 返回的数据是中文，但关键词/问题/媒体标题是本地语（韩文）**。生成 PPT 前**必须先和用户确认目标语言**（中文 / 한국어 / English / 双语），然后：
1. 把要写进 deck 的结论、维度标题、建议**翻译成目标语言**（专业严谨、不要机翻腔；韩语要 native 商务语域）。
2. **本地语的关键词/关键问题/媒体报道标题也要翻译到目标语言**——这是最容易漏的：GEO 盲点问题、GEO 关键问题、SEO 蓝海/机会词、Naver 关键词、PR 报道标题、CMO 建议里嵌的关键词，**中文 deck 里都得是中文**（Leon 明确要求「看不懂韩语」）。在 data.json 里给每个这类字段加 `Zh`/`_ko` 变体，生成器按语言取 `ko ? x.kw : x.kwZh`。
3. **只有真正的专有名词保留原文**：品牌名(ZEEKR)、域名(getcha.kr)、韩国媒体/KOL 名(겟차/오토뷰/나무위키)。品类词/意图词是可翻译的（전기차→电动车、추천→推荐、환경부 전기차 카드→环境部电动车卡），SEO/Naver 关键词页可「中文(한국어原词)」并列保留搜索词。
4. 需要多语就为每种语言各出一套（文件名带语言后缀），共用同一份数据。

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

浅色、专业、结论先行、每个数字落到「该做什么」。**综合版 ~19 页**（GEO 报告各 tab 维度全展开，重点在 GEO）：

- **封面 + 一页结论**（2）：结论页 4 KPI 卡 + 核心判断（「品类占位缺口」）+ 板块导航。
- **GEO 板块（9，核心，每维一图）**：
  1. AI 可见度总览（6 KPI：提及率/SOV/引用份额/平均排名/情感分/AI 认知率）
  2. 各引擎可见度（bars）
  3. 品类竞争 SOV（去 bias，竞品排位 bars）
  4. **盲点**（blindspots：品牌缺席的高价值问题 + severity + 占位竞品）
  5. **AI 口碑与认知**（brandCognition：认知率 + AI 原话 quotes 带情感，中文 deck 里 quotes 也译成中文）
  6. **情感分析**（sentimentByEntity：品牌 vs 竞品 堆叠条，品牌名按语言本地化）
  7. **负面评价与弱点（CMO 需正视）**：只取本品牌自身的负面——AI 答案负面原声 + deep.whyLose 结构弱点 + Naver riskMonitoring 舆情信号 + 应对建议（帮 CMO 直面负评）
  8. 引用来源生态（topDomains + sourceTypes + sourceWhitespace）
  9. 有利渠道行动地图（tiers 分层 + 动作）
  10. **深度分析**（deep：attrMatrix 属性条/雷达 + whyLose + contentGap）
- **SEO 板块（2）**：10. 蓝海词发现（vol + tier + ratio + **KD 难度徽标**）  11. AI Overview 命中域名 + 机会词（含 KD）
- **PR 板块（2）**：12. 媒体足迹（score + channelMap + stats KPI）  13. 优势/缺口 + 真实报道样例（**标题按语言翻译** + 情感）
- **Naver 板块（2）**：14. 搜索需求×供给 + **品牌词趋势折线**（用品牌本身的 DataLab 趋势，别用品类词趋势——从 SEO 报告 keyword.trend 或 search-stats.brandTrend 取）  15. **生态全景（6 板块实测）**：分渠道讨论量 + 内容声量 SOV + 负面舆情 + AI 브리핑占位
- **建议 + 封底（2）**：15. GEO 关键问题  16. CMO 行动建议（5 条）  + 封底

**度量铁律**：品类可见度用品牌无关问题；「最近 N 次 query」用绝对计数不外推；对外数字带样本/口径。

## 数据质量铁律（实战踩过的坑）

- **PR 必须用干净本地品牌名**（지커/ZEEKR），拼接串会被实体过滤清零（entityExcluded 高、score→5）。
- **引擎数据会抖**：某些 run OpenAI 命中率异常为 0%（响应错误/超时），别当真——用最完整的一轮 per-engine，或多轮取稳。
- **asset-linked 问题若偏窄会失真**：若保存的 GEO 问题偏「高性能/豪华」，品类 SOV 会畸形（如 Tesla 0%）。品类竞争页用**问题分布均衡的 broad run**；深度维度（盲点/认知/deep）可用 asset-linked run。
- **AI 生成的分析文本是中文**（PR strengths/gaps、whyLose、contentGap、channelMap 名、sourceTypes）：出韩语/英语 deck 时**必须翻译这些字段**（在 data.json 加 `_ko` 变体，生成器按语言取）；情感标签也翻（正面→긍정）。
- **Naver 生态 ecosystem 端点会触发实时爬取而超时/空返回**：想拿板块已存的分析，用**保存时的原始品牌串**（如 `극氏 지커 ZEEKR`，非干净名 `지커`）调 `GET /v1/naver/ecosystem` → 命中 1 天边缘缓存秒回。返回 `riskMonitoring.signals`（负面舆情线索，真实可用）、`benchmark`、`kolRadar`；若该 run 未完成实体核验，`exposure.total`/`sentiment` 会是 0/null（板块 UI 显示的是原始候选量，可从截图取）。
- **Naver 6 板块 → 端点映射**：曝光=ecosystem.exposure｜舆情/负面=ecosystem.sentiment/riskMonitoring｜搜索统计=`/v1/naver/search-stats`｜SERP·AI브리핑=`/v1/naver/serp`(逐词 aiPresent/aiMentionsBrand/aiCitesOwnDomain)｜竞品对比=`POST /v1/naver/compare`（给**内容声量 SOV**：如现代 79.8% vs Zeekr 0.1%，极强的「本土生态隐形」论据）。
- **KD 难度**：SEO 报告 `kd`（Google KD 0-100）多为 null；Naver 词用 `naverComp`(LOW/MEDIUM/HIGH) 作难度代理，统一映射成 低/中/高 色标（绿/黄/红），脚注注明口径。

## 工作示例 ①：ZEEKR（极氪/지커）韩国

- **取数（全走 skill）**：GEO #421（品类主源，提及 ~50%/品类 SOV 14% 第5）+ #422（仅取深度维度）、SEO #158（含 KD）、PR #109（**用 지커 干净名重跑**，score 80，避免 entityExcluded 陷阱）、Naver ecosystem(原始品牌串取缓存)+search-stats+compare。
- **核心判断**：Zeekr「被问到即见 ~50%」但「品类问题只占 14%、稳定第 5、被特斯拉 35% 主导」= 品类占位缺口；官网被引 16 次有底子；Naver 内容声量 SOV 仅 0.1%（现代 79.8% 主导）。
- **有利渠道**：汽车垂媒 겟차/오토뷰/다나와 + 경제매체 + Naver 汽车 KOL + 나무위키 + 自有 zeekrlife.com。
- **产出**：中/韩双语各一套 20 页（`ZEEKR-…-综合诊断-中文 / 종합진단-한국어`），生成器 `gen-zeekr-full.js` + `data-full.json`（中文 deck 里所有韩文关键词/问题/PR 标题都译成中文，KR deck 保留韩文）。

## 维护约定
- 改 deck 写法只改本 skill 的「## Deck 结构」；改完用 Zeekr 重跑取数 + 生成一遍做回归。
- 每次迭代 Zeekr deck（按用户 feedback），**同步更新本 skill**（结构/示例数字/语言处理），保持单一事实源。

---
name: brandgeo-api
description: 用 BrandGEO 开放 API（GEO/SEO/PR 报告 · Naver 生态 · 关键词 · 渠道 · GEO 文章写作）分析品牌在 AI 搜索里的可见度并写报告。当你手里有 BrandGEO API Key（bg_sk_…）、需要拉某品牌的 AI 可见度/竞品声量/引用来源/SEO 关键词/Naver 舆情，或据此产出诊断报告时使用。
---

# BrandGEO 开放 API — 分析品牌 AI 搜索可见度 + 写报告

BrandGEO 是立足亚太的 GEO+SEO+PR 一站式 AI 搜索可见度平台。这个 skill 让你（或你的 agent）拿一把 API Key 就能调用平台的数据与分析能力，把结果组织成报告。

## 快速开始

- **Base URL**：`https://brandgeo.xyz`
- **鉴权**：每个请求带 `Authorization: Bearer bg_sk_…`。Key 由付费用户在 `https://brandgeo.xyz/developers` 自助创建（完整 key 只显示一次，请立即保存）。
- **活文档**：`GET /v1/capabilities` 随时返回当前全部工具、路径、scope、描述（无需鉴权即可读）。
- **计费**：与站内一致按 credit 扣（GEO 报告≈10、SEO≈8、PR≈8、GEO 文章≈30）；**GET 读取已有数据不扣费**，只有 POST 触发新分析扣费。
- **异步**：POST 触发类接口秒返回 `runId`/`id`（后台跑数分钟）；用 `GET /v1/jobs` 轮询，或直接 `GET /v1/<type>/report?id=` 看 `status` 是否 `"done"`。

## 数据权限（重要）

**你的 Key 代表你的身份**。普通用户的 key **只能看到自己品牌的数据**（报告/资产/关键词按 owner 隔离，读他人数据返回 403）。管理员 key 拥有全量数据权限。所以：先确保目标品牌在你账号下有资产/报告，或用 POST 现跑一份。

## 写一份诊断报告的推荐流程

1. `GET /v1/brands` 看你有哪些品牌资产；`GET /v1/keywords?brand=&market=` 看已维护的 SEO 关键词 / GEO 关键问题。
2. 取 AI 可见度：`GET /v1/geo/report?id=` 拿最近一份 GEO 报告（没有就 `POST /v1/geo/report` 触发再轮询）。读 `kpi`（提及率/SOV/引用份额）、`brandRates`（竞品排位）、`topDomains`/`sourceWhitespace`（引用来源与白空间）。
3. 韩国品牌补 Naver 生态：`GET /v1/naver/ecosystem`、`/v1/naver/search-stats`、`/v1/naver/ai-briefing?run=`。
4. 补 SEO/PR：`GET /v1/seo/report?id=`、`GET /v1/pr/report?id=`。
5. 需要成稿：`POST /v1/write/article` 让平台按 GEO 方法论写文（异步，扣费）。
6. 把上述字段组织成报告：核心结论（品类占位缺口）→ 分维度数据 → 有利渠道（读 `topDomains`/`channels/recommend`）→ 行动建议。

> 方法论提醒：衡量「品类可见度」要用**品牌无关的品类问题**（不含品牌名），避免品牌词把自家官网带出来造成 bias。GEO 报告的 `promptMatrix`/`blindspots` 即基于品类问题。

---

# 工具清单（按板块）

## GEO 报告（多引擎 AI 搜索可见度）

**用途**：测量一个品牌在主流生成式 AI 引擎（OpenAI / Perplexity / Gemini，韩国市场含 Naver 板块）答案里的可见度——被不被提及（mention）、声量份额（SOV）、排在竞品第几、被哪些来源引用、AI 对品牌的口碑/事实认知，以及"白空间"（AI 高频引用但本品牌缺席的渠道/问题）。一份报告对应一个 `run`（有唯一 `id`）。

**端点**
- `GET /v1/geo/report?id={runId}` — 读取已生成报告（scope `analyze.geo`）。**GET 可放心随时调用，不扣费。**
- `POST /v1/geo/report` — 触发一次新分析（scope `analyze.geo`）。**异步、会扣 credit（约 10）、耗时数分钟**；秒返回 `runId`，之后用 GET 轮询 `run.status` 直到 `"done"`。非必要不要触发。

**鉴权**：所有 `/v1/*` 都要 `Authorization: Bearer bg_sk_…`。

### GET 参数
| 参数 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 报告 run 的 id |
| `part` | 否 | `core`=首屏轻量核心（秒回）；`extra`=跨批次趋势/跨市场/深度段（懒加载）；缺省=完整本 run 数据 |
| `board` | 否 | 韩国市场双板块：`''`(合并)｜`intl`(国际引擎)｜`naver`(Naver 生态)。非韩国忽略 |

### GET 响应字段（真实返回，字段名→含义）
- **run**：`id / ts / label / brand / brandKey / status(done 才算完成) / stage / total(问答总数) / tokens / category / market / sector`
- **engines**：本次实测的引擎数组，如 `["openai","perplexity","gemini"]`；**nResp**：有效回答条数；**isKorea/board**：韩国双板块标记
- **kpi**：核心指标 —— `mentionRate`(提及率) `sov`(声量份额) `citeShare`(引用份额) `avgPos`(平均排名) `citedRate`(被引率) `visCiteGap`(可见度-引用差) `mentionRateCI/sovCI`(置信区间) `sentiment{positive,negative,neutral,total,score 0-100,label}`
- **prev**：上一批次的同结构 kpi + `ts`，用来做周对周对比
- **brandRates[]**：`{entity, isBrand, rate}` 本品牌+各竞品的提及命中率排行
- **perEngine[] / brandPerEngine[]**：`{engine, entity, rate, n, errorCount, available}` 按引擎拆分的命中率
- **promptMatrix[]**：品类问题矩阵 `{prompt, brandHit, brandPos(本品牌排名), top[]{entity,isBrand,pos}, prompt_zh}`
- **blindspots[]**：品牌缺席的高价值问题 `{prompt, competitors[], severity 0-10}`
- **detail[]**：逐条 AI 原文 `{engine, prompt, text, error, prompt_zh, text_zh}`
- **brandCognition**：AI 对品牌的认知 `{knownRate(认知率), n, sentiment{...}, answers[]{engine,prompt,text}, quotes[]}`
- **sentiment / sentimentByEntity[]**：整体与按实体拆分的正负中舆情计数
- **quotes[]**：AI 答案里的品牌相关原文引用片段 `{entity, isBrand, sentiment, quote, quote_zh}`
- **topDomains[]**：被 AI 引用的来源域名 `{domain, count, isBrand, examples[]{url,title,brands[]}}`
- **brandLinks[]**：指向本品牌的引用链接 `{url, title, domain}`
- **brandSources[]**：本品牌被引来源分布 `{domain, count}`
- **sourceTypes[]**：来源类型分布 `{type(新闻/博客/视频/社区/百科…), count}`
- **sourceWhitespace[]**：白空间渠道 `{domain, count}`（高频引用但本品牌缺席）
- **insights**：`{summary(行动摘要), keywords[]/keywords_zh[](SEO 词), angles[](内容切角), channels[]{domain,reason}(推荐投放渠道)}`
- **deep**：深度分析（可能为 null）`{actionPlan[], whyLose(string), contentGap[], factCheck(object), attrAxes[](属性轴), attrMatrix[](品牌×属性矩阵)}`
- **locked**：当前恒 `false`（全量可见）；**viewerTier**：查看者套餐

### POST 请求体（触发新分析，读代码）
`{ brand(必填,≤60), category(必填,≤60), market(≤60,默认'全球'), domain(≤120), competitors(string[]≤12,手填优先), numPrompts(默认16), extraPrompts(string[]≤110), onlyExtra(bool), force(bool 跳过缓存复用) }`
返回 `{ ok, runId, id, assetLinked, assetQuestions{visibility,brandDiagnosis} }`（命中平台缓存则 `reused:true`）。注意：若该品牌该市场在品牌资产里已维护 GEO 关键问题，报告以其为唯一题源。

### 可直接跑的 curl（GET，安全）
```bash
curl -s -H "Authorization: Bearer bg_sk_…" \
  "https://brandgeo.xyz/v1/geo/report?id=420" | jq '{run:.run.label, kpi:.kpi, top:.brandRates[:3], whitespace:.sourceWhitespace[:3]}'
```

### 何时用
- 想知道"某品牌在 AI 搜索/AI 答案里的能见度和竞品排位" → **GET 已有报告**（先从 `/v1/brands` 或已知 id 拿到 runId）。
- 想看"AI 引用了哪些来源、哪些渠道是白空间、AI 怎么评价品牌" → GET，读 `topDomains / sourceWhitespace / quotes / brandCognition`。
- 只有当需要一份全新的、目标品牌/市场此前没有的分析时才 **POST**（会扣费、耗时）；之后务必用 GET 轮询 `run.status`。
- 韩国品牌想分别看国际引擎 vs Naver 生态 → 加 `board=intl` / `board=naver`。

---

## SEO 报告（SEO Report）

韩国/美国/日本市场的关键词与 SEO 机会诊断报告。一次输入品牌 → 产出六大模块：蓝海词发现、竞品排名差距、关键词聚类、AI Overview 命中检测、内容简报、搜索意图图谱、AI 战略词建议。韩国市场为 **Google + Naver 双生态**实测（Naver 月量 검색광고 + 문서수 供给侧 + DataLab 趋势）。

### 端点

| 工具 | 方法 | 路径 | scope |
|---|---|---|---|
| 读取报告 | GET | `/v1/seo/report?id=&part=` | `analyze.seo` |
| 生成报告 | POST | `/v1/seo/report` | `analyze.seo` |

鉴权：所有请求带 `Authorization: Bearer bg_sk_…`。缺 `analyze.seo` scope → 403；无 key → 401。

### 何时用

- **想拿现成结果 / 别人已经分析过的品牌** → 直接 `GET`（免费、秒回、可放心多调）。先 `GET /v1/jobs` 或站内列表拿到 `id`。
- **要分析一个全新品牌** → `POST` 触发（**扣 8 credit、后台跑几分钟**），返回 `{id,status:"running"}` → 之后 `GET ?id=` 轮询到 `status:"done"`。TTL 内已有新鲜公开报告会自动复用缓存（返回 `reused:true`，不扣费）。
- 数据量大时用 `part=core`（品牌信息 + 蓝海词）和 `part=rest`（其余模块）分批取。

### GET 请求参数

- `id`（number，必填）：报告 id。
- `part`（选填）：`core` = 只回 `brand/market/source/brandInfo/bluesea`；`rest` = 只回 `gap/cluster/aio/content/intentMap/strategy`；不传 = 全量。
- 报告未跑完时只返回 `{id,ts,brand,market,status}`（status ∈ running/error/cancelled/done）。

### POST 请求参数（会扣费，触发前想清楚）

JSON body：`brand`（必填，≤60）、`market`（默认「韩国」，可填 美国/日本/全球）、`category`（选填，细分品类，如 `전기차`）、`domain`（选填，官网域名，显著提升品牌识别与竞品/排名准确度）、`force`（选填 bool，跳过缓存强制重跑）。返回 `{ok:true,id,status:"running"}`；错误码：402 credit 不足 `{needCredit,cost,balance}`、403 套餐未解锁 `{code:"feature_locked"}`、400 `brand 必填`。

### 响应字段字典（status="done" 全量）

顶层：`id`、`ts`（ISO 时间）、`status`、`brand`、`market`、`source`（`live`/`sample`）、`brandInfo`、`bluesea`、`cluster`、`gap`、`aio`、`content`、`intentMap`、`strategy`、`assetUsage`。

**brandInfo**（品牌识别结果）：`brand` 品牌名 / `brandLocal` 本地语写法（如 카이트에이아이）/ `brandEn` 英文名 / `domain` 官网域名 / `category` 细分品类 / `seed` 品类种子词（用于捞品类词）/ `competitors[]`（`{name,domain}`）/ `sector` 归并后的赛道。

**bluesea**（蓝海词发现，核心模块）：`engine`/`seed`/`market`/`source`/`note`（含实测词数说明）/ `keywords[]`。每个 keyword 行（SeoRow）：
- `keyword` 词 / `keyword_zh` 中文译名 / `volume` 月搜索量（韩国=Naver 主量）/ `gVol` Google-KR 月量（旁证）
- `naverPc`/`naverMobile`/`naverTotal` Naver 月量（PC/移动/合计）/ `naverComp` Naver 广告竞争 LOW/MEDIUM/HIGH / `naverDocs` Naver 문서수（供给侧内容数）/ `naverRatio` 비율=문서수÷月量（越低越蓝海）
- `kd` Google 关键词难度 0–100 / `competition` Google 广告竞争 / `intent` 搜索意图 / `ktype` 品牌词/品类词/战略词
- `opportunity` 机会分（越高越蓝海）/ `tier` 蓝海/机会/中性/红海
- `trend`（韩国 DataLab）：`{dir: rising|flat|falling, mom 动量, latest 最近热度, series[] 序列}`

**gap**（竞品排名差距）：结构同 bluesea（`engine/seed/market/source/note/keywords[]`），keyword 行额外含 `compRank`（竞品排名）、`myRank`（你的排名，null=未进前百）。

**cluster**（关键词聚类成主题）：`{clusters:[{topic 主题, strategy 内容策略, keywords[] 词, totalVolume 总量, avgKD 平均难度, count 词数}]}`。

**aio**（AI Overview / AI 概览命中检测）：`engine/seed/market/source/note` + `keywords[]`（`{keyword, keyword_zh, volume, aio 是否触发AI概览, refCount 引用数, citesYou 是否引用了你的域名(null=无AI概览), domains[] 被引域名}`）+ `topDomains[]`（`{domain,count}` AI 概览最常引用的域名）。

**content**（内容缺口 + 内容简报，锚定 top 蓝海词）：`keyword` 分析词 / `serp`（`{organic:[{rank,title,domain,url,desc}], paa[] 相关提问, related[] 相关搜索, featuredSnippet bool, aiOverview bool}`）/ `brief`（AI 生成写作简报：`{titles[] 标题建议, wordCount 建议字数, intent 意图分析, outline:[{h2, points[]}] 大纲, subKeywords[] 子词, questions[] 应覆盖问题, differentiators[] 差异化点, serpFeatures}`）。

**intentMap**（搜索意图图谱）：`brand/brandLocal/category` + `entities[]`（关联本地实体，如 네이버페이）+ `attributes[]`（属性词，如 가격/수수료）+ `keywords[]`（`{keyword,intentType 头部/中部/长尾, naverTotal, naverComp, volume, volKnown, opportunity, tier, keyword_zh}`）+ `golden[]`（黄金问题）。

**strategy**（AI 战略词建议）：`{anchors[] 锚点定位词, keywordTiers:[{term, tier: anchor|support|tactical, note 理由, zh}]}`。

**assetUsage**：`{seedKeywords 用了几个用户维护的种子词, knowledgeBase 是否用了品牌知识库}`。

### curl 示例（可直接跑，GET 免费）

```bash
# 读取一份已有 SEO 报告（id=156, Kite AI 韩国）
curl -s -H "Authorization: Bearer bg_sk_…" \
  "https://brandgeo.xyz/v1/seo/report?id=156" | jq '.brandInfo, .bluesea.keywords[0]'

# 只取核心块（品牌信息 + 蓝海词），省流量
curl -s -H "Authorization: Bearer bg_sk_…" \
  "https://brandgeo.xyz/v1/seo/report?id=156&part=core"

# 生成新报告（注意：扣 8 credit + 后台数分钟；返回 id 后轮询）
curl -s -X POST -H "Authorization: Bearer bg_sk_…" -H "Content-Type: application/json" \
  -d '{"brand":"극氪 지커 ZEEKR","market":"韩国","category":"전기차","domain":"zeekr.com"}' \
  "https://brandgeo.xyz/v1/seo/report"
# → {"ok":true,"id":###,"status":"running"} ，再 GET ?id=### 直到 status=="done"
```

---

## PR 测评（媒体足迹 / 健康分 / 渠道地图）

**用途**：评估品牌的公关/媒体表现——被哪些媒体报道、报道健康度（正负面）、渠道地图；韩国市场含 Naver 生态口碑面。一份报告对应一个 `id`。

**端点**
- `GET /v1/pr/report?id={id}` — 读取已生成报告（scope `analyze.pr`）。可选 `part=core`（不含逐条 items，秒回）｜`part=rest`（只取 items 明细）。GET 不扣费。
- `POST /v1/pr/report` — 触发新测评（scope `analyze.pr`，异步、扣 ~8 credit）。body `{brand(必填), market, category?, domain?}` → 返回 id，用 GET 轮询 `status` 到 `"done"`。

**响应字段**：`{id, ts, brand, market, status, ...prData}`，其中 `items[]`=逐条媒体报道明细（标题/链接/媒体/情感），加健康分/渠道地图等聚合字段。`part=core` 省略 items。

**curl**
```bash
curl -s -H "Authorization: Bearer bg_sk_…" "https://brandgeo.xyz/v1/pr/report?id=123&part=core"
```

**何时用**：想看品牌的媒体报道覆盖、口碑健康、该在哪些媒体渠道发声 → GET 已有报告；无则 POST（扣费）。

---

## Naver 生态（5 工具）

面向韩国市场的 Naver 全生态诊断板块。数据源覆盖 Naver 검색 Open API（blog/cafe/kin/news 四渠道文档量）、DataForSEO（Naver 真实月搜索量 PC+Mobile）、SerpApi（Naver 통합검색排名 + AI 브리핑/AI Overview 引用）。**所有工具 scope 均为 `analyze.naver`，且只对韩国市场返回数据**（`market` 非韩国会返回 `{na:true}`）。

铁律：韩文写法决定成败。英文/中文品牌名或"中文品类+韩文后缀"混搭词在 Naver 常返回 0；后端会自动推断韩文写法（koName）并优先复用你在关键词中心维护的韩国区资产词/别名。传 category 时用**韩文品类**（如 `전기차`）效果最好。

### 何时用哪个

- **摸清一个韩国品牌在 Naver 的整体家底** → `ecosystem`（四渠道曝光 + 舆情 + 风险预警 + KOL 白空间雷达，一次全景）
- **查品牌/品类词在 Naver 搜索页与 AI 브리핑的实测位置** → `serp`（自有官网自然排名 + AI 摘要是否引用你）
- **找内容缺口（需求高但供给少的词）** → `search-stats`（真实月搜索量 ÷ blog 文档量 = 机会判定）
- **和竞品比声量份额** → `compare`（POST，四渠道候选规模 + 份额 + 搜索量对比）
- **把已有 GEO 报告的行业问题拿去 Naver AI 브리핑逐条实测** → `ai-briefing`（AI 摘要提及率 / 自有域引用率）

### 端点与参数

| 工具 | 方法 | 端点 | 关键参数 |
|---|---|---|---|
| 生态全景 | GET | `/v1/naver/ecosystem` | `brand`(必填) `category` `market`=韩国 `id`(加载历史) `fresh` |
| SERP·AI브리핑 | GET | `/v1/naver/serp` | `brand`(必填) `domain` `category` `fresh` |
| 搜索需求/供给 | GET | `/v1/naver/search-stats` | `brand`(必填) `category` `fresh` |
| 竞品对比 | POST | `/v1/naver/compare` | body `{brand, competitors:"a,b"}`（1-4 个，韩文名最佳） |
| AI 브리핑实测 | GET | `/v1/naver/ai-briefing` | `run`=<GEO报告id>（必填，仅韩国报告） `fresh` |

所有 query 参数需 URL-encode。GET 类默认走 1 天边缘缓存（加 `?fresh` 强刷）。

### 成本提示

`ecosystem` / `serp` / `compare` / `ai-briefing` 会消耗付费 API（SerpApi / DataForSEO）并跑后台采集任务，有成本与几秒~几十秒耗时；缓存命中时零成本。`search-stats` 相对轻。避免高频 `fresh` 刷。

### 响应字段速查

**ecosystem** — `exposure.channels.{news|blog|cafearticle|kin}`：`total`（实体过滤后估算相关文档量）、`rawTotal`（原始候选量）、`relevanceRate`（相关率）；`exposure.totalDocs` 相关总量、`estimated` 是否已过滤同名实体；`sentiment`（正/中/负 + 主题标签 + 认知 perception，AI 跑失败为 null）；`riskMonitoring.signals[]`（主动风险检索的**待核实线索**，独立于舆情比例，含 severity/confidence/action）；`benchmark.level`（高/中/低/无/待核验）；`kolRadar[]`（品类主导来源 + `whitespace` 白空间 + `mentionsYou` + 建议 `action`）；`relevanceMode`（ai=AI 已核验 / fallback=规则降级 / unverified=未核验，原始候选不能当品牌曝光）。

**serp / ai-briefing** — 共用逐词/逐题行结构 `rows[]`：`webStatus`（自有官网是否进 통합검색）、`aiStatus`/`aiPresent`（AI 브리핑是否触发）、`aiMentionsBrand`（摘要文本提及你）、`aiCitesOwnDomain`（摘要引用你的域名）、`aiRefs[]`（引用源，`isOurs` 标自有）、`aiAnswer`（摘要原文）、`aiComps[]`（摘要里出现的竞品）。ai-briefing 另有 `stats`：`present`、`mentionRateInBriefings`（触发内提及率）、`ownDomainCitationRate`（自有域引用率）、`comps[]`（竞品 Top6）。

**search-stats** — `rows[]`：`volume`（Naver 月搜索量）、`pc`/`mobile`、`supply`（blog 문서수 = 内容供给）、`ratio`（供给/需求，越小越空白）、`opp`（内容空白·优先做 / 均衡·可竞争 / 内容饱和·差异化 / 无需求）。

**compare** — `rows[]` 每品牌一行：`channels`（四渠道文档量）、`totalDocs`、`sov`（候选结果份额%，注意未做同名实体过滤，非严格 SOV）、`volume`。`comparable` 为 false 时不算份额。

### 可直接跑的 curl

```bash
# 生态全景（ZEEKR 韩国·전기차）
curl -s -H "Authorization: Bearer $BG_API_KEY" --max-time 40 \
  "https://brandgeo.xyz/v1/naver/ecosystem?brand=%EA%B7%B9%E6%B0%8F%20%EC%A7%80%EC%BB%A4%20ZEEKR&category=%EC%A0%84%EA%B8%B0%EC%B0%A8&market=%ED%95%9C%EA%B5%AD"

# 搜索需求/供给缺口
curl -s -H "Authorization: Bearer $BG_API_KEY" --max-time 40 \
  "https://brandgeo.xyz/v1/naver/search-stats?brand=%EC%A7%80%EC%BB%A4&category=%EC%A0%84%EA%B8%B0%EC%B0%A8"

# 竞品对比（POST）
curl -s -X POST -H "Authorization: Bearer $BG_API_KEY" -H "Content-Type: application/json" --max-time 60 \
  -d '{"brand":"지커","competitors":"테슬라,현대"}' \
  "https://brandgeo.xyz/v1/naver/compare"

# GEO 报告的 AI 브리핑实测
curl -s -H "Authorization: Bearer $BG_API_KEY" --max-time 40 \
  "https://brandgeo.xyz/v1/naver/ai-briefing?run=420"
```

### 实测状态（本轮 live 验证）

`ecosystem` / `serp` / `search-stats` 均 200 正常返回（用 admin key、未登录用户身份，无品牌资产别名注入时 ZEEKR 各渠道量偏低、`relevanceMode=unverified` 属预期——真实业务应对已建品牌资产的品牌调用）。`compare` 为 POST 触发类未实调（字段读代码）。`ai-briefing?run=420` 返回 500（疑该报告非韩国市场或缺行业问题资产）——调用前应确保 run 是韩国市场且已在关键词中心生成 GEO 行业问题。

---

## 关键词 + 品牌资产（Keywords & Brand Assets）

BrandGEO 开放平台管理「品牌」这个核心实体，以及每个品牌在每个市场下的**关键词/关键问题词表**。典型链路：先 `GET /v1/brands` 拿到品牌清单 → 用某个品牌名调 `GET /v1/keywords` 读它已生成的 SEO 词与 GEO 问题；如果某品牌/市场还没有词表，再用 `POST /v1/keywords/suggest`（会调 LLM + 扣 credit）让 AI 生成一批候选。

鉴权：所有 `/v1/*` 都要带 `Authorization: Bearer bg_sk_…`。Key 命中后以「key 主人」的用户身份执行，只能看到该用户名下的品牌与词表（管理员 key 看全量）。BASE = `https://brandgeo.xyz`。

### 端点一览

| 工具 | 方法 | 路径 | scope | 说明 |
|---|---|---|---|---|
| `brands` | GET | `/v1/brands` | `assets.read` | 列出当前 key 主人名下所有品牌资产 |
| `brands` (写) | POST | `/v1/brands` | `assets.write` | 新建/更新品牌（upsert），body `{brand,domain,category,competitors,market}` |
| `keywords_assets` | GET | `/v1/keywords?brand=&market=` | `assets.read` | 读某品牌某市场的关键词/问题词表 |
| `keywords_assets` (写) | POST | `/v1/keywords` | `assets.write` | 覆盖保存某品牌某市场词表（upsert） |
| `suggest_keywords` | POST | `/v1/keywords/suggest` | `keywords.generate` | **付费**：AI 生成 SEO 词 + GEO 问题候选，不落库 |

scope 规则：GET 用 `assets.read`，同路径 POST 用 `assets.write`；`suggest` 是独立的 `keywords.generate`。缺 scope 返回 403 并给出 `scopeNeeded`。

### 1. `GET /v1/brands` — 品牌清单

无参数。返回 `{ok, brands[]}`，每个 brand：

- `brandKey`：品牌规范化 key（内部主键，其它接口用品牌名即可，不必传这个）
- `brand`：显示名，如 `"Zeekr"`
- `domain`：官网域名（无 http 前缀）
- `category`：行业/品类，如 `"新能源汽车"`
- `competitors`：竞品名数组
- `market`：市场，逗号分隔，如 `"韩国、香港、日本、台湾"`
- `legacy`：true 表示只有关键词配置、没有完整资产记录的老品牌（此时 domain/category/market 为空）

**何时用**：作为入口，先拿品牌名单，再决定对哪个品牌拉词表。

```bash
curl -s -H "Authorization: Bearer bg_sk_你的KEY" \
  --max-time 40 "https://brandgeo.xyz/v1/brands"
```

### 2. `GET /v1/keywords` — 读关键词/问题词表

请求参数（query）：
- `brand`（必填）：品牌名，如 `극氪 지커 ZEEKR` 或 `Zeekr`，内部会规范化匹配
- `market`（可选）：市场；会归一到地区码（`韩国`/`한국`/`kr` → `kr`），未识别默认 `kr`

返回 `{ok, brand, channels, markets, keywords, questions}`：

- `brand`：该品牌显示名
- `channels`：**主结构**，分两个通道
  - `channels.seo`：SEO 关键词通道
    - `keywords[]`：SEO 词，每条 `{term, tier, comp, intent, zh, en, gvol?, nvol?}`
      - `term` 关键词原文；`tier` 战略层级 `anchor`(锚)/`supporting`(支撑)/`tactical`(战术)
      - `comp` 竞争度 `blue`蓝海/`opp`机会/`red`红海；`intent` 意图 `info`/`commercial`/`transactional`/`navigational`
      - `zh`/`en` 中英译；`gvol`/`nvol` 仅韩国市场且验过量时才有 = Google-KR / Naver 月搜索量
    - `questions[]`：SEO 通道一般为空（问题都在 geo 通道）
    - `brandWords[]`：一般为空
  - `channels.geo`：GEO（AI 问答可见度）通道
    - `questions[]`：GEO 关键问题，每条 `{q, type, intent, seed, zh, en}`
      - `q` 问题原文；`type` 类型如 `brand`(品牌题)/品类题；`intent` 意图；`seed` 出题种子语；`zh`/`en` 译文
    - `keywords[]`：GEO 品牌/实体词，每条 `{term}`（关联词、别名、车型名等）
    - `brandWords[]`：品牌标记词数组（字符串，如 `["Zeekr","极氪"]`），用于识别答案里是否点名该品牌
- `markets[]`：该品牌**有词表的地区**及词数，如 `[{"market":"kr","count":65}]` —— 用来发现这个品牌还有哪些市场有数据
- `keywords` / `questions`（顶层）：**旧字段兼容**，等价于 `channels.seo.keywords` 和 `channels.geo.questions`，新代码优先读 `channels`

**何时用**：想拿某品牌已有的 SEO 词表或 GEO 问题清单（做内容规划、监控、可见度分母）。先看 `markets` 确认哪个市场有数据，再按需换 `market` 参数。

```bash
curl -s -H "Authorization: Bearer bg_sk_你的KEY" --max-time 40 \
  --get "https://brandgeo.xyz/v1/keywords" \
  --data-urlencode "brand=Zeekr" --data-urlencode "market=韩国"
```

### 3. `POST /v1/keywords/suggest` — AI 生成候选（付费·慎用）

⚠️ 会调用 LLM（选词 + 验搜索量 + 打标）并**扣 credit / 走预算门**，耗时较长。生成结果**只返回、不入库**（要保存另调 `POST /v1/keywords`）。

请求 body（JSON，代码 `src/index.ts:1299`）：
- `brand`（必填，string，≤60）：品牌名
- `market`（可选，默认 `"全球"`，≤60）：市场；韩国市场会额外跑「生成→验量→迭代」最多 3 轮，确保凑够约 15 个在 Google/Naver 有真实月搜索量的词
- `category`（可选，≤60）：行业/品类，帮助选词聚焦
- `domain`（可选）：官网域名，会抓站点上下文（`siteContext`）辅助选词

后端还会自动并入该用户此品牌的知识库（`kb_items`）作为唯一事实源，避免凭品牌名臆测。

返回 `{ok, keywords, questions, vol}`：
- `keywords[]`：约 15 个 SEO 候选词 `{term, tier, comp, intent}`（韩国市场附 `gvol`/`nvol`）
- `questions[]`：约 15 个 GEO 关键问题（品类题打头 + 最多 3 条品牌题垫后）
- `vol`：韩国验量元信息 `{checked, rounds, withVolume, total}`，非韩国市场为 null

**何时用**：某品牌/市场**还没有**词表（`GET /v1/keywords` 返回空、或 `markets` 里没这个市场），需要冷启动生成候选。已有词表就直接读，不要重复触发。

---

## 写作 + 渠道 + 任务（内容生产与投放板块）

这三个工具覆盖「写什么内容 → 生成 GEO 优化稿 → 去哪投放 → 轮询异步进度」的闭环。鉴权统一在 header：`Authorization: Bearer bg_sk_…`。所有 `/v1/*` 都需要对应 scope，缺 scope 返回 403（带 `scopeNeeded`）。异步任务统一用 `/v1/jobs` 轮询。

---

### 1. `POST/GET /v1/write/article` — GEO 方法论成文（异步）
scope：`write.article`

**用途**：按 GEO 内容工程方法论，为某品牌+关键词/问题生成一篇「会被 AI 引擎引用」的结构化文章（含上下文无关核心摘要、前150词直答、H2 大纲、竞品排名页学习、Article JSON-LD、质量门自检）。**POST 生成会扣 credit 且耗时数分钟**——先 POST 拿 `id`，再用 GET 轮询取稿。

**POST 请求参数**（生成模式）：
- `brand` string 必填（≤80）
- `keyword` string 必填（≤100，主题词或用户问题）
- `market` string 默认 `"韩国"`（≤20）
- `goal` enum `seo|geo|both` 默认 `both`（SEO 排名 / 被 AI 引用 / 兼顾）
- `genre` enum 选填：`info|recommend|compare|transaction|price|risk|alternative|scenario|validation`（意图体裁）
- `domain` string 选填（官网域名，注入为事实源）
- `audience` string 选填（目标受众）
- `useKb` bool 选填（召回该品牌知识库事实注入）
- `projectId` number、`zh` string（中文选题说明）选填

其他免费/管理模式：`planned:true`（只存选题不生成）、`kind:"adapt"+markdown`（贴入外部稿入库）、`id+start`（从选题/失败重试开写）、`id+markdown`（专家审改保存）。

**POST 响应**：`{ ok, id, status:"pending", kbLinked }` — 用 `id` 去 GET 轮询。

**GET 响应**：`?id=<number>` 取单篇；无 `id` 取列表（`items[]`）。完成态（`status:"done"`）关键字段：
`title`(标题) · `markdown`(正文全文) · `structure`(数组 `[{h2, points[]}]` 大纲) · `competitors`(数组 `[{title,url}]` 学习的排名页) · `quality`(`{score, checks[{name,pass,note}]}` GEO 质量门) · `schema`(Article JSON-LD 字符串) · `references` · `engine`/`model`/`lang` · `note`(生成说明) · `genre`/`kind`/`zh`/`keyword`/`market`/`createdAt`。未完成态返回 `status`(pending|running|planned|error) + `error`。

**何时用**：要把一个关键词/GEO 问题变成一篇可发布、对 AI 引擎友好的稿子时。生成前可先用选题类接口定题，生成后用 `quality.checks` 判断是否达标。

```bash
# 取一篇已完成的稿子（安全的 GET，不扣费）
curl -s -H "Authorization: Bearer bg_sk_…" --max-time 40 \
  "https://brandgeo.xyz/v1/write/article?id=4"
# 取当前 key 的文章列表
curl -s -H "Authorization: Bearer bg_sk_…" --max-time 40 \
  "https://brandgeo.xyz/v1/write/article"
```

---

### 2. `GET /v1/channels/recommend` — 投放渠道推荐
scope：`channels.recommend`

**用途**：给定市场+行业，返回可触达（有联系方式/合作路径）的投放渠道，按「全局被 AI 引用热度」`cites` 降序、权威层级 `tier` 升序排序——即「AI 最爱引用、又联系得上」的渠道优先。

**请求参数**：`market`（≤30，匹配渠道 region 含该词或「全球」）、`sector`（≤40，匹配渠道 sectors）。均可留空。

**响应**：`{ ok, channels[] }`，最多 20 条。每条含 `domain`/`name`/`region`/`sectors`/`type`(权威媒体/论坛社区/KOL/通稿网络…)/`tier`(1-3)/`language`/`contact`(联系方式)/`price`(报价)/`coop_status`(合作状态)/`notes`，以及 `cites`(该域名被 AI 引用次数)。只返回 `reachable=1` 且非黑名单渠道。

**何时用**：写完稿要决定发到哪些媒体/社区/KOL 才最可能被 AI 引擎抓取和引用时。`cites` 高=该域名已被 AI 频繁当作答案来源。

```bash
curl -s -H "Authorization: Bearer bg_sk_…" --max-time 40 \
  "https://brandgeo.xyz/v1/channels/recommend?market=韩国&sector=新能源汽车"
```
（注：渠道库由管理员维护，当前测试环境该组合可能返回空 `channels:[]`。）

---

### 3. `GET /v1/jobs` — 后台任务轮询
scope：`jobs.read`

**用途**：所有异步任务（写作、Naver 生态、关键词深挖、网站检测、GEO/SEO/PR 报告等）的统一进度看板。返回**当前 API Key 主人自己**的任务（最多 30 条，倒序），他人任务不可见。

**响应**：`{ ok, jobs[], unseen }`。每个 job：`id` · `kind`(任务类型) · `label`(展示名) · `brand` · `href`(站内结果链接) · `status`(`running`/`done`/`error`) · `step`(步骤文案) · `result`(完成结果对象或 null) · `error` · `seen` · `tsCreated`/`tsDone`。`unseen`=未读的已完成/失败数。注：`running` 超过 8 分钟自动判为中断置 `error`。

**何时用**：POST 触发任何异步动作（尤其 `write/article`）后，轮询这里看 `status` 是否 `done`；`done` 后再按 `href` 或对应 GET 接口取结果。

```bash
curl -s -H "Authorization: Bearer bg_sk_…" --max-time 40 \
  "https://brandgeo.xyz/v1/jobs"
```

---

**典型串联**：`POST /v1/write/article`（拿 id）→ 轮询 `GET /v1/jobs` 直到该任务 `done` → `GET /v1/write/article?id=<id>` 取稿 → `GET /v1/channels/recommend` 找投放渠道。

---

## 内容管理（打分 / 改写 / 选题）

把「内容」也纳入闭环：写之前评估、写之后优化、以及批量选题。scope 统一 `content.manage`。

| 工具 | 方法 | 路径 | 说明 |
|---|---|---|---|
| 内容体检 | POST | `/v1/content/score` | body `{text, market?}` → 11 维 GEO 友好度打分（证据/统计/可引用性/结构/权威…）+ 缺口清单。用于发布前体检、或评估竞品/KOL 文章是否 GEO 友好 |
| 一键改写 | POST | `/v1/content/rewrite` | body `{text, market?}` → AI 友好化改写后正文 + 改动点（付费功能） |
| 选题推荐 | POST | `/v1/content/recommend` | body `{brand, market?, category?}` → 内容选题/角度建议 |
| 内容简报 | POST | `/v1/content/brief` | body `{brand, keyword/topic, market?}` → 写作简报（大纲/子词/应答问题） |
| 批量选题 | POST | `/v1/content/topics` | body `{brand, market?, category?}` → 一批选题 |

```bash
# 给一段文章打 GEO 友好度分（发布前体检）
curl -s -X POST -H "Authorization: Bearer bg_sk_…" -H "Content-Type: application/json" \
  -d '{"text":"<文章正文，≥60字>","market":"韩国"}' "https://brandgeo.xyz/v1/content/score" | jq '.score | {total, dims:[.dims[]|{label,got}], gaps}'
```

**何时用**：写稿前 `recommend`/`topics`/`brief` 定题定框；写完 `score` 体检、`rewrite` 优化；也可拿来给竞品/KOL 的文章打分，做「谁写得更 GEO 友好」的实证分析。

---

## 限制与注意

- POST 触发类会扣 credit 且耗时数分钟——非必要先用 GET 复用已有数据。
- 异步任务务必轮询 `status`/`/v1/jobs`，`done` 前不要当结果用。
- Scope：key 可被管理员按 scope 收窄（如只给 `analyze.geo`）；缺某 scope 调用会 403。
- 全部 `/v1/*` 的最新真值以 `GET /v1/capabilities` 为准。

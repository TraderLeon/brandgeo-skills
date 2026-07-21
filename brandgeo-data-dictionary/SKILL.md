---
name: brandgeo-data-dictionary
description: BrandGEO 全部开放数据接口与字段字典速查。当你要知道 BrandGEO API 有哪些端点、每个端点返回哪些字段及其含义（GEO/SEO/PR/Naver/关键词/渠道/任务），或在写调用代码前查数据结构时使用。
---

# BrandGEO 数据接口 + 字段字典

所有接口在 `https://brandgeo.xyz/v1/*`，鉴权 `Authorization: Bearer bg_sk_…`。
**活文档**（永远最新）：`GET /v1/capabilities`。本字典是字段级速查，便于写调用代码。

| 工具 | 方法 | 路径 | scope |
|---|---|---|---|
| geo_report_get | GET | /v1/geo/report?id={runId} | analyze.geo |
| geo_report_post | POST | /v1/geo/report | analyze.geo |
| seo_report (GET 读取) | GET | /v1/seo/report | analyze.seo |
| seo_report (POST 生成) | POST | /v1/seo/report | analyze.seo |
| naver_ecosystem | GET | /v1/naver/ecosystem | analyze.naver |
| naver_serp | GET | /v1/naver/serp | analyze.naver |
| naver_search_stats | GET | /v1/naver/search-stats | analyze.naver |
| naver_compare | POST | /v1/naver/compare | analyze.naver |
| naver_ai_briefing | GET | /v1/naver/ai-briefing | analyze.naver |
| brands | GET | /v1/brands | assets.read (GET) / assets.write (POST) |
| keywords_assets | GET | /v1/keywords | assets.read (GET) / assets.write (POST) |
| suggest_keywords | POST | /v1/keywords/suggest | keywords.generate |
| write_article | POST（生成/保存）+ GET（取稿/列表） | /v1/write/article | write.article |
| recommend_channels | GET | /v1/channels/recommend | channels.recommend |
| jobs | GET | /v1/jobs | jobs.read |
| pr_report | GET/POST | /v1/pr/report | analyze.pr |

---

# 各端点字段字典

## GEO 报告（多引擎 AI 搜索可见度）

### `GET /v1/geo/report?id={runId}` — scope `analyze.geo`
**请求参数**：id (int, 必填) — GEO 报告 run 的 id；可选 part=core|extra（core=首屏轻量核心，extra=跨批次趋势/跨市场/深度懒加载段，缺省=完整本 run 数据）；可选 board=''|intl|naver（韩国市场双板块，缺省=合并）

**响应字段**：run{id,ts,label,brand,brandKey,mode,status,stage,total(问答总数),tokens,category,market,sector,rawBrand,rawSector}; engines[](实测引擎: openai/perplexity/gemini); nResp(有效回答数); isKorea(bool 韩国双板块); board; kpi{mentionRate 提及率, sov 声量份额, citeShare 引用份额, avgPos 平均排名, mentionRateCI/sovCI 置信区间, citedRate 被引率, visCiteGap 可见度-引用差, sentiment{positive,negative,neutral,total,score(0-100),label}}; prev{上一批次同结构 kpi+ts 用于周对周对比}; brandRates[]{entity 品牌/竞品, isBrand, rate 命中率}; perEngine[]{engine,entity,rate,n 样本数,errorCount,available}; brandPerEngine[]{engine,rate,n,errorCount,available}(仅本品牌); promptMatrix[]{prompt 品类问题,brandHit,brandPos 本品牌排名,top[]{entity,isBrand,pos},prompt_zh}; blindspots[]{prompt 品牌缺席的问题,prompt_zh,competitors[]占位竞品,severity 0-10 严重度}; detail[]{engine,prompt,text AI原文,error,prompt_zh,text_zh}; brandCognition{knownRate 品牌认知率,n,sentiment{...},answers[]{engine,prompt,text},quotes[]}; sentiment{positive,neutral,negative,unknown}; sentimentByEntity[]{entity,positive,neutral,negative,unknown,isBrand}; quotes[]{entity,isBrand,sentiment,quote,quote_zh}(AI原文引用片段); topDomains[]{domain,count,isBrand,examples[]{url,title,brands[]}}(被AI引用的来源域名); brandLinks[]{url,title,domain}(指向本品牌的引用链接); brandSources[]{domain,count}(本品牌被引来源分布); sourceTypes[]{type,count}(来源类型: 新闻/博客/视频/社区/百科…); sourceWhitespace[]{domain,count}(白空间: 高频引用但本品牌缺席的渠道); insights{summary 行动摘要,keywords[]/keywords_zh[] SEO词,angles[] 内容切角,channels[]{domain,reason}}; deep{actionPlan[],whyLose(string),contentGap[],factCheck(object),attrAxes[]属性轴,attrMatrix[]品牌×属性矩阵}(深度分析,可能为null); locked(false=全量可见); viewerTier

### `POST /v1/geo/report` — scope `analyze.geo`
**请求参数**：JSON body（读代码 /api/analyze）: brand(string, 必填, ≤60), category(string, 必填, ≤60), market(string, 可选, ≤60, 缺省'全球'), domain(string, 可选, ≤120 官网), competitors(string[], 可选, ≤12 手填竞品优先), numPrompts(int, 可选, 默认16), extraPrompts(string[], 可选, ≤110 自定义品类问题), onlyExtra(bool, 可选, 仅用自定义题), force(bool, 可选, 跳过平台缓存复用强制重跑)。注: 若该品牌该市场已在品牌资产维护了 GEO 关键问题，报告以其为唯一题源，运行时不再自动生成品牌题。

**响应字段**：返回 {ok, runId, id, assetLinked, assetQuestions{visibility,brandDiagnosis}} 或复用时 {ok,runId,id,reused:true}。runId 秒返回(异步排队)，随后用 GET /v1/geo/report?id={runId} 轮询 status 直到 'done' 取全量结果。计费: geo_refresh 约 10 credit。

## SEO 报告

### `GET /v1/seo/report` — scope `analyze.seo`
**请求参数**：id: number 必填（报告 id）；part: "core"|"rest" 选填（分批取，省流量）

**响应字段**：见 skill 章节字段字典

### `POST /v1/seo/report` — scope `analyze.seo`
**请求参数**：JSON body: brand(string,必填,≤60)；market(string,选填,默认"韩国",≤20,如 韩国/美国/日本)；category(string,选填,≤40,如 전기차)；domain(string,选填,≤120,官网域名,提升识别准确度)；force(bool,选填,跳过缓存复用强制重跑,会重复扣费)

**响应字段**：{ok:true, id:number, status:"running"}（新任务）或 {ok:true, id, status:"done", reused:true}（命中 TTL 内公开缓存,不扣费）；错误：401 未登录/无效 key、402 credit 不足{needCredit,cost,balance}、403 套餐未解锁{code:"feature_locked"}、400 brand 必填

## Naver 生态（5 工具）

### `GET /v1/naver/ecosystem` — scope `analyze.naver`
**请求参数**：brand (string, 必填, ≤80); category (string, 选填, ≤80, 韩文品类效果最好); market (string, 默认"韩国", 仅韩国市场有数据); id (number, 选填→按已存分析 id 加载历史, 不触发新采集); fresh (存在即绕过边缘缓存)

**响应字段**：brand/category/market/koName: 品牌与推断韩文写法; exposure: {channels:{news|blog|cafearticle|kin:{total 相关估算文档数, rawTotal 原始候选量, items[], sampled 抽样数, relevantSample 相关样本数, relevanceRate 相关率}}, totalDocs 估算相关总量, rawTotalDocs 原始总量, sources[] 品牌来源站点, estimated 是否已做实体过滤, partial 是否有渠道失败}; sentiment: {relevant[],positive,neutral,negative,sampled,tags[],summary(+En/Ko),negatives[],perception{assoc[],position,gap}} 或 null; riskMonitoring: {status(ready|partial|empty|failed|unavailable),scanned,relevant,signals[{title,zh,en,risk,severity,confidence,evidence,action,link,status:待核实线索}],note}; benchmark:{level(高|中|低|无|待核验),zh}; kolRadar[]:{name,channel,count,queryHits,mentionsYou,whitespace 白空间,action 建议动作}; kolStatus:{candidates,partial,errors}; relevanceMode(ai|fallback|unverified); assetUsage:{aliases,keywords,kolQueries}; note

### `GET /v1/naver/serp` — scope `analyze.naver`
**请求参数**：brand (string, 必填, ≤80); domain (string, 选填→自有官网域名, 缺省时对登录用户从品牌资产读取); category (string, 选填); fresh (绕过缓存)。后端自动拼词: [韩文名, brand, "<韩文名> 후기", category] 取前 4 个实测

**响应字段**：brand/domain/koName/keywords[]: 实测用的关键词; source(live|unconfigured); rows[]: 每词一行, {keyword; webStatus(hit|miss|error 通합검색是否有自有官网排名); aiStatus(hit|miss|error AI 브리핑是否出现); ourWebRank 自有官网自然排名; ourWebUrl; topWeb[]{pos,source,link}; newsCount; topNews[]{pos,outlet,date,title}; aiPresent AI摘要是否触发; aiMentionsBrand 摘要文本提及品牌; aiCitesOwnDomain 摘要引用自有域名; aiCitesBrand; aiRefs[]{title,source,link,isOurs}; aiAnswer AI摘要原文≤700字; aiComps[]{name,link} 摘要里出现的竞品}; note

### `GET /v1/naver/search-stats` — scope `analyze.naver`
**请求参数**：brand (string, 必填, ≤80); category (string, 选填, 韩文品类才拼韩文后缀词); fresh (绕过缓存)。后端自动扩词(≤12): brand+韩文名+关键词中心资产词+"<韩文名> 후기/가격/추천"+韩文品类词, 登录用户自动同步资产词

**响应字段**：brand/category; assetSynced: 同步自关键词中心的资产词数; rows[]: {term; isBrand 是否品牌词; isAsset 是否资产词; volume Naver月总搜索量(PC+Mobile); pc; mobile; supply Naver blog 문서수(内容供给量); ratio 供给/需求比(越小越空白); opp 机会判定(内容空白·优先做|均衡·可竞争|内容饱和·差异化|无需求)}; note

### `POST /v1/naver/compare` — scope `analyze.naver`
**请求参数**：brand (string, 必填); competitors (string 逗号/、分隔 或 string[], 1-4 个, 韩文名效果最好, 缺省时对登录用户从品牌资产 competitors 读取)。示例 body: {"brand":"...","competitors":"테슬라,현대"}

**响应字段**：brand; comparable 是否所有对象都成功可比; rows[]: 每个品牌一行 {name; isBrand; channels{news|blog|cafearticle|kin: 各渠道原始 문서수, 失败为 null}; totalDocs 四渠道候选总量; sov 候选结果份额%(原始文档数占比, 未做实体过滤, 非严格SOV); available; partial; volume Naver月搜索量; pc; mobile}; note (强调是候选规模份额非严格SOV)

### `GET /v1/naver/ai-briefing` — scope `analyze.naver`
**请求参数**：run (number, 必填→已有 GEO 报告 id, 仅韩国市场报告)。后端按 run 取报告品牌, 从关键词中心拉该品牌 GEO『行业类』关键问题(≤28, 不含品牌题)逐条实测 Naver AI 브리핑; fresh 绕过缓存。注意: 无现成缓存时会真跑 SerpApi(有成本)

**响应字段**：run/brand/koName/domain; questions[]: 实测的行业问题; rows[]: 每题一行, 同 serp 的 NaverCheckRow 结构(webStatus/aiStatus/aiPresent/aiMentionsBrand/aiCitesOwnDomain/aiRefs/aiAnswer/aiComps 等); stats: {asked 提问数, present AI브리핑触发数, mentions 摘要提及品牌数, ownDomainCites 引用自有域名数, mentionRate 提及率%, mentionRateInBriefings 触发内提及率%, ownDomainCitationRate 自有域引用率%, aiSov(停用为null), comps[]{name,n} 摘要里出现的竞品Top6}; questionScope="industry"; methodology; note; cachedAt

## 关键词 + 品牌资产 (Keywords & Brand Assets)

### `GET /v1/brands` — scope `assets.read (GET) / assets.write (POST)`
**请求参数**：GET: 无参数。POST(写,不建议在只读场景触发): {brand(必填,string), domain?, category?, competitors?(string[]), market?}

**响应字段**：ok: 布尔; brands[]: 品牌数组; brandKey: 规范化主键; brand: 显示名; domain: 官网域名(无http); category: 行业品类; competitors: 竞品名数组; market: 市场(逗号分隔); legacy: 仅有关键词配置无完整资产的老品牌标记

### `GET /v1/keywords` — scope `assets.read (GET) / assets.write (POST)`
**请求参数**：GET query: brand(必填,string,品牌名会规范化匹配), market(可选,会归一到地区码,未识别默认kr)。POST body(写): {brand(必填), market?, channels{seo,geo}...}

**响应字段**：ok; brand: 显示名; channels.seo.keywords[]{term,tier(anchor/supporting/tactical),comp(blue/opp/red),intent(info/commercial/transactional/navigational),zh,en,gvol?(GoogleKR月量),nvol?(Naver月量)}; channels.geo.questions[]{q,type,intent,seed,zh,en}; channels.geo.keywords[]{term}(品牌/实体关联词); channels.geo.brandWords[](品牌标记字符串数组); markets[]{market,count}(有词表的地区及词数); keywords/questions(顶层,旧字段兼容=seo.keywords/geo.questions)

### `POST /v1/keywords/suggest` — scope `keywords.generate`
**请求参数**：body JSON: brand(必填,string,≤60); market(可选,默认"全球",≤60,韩国市场跑验量迭代最多3轮); category(可选,≤60); domain(可选,抓站点上下文)。自动并入该用户此品牌知识库kb_items作事实源。付费:走LLM预算门/扣credit,结果不入库

**响应字段**：ok; keywords[]{term,tier,comp,intent,(韩国附gvol/nvol)}约15条SEO候选; questions[]约15条GEO问题(品类题打头+≤3品牌题); vol: 韩国验量元信息{checked,rounds,withVolume,total},非韩国为null

## 写作 + 渠道 + 任务（write / channels / jobs）

### `POST（生成/保存）+ GET（取稿/列表） /v1/write/article` — scope `write.article`
**请求参数**：POST 生成正文（异步，扣 credit，本任务未触发）：brand string 必填≤80；keyword string 必填≤100（主题词/问题）；market string 默认"韩国"≤20；domain string 选填≤120（官网域名，注入为事实源）；audience string 选填≤120（目标受众）；goal enum seo|geo|both 默认 both（写作目标：SEO排名/被AI引用/兼顾）；genre enum 选填 info|recommend|compare|transaction|price|risk|alternative|scenario|validation（意图体裁）；useKb bool 选填（关联该品牌知识库召回事实注入）；projectId number 选填（归属项目）；zh string 选填≤200（中文选题说明）。POST 其他模式：planned:true+keyword（只存选题，免费）；kind:"adapt"+markdown（贴入外部稿入库，免生成费）；id+start（从选题/失败重试开写）；id+markdown 或 id+zhMap（专家审改保存，免费，仅作者/超管）。GET：?id=<number> 取单篇；无 id 取当前 key 主人的列表（LIMIT 50）

**响应字段**：POST 返回（异步已排队）：ok bool；id number（文章行 id，后续用它轮询）；status "pending"；kbLinked bool（是否注入了知识库）。planned/adapt 模式返回 ok/id/(planned|kind)。GET ?id= 未完成：id, status(pending|running|planned|error), brand, keyword, market, genre, kind, zh(中文选题), sourceType, sourceQuestion, error。GET ?id= 完成(status=done)：id；status;createdAt;genre(体裁);kind(write/adapt);zh(中文选题说明);keyword;market;lang(正文语言如 ko);engine(如 gemini);model(如 gemini-2.5-flash);title(标题);markdown(正文全文,GEO结构化,含上下文无关核心摘要);structure(数组[{h2,points[]}] 大纲,points 为中文写作指引);competitors(数组[{title,url}] 学习的当前排名页);quality(对象{score 0-100, checks[{name,pass,note}]} GEO质量门检查);schema(string, Article JSON-LD 结构化数据);references(数组 引用来源,可能为空[]);note(string 生成说明,如"结构学自6篇当前排名页·gemini起草·质量门65/100");sourceType;sourceQuestion。GET 列表：items[]，每项 id,status,brand,keyword,market,model,quality,genre,kind,zh,created_at,sourceType,sourceQuestion

### `GET /v1/channels/recommend` — scope `channels.recommend`
**请求参数**：market string 选填≤30（目标市场，如 韩国；匹配渠道 region 含该词或含"全球"）；sector string 选填≤40（行业，如 新能源汽车；匹配渠道 sectors 为空或含该词）。两者留空则不按该维度过滤。

**响应字段**：ok bool；channels 数组（最多 20 条，已按 cites 降序、tier 升序排序）。每条=channels 表整行 + cites：id number；domain string(主域名,小写去www);name string(渠道名);region string(主要地区,逗号多值);sectors string(擅长行业,逗号多值);type string(权威媒体/行业媒体/博客/论坛社区/UGC平台/KOL/通稿网络);tier number(权威层级1-3,0=未评);language string(内容语言);reachable number(1=可触达);contact string(联系方式);price string(报价如 $500/篇);coop_status string(未联系/已联系/已合作/黑名单);notes string;ts_created/ts_updated;cites number(该域名在全局 GEO 回答里被 AI 引用的次数,作渠道优先级代理指标,可按 market 过滤统计)。仅返回 reachable=1 且 coop_status≠黑名单 的渠道。

### `GET /v1/jobs` — scope `jobs.read`
**请求参数**：无查询参数。返回当前 API Key 主人自己的后台任务（他人任务不可见；未登录/无归属返回空）。

**响应字段**：ok bool；jobs 数组（最多 30，按完成/创建时间倒序）；unseen number(未读的已完成/失败 ai_jobs 数)。每个 job：id(number 或 报告任务的字符串如 "r_geo_420");kind(任务类型,如 naver_eco/kw_deep/site_audit/geo_article/report_geo);label(展示名);brand(品牌);href(站内结果链接);status(running|done|error);step(当前步骤文案,如"采集中…"/"已完成");result(完成结果对象或 null,如 {keywords:17,questions:15,signals:{...}} 或 {note:"…完成"});error(错误文案或 null);seen(bool 是否已读);tsCreated(ISO);tsDone(ISO 或 null)。注：running 超过 8 分钟会被判定为中断→自动置 error。

## PR 测评

### `GET/POST /v1/pr/report` — scope `analyze.pr`
**请求**：GET ?id=&part=core|rest；POST {brand(必填),market,category?,domain?}(异步扣费)

**响应字段**：id, ts, brand, market, status, items[](逐条媒体报道:标题/链接/媒体/情感) + 健康分/渠道地图聚合字段

---

> 字段可能随平台演进变化，写代码前以 `GET /v1/capabilities` 与实际返回为准。

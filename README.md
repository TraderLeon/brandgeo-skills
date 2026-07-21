# BrandGEO Skills — 开放 API 的 Agent Skills

[English](#english) · [中文](#中文)

**BrandGEO** 是立足亚太的 GEO（生成式引擎优化）+ SEO + PR 一站式 **AI 搜索可见度平台**。这个仓库开源了一组 **Agent Skills**——把 BrandGEO 的开放 API 封装成你的 AI agent（Claude Code / 任意 MCP-style agent）可以直接调用的能力：拿一把 API Key，就能分析任意品牌在 AI 搜索里的可见度、竞品声量、引用来源、SEO 关键词、Naver 生态舆情，并据此写报告。

> 平台：<https://brandgeo.xyz> · 活文档：`GET https://brandgeo.xyz/v1/capabilities`（无需鉴权）

---

## 三个 Skill

| Skill | 用途 |
|---|---|
| [`brandgeo-api`](./brandgeo-api/SKILL.md) | **怎么调数据**：GEO/SEO/PR 报告、Naver 生态、关键词、品牌资产、内容管理（打分/改写/选题）、GEO 文章写作、渠道推荐、任务轮询——每个工具的用途、参数、真实响应字段、可直接跑的 curl。 |
| [`brandgeo-data-dictionary`](./brandgeo-data-dictionary/SKILL.md) | **字段字典速查**：全部 `/v1/*` 端点 + 每个端点返回哪些字段及含义。写调用代码前查结构用。 |
| [`brandgeo-report-writer`](./brandgeo-report-writer/SKILL.md) | **怎么写报告**：用 API 把一个品牌的 GEO+SEO+PR 数据拉齐、按标准结构写成「AI 搜索可见度诊断报告」的单一事实源，含工作示例。 |
| [`brandgeo-deck-writer`](./brandgeo-deck-writer/SKILL.md) | **怎么做 PPT**：拉齐数据 → 生成专业 CMO 诊断 deck（pptxgenjs，浅色风，指定目标语言并翻译）。取数走 API，pptx 生成用 agent 能力。 |

## 快速开始

1. **拿 Key**：付费用户在 <https://brandgeo.xyz/developers> 自助创建（完整 key 只显示一次，`bg_sk_…`）。
2. **装 Skill**：把三个文件夹放进你的 skills 目录（Claude Code：`~/.claude/skills/`）。
3. **调用**：
   ```bash
   export BG_API_KEY=bg_sk_你的KEY
   # 看有哪些能力
   curl -s https://brandgeo.xyz/v1/capabilities | jq '.tools[].path'
   # 读一份 GEO 报告
   curl -s -H "Authorization: Bearer $BG_API_KEY" \
     "https://brandgeo.xyz/v1/geo/report?id=420" | jq '{kpi:.kpi, top:.brandRates[:3]}'
   ```

## 能力全景

- **AI 可见度（GEO）**：多引擎（OpenAI / Perplexity / Gemini / Naver CLOVA）品牌提及率、声量份额、竞品排位、引用来源、白空间、AI 口碑认知。
- **SEO**：蓝海词发现、竞品排名差距、AI Overview 命中、内容简报；韩国 Google + Naver 双生态实测。
- **PR**：媒体足迹、健康分、渠道地图。
- **Naver 生态**：四渠道曝光、AI 브리핑占位、搜索需求×供给、竞品声量对比。
- **品牌资产 + 关键词**：读写品牌资产、SEO 词 / GEO 问题词表。
- **内容管理**：GEO 友好度打分、一键 AI 友好化改写、选题/简报生成。
- **内容生产 + 投放**：GEO 方法论成文、投放渠道推荐、异步任务轮询。

## 鉴权与数据权限

- 每个请求带 `Authorization: Bearer bg_sk_…`。
- **你的 Key 代表你的身份**：普通用户只能看到自己品牌的数据（按 owner 隔离，读他人数据 403）；管理员看全量。
- Scope 可被收窄（如只给 `analyze.geo`）；缺 scope 返回 403。计费与站内一致按 credit（GET 读取不扣费，POST 触发新分析才扣）。

## 反馈

Issues / PR welcome。字段以 `GET /v1/capabilities` 与实际返回为准。

---

<a name="english"></a>
## English

**BrandGEO** is an APAC-focused GEO (Generative Engine Optimization) + SEO + PR platform for **AI-search visibility**. This repo open-sources a set of **Agent Skills** that wrap the BrandGEO public API so your AI agent (Claude Code or any agent) can, with a single API key, analyze any brand's visibility in AI answers (ChatGPT / Perplexity / Gemini / Naver CLOVA), competitor share of voice, citation sources, SEO keywords, and Naver-ecosystem sentiment — and write reports from it.

**Three skills**: [`brandgeo-api`](./brandgeo-api/SKILL.md) (how to call the data), [`brandgeo-data-dictionary`](./brandgeo-data-dictionary/SKILL.md) (endpoint + field reference), [`brandgeo-report-writer`](./brandgeo-report-writer/SKILL.md) (how to write a report).

**Quick start**: get a key at <https://brandgeo.xyz/developers>, drop the folders into `~/.claude/skills/`, and call `https://brandgeo.xyz/v1/*` with `Authorization: Bearer bg_sk_…`. Live capability doc (no auth): `GET https://brandgeo.xyz/v1/capabilities`.

MIT licensed.

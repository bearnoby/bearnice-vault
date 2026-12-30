---
pageType: entity
entityType: system
id: entity.systems.models-and-spend
title: "System: models and spend"
aliases:
  - models
  - model audit
  - spend
  - model costs
sourceIds:
  - repo:config/openclaw.json
  - repo:jobs/
  - repo:tools/job-sources/grade.mjs
  - repo:tools/letters/writer.mjs
  - repo:tools/ops/report.mjs
updatedAt: 2026-12-30T20:10:00.000Z
---

# System: models and spend

Which model runs each part of Bearnice, what each part costs at API rates, and what it would cost on the other current models. It comes from the model audit (brief 22): usage was measured over the 30 days 18 Nov to 18 Dec 2026, and prices are as of 18 Dec 2026. Bear's full report is the "Bearnice model audit" doc in his Claude app. Live spend is in the [[entities/systems/ops-report|ops report]].

## Which model runs what

| Part | Model | Set in | 30 days, at API rates |
|---|---|---|---|
| DM chat (and her one-off reminders) | `anthropic/claude-sonnet-5-5`, thinking medium | `config/openclaw.json`, the assistant's `model` | $13.07, 128 turns |
| Job grading ([[entities/systems/job-feed|Job feed]]) | Sonnet 5.5, low effort, Batch API, one ad per request with his resumes in the cached prompt (since 30 Dec 2026: about $0.0035 a job, roughly 3 times the old cost) | `tools/job-sources/grade.mjs` | about $6.41 (before the change) |
| Heartbeat ([[entities/systems/heartbeat|Heartbeat]]) | `deepseek/deepseek-v4-flash` (served as V4.1 Flash-1214), thinking low | the assistant's `heartbeat.model` | $1.76, 361 runs |
| Events radar ([[entities/systems/events-radar|Events radar]]) | `deepseek/deepseek-flash`, thinking high | `jobs/bearnice-events-radar.yaml` | $1.72 |
| Job board follow-ups ([[entities/systems/job-board|Job board]]) | `deepseek/deepseek-flash`, thinking high | `jobs/bearnice-job-board-followups.yaml` | $0.75 |
| Morning brief ([[entities/systems/morning-brief|Morning brief]]) | `deepseek/deepseek-flash` | `jobs/bearnice-morning-brief.yaml` | $0.47 |
| Dreaming ([[entities/systems/memory-and-vault|Memory and vault]]) | `deepseek/deepseek-flash` | memory-core `dreaming.model` | under $0.50 (estimate; not logged) |
| Letter reword ([[entities/systems/cover-letters|Cover letters]]) | DeepSeek V4.1 Flash on OpenRouter | `tools/letters/reword.mjs` | $0.01 |
| Web search (`web_search`) | Gemini 3.6 Flash with Google Search grounding | OpenClaw's default for the gemini search provider | $1 to $4 (estimate), 514 searches |
| Reading images | Gemini 3 Flash Preview | `tools.media.image` | $0, none in 30 days |
| Voice notes, camera | ElevenLabs Scribe v2, NovelAI Diffusion 4.5 | `tools.media`, `tools/bearnice-camera` | $0, none in 30 days |
| Subagents, utility model | DeepSeek Flash (the only one allowed) | `config/openclaw.json` | none run; utility chores not logged |

Billed to API keys over the 30 days, with the upgrades run already retired: about $26 to $29 (Anthropic $19.53, DeepSeek about $5, Google $1 to $4). Two parts run through Claude Code on Bear's Claude subscription and are left out of everything below: the cover-letter writer (Fable 5.2) and the builder ([[entities/systems/upgrades-and-builds|Upgrades and builds]]).

## What each job would cost on each model

These figures take the same 30 days of measured tokens and reprice them at each model's list price:
- Cache reads stay cache reads.
- Claude's cache writes count as normal input on other vendors, which don't charge for writing a cache.
- Grading uses Batch prices where a vendor offers them.
- DeepSeek rows show the off-peak price, then the peak price.

They're rough: models differ in tokenizer and in how much they think, and none of that is modelled.

| Model | DM chat | Job grading | Heartbeat | Morning brief | Events radar | Follow-ups |
|---|---|---|---|---|---|---|
| Now | $13.07 | $6.41 | $1.76 | $0.47 | $1.72 | $0.75 |
| Claude Fable 5.2 | $48.37 | $25.57 | $85.53 | $16.14 | $59.91 | $37.05 |
| Claude Opus 5.5 | $26.14 | $12.82 | $50.96 | $9.23 | $39.03 | $22.69 |
| Claude Sonnet 5.5 | $13.07 | $6.41 | $25.48 | $4.62 | $19.52 | $11.35 |
| Claude Haiku 5.5 | $0.75 | $0.32 | $1.68 | $0.29 | $1.43 | $0.78 |
| GPT-6.3 Astra | $45.17 | $24.21 | $101.93 | $18.46 | $78.07 | $45.39 |
| Gemini 4 Carbon | $22.59 | $12.11 | $50.96 | $9.23 | $39.03 | $22.69 |
| Gemini 4 Neon | $16.94 | $9.08 | $38.22 | $6.92 | $29.28 | $17.02 |
| Gemini 4 Hydrogen | $8.47 | $4.54 | $19.11 | $3.46 | $14.64 | $8.51 |
| Gemini 3.8 Flash (2027 price) | $9.93 | $4.57 | $25.26 | $4.33 | $21.45 | $11.64 |
| DeepSeek V4.1 Flash-1214 | $0.73-1.46 | $0.83-1.66 | $1.39-2.78 | $0.27-0.53 | $0.96-1.93 | $0.60-1.21 |
| DeepSeek V4 Pro-0813 | $3.25-6.49 | $3.33-6.66 | $6.16-12.31 | $1.16-2.32 | $4.63-9.27 | $2.75-5.50 |

| Model | In / out, $ per M tokens | Cache read | Intelligence |
|---|---|---|---|
| Claude Fable 5.2 | 8 / 40 | 0.20 | 65 |
| GPT-6.3 Astra | 8 / 40 | 0.40 | 64 |
| Gemini 4 Neon | 3 / 15 | 0.15 | 62 |
| Gemini 4 Carbon | 4 / 20 | 0.20 | 60 |
| Claude Opus 5.5 | 4 / 20 | 0.20 | 59 |
| Claude Sonnet 5.5 | 2 / 10 | 0.10 | 55 |
| Gemini 4 Hydrogen | 1.50 / 7.50 | 0.075 | 54 |
| DeepSeek V4.1 Flash-1214 | 0.30 / 1.20 peak, half off-peak | 0.006 | 41 |
| Claude Haiku 5.5 | 0.10 / 0.50 | 0.01 | 37 |
| DeepSeek V4 Pro-0813 | 1.32 / 3.96 peak, half off-peak | 0.044 | 23 |
| Gemini 3.8 and 3.6 Flash | 0.75 / 3.75 through 2026; 1.50 / 7.50 from 1 Jan 2027 | — | not listed |

Intelligence is the Artificial Analysis Index v5.0.2, with each model at its highest effort.

Bear's scenarios (18 Dec):
- **DMs on Hydrogen:** about $8.50 instead of $13.07, or up to $36 if Gemini's cache never hits.
- **Grading on DeepSeek Flash:** about $0.90 instead of $6.41. Only the 10:00 weekday run pays peak. It could reach $2 if the model reasons at length. DeepSeek has no Batch API and no schema-enforced output.
- **Both together:** the Anthropic part drops to $0.05, and all API keys to about $15 to $18.

He hasn't decided on any swap. A swap would be its own brief, with a quality test first.

## How to check it

- Live spend: `site/data/ops.json`, section `spend` (the `/ops/` page).
- Live models: `docker exec openclaw-gateway openclaw cron list --all --json` (each job's `payload.model`) and the assistant's `model` and `heartbeat.model` in the live config.
- Grading: `jobs/pool.json` → `grading.log` (last 50 batches, `cost_usd`) and `grading.spent_usd` (running total).
- Per-call usage is in each assistant message's `usage` in the agent database's `transcript_events`; the audit summed those.

## Gotchas

- **DeepSeek charges double at peak** (weekdays 01:00-04:00 and 06:00-10:00 UTC). In Budapest winter time the events radar (09:30) and the morning brief (10:00) both run inside it.
- **Cache writes are most of the Claude bills.** They are 68% of the DM cost: her cache lasts 5 minutes, and most messages come further apart than that.
- **Every Gemini and OpenAI option costs 10 to 50 times more for the heartbeat and daily jobs.** Most of their input is DeepSeek cache hits, at $0.006 per M tokens.
- **Web search doubles in price on 1 Jan 2027** (Gemini 3.6 Flash). Grounding is free for the first 5,000 searches a month, then $14 per 1,000.
- **`deepseek-flash` and `deepseek-v4-flash` are now the same model** (V4.1 Flash-1214 since 14 Dec 2026), but OpenClaw prices the second at old rates; see [[entities/systems/ops-report|Ops report]].

## Change log

- 2026-12-30 build/28-grader-product-fit: job grading sends one ad per request with both resumes in the prompt; a full regrade of the pool cost $12.20.
- 2026-12-18 build/22-model-audit: note written from the audit; weekly upgrades run (Opus 5.5, $4.55 in the 30 days) retired the same day.

## Notes
<!-- openclaw:human:start -->
<!-- openclaw:human:end -->

## Related
<!-- openclaw:wiki:related:start -->
### Referenced By

- [[entities/systems/systems|Bearnice's systems]]
- [[entities/systems/ops-report|System: ops report]]
- [[entities/systems/upgrades-and-builds|System: upgrades and builds]]

### Related Pages

- [[entities/systems/discord-access|System: Discord access]]
- [[entities/systems/heartbeat|System: heartbeat]]
- [[entities/systems/memory-and-vault|System: memory and vault]]
<!-- openclaw:wiki:related:end -->

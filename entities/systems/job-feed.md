---
pageType: entity
entityType: system
id: entity.systems.job-feed
title: "System: job feed"
aliases:
  - job hunt feed
  - job sources
  - bearnice-job-sources
sourceIds:
  - repo:tools/job-sources
  - repo:jobs/bearnice-job-sources.yaml
updatedAt: 2026-12-30T20:10:00.000Z
---

# System: job feed

Finds jobs for Bear's move to Europe (and, ranked lower, in his home markets the US and Australia) and keeps the best ones as cards in two channels, one per role family: software engineering in #software-jobs, product, program and project management in #product-jobs. Both feed the one #job-board. A fetch with no model pulls company boards, job boards and forwarded job-alert mail into a pool; Claude Sonnet 5.5 grades each new job once against his two resumes (resume fit 0-50, Batch API, one ad per request) and the rest of the 0-100 score is arithmetic; a feed step with no model keeps the top 24 A and B cards of each family in its channel. What happens after a tap is the [[entities/systems/job-board|job board]]. Hub: [[entities/systems/systems|Bearnice's systems]].

## Files

- Repo `tools/job-sources/`: `run.sh` (the job: fetch, grade, feed; each step runs even if the one before failed), `fetch.mjs` (sources, dedupe, screening, pool), `grade.mjs` (Sonnet batch; reads the resume PDFs through `tools/letters/history.mjs`), `score.mjs` (the arithmetic and its defaults), `feed.mjs` (cards and the status messages, one feed per family). Repo `tools/lib/job-feeds.mjs` names the two feeds (family, channel name, how its id is found); the board check uses it too. Tests in `tools/job-sources/test/`. One npm dependency, `@anthropic-ai/sdk`.
- Repo `jobs/bearnice-job-sources.yaml`; her skills `job-scout` ("The feed runs itself", "Your part in the feed") and `scout-now`.
- Her workspace `jobs/`: `sources/resume-2026-swe.pdf` and `resume-2026-tpm.pdf` (his resumes: fit is judged against both; the grader keeps their text in `resume-2026-<k>.txt` next to them, re-extracted when a PDF is newer, contact lines dropped), `visa/routes.md` (his visa routes, sent whole in the prompt), `profile.json` (what he wants; only its logistics facts go to the grader: citizenship, languages, salary, sectors, dealbreakers, place tiers), `companies.json` (employers; a `board` there makes the fetch poll it: 45 of 64 have one; `us_ok` or `bear_named` make an employer "named" for the US/Australia place points), `sources.json` (`countries` `tier1`-`tier4`, `hard_no_places`, `sectors_liked`, `board.max_interested` for the [[entities/systems/job-board|job board]]), `grading.json` (the score, below; bands A 75, B 60), `pool.json` (found jobs, grades, `last_run`, `sources` (per source: `last_ok`, `last_full`, `countries` done, `pending` countries left for the next run, `blocked` since when), `grading.log`, `grading.spent_usd`, `feed.status_messages` (the status message id per family, `engineering` and `product`)), `seen.json` (each card is a listing with `status: new`, `message_id`, `channel_id`, `family`, `pool_key`, `score`; every listing has `family` since 27 Dec 2026).
- The score (`grading.json`, Bear's weights of 26 Dec 2026; defaults in `score.mjs`): fit 50 (Sonnet, from the resumes: a product, program or project role is judged on its domain, its work and the experience it requires, technologies only where required; place, level and sector stay out of fit); place 15 (tier 1 15, tier 2 12, remote 10, tier 3 7, tier 4 3; US/Australia 0, or 5 from a named employer); sector 10 (preferred 10, adjacent 5; HFT is adjacent); level 10 (senior 10, plain/II 5, staff 0); visa route 10 (stated 10, registered or likely 8, `board_flag` 8 for an arbeitnow sponsorship tick, US/Australia always 5, unknown 0); recency 5 (posted today 5, within 7 days 4, 14 days 3, 30 days 2, older 0, no date 2). Tiers today: 1 NL NO SE DE DK CH; 2 BE FR FI LU; 3 GB ES PT AT PL CZ HU RO; 4 IE. A country in no tier is not searched (remote roles apart).
- `family` on every pool job: `engineering` or `product`, from the title when it is fetched (`family()` in `fetch.mjs`; a title that is neither is dropped as `off_role`). It decides the card's channel. Feed jobs also keep `channel_id`.
- Pool job fields from brief 23: `sponsor_flag` (`arbeitnow`: in its `?visa_sponsorship=true` list), `home` (`US`/`AU`) and `home_preferred`, `card_content` (the card's text as posted, to spot a changed score), status `closed` (a LinkedIn ad no longer taking applications; never graded or shown).
- Env (gateway): `ANTHROPIC_API_KEY`, `JOB_GRADER_MODEL` (default `claude-sonnet-5-5`), `AGENTMAIL_API_KEY`, `AGENTMAIL_INBOX`, `DISCORD_BOT_TOKEN_BEARNICE`, `DISCORD_CHANNEL_JOB_HUNT` (holds the id of #software-jobs, which was #job-hunt), `JOB_SOURCES_DIR`; #product-jobs is found by name in her `config/discord-channels.json` (or `DISCORD_CHANNEL_PRODUCT_JOBS`, not set).

## Jobs

| Job | Schedule | Model | Posts to |
|---|---|---|---|
| `bearnice-job-sources` | `0 10-22/2 * * *`, Bear's time (Europe/Berlin now), timeout 30 min | none; the grader calls Sonnet 5.5 itself | #software-jobs, #product-jobs |

`/scout_now` (skill `scout-now`) runs the job now, also outside its hours. When the feed posts new cards it runs `tools/job-board/check.mjs` once itself, so they get their taps without waiting for the [[entities/systems/taps|taps]] pass.

## Discord

- #software-jobs (text, id `1564231811310157906`, renamed from #job-hunt on 27 Dec 2026) and #product-jobs (text, id `1586846461474373673`, made then, right below it): each has up to 24 cards of its own family, best last, and its own status message edited each run (its cards, its family's pool, last fetch's funnel, failed sources, each failed line ending with how many countries are left and the source's last full fetch, and the shared `⭐ Board: n of 10 starred` with any stars waiting). Their topics say what they hold and that everything Bear says there is for Bearnice. A card: title and company; place, date, salary; `✈️ route (sponsorship word)` (a flagged arbeitnow job says "sponsorship ticked on arbeitnow, unverified"); `🎯 82/100 A · fit 40/50 · place 15/15 · sector 5/10 · level 10/10 · visa 8/10 · fresh 4/5`; the why; the link. Each run edits a card whose text changed (recency decays, weights or tiers change), so its numbers are today's. Stars waiting for room on the board stay on their card with ⏳ and don't take a feed slot. `feed.size` (per channel), `bump_margin` (3) and `max_per_company` (3, per channel) are code defaults. A job only bumps a card of its own family.

## How to check it

- `docker exec openclaw-gateway openclaw cron list --all --json`: `bearnice-job-sources` has `state.lastStatus` `ok` and `consecutiveErrors` 0. A run takes about 8 minutes (the Workday tenants take turns).
- `pool.json` `last_run`: `at` within the last 2 hours between 10:00 and 22:00, `failed` empty. From the repo root: `python3 -c 'import json;r=json.load(open("agents/assistant/jobs/pool.json"))["last_run"];print(r["at"],r["funnel_line"],r["failed"])'`
- Without writing anything: `docker exec openclaw-gateway node /home/node/tools/job-sources/fetch.mjs --dry-run --only=<source>` (add `--why=<source>` for each posting's fate) and `node /home/node/tools/job-sources/feed.mjs --dry-run` (one line per channel: cards on it, what it would bump and post).
- A source that stopped early: `pool.json` `sources["<name>"].pending` lists the countries the next run will do; `last_full` is when it last answered for every country.
- Grading spend is `pool.json` `grading.spent_usd` ($1.99 in total on 11 Nov, $15.73 on 26 Dec, $30.57 on 30 Dec) and the Spend section of `/ops/`. One job costs about $0.0035 (the 11,500-token system prompt is a cache read each time); the full regrade of 30 Dec (3,004 jobs, then 620 again after a wording fix) cost $12.20.
- What Sonnet sees, exactly: `docker exec -w /home/node/tools/job-sources openclaw-gateway node -e 'import("./grade.mjs").then(async g=>console.log(g.systemPrompt(await g.resumes())))'` (prints his resume text: don't paste it anywhere but to Bear).
- Regrade options: `grade.mjs --regrade` (every job not closed, feed cards too: they keep status `feed`), `--regrade-before=<ISO>` (only jobs last graded before then: run it in parts with `--max`, and again for the few that failed), `--keys=<file>` (a JSON list of pool keys). Run a regrade between feed runs (they start at even hours) and collect it with `grade.mjs --max=0`.
- LinkedIn: the grader's line `ad text fetched for N`; `grader: N LinkedIn ads no longer take applications: closed`; `grader: LinkedIn refused 3 times running` means it stopped for the run. Mail: `mail <added>/<postings>` in the per-source counts; 0 postings for days while alerts arrive means the alert layout changed again (test with `parseLinkedIn` on one message).

## Gotchas

- Two feed channels (brief 25): `DISCORD_CHANNEL_JOB_HUNT` keeps its old name but is #software-jobs. #product-jobs has no `.env` variable: the feed and the check find it by name in `config/discord-channels.json`, so keep its entry there (renaming the channel in Discord is fine, the registry keeps the id). Without it the product feed is skipped (`no channel for #product-jobs`). Product jobs score lower than software ones (on 29 Dec: 1 A and 113 B of 741), so #product-jobs is mostly B cards.
- `sources.json` on the server only sets `countries` and `sectors_liked`. Queries, boards, ages, refresh hours and the feed's size are the defaults in `fetch.mjs` (`DEFAULTS`) and `feed.mjs` (`FEED`) until a key is added to the file. The skill describes them as living in `sources.json`.
- Changing weights in `grading.json` re-scores for free on the next run; changing `fit_max`, what fit means or the resumes needs a regrade (about $10 for the ~3,000-job pool).
- One ad per request on purpose (`GROUP = 1`, brief 28): graded 20 to a request, Sonnet ranks the ads against each other and squeezes good fits down (Datadog RUM PM: 46 alone, 38 in a group). Don't raise it to save money.
- About 7% of one-ad requests run away (repeating `</br>` or `}}`): the reply is capped at 1,000 tokens, the request fails and the job is graded again next run. Shorter junk after the `why` ("...}]}</br>") is cut by `cleanNote`.
- No worked examples or sample scores in the prompt (Bear, 29 Dec 2026), and rejects lean inclusive (30 Dec: "better to include more and let me cut from the board"): forward-deployed and solutions roles are graded; off_profile keeps frontend/mobile-only engineering, hardware, security engineering, pre-sales, pure research, people managers and roles far from his level (graduate intakes, principal and up).
- A new resume goes in place of `jobs/sources/resume-2026-<swe|tpm>.pdf` (same names: the letters writer reads them too); the grader re-reads it on its next run, then regrade. A missing or empty resume stops the grader with an error (the feed still runs).
- Ad text in the pool is cut at 1,500 characters when a list response carried it (2,500 when the grader fetched it), so an ad's requirements can be missing; the grader then judges from what is there.
- A card leaves only by a tap or by a better job (3 points or more) bumping it; the bumped job goes back to the pool. Age never removes a card.
- Arbeitsagentur answered this host with 403 until mid-November (shown as "blocked" if it comes back); it answers again (checked 24 Nov).
- Workday (Philips, Cisco, Hitachi Energy, NVIDIA) sits behind Cloudflare, which answers every HTTP/1.1 request (Node's `fetch`) with 429 + `cf-mitigated: challenge`. The fetch talks to Workday over HTTP/2 (`node:http2`) as `BearniceJobFeed/1.0`, 1.5-2.5 s between requests, one tenant at a time. A bot check is never retried: the source waits a day (`blocked`) and stays in the failed list until it passes. Never switch Workday back to `fetch` or a browser user agent. Workday sends its total only on the first page (later pages say 0, and past the end it starts again).
- Microsoft careers 429s about every other request without its session cookie, so it keeps its cookies for the run and retries a 429 up to 6 times, 5-15 s apart.
- A rate-limited country no longer stops a source: it pauses 30-40 s and tries the next; 3 in a row (or a bot check) stop it for the run. Countries not reached go in `pending`, and the next run does only those (resume). A partial answer closes jobs only in the countries it finished. The 4-minute `source_budget_s` counts per source.
- Mail: only messages whose sender or subject matches LinkedIn, ReLocue, "job" or "Fwd" are read; re-reading one is harmless.
- The job's time zone follows Bear: `crons.sh` sets it from `travel.json` on each deploy, and she re-times it with `automations` when he moves (AGENTS.md).

- arbeitnow: the API never sends `visa_sponsorship`; `?visa_sponsorship=true` is a real filter, but the tick is the employer's own and about 70% of its jobs carry it (only about 1 in 5 of those ads mention visa or relocation). It holds only about a week of jobs (some 20 pages) and is only roughly newest first, so a read stops when most of a page is older than `since`; the fetch reads both lists, up to 30 pages each.
- LinkedIn alerts: since about 9 Dec 2026 the mail's text is blocks of title / company / place / tag lines / `View job: <link>`; until 26 Dec every alert parsed to 0 jobs. The tag lines (`Fast growing`, `This company is actively hiring`, `Apply with resume & profile`, connections) must be dropped or they read as the place. Alerts name small towns: a town missing from `CITIES` in `fetch.mjs` makes the job off-location.
- LinkedIn ad text: the public job page answers this host with 999, so the grader reads the guest endpoint `jobs-guest/jobs/api/jobPosting/<id>`, 6-9 s apart, at most 40 a run; it 429s now and then (wait 30-40 s, retry; 3 refusals in a row stop it for the run) and the ads not read wait ungraded. Unofficial: if LinkedIn blocks it for good, those jobs are graded from title and company. The apply link is behind sign-in and is not used (never log in as Bear).
- US and Australia: since 26 Dec every company board is read for both (Amazon, Microsoft and Workday search them as countries, so those sources take longer and resume more often). A home-market job is never a `no_sponsorship` reject and is track D.
- Tiers: the feed re-tiers every pool job from `sources.json` `countries` each run, so a tier change needs nothing else. Weights in `grading.json` likewise. Changing the sector lists needs a regrade (Sonnet picks the class) or a relabel of `grade.sector_class`, as done for the 7 HFT jobs.

## Change log

- 2026-12-30 build/28-grader-product-fit: the grader judges fit against his two resumes (text cached next to the PDFs) instead of a profile summary; product and program roles judged on domain, work and stated requirements; one ad per request; off_profile frontend-only for engineering only, forward-deployed roles graded; `--regrade` includes feed cards, `--regrade-before`, `--keys`; whole pool regraded ($12.20, backup `pool.json.bak-20261230-brief28`); the stale "excludes Paris" line in `visa/routes.md` fixed (backup `routes.md.bak-20261229-brief28`).
- 2026-12-29 build/25-split-job-feed: the feed split into #software-jobs (#job-hunt renamed, same id and cards) and #product-jobs (new), by the title's family; 24 cards and a status message per channel; `family` and `channel_id` on listings (backfilled for all 254, backup `seen.json.bak-20261227-family`); `pool.feed.status_messages` replaces `status_message_id`; first run posted 24 product cards.
- 2026-12-26 build/23-arbeitnow-sponsorship-and-reset: arbeitnow's sponsorship filter tags jobs (`sponsor_flag`, `flagged`, 8 route points); arbeitnow read in full; full reset (24 untapped cards and 110 starred-only roles cleared, pool emptied, re-pulled since 26 Nov and regraded, $1.64; backups `*.bak-20261226-reset`, removed listings in `jobs/reset-20261226-removed.json`); score reworked (level, recency 0-5, HFT adjacent, place tier 4, US/Australia from any employer); cards show the whole score and are edited when it changes; tiers re-applied each run; LinkedIn's new alert layout read (238 jobs caught up) and LinkedIn ad text from the guest endpoint, closed LinkedIn ads not graded.
- 2026-12-18 build/18-job-source-429s: Workday over HTTP/2 (Cloudflare refused HTTP/1.1) and no 40-per-country cap; Microsoft keeps its session cookie and every country has a name (no more "undefined"); a 429 no longer skips the rest of a source; sources resume where they stopped (`pending`), with the last full fetch in the failed line. First full run: all five fixed sources fetched, 132 new jobs.
- 2026-11-11 Note written (V3) from the repo at `c076417` and read-only server checks.
- 2026-11-10 `normCo` keeps "B.V." out of the dedupe key (R3, `e7756f3`); moved to `jobs/bearnice-job-sources.yaml` (`26166ca`); ported to `tools/lib` (`9498337`).
- 2026-11-09 Built: no-model fetch with per-source refresh, LinkedIn and ReLocue mail, Sonnet grading on Bear's 50/50 score, top-24 feed, at most 3 cards per company. Replaced the Mon/Wed Opus scout (`bearnice-job-scout`, retired).

## Notes
<!-- openclaw:human:start -->
<!-- openclaw:human:end -->

## Related
<!-- openclaw:wiki:related:start -->
### Referenced By

- [[entities/systems/systems|Bearnice's systems]]
- [[entities/systems/job-board|System: job board]]
- [[entities/systems/models-and-spend|System: models and spend]]
<!-- openclaw:wiki:related:end -->

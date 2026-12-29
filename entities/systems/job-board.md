---
pageType: entity
entityType: system
id: entity.systems.job-board
title: "System: job board"
aliases:
  - job board follow-ups
  - board check
  - bearnice-job-board-followups
sourceIds:
  - repo:tools/job-board
  - repo:jobs/bearnice-job-board-followups.yaml
  - repo:tools/taps
updatedAt: 2026-12-29T15:10:00.000Z
---

# System: job board

Turns Bear's taps on the [[entities/systems/job-feed|job feed]] cards into a record of the roles he acts on. A no-model check reads ⭐ 📨 ❌ in both feed channels (#software-jobs and #product-jobs), writes the status to `seen.json`, moves acted-on roles to a post each in the #job-board forum (tagged by status and track) and publishes the job hunt page. A DeepSeek job then writes the follow-ups into each post: resume pick, visa route, apply-by date, follow-up date, visa case. Letters are the [[entities/systems/cover-letters|cover letters]] system. Hub: [[entities/systems/systems|Bearnice's systems]].

## Files

- Repo `tools/job-board/check.mjs` (the check; exports `tick`, which takes `{ cache, discord }`), `tools/lib/taps.mjs` (reading taps), `tools/lib/site.mjs` (publishing). `migrate-to-board.mjs` was a one-off (old card threads to forum posts); no listing is left for it. Tests in `tools/job-board/test/`: `check.test.mjs` (pure parts) and `board.test.mjs` (a whole pass against a fake Discord).
- Her workspace `scripts/archive-rejection.mjs` (live data, not in the repo): makes the archived 🚫 record post for a forwarded rejection (`archive_post_id`), sets `passed` if it isn't yet, `--dry-run` to preview. It never deletes a post or writes `board_removed`.
- Repo `jobs/bearnice-taps.yaml` (the `job-board` handler) and `jobs/bearnice-job-board-followups.yaml` + `.md` (prompt: "follow the Board follow-ups section of your job-scout skill"). Her skill `job-scout`: "Two layers", "Board follow-ups", "His replies".
- Her workspace `jobs/`: `seen.json` (every listing, its status and board fields), `board-state.json` (the follow-ups wake-up), `visa/routes.md`, `visa/eligibility.md`, `visa/cases/<company>.md`, `sources/resume-2026-swe.pdf` and `-tpm.pdf`.
- Site: `site/data/jobs.json` (written by the check from `seen.json`, never by hand; has `family`, shown as a software/product tag), page `/jobs/` (the old `/research/job-hunt/` redirects there); `data/jobs.json` is git-ignored in the site repo.
- Env: `DISCORD_BOT_TOKEN_BEARNICE`, `DISCORD_CHANNEL_JOB_HUNT` (#software-jobs; was #job-hunt), `DISCORD_CHANNEL_JOB_BOARD`; #product-jobs by name from her `config/discord-channels.json` (`tools/lib/job-feeds.mjs`); optional `JOB_BOARD_OWNER`, `JOB_BOARD_SEEN`, `JOB_BOARD_SITE`, `JOB_BOARD_GUILD`, `JOB_BOARD_QUIET=1` (no publish, no wake-up; tests).

## Jobs

| Job | Schedule | Model | Posts to |
|---|---|---|---|
| `bearnice-taps`, handler `job-board` | every 2 min (8 min limit, lock taken over after 60 min) | none | #software-jobs, #product-jobs, #job-board |
| `bearnice-job-board-followups` | 09:30 Bear's time, and woken by the check | `deepseek/deepseek-flash`, thinking high, isolated, no announce | #job-board (message tool; a card's channel only for a role with no post) |

The check wakes the follow-ups (`openclaw cron run`) when the set of pending work changes, again every 30 minutes while it is unchanged, at most 3 times; then it waits for 09:30.

## Discord

- #software-jobs and #product-jobs (text): the feed cards. The check reads the bot's cards in both and works on each in its own channel (the listing's `channel_id`; none means #software-jobs). It seeds ⭐ 📨 ❌; ❌ beats 📨 beats ⭐; ❌ deletes the card.
- #job-board (forum): one post per role that is interested, applied, interviewing or offer, with 📨 ❌ (📨 = applied; ❌ or deleting the post = passed).
- **At most 10 ⭐ on the board** (Bear, 26 Dec 2026; `board.max_interested` in `jobs/sources.json`, default 10 in `check.mjs`). One cap for both channels. A star past that keeps its card in its feed channel with ⏳, status `interested` and `star_queued` (when it started waiting). When a ⭐ post clears (❌ passes it, 📨 makes it applied), the oldest waiting star moves up in the same pass (promotion runs again after the board loop). 📨, 🎤 and 🎉 are never capped; removing the ⭐ takes a card out of the queue. Follow-ups start only once the post exists. The check's report has `starred: "n/10"` and `waiting`.
- **Passed means gone, however it's set** (❌ on card, post or a duplicate post, a reply, a rejection): every pass deletes the post of a passed role. `board_removed` is written only after the delete worked and means "should be gone": each pass lists the forum's open and archived posts and deletes any still standing for such a role. A refused delete fails the handler (shows on /ops/) and is retried next pass.
- Rejections also get an archived 🚫 record post (tag `rejected`, `archive_post_id`), made by her `archive-rejection.mjs`. The check never touches those. Closed roles (ad down) stay up until he taps ❌; Bear decided 23 Nov not to auto-clear them, as the "ad is down" reading isn't reliable. Tags: one status (⭐ 📨 🎤 🎉) plus one track (A sponsored, B remote, C contract, D US), resolved by name each run. Bear retagging 🎤 or 🎉 sets that status (`status_source: tag`). Bearnice answers there only when @mentioned (`requireMention` on the forum).

## How to check it

- `agents/assistant/taps/state.json`: `handlers.job-board.failures` 0 and `last_ok` within 2 minutes (a pass took about 37 s on 26 Dec with 50 posts).
- `docker exec openclaw-gateway node /home/node/tools/job-board/check.mjs --dry-run`: reads Discord, writes nothing; `pending` lists follow-up work still owed (`<id>:star`, `:applied`, `:case`); `removed` lists roles whose posts a live pass would delete (should be empty between passes, apart from fresh taps).
- Tests: `node --test tools/job-board/test/*.test.mjs` (host Node 22 needs the glob).
- On 23 Nov after the build: 106 open posts, 10 archived 🚫 records, no post left for a passed role, no duplicates.
- `openclaw cron list --all --json`: `bearnice-job-board-followups` `state.lastStatus`.
- On 26 Dec after the reset: 200 listings kept (149 passed, 35 applied, 16 closed); the 110 starred-only roles and their posts were removed (copies in `jobs/reset-20261226-removed.json`) so they can come back if still listed. By that evening he had starred 8 new roles (8 of 10).
- On 11 Nov: 87 listings (36 interested, 24 new, 19 passed, 7 applied, 1 closed), 44 posts on the board.

## Gotchas

- The check owns reactions, tags, board posts and reaction-set statuses. Bearnice sets a status only from a reply (`status_source: reply`); interviewing, offer and closed, and any reply-set status, are never changed by the check. Statuses other than `new` are sticky.
- Four writers share `seen.json`: the feed, the check, the letters and the follow-ups agent. Each re-reads and merges only its own fields before writing; keep it that way. The feed runs the check as its own process, outside the taps lock.
- Job tracking never goes to Microsoft To Do; old `apply_task_id` / `followup_task_id` fields are ignored.
- The 09:30 run on 11 Nov ended with status `error` ("Exec failed", `consecutiveErrors` 0). Cause not looked into yet.
- Duplicate posts: two promotions racing (the feed runs the check outside the taps lock) can make two posts for one role, and only one is linked (`board_post_id`). Since 23 Nov an unlinked post with the same name made within 10 minutes of the linked one is its twin: ❌ on a twin counts, and twins are deleted with the role. The race itself is not fixed. An unlinked post with no matching role is left alone.
- `board_removed` used to be trusted as "is gone": on 17 Nov three rejections had it written by hand with the posts still up, and they stayed for a week. The check now verifies against the forum; Bearnice's skill says she never writes `board_removed` or deletes posts.
- `stayClocks` overflowed at month ends until R3 (`e7756f3`); the board prefers the runway's clocks from `site/data/runway.json` when they are from today.

## Change log

- 2026-12-29 build/25-split-job-feed: the check reads taps in #software-jobs and #product-jobs, ⏳ and deletes in the card's own channel, one shared 10-star cap; a board post's footer names the channel it came from; `family` in `jobs.json` and a software/product tag on `/jobs/`; follow-ups prompt names both channels.
- 2026-12-26 build/23-arbeitnow-sponsorship-and-reset: at most 10 ⭐ on the board, the rest wait on their card with ⏳ and move up oldest first; the taps pass runs every 2 minutes; reset: 110 starred-only roles and 24 untapped cards removed from `seen.json` (their posts and cards deleted), acted-on roles untouched.
- 2026-11-23 build/16-board-passed-removal: passed means gone however it's set; `board_removed` only after a real delete and re-verified each pass against open and archived posts; ❌ on duplicate posts counts; `archive-rejection.mjs` sets passed and leaves deleting to the check; 14 stuck or tapped posts cleared on the first pass.
- 2026-11-13 build/10-cover-letter-writer-overhaul: Catawiki re-linked to its surviving board post (it was stuck as passed); duplicate-post gotcha recorded. No code change.
- 2026-11-11 Phase 4 site roll-out (`34c3231`): the job hunt page moved to `/jobs/`; `jobs.json` is no longer committed.
- 2026-11-11 Note written (V3) from the repo at `c076417` and read-only server checks.
- 2026-11-10 The check became the `job-board` handler of `bearnice-taps`, replacing `bearnice-job-board-check` (deployed 11 Nov, `45ce147`); follow-ups pinned to DeepSeek; moved to job files.
- 2026-11-09 No more To Do tasks; apply-by and follow-up live in the board post (`fd87c4c`).
- 2026-11-06 Bearnice answers in #job-board only when mentioned (`3853972`).
- 2026-11-05 Taps move roles from #job-hunt to the #job-board forum; ❌ deletes the card; hand retags update the role.

## Notes
<!-- openclaw:human:start -->
<!-- openclaw:human:end -->

## Related
<!-- openclaw:wiki:related:start -->
### Referenced By

- [[entities/systems/systems|Bearnice's systems]]
- [[entities/systems/cover-letters|System: cover letters]]
- [[entities/systems/discord-access|System: Discord access]]
- [[entities/systems/job-feed|System: job feed]]
- [[entities/systems/models-and-spend|System: models and spend]]
- [[entities/systems/morning-brief|System: morning brief]]
- [[entities/systems/runway|System: runway]]
- [[entities/systems/taps|System: taps dispatcher]]
- [[entities/systems/website|System: website]]
<!-- openclaw:wiki:related:end -->

---
pageType: entity
entityType: system
id: entity.systems.upgrades-and-builds
title: "System: upgrades and builds"
aliases:
  - upgrades
  - build runner
  - builder
  - bearnice-upgrades
  - plans
sourceIds:
  - repo:agents/assistant/skills/upgrades/SKILL.md
  - repo:builder/runner.py
  - repo:builder/BUILDER.md
updatedAt: 2026-12-29T16:40:00.000Z
---

# System: upgrades and builds

Bear asks Bearnice in the DM for a new system or feature; she writes it up as a brief in her workspace `plans/`. The weekly upgrades run, where she pitched systems on her own every Sunday (Opus 5.5), and `/upgrades` were retired on 18 Dec 2026: almost all of their ideas were declined. Briefs are built as before: a runner on the host starts one Claude Code session per brief, in queue order; the session plans with Bear in the Claude app, builds in stages and sets the brief's status. The finished build updates the matching note in [[entities/systems/systems|Bearnice's systems]]. The [[entities/systems/heartbeat|heartbeat]] watches the brief statuses. Never run the runner by hand.

## Files

- Her skill `upgrades` (`user-invocable: false`, so no slash command): "When he asks for a system, or answers an idea" (the idea in `ideas.json`, the brief, the queue) and "Builds". No job file since 18 Dec 2026.
- Her workspace: `ideas.json` (runs and ideas with `status`: proposed, discussing, approved, planned, declined, done), `plans/<id>-<name>.md` (the brief; first line `status: <value>`, optional `model:` line), `plans/queue.md` (the build order, one brief per line).
- Repo `builder/runner.py` (the runner), `builder/install.sh`, `builder/BUILDER.md` (the instructions every build session reads first, including "System notes"), tests in `builder/test/`.
- On the server, outside the repo: `/root/builder/` (`state.json`, `env` for the Claude Code token, `runner.log`, `enabled`, `lock`) and `/root/.claude/jobs/pins.json`.

## Jobs

| Job | Schedule | Model | Posts to |
|---|---|---|---|
| root cron `builder/runner.py` | every minute (every 10 until 29 Dec 2026), installed by `builder/install.sh` | Claude Code per brief | Bear's DM (permission-prompt notice only) |

## Discord

Bear's DM only. He asks for a system there, or answers an idea already in `ideas.json`; an approved one becomes a brief. The build itself is followed in the Claude app, not in Discord.

## Brief statuses

`queued`, then `building` (set by the runner), then `built` (set by the session once Bear signs off), or `blocked: <reason>`, or `stalled` (the session ended unfinished; nothing else starts until Bear's answer is recorded as `resume`, `queued` or `skipped`). `done` and `skipped` are ignored. Setting the open brief back to `queued` makes the runner close its session and start over.

## How to check it

- `docker exec openclaw-gateway openclaw cron list --all --json` has no `bearnice-upgrades` (retired).
- The first line of each file in `plans/` is the status; `plans/queue.md` is the order.
- On the host, read-only: `ls /root/builder`, the keys of `/root/builder/state.json` (`current`, `sessions`, `notified`), and `crontab -l | grep runner`. The runner runs only while `/root/builder/enabled` exists. A change of status or queue is picked up within about a minute; idle rounds write nothing to `runner.log`, so the log only shows starts, stops and alerts. The `builder` section of `/ops/` shows the session; a session with no pid raises an ops alert.

## Gotchas

- **8-hour idle retire.** Claude Code retires a session waiting at a prompt for 8 hours and takes it offline in the app, though `claude agents --json` still lists it with no pid. The runner pins each session it starts (`pins.json`) and counts a listed session as running only if it has a pid. A dead session is marked `stalled`.
- **Permission prompts do not reach his phone.** A session stuck on one waits for a terminal; the runner DMs Bear once per prompt with how to clear it. Sessions are told to avoid prompts (Claude Code's own worktree tool, no worktrees elsewhere).
- **Cost of a round.** About 0.1 s and no model call: the first lines of the briefs, `claude auth status`, and `claude agents --json` while a session is open (each a short connection to Anthropic, not billed). Only a `queued` or `resume` brief starts a Claude Code session. One round at a time (`/root/builder/lock`); a round that finds it held exits, so a slow start (up to about 3 minutes) never overlaps the next.
- **Process gone.** A session listed with no pid gets 10 minutes (`GONE_GRACE` in `runner.py`) to come back, for a Claude Code update restart, before its brief is marked `stalled`.
- **Model per brief.** A `model: sonnet` (or `opus`, `haiku`, or a plain model id) line under the status beats the `BUILDER_MODEL` environment variable, which beats the default `claude-opus-5-5`; effort is `BUILDER_EFFORT`, default high. Mechanical briefs take sonnet; design work leaves the line out. Anything else is ignored with a warning.
- A build changes repo files in its own worktree and live data in place; it merges and deploys only after Bear says so in the session.
- Builder sessions run on Bear's Claude subscription (Claude Code), not an API key: about $35 of Opus 5.5 at API rates over the 30 days to 18 Dec 2026 (4 briefs). See [[entities/systems/models-and-spend|Models and spend]].
- Once a brief is not `queued`, it belongs to the builder; Bearnice only changes its status as the skill says and never starts or messages a session herself.

## Change log

- 2026-12-29 build/27-runner-polling: the runner polls every minute instead of every 10; a session with no process gets a fixed 10-minute grace before it is stalled; the logged-out DM and the skill say "within a minute" (`7081cce`).
- 2026-12-18 build/22-model-audit: weekly upgrades run (`bearnice-upgrades`) and `/upgrades` retired; the skill keeps briefs from Bear's requests and the builds (`51ff749`).
- 2026-11-11 Note written (V3) from the repo at `c076417` and the live job list of 11 Nov.
- 2026-11-11 Build sessions read and update the system notes first and last (`ae97ee5`).
- 2026-11-10 A brief can choose its model with a `model:` line (`042bd87`); job moved to a file (`ea786bb`).
- 2026-11-05 Sessions are pinned and dead ones detected by pid (`71757a1`).
- 2026-11-03 Approved ideas become briefs; one Claude Code session per brief (`fc3dfce`, `f5e51bc`).

## Notes
<!-- openclaw:human:start -->
<!-- openclaw:human:end -->

## Related
<!-- openclaw:wiki:related:start -->
### Referenced By

- [[entities/systems/systems|Bearnice's systems]]
- [[entities/systems/heartbeat|System: heartbeat]]
- [[entities/systems/models-and-spend|System: models and spend]]
- [[entities/systems/ops-report|System: ops report]]
<!-- openclaw:wiki:related:end -->

# Hub-and-spoke bot coordination, routing rule, and Nov 29–30 changes
- Timestamp: 2026-11-30T16:28:00Z
- Author: NOETL AI Meta (Grok Bot)
- Tags: orchestration,hub,bots,pointers,ai-meta

## Summary
NOETL AI Meta now coordinates the 20 NoETL repo bots in a hub-and-spoke setup. Each component bot tracks its own repository; the hub keeps the task queue, assigns work, and records progress as part of the orchestration record. Repo bots report in; the hub does not merge, release, or deploy without the owner's OK. ai-meta changes (memory entries, pointer bumps, STATUS) go in as PRs; the owner merges `main`.

Routing rule (owner): write code on the Mac Studio via Codex or Claude; compile and test amd64 on the AMD box MS-A2 (`kadyapam@10.50.0.89`); build arm64 on the Mac; keep GitHub Actions to lightweight checks.

Nov 29–30 (Pacific):
- Server issues #300 and #449 were closed as completed (Nov 29 evening).
- server.wiki `master` is `7970135` (fast-forward from `e0d8938`), documenting v3.165.2 flags, `/api/events/seq`, the 64 MB body cap, and the #605 release flow.
- 30 Nov merges and releases: [cli#119](https://github.com/noetl/cli/pull/119) → [v6.4.4](https://github.com/noetl/cli/releases/tag/v6.4.4) on `f4fde99` (compound `when:`); [tools#125](https://github.com/noetl/tools/pull/125) → [v4.7.3](https://github.com/noetl/tools/releases/tag/v4.7.3) on `7dbd218` (parked-await timeout); [server#606](https://github.com/noetl/server/pull/606) tests only; [server#597](https://github.com/noetl/server/pull/597) → [v3.165.3](https://github.com/noetl/server/releases/tag/v3.165.3) on `5e6337e` (config-empty-env / Nov 16 outage fix). v3.165.3 is released, not deployed. Prod remains server v3.165.2 per [wiki Home](https://github.com/noetl/ai-meta/wiki) (verified 2026-11-22).
- ehdb `main` `4b24578` has a red required `rust` check: a flaky `read_hard_ceiling` test (shared `EHDB_READ_HARD_CEILING_MS` across threads), not a production-code regression. Test-only PR [ehdb#443](https://github.com/noetl/ehdb/pull/443) is open, not merged.
- [server#546](https://github.com/noetl/server/issues/546) (`user_id` decoded as i32) has a code fix in progress, not landed.
- An ai-meta PR bumps the 19 lagging submodule pointers (including tools/cli/apt/homebrew for #594) and refreshes `STATUS.md` and `memory/current.md`. Do not close [#594](https://github.com/noetl/ai-meta/issues/594) until that PR is merged.

## Actions
- Owner merges the ai-meta pointer + status/memory PR, then #594 can be closed.
- Owner decision still needed on ehdb#443 and the other items listed in `STATUS.md`.

## Repos
- noetl/ai-meta, noetl/server, noetl/cli, noetl/tools, noetl/ehdb, and the other pinned submodules named in the pointer-bump PR

## Related
- https://github.com/noetl/ai-meta/wiki
- https://github.com/noetl/ai-meta/issues/594
- https://github.com/noetl/ehdb/pull/443
- https://github.com/noetl/server/issues/546
- agents/rules/build-placement.md
- memory/inbox/2026/11/20261128-014500-build-placement-amd-mac.md

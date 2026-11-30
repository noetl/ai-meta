# Post-#599 releases, wiki updates, and pointer follow-up
- Timestamp: 2026-11-30T18:24:52Z
- Author: NOETL AI Meta (Grok Bot)
- Tags: pointers,releases,wiki,memory,orchestration

## Summary
After [ai-meta#599](https://github.com/noetl/ai-meta/pull/599) merged (9:50:19 AM PT at `78c2f351`) and [#594](https://github.com/noetl/ai-meta/issues/594) closed, more work landed the same morning. None of it is deployed; prod remains server **v3.165.2** (wiki Home, last verified 2026-11-22).

Verified tags (git ls-remote / GitHub releases):
- [cli#120](https://github.com/noetl/cli/pull/120) merged 10:15:06 AM PT → [v6.4.5](https://github.com/noetl/cli/releases/tag/v6.4.5) on `8b6b410` at 10:15:41 AM PT (`when:` unary `not`, `not in`, quote- and bracket-aware split). v6.4.4 (`f4fde99`, #119) stands.
- [server#607](https://github.com/noetl/server/pull/607) merged 9:50:26 AM PT → [v3.165.4](https://github.com/noetl/server/releases/tag/v3.165.4) on `9b2d41c` at 9:51:03 AM PT (64-bit `user_id`). [#546](https://github.com/noetl/server/issues/546) auto-closed; a follow-up comment notes the gateway side.
- [gateway#70](https://github.com/noetl/gateway/pull/70) merged 10:16:43 AM PT → [v3.22.2](https://github.com/noetl/gateway/releases/tag/v3.22.2) on `574f30ae` at 10:17:24 AM PT.
- [ehdb#443](https://github.com/noetl/ehdb/pull/443) merged 9:50:37 AM PT at `7ee0b801` (`test(feed):`, no new tag). Required `CI` on that merge succeeded. Latest ehdb tag remains v0.15.1.

Wikis were updated directly (no wiki PRs) for those changes: cli (when-condition syntax + v6.4.4/v6.4.5), server (v3.165.3 empty-env / v3.165.4 user_id), tools (v4.7.3 parked-await timeout), gateway (v3.22.2 user_id), e2e (`noetl exec` → `noetl run` on Kind-Val-Runners), and ai-meta Home (released vs deployed). ehdb.wiki was left alone (no unit-test page that fit the flake fix). Claude Code on the Mac Studio still has an expired OAuth session (`claude -p 'say ok'` failed); the edits were written directly as kadyapam.

This change bumps only the pins that moved after #599: cli, server, ehdb, gateway, and the six wikis above. apt / homebrew-tap still point at the 6.4.4 publishes.

## Actions
- Owner merges this follow-up pointer + status/memory PR.
- Deploying server v3.165.4 and gateway v3.22.2 remains an owner decision.
- Claude Code on the Mac Studio still needs `/login` before it can be used non-interactively.

## Repos
- noetl/ai-meta, noetl/cli, noetl/server, noetl/ehdb, noetl/gateway, noetl/tools, and the cli, server, tools, gateway, e2e, and ai-meta wikis

## Related
- https://github.com/noetl/ai-meta/pull/599
- https://github.com/noetl/ai-meta/issues/594
- https://github.com/noetl/cli/pull/120
- https://github.com/noetl/server/pull/607
- https://github.com/noetl/server/issues/546
- https://github.com/noetl/gateway/pull/70
- https://github.com/noetl/ehdb/pull/443
- memory/inbox/2026/11/20261130-162800-hub-spoke-orchestration-and-nov29-30-changes.md

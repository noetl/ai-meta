# EHDB #426 hardening batch: 8 PRs, Codex round 1, AMD + kind verified
- Timestamp: 2026-12-01T08:35:00Z
- Author: NOETL AI Meta (Grok Bot)
- Tags: ehdb,security,426,consensus,kind,amd

## Summary
Owner direction t21u (Nov 30, 11:28 PM PT): Claude writes, Codex validates until consensus, then Grok consolidates, compiles, deploys to kind and tests. Owner direction t22u: update the issues, the wiki and ai-meta.

- **Tooling:**
  - Codex upgraded 0.118.0 → 0.166.0 (`codex exec` works, model gpt-5.6-sol). Its quota ran out around 11:55 PM PT and resets Dec 1, 4:29 AM PT.
  - Claude Code 2.1.282 is blocked: the OAuth session expired, and the owner must run `claude`, then `/login`.
  - Running the Codex sandbox on the Mac needs the real paths for `--add-dir`, because `~/.cargo` is a symlink: `/Volumes/X10/dev/cargo`, `/Volumes/X10/dev/caches/rustup/.rustup`, `~/.cargo-queue`.
- **Round 1** (Codex reviewer, read-only):
  - REQUEST_CHANGES on #445, #446, #449, #450 and #452.
  - APPROVE_WITH_NITS on #447 and #451; APPROVE on #448.
  - A Codex author session fixed every item. Fixes are pushed as new commits, and main d9a2256 (#421) is merged in. No force-push.
- **Consensus:** #447, #448 and #451 are agreed (Codex-only). For #445, #446, #449, #450 and #452 the fixes are pushed, but the Codex round-2 re-review and the Claude review are pending.
- **AMD** (base d9a2256): each PR passes fmt and clippy `-D warnings`. All 8 together pass `cargo test --workspace`: 1,358 passed, 0 failed.
- **Kind** (AMD box, local only): image `localhost/noetl-worker:6.11.9-ehdb426` is worker v6.11.9 with `[patch]` setting ehdb to main + the 8 PRs. It runs on sts/noetl-cmdbus-writer, deploy/noetl-worker-rust and deploy/noetl-worker-system-pool. Rollback image: `6.11.9-pb1`.
  - ehdb-selfcheck suite, system, rag and eventlog all pass.
  - tier-concurrency: no regression. Shedding right after a pod start shows up on both images (old 6 and 5; new 0, 0, 7 and 0), so it is noise, not an improvement.
  - Playbook smoke: 7/8, the same as baseline (iterator_save_test was already failing on DB credentials).
- **Findings:**
  - On main, `ehdb-reference` `torn_tail_on_the_wire` was flaky (4 of 5 runs failed on AMD); #448 fixes it.
  - With the current lock, in-repo builds need ≥1.85 (edition-2024 indexmap, hashbrown and clap), although the workspace declares 1.82.
  - Worker `tier_store.rs:714` always builds the local-reference driver, so the durable_segment flag has no effect there (#254).

## Update (Dec 1, 11:50 AM PT): Codex rounds 2–3
- Round 2 APPROVE: #445 `719826c`, #446 `b5f4529`, #450 `e9c3d2f`, #452 `8cbb64d`. All agreed are Codex-only, pending Claude, which is still logged out.
- #449: round 2 asked for changes, so **5bb0fb6** was pushed:
  - The permit is held until the stream is torn down.
  - HTTP/2 `max_concurrent_streams` and keepalives are on.
  - A loopback backpressure test fails on the old behaviour.
  - The Codex author session aborted on a "cybersecurity risk" content flag. Grok finished the test; the prompt was not rephrased to get past the flag.
  - **Round 3 is still REQUEST_CHANGES**: a client that stops reading but still answers PINGs keeps its permit. The 3-round limit is reached, so this is an owner design call (transport reset or connection teardown at the deadline).
- AMD (base d9a2256): integration of all 8 passes the full workspace, **1,359 passed, 0 failed**.
- Kind was redeployed as `localhost/noetl-worker:6.11.9-ehdb426b` (rollback `6.11.9-pb1`): worker ehdb tests 449 passed, selfchecks ok, smoke 7/8 (unchanged).
- Docs: ehdb#426 comment https://github.com/noetl/ehdb/issues/426#issuecomment-7322686638; ehdb.wiki 37974a6.

## Actions
- Claude review once the owner has done `/login`. Owner decision on the #449 transport-level teardown.
- Owner: merge decisions on #445–#452. Six cut patch releases, #451 cuts a minor (`feat:`), and #448 cuts none. Note that #450 refuses to replay a journal with a cross-tenant attach.
- Owner design calls:
  - feed-face auth
  - the Flight SQL tenant source
  - refusing overlap at register time (ai-meta#520)
  - #254: wire durable_segment into tier_store, or declare it superseded by L0
  - an MSRV CI job
- Kind still runs the `6.11.9-ehdb426` worker image. It now runs `6.11.9-ehdb426b`. Roll back with `kubectl -n noetl set image` to `6.11.9-pb1` when done.

## Repos
- noetl/ehdb, noetl/worker (kind image only, nothing committed), noetl/ai-meta

## Related
- https://github.com/noetl/ehdb/issues/426#issuecomment-7305295147
- https://github.com/noetl/ehdb/issues/254#issuecomment-7305303192
- https://github.com/noetl/ai-meta/issues/520#issuecomment-7305303672
- ehdb.wiki Sessions-Log commit dad174e
- PRs: https://github.com/noetl/ehdb/pull/445 … https://github.com/noetl/ehdb/pull/452

## Update 2026-12-01 1:20 PM PT: Claude writes / Grok validates

- New PRs for the plan items that need no design call:
  - [#453](https://github.com/noetl/ehdb/pull/453): C6 feed docs
  - [#454](https://github.com/noetl/ehdb/pull/454): C8 L0 error counters and poison-tolerant manifest lock
  - [#455](https://github.com/noetl/ehdb/pull/455): C5 hybrid score normalisation
  - [#456](https://github.com/noetl/ehdb/pull/456): C9 catalog/storage hardening, without the TableId format change
- A1/A10: the NATS T5 wording is fixed (493725a).
- Loop: Claude Code reviews and fixes; Grok validates on amd64.
  - 11 of 11 PRs reached Claude+Grok consensus: #445–#448 and #450–#456.
  - #449: the deadline teardown is still an owner design call.
- Full integration of all 12: fmt, clippy `-D warnings` and **1,375 / 0** workspace tests.
- Kind (AMD) runs 6.11.9-ehdb426c: worker ehdb tests 449/0, four self-checks ok, concurrency 400 and 396 (the misses are explicit load-shed refusals), smoke 7/8, which is unchanged.
- Details: https://github.com/noetl/ehdb/issues/426#issuecomment-7326097421
- Owner t29u: from now on Claude Code runs use Sonnet (`--model sonnet`).

- ehdb.wiki Sessions-Log: c299fe8

## Update 2026-12-01 2:05 PM PT: follow-ups (Claude Sonnet writes / Grok validates)

- [noetl/worker#412](https://github.com/noetl/worker/pull/412): the `tier-concurrency` self-check read-back is now paged. The old "0 sequences" result was the single 1,000-record scan window.
- [ehdb#457](https://github.com/noetl/ehdb/pull/457) (stacked on #455): NaN-safe cosine.
- [ehdb#458](https://github.com/noetl/ehdb/pull/458) (stacked on #453): `cargo doc --workspace -D warnings` from 80 errors to 0.
- MSRV: the declared 1.82 can't build the locked graph. The real floor is 1.85, plus 1.88 for ehdb-gossip. The owner decides whether to raise it or pin dependencies.
- All Claude (Sonnet) + Grok consensus. The 14-PR integration passes with 1,377 / 0 tests. Kind runs 6.11.9-ehdb426d, and the concurrency check now reports real numbers.
- Details: https://github.com/noetl/ehdb/issues/426

- ehdb.wiki Sessions-Log: e994546

# STATUS

Present-tense working state for the current session arc. Updated as work lands.
History lives in the [ai-meta wiki's Sessions Log](https://github.com/noetl/ai-meta/wiki/Sessions-Log);
open work lives in the [`ai-task` issue queue](https://github.com/noetl/ai-meta/issues?q=is%3Aopen+label%3Aai-task).
This file is the short answer to *"what is in flight right now."*

**Last updated:** 2026-12-05 afternoon — after [ai-meta#609](https://github.com/noetl/ai-meta/pull/609) landed on `main` (`49d5269a`, 11:45:48 AM PT) and the t75u merge-all plus follow-up releases. Pins include quantum `06b0f905`, quantum-wiki `cbc716a4`, server `34cd5b02` (GitHub **v4.2.0**), cli `582b329c` (GitHub **v9.1.1**, after [#139](https://github.com/noetl/cli/pull/139) and [#138](https://github.com/noetl/cli/pull/138)), worker `6413662a` (**v7.0.1**), tools `6c68a10e` (**v6.1.0**), gui `92542560` (**v1.12.4**), ops `eb4cb0c6`, e2e `9cc5dda7`, apt `31d701bb` and homebrew-tap `e63d2572` (both noetl **9.1.0**; cli is already **v9.1.1**), signal-mesh `82ba1aad` and signal-mesh-wiki `4f086ee7`, catalog `756f3c6b` (GitHub **v1.0.1**), ehgraph `a1f97f1c`, ehdb `14cc7b85` (GitHub **v0.16.0**), gateway `88e3540c` (GitHub **v3.23.0**), docs `0477d792`. Last pod-verified prod versions are still the 2026-11-22 wiki Home read (server **v3.165.2**). Newer GitHub tags and the ops ledger are not a pod-verified prod deploy. The book bot's claim that prod `GATEWAY_AUTH_BYPASS` was unset, with no GKE deploys, was not independently re-checked here.

## 2026-12-04 late — pin bumps after #605

[#605](https://github.com/noetl/ai-meta/pull/605) is on `main` (`90633cb0`, owner-merged 8:02:59 PM PT). This change fast-forwards every submodule or wiki whose tracked branch moved (all ancestry-checked):

- `repos/quantum` `0fa6ec3b` → `6710670d` (current `main`; squash-merges [quantum#48](https://github.com/noetl/quantum/pull/48) 11:19:43 PM PT, [#49](https://github.com/noetl/quantum/pull/49) 11:31:07 PM PT, [#50](https://github.com/noetl/quantum/pull/50) 11:46:06 PM PT).
- `repos/quantum-wiki` `b46daae1` → `613ec144` (current `master`; "Sync wiki from docs/wiki @ 6710670 (PRs #48, #49, #50)", 11:46:38 PM PT).
- `repos/server` `1c916f03` → `5d1cd6fd` (current `main`; [server#614](https://github.com/noetl/server/pull/614), GitHub tag [v4.1.3](https://github.com/noetl/server/releases/tag/v4.1.3), crate noetl-orchestrate-core **0.2.1**). Also carries #613 (**v4.1.1**, crate 0.2.0) and #616 (**v4.1.2**).
- `repos/cli` `120a1b89` → `bedcbb13` (current `main`; `chore(release)` **v8.0.1** after [cli#126](https://github.com/noetl/cli/pull/126), which re-lands the then-list fix on `main` and closes the #125-not-on-main gap). Also carries #122, #123, #128 and **v8.0.0**.
- `repos/worker` `e2d23f5f` → `00f4ed47` ([worker#414](https://github.com/noetl/worker/pull/414), GitHub tag [v7.0.0](https://github.com/noetl/worker/releases/tag/v7.0.0)).
- `repos/tools` `7dbd2181` → `c4c20676` (current `main`; [tools#128](https://github.com/noetl/tools/pull/128), GitHub tags **v6.0.0**–[v6.0.2](https://github.com/noetl/tools/releases/tag/v6.0.2)).
- `repos/gui` `36b103fa` → `92542560` (`chore(release)` [v1.12.4](https://github.com/noetl/gui/releases/tag/v1.12.4); also #51/#52 and v1.12.3).
- `repos/ops` `199fa756` → `af6546a5` (current `main`; [ops#411](https://github.com/noetl/ops/pull/411)). Also carries #406–#410, #412–#414.
- `repos/e2e` `ad8563c3` → `9cc5dda7` ([e2e#97](https://github.com/noetl/e2e/pull/97); also #96 and #98).
- `repos/apt` `01e29f28` → `88d05a48` (noetl **8.0.1**) and `repos/homebrew-tap` `4ef7474d` → `32610b48` (noetl **8.0.1**).
- `repos/signal-mesh` `b41afd63` → `82ba1aad` ([signal-mesh#15](https://github.com/noetl/signal-mesh/pull/15), 7:07:17 PM PT) and `repos/signal-mesh-wiki` `3580935a` → `4f086ee7` (7:06:00 PM PT).

`noetl.io` is not an ai-meta submodule; git `main` is still `a078cdcb` (#10). The book bot's Cloudflare Pages deploy `2b30ab4b` (rollback `90543ac4`) is not a git commit on that repo. Owner merges. AGENTS.md is not changed.

After this PR was opened, [catalog#29](https://github.com/noetl/catalog/pull/29), [#30](https://github.com/noetl/catalog/pull/30) and [#31](https://github.com/noetl/catalog/pull/31) landed on catalog `main`. A follow-up commit fast-forwards `repos/catalog` `473b2d55` → `957d4f8a` (current `main`, the #31 merge, 12:02:24 AM PT Dec 5). There is no catalog wiki submodule. [catalog#28](https://github.com/noetl/catalog/pull/28) is still open; rust and image checks are green on `957d4f8a`, but semantic-release failed again (run [47497040491](https://github.com/noetl/catalog/actions/runs/47497040491), GH006: protected `main` requires the `rust` check — the same class of failure #28 is meant to fix).

A later follow-up fast-forwards `repos/quantum` `6710670d` → `f0f8fb51` (current `main`; squash-merge of [quantum#51](https://github.com/noetl/quantum/pull/51), 1:14:15 AM PT Dec 5, docs wording plus Kaggle submission 3) and `repos/quantum-wiki` `613ec144` → `c69ed019` ("Sync wiki from docs/wiki @ f0f8fb5 (PR #51)", 1:14:29 AM PT). Both are ancestry-checked fast-forwards.

Another follow-up fast-forwards `repos/quantum` `f0f8fb51` → `0f98616e` (current `main`; squash-merge of [quantum#52](https://github.com/noetl/quantum/pull/52), 1:19:53 AM PT Dec 5, optional GPU fit engine). `repos/quantum-wiki` is unchanged at `c69ed019`.

A further follow-up fast-forwards `repos/quantum` `0f98616e` → `4eb05c69` (current `main`; squash-merge of [quantum#53](https://github.com/noetl/quantum/pull/53), 2:05:21 AM PT Dec 5, dqi round 5) and `repos/quantum-wiki` `c69ed019` → `098b3fa6` ("Sync wiki from docs/wiki @ 4eb05c6 (PR #53)", 2:05:55 AM PT). The wiki had already moved, so it is included. Both are ancestry-checked fast-forwards.

A further follow-up fast-forwards `repos/quantum` `4eb05c69` → `fca75aa8` (current `main`; squash-merge of [quantum#54](https://github.com/noetl/quantum/pull/54), 3:24:39 AM PT Dec 5, docs recording Kaggle submission 4) and `repos/quantum-wiki` `098b3fa6` → `7c717bf2` ("Sync wiki from docs/wiki @ fca75aa (PR #54)", 3:24:54 AM PT). Both are ancestry-checked fast-forwards.

A further follow-up fast-forwards `repos/quantum` `fca75aa8` → `fa23328a` (current `main`; squash-merges of [quantum#56](https://github.com/noetl/quantum/pull/56) at 6:18:09 AM PT then [quantum#55](https://github.com/noetl/quantum/pull/55) at 6:38:02 AM PT Dec 5) and `repos/quantum-wiki` `7c717bf2` → `0ea6aaa0` ("Sync wiki from docs/wiki @ fa23328 (PRs #56, #55)", 6:38:20 AM PT). Both are ancestry-checked fast-forwards.

A further follow-up fast-forwards `repos/quantum` `fa23328a` → `c0276695` (current `main`; squash-merges of [quantum#57](https://github.com/noetl/quantum/pull/57) at 7:46:37 AM PT then [quantum#58](https://github.com/noetl/quantum/pull/58) at 8:07:54 AM PT Dec 5) and `repos/quantum-wiki` `0ea6aaa0` → `9b3bd3c3` (wiki syncs @ `457a753` / #57, 7:47:16 AM PT, then @ main / #58, 8:08:02 AM PT). Both are ancestry-checked fast-forwards.




## 2026-12-05 morning — pin bumps after #606

[#606](https://github.com/noetl/ai-meta/pull/606) is on `main` (`75def98a`, owner-merged 8:51:39 AM PT Dec 5). This change fast-forwards every submodule or wiki whose tracked branch moved (all ancestry-checked):

- `repos/quantum` `c0276695` → `cc8df6b0` (current `main`; squash-merge of [quantum#59](https://github.com/noetl/quantum/pull/59), 9:15:39 AM PT, submission-6 docs).
- `repos/quantum-wiki` `9b3bd3c3` → `faa5c7ed` (current `master`; "Sync wiki from docs/wiki @ main (PR #59)", 9:15:47 AM PT).
- `repos/catalog` `957d4f8a` → `e0702575` (current `main`; merge of [catalog#28](https://github.com/noetl/catalog/pull/28), 9:00:13 AM PT). GitHub Release **v1.0.0** and tag `v1.0.0` point at this same commit; there is no later release commit on `main`.
- `repos/ehgraph` `c3fa62f4` → `e7098361` (current `main`; merge of [ehgraph#25](https://github.com/noetl/ehgraph/pull/25) as `8fc66260` at 8:59:51 AM PT, then [ehgraph#26](https://github.com/noetl/ehgraph/pull/26) as `e7098361` at 9:01:48 AM PT). `repos/ehgraph-wiki` is unchanged.
- `repos/cli` `bedcbb13` → `571b264b` (current `main`; squash-merge of [cli#127](https://github.com/noetl/cli/pull/127) `82158389` at 8:52:56 AM PT, then `chore(release)` **v9.0.0**).
- `repos/apt` `88d05a48` → `a7116c84` (current `main`; "noetl 9.0.0", 9:14:46 AM PT).
- `repos/homebrew-tap` `32610b48` → `8f23419b` (current `main`; "noetl 9.0.0", 9:11:19 AM PT).

Server, worker, tools, gui, ops, e2e, docs, book, gateway, and the other wikis did not move.

## 2026-12-05 midday — pin bumps after #607

[#607](https://github.com/noetl/ai-meta/pull/607) is on `main` (`91cd38e4`, owner-merged 10:09:09 AM PT Dec 5). This change fast-forwards every submodule or wiki whose tracked branch moved (all ancestry-checked):

- `repos/quantum` `cc8df6b0` → `06b0f905` (current `main`; squash-merges of [quantum#60](https://github.com/noetl/quantum/pull/60) at 10:17:09 AM PT, docs-only R14 dfthcsos, then [quantum#61](https://github.com/noetl/quantum/pull/61) at 11:12:45 AM PT, submission-7 docs).
- `repos/quantum-wiki` `faa5c7ed` → `cbc716a4` (current `master`; wiki syncs @ main / #60 at 10:17:16 AM PT, then @ `06b0f90` / #61 at 11:12:54 AM PT).
- `repos/ops` `af6546a5` → `79811ad1` (current `main`; merge of [ops#415](https://github.com/noetl/ops/pull/415) at 10:09:15 AM PT).

Server, cli, worker, tools, gui, e2e, apt, homebrew-tap, catalog, ehgraph, docs, book, gateway, and the other wikis did not move.

## 2026-12-05 afternoon — pin bumps after #608

[#608](https://github.com/noetl/ai-meta/pull/608) is on `main` (`931ee25b`, owner-merged 11:37:18 AM PT Dec 5, t66u). This change fast-forwards every submodule or wiki whose tracked branch moved (all ancestry-checked):

- `repos/ehgraph` `e7098361` → `45663cd5` (current `main`; merge of [ehgraph#27](https://github.com/noetl/ehgraph/pull/27) at 11:29:22 AM PT, digest pin of the ehgraph image). `repos/ehgraph-wiki` is unchanged.

No other submodule or wiki tip had moved.

## 2026-12-05 afternoon — pin bumps after #609 / merge-all

[#609](https://github.com/noetl/ai-meta/pull/609) is on `main` (`49d5269a`, owner-merged 11:45:48 AM PT Dec 5). After the owner's "Merge all PRs" (t75u) and the follow-up release commits, this change fast-forwards every submodule or wiki whose tracked branch moved (all ancestry-checked):

- `repos/server` `5d1cd6fd` → `34cd5b02` (current `main` and GitHub **v4.2.0**; merges of [server#624](https://github.com/noetl/server/pull/624)–[#627](https://github.com/noetl/server/pull/627)). release-server run [47563035338](https://github.com/noetl/server/actions/runs/47563035338) succeeded.
- `repos/cli` `571b264b` → `582b329c` (current `main` and GitHub **v9.1.1**; [cli#106](https://github.com/noetl/cli/pull/106), [#135](https://github.com/noetl/cli/pull/135)–[#137](https://github.com/noetl/cli/pull/137), `chore(release)` **v9.1.0** at `0815f1f4`, [cli#139](https://github.com/noetl/cli/pull/139), [cli#138](https://github.com/noetl/cli/pull/138) at 12:22:07 PM PT, then `chore(release)` **v9.1.1**). Semantic Release run [47563007048](https://github.com/noetl/cli/actions/runs/47563007048) succeeded for 9.1.0.
- `repos/ehdb` `d9a22561` → `14cc7b85` (current `main` and GitHub **v0.16.0**; merges of [ehdb#445](https://github.com/noetl/ehdb/pull/445)–[#455](https://github.com/noetl/ehdb/pull/455)). Semantic Release runs [47563018825](https://github.com/noetl/ehdb/actions/runs/47563018825) and [47563031507](https://github.com/noetl/ehdb/actions/runs/47563031507) succeeded.
- `repos/catalog` `e0702575` → `756f3c6b` (current `main` and GitHub **v1.0.1**; merge of [catalog#32](https://github.com/noetl/catalog/pull/32)). CI run [47562962309](https://github.com/noetl/catalog/actions/runs/47562962309) succeeded.
- `repos/gateway` `574f30ae` → `88e3540c` (current `main` and GitHub **v3.23.0**; merge of [gateway#69](https://github.com/noetl/gateway/pull/69) then `chore(release)`). test run [47562873895](https://github.com/noetl/gateway/actions/runs/47562873895) succeeded.
- `repos/ehgraph` `45663cd5` → `a1f97f1c` (current `main`; merge of [ehgraph#28](https://github.com/noetl/ehgraph/pull/28)). CI run [47562978224](https://github.com/noetl/ehgraph/actions/runs/47562978224) succeeded.
- `repos/ops` `79811ad1` → `eb4cb0c6` (current `main`; merge of [ops#395](https://github.com/noetl/ops/pull/395)).
- `repos/docs` `452dff62` → `0477d792` (current `main`; merge of [docs#223](https://github.com/noetl/docs/pull/223) then [docs#236](https://github.com/noetl/docs/pull/236) at 12:21:18 PM PT).
- `repos/tools` `c4c20676` → `6c68a10e` (current `main` and GitHub **v6.1.0**; merge of [tools#124](https://github.com/noetl/tools/pull/124) at 12:17:23 PM PT).
- `repos/worker` `00f4ed47` → `6413662a` (current `main` and GitHub **v7.0.1**; merge of [worker#412](https://github.com/noetl/worker/pull/412) at 12:10:07 PM PT).
- `repos/homebrew-tap` `8f23419b` → `e63d2572` (current `main`; "noetl 9.1.0", 12:17:18 PM PT).
- `repos/apt` `a7116c84` → `31d701bb` (current `main`; "noetl 9.1.0", 12:21:08 PM PT). Neither packaging repo has a 9.1.1 commit yet.
- `repos/noetl.ai` `e5ce32ce` → `8cacdfe6` (current `main`; merges of [noetl.ai#11](https://github.com/noetl/noetl.ai/pull/11) and [#12](https://github.com/noetl/noetl.ai/pull/12)).

Quantum, book, e2e, gui, signal-mesh, travel, and the other wikis did not move.

## 2026-12-04 evening — pin bumps after #604

[#604](https://github.com/noetl/ai-meta/pull/604) is on `main` (`bdcae1e2`, owner-merged 6:59:42 PM PT). Owner “All merged. Go” at 7:01 PM PT (pt49u) covered [quantum#47](https://github.com/noetl/quantum/pull/47), [server#612](https://github.com/noetl/server/pull/612), [cli#124](https://github.com/noetl/cli/pull/124), [cli#125](https://github.com/noetl/cli/pull/125), and [noetl.io#10](https://github.com/noetl/noetl.io/pull/10). This change fast-forwards only the pins that moved (all ancestry-checked):

- `repos/quantum` `806d75f0` → `0fa6ec3b` (current `main`; [quantum#47](https://github.com/noetl/quantum/pull/47) merge, 7:01:33 PM PT).
- `repos/quantum-wiki` `a07a02f1` → `b46daae1` (current `master`; "Sync wiki from docs/wiki @ 0fa6ec3 (PR #47)", 7:02:40 PM PT).
- `repos/server` `748c64d6` → `1c916f03` (current `main`; [server#612](https://github.com/noetl/server/pull/612) merge, 7:01:01 PM PT; GitHub tag [v3.166.0](https://github.com/noetl/server/releases/tag/v3.166.0) is on this SHA, not a pod-verified prod deploy).
- `repos/cli` `24bdbe33` → `120a1b89` (current `main`; [cli#124](https://github.com/noetl/cli/pull/124) merge `81d70f3a` at 7:01:07 PM PT, then `chore(release)` **v6.4.6** at 7:01:35 PM PT). **[cli#125](https://github.com/noetl/cli/pull/125) is not on `main`:** it was merged at 7:01:15 PM PT (`073c8050`) with base `fix/local-dialect-loud-ignores` (`d9cdf516`, the #124 branch), not `main`. Current `main` does not contain that merge.
- `repos/ehgraph` `f200516d` → `c3fa62f4` (current `main`; [ehgraph#24](https://github.com/noetl/ehgraph/pull/24) squash/merge, 7:03:06 PM PT). Moved since #604; included because it is a fast-forward.

`noetl.io` is not an ai-meta submodule; [noetl.io#10](https://github.com/noetl/noetl.io/pull/10) merged 7:01:22 PM PT at `a078cdcb` (current noetl.io `main`) and is logged only. apt and homebrew-tap are still in sync at the 6.4.5 tips and are not bumped. Owner merges. AGENTS.md is not changed.


## 2026-12-04 afternoon — pin bumps after #603

[#603](https://github.com/noetl/ai-meta/pull/603) is on `main` (`8430d804`, owner-merged 10:43:42 AM PT). This change fast-forwards only the pins that moved since then (all ancestry-checked):

- `repos/quantum` `617a6e7f` → `806d75f0` (current `main`; squash-merges [quantum#44](https://github.com/noetl/quantum/pull/44) 2:32:06 PM PT, [#45](https://github.com/noetl/quantum/pull/45) 2:39:00 PM PT, [#46](https://github.com/noetl/quantum/pull/46) 2:44:53 PM PT).
- `repos/quantum-wiki` `c3f4e29c` → `a07a02f1` (current `master`; "Sync wiki from docs/wiki @ 806d75f (PRs #44, #45, #46)", 3:14:59 PM PT).
- `repos/docs` `51c7ca36` → `452dff62` (current `main`; [docs#224](https://github.com/noetl/docs/pull/224)–[#235](https://github.com/noetl/docs/pull/235) merged 2:31–2:37 PM PT; tip is the #235 merge).
- `repos/book` `2746b3df` → `c75f595c` (current `main`; [book#118](https://github.com/noetl/book/pull/118), [#120](https://github.com/noetl/book/pull/120), [#121](https://github.com/noetl/book/pull/121), [#119](https://github.com/noetl/book/pull/119); tip is the #119 merge, 2:38:21 PM PT).
- `repos/ops` `7695b1b1` → `199fa756` (current `main`; [ops#405](https://github.com/noetl/ops/pull/405) record-only STS pin, 5:13:49 PM PT).

Checked and left unchanged (already in sync with the tracked branch): `repos/doctor` `52041d10` and `repos/noetl-doctor-wiki` `d508d4ea`; `repos/gateway` `574f30ae` (= tag **v3.22.2** / current `main`, not the stale v3.19.0 pin some reports still cite); `repos/ehgraph` `f200516`; `repos/signal-mesh` `b41afd63` and `repos/signal-mesh-wiki` `3580935a`; `repos/noetl.ai` `e5ce32ce`. `noetl.io` is not an ai-meta submodule. The doctor tag **v0.1.3** is `2408f015`, which is not the same SHA as doctor `main`. Owner merges. AGENTS.md is not changed.


## 2026-12-04 — quantum pin after #43

[#600](https://github.com/noetl/ai-meta/pull/600) and [#601](https://github.com/noetl/ai-meta/pull/601) are on `main` (`6228230b`). [quantum#43](https://github.com/noetl/quantum/pull/43) squash-merged at `617a6e7f` (10:34:09 AM PT). This change fast-forwards only:

- `repos/quantum` `02a8dade` → `617a6e7f` (current `main`, the #43 merge).
- `repos/quantum-wiki` `022120f` → `c3f4e29c` (current `master`; "Sync wiki from docs/wiki @ 617a6e7 (PR #43)", 10:37:00 AM PT; Status and Roadmap, geomean 3.5040x).

No other submodule pins are changed. Other pins were in sync at open time; `repos/noetl.ai` stays at `e5ce32ce` (in sync with main). `noetl.io` is not an ai-meta submodule. Owner merges. AGENTS.md is not changed.

## 2026-12-04 — pointer bumps after #602

All of these are fast-forwards of pins that moved after #600 was opened (and after #602 registered quantum). Owner merges. AGENTS.md is not changed.

- `repos/quantum` `7b55299` → `02a8dade` (current `main`, 2026-12-04 8:50 AM PT). Newer than the Q43 floor `9b4142fd` (#41); the tip is [quantum#42](https://github.com/noetl/quantum/pull/42) (invsqrt local 11.075x). Also carries #38–#41.
- `repos/quantum-wiki` `940e87a` → `022120f` (current `master`; synced through #41 / `9b4142f`).
- `repos/book` `2777082` → `2746b3df` (18 commits, through [book#117](https://github.com/noetl/book/pull/117)).
- `repos/docs` `536d612` → `51c7ca36` ([docs#220](https://github.com/noetl/docs/pull/220) book nav link).
- `repos/noetl.ai` `4ef8f26` → `e5ce32ce` ([noetl.ai#10](https://github.com/noetl/noetl.ai/pull/10) book nav link).
- Also drifted since #600: `repos/cli` `8b6b410` (v6.4.5) → `24bdbe33` ([cli#121](https://github.com/noetl/cli/pull/121), Apache-2.0 metadata, no new tag); `repos/server` `9b2d41c` (v3.165.4) → `748c64d6` ([server#608](https://github.com/noetl/server/pull/608) / [v3.165.5](https://github.com/noetl/server/releases/tag/v3.165.5)); `repos/worker` `c8c6a73` → `e2d23f5f` ([worker#411](https://github.com/noetl/worker/pull/411) / [v6.19.2](https://github.com/noetl/worker/releases/tag/v6.19.2)); `repos/ehdb` `7ee0b801` → `d9a22561` ([ehdb#421](https://github.com/noetl/ehdb/pull/421) bench, still no tag past v0.15.1); `repos/ehdb-wiki` `e52e893` → `e994546f`; `repos/ops` `213bccc` → `7695b1b1` (prod ledger + runbooks); `repos/noetl-ops-wiki` `0c0bfb54` → `facd90df`; `repos/apt` `66ba67be` → `01e29f28` and `repos/homebrew-tap` `4b0bc632` → `4ef7474d` (both noetl 6.4.5).

## 2026-12-02 — register noetl/quantum

[noetl/quantum](https://github.com/noetl/quantum) is under `ai-meta/repos/` as of [#602](https://github.com/noetl/ai-meta/pull/602):

- `repos/quantum` — SSH remote `git@github.com:noetl/quantum.git`, gitlink pinned at merge to `7b55299` (2026-12-02 7:45 PM PT; noetl/quantum#34, #35, #33, #36 and #37). Combined score stays labeled unconfirmed (owner t37s1).
- `repos/quantum-wiki` — SSH remote `git@github.com:noetl/quantum.wiki.git`, `branch = master`, gitlink pinned at merge to `940e87a` (master had not moved then).

It is the NoETL entry for the Kaggle competition [Google Verifiable Quantum Circuit Compilation](https://www.kaggle.com/competitions/google-verifiable-quantum-circuit-compilation).

## 2026-11-30 — releases, pointer bump, hub

Source for **deployed** prod versions: [ai-meta wiki Home](https://github.com/noetl/ai-meta/wiki), last verified against prod on 2026-11-22. Do not treat a newer GitHub release as running in prod until wiki Home (or a fresh prod read) says so.

### Deployed vs released

| component | deployed (prod) | latest released | notes |
| :-- | :-- | :-- | :-- |
| server | **v3.165.2** (digest `3d5e6959`, pod started 2026-11-19 12:39Z; last pod-verified 2026-11-22) | **v3.165.5** (tag on `748c64d`, [server#608](https://github.com/noetl/server/pull/608), 2026-11-30 4:34 PM PT) | v3.165.3/v3.165.4 as in the 2026-11-30 section. The ops ledger (`7695b1b`) records a prod roll of v3.165.5; that roll was not re-checked against serving pods in this change. |
| EHDB library (in the server) | **v0.15.1** | v0.15.1 | Unchanged in the server pin. ehdb `main` is now `d9a22561` (includes [ehdb#443](https://github.com/noetl/ehdb/pull/443) and [ehdb#421](https://github.com/noetl/ehdb/pull/421); `test:`/`bench:`, no tag past v0.15.1). |
| workers | cmdbus-writer + system ×2 **v6.11.9** `f866f614`; user pool **v6.19.0** `0bdd9a47`; auth pool **v6.18.0** `e5b1d72c` (wiki Home, 2026-11-22) | tag **v6.19.2** on `e2d23f5` ([worker#411](https://github.com/noetl/worker/pull/411), 2026-11-30 2:56 PM PT) | The ops ledger records a prod roll of 6.19.2; not re-checked against pods here. Previous tag v6.19.1. |
| ehgraph | embedded in the server at git **`f200516`** (crate 0.1.0, untagged) | same SHA is current `noetl/ehgraph` `main` | |
| cli | (not re-verified against prod this cycle) | **v6.4.5** on `8b6b410`, 10:15:41 AM PT; `main` is `24bdbe33` ([cli#121](https://github.com/noetl/cli/pull/121), chore, no new tag) | [cli#120](https://github.com/noetl/cli/pull/120). apt `01e29f28` and homebrew-tap `4ef7474d` publish noetl 6.4.5. |
| tools | (not re-verified against prod this cycle) | **v4.7.3** on `7dbd218`, 7:53:04 AM PT | [tools#125](https://github.com/noetl/tools/pull/125). Unchanged since [#599](https://github.com/noetl/ai-meta/pull/599). |
| gateway | (not re-verified this cycle) | **v3.22.2** on `574f30ae`, 10:17:24 AM PT | [gateway#70](https://github.com/noetl/gateway/pull/70): 64-bit `user_id`, matching server#607 / #546. Previous tag v3.22.1 `4f28453`. **Not deployed.** |

### Today's merges (30 Nov 2026, PT)

- **cli#119** squash-merged 7:52:24 AM PT; [cli#112](https://github.com/noetl/cli/issues/112) auto-closed. Compound `when:` `and`/`or` no longer fires when false.
- **tools#125** squash-merged 7:52:38 AM PT; [tools#122](https://github.com/noetl/tools/issues/122) auto-closed. Step timeout is honored on a parked await.
- **server#606** squash-merged 8:02:25 AM PT at `b2d6dd9` (`test:` prefix, no version bump; tests for #449).
- **server#597** brought up to date with a merge commit of `main` (no rebase / force-push), then squash-merged 8:10:01 AM PT at `5e6337e`. Cuts **v3.165.3**.
- Overnight on Nov 29: server [#300](https://github.com/noetl/server/issues/300) and [#449](https://github.com/noetl/server/issues/449) closed as completed.
- **ai-meta#599** merged 9:50:19 AM PT at `78c2f351`. [ai-meta#594](https://github.com/noetl/ai-meta/issues/594) closed 9:50:21 AM PT.
- **server#607** squash-merged 9:50:26 AM PT at `9b2d41c`. [server#546](https://github.com/noetl/server/issues/546) auto-closed. Cuts **v3.165.4**.
- **ehdb#443** squash-merged 9:50:37 AM PT at `7ee0b801` (`test(feed):`, no new tag). `CI` on that merge succeeded.
- **cli#120** squash-merged 10:15:06 AM PT at `e0da89f`. Cuts **v6.4.5** (tag on `8b6b410`, 10:15:41 AM PT). Follow-up to #119; no additional issue to close.
- **gateway#70** squash-merged 10:16:43 AM PT at `a867577`. Cuts **v3.22.2** (tag on `574f30ae`, 10:17:24 AM PT). Gateway side of #546.

### Pointer bumps after #599

[#599](https://github.com/noetl/ai-meta/pull/599) is on `main`. The first #600 commit bumped the pins that had moved right after that merge (cli v6.4.5, server v3.165.4, ehdb `7ee0b801`, gateway v3.22.2, and the 2026-11-30 wiki heads). After merging #602 from `main`, a second commit fast-forwards the pins that drifted later (see the 2026-12-04 section above). Owner merges `main`. AGENTS.md is not changed.

### ehdb CI

[ehdb#443](https://github.com/noetl/ehdb/pull/443) landed. The required `CI` check on ehdb `main` `7ee0b801` succeeded (run 46477789624). `main` is now `d9a22561`. Latest tag remains v0.15.1.

### Open owner decisions

- Merge this follow-up ai-meta pointer + status/memory PR.
- Confirm current prod versions (last pod-verified server v3.165.2 on 2026-11-22; ops ledger later records v3.165.5 and worker 6.19.2). Gateway v3.22.2 remains a separate deploy question.
- Whether to make the server `test` check required on `main`.
- server [#434](https://github.com/noetl/server/issues/434) and [#203](https://github.com/noetl/server/issues/203).
- cli license mismatch: landed as [cli#121](https://github.com/noetl/cli/pull/121) (`24bdbe33`, 2026-11-30 1:34 PM PT, `chore:`, no new tag).
- [cli#106](https://github.com/noetl/cli/pull/106) (instance enroll/push): rebase and review; pairs with server #567–#569; would cut cli 6.5.0; security gaps noted (no TLS on the push listener, early-return bearer compare, `--token` in shell history).
- [tools#124](https://github.com/noetl/tools/pull/124) and [tools#115](https://github.com/noetl/tools/pull/115) need rebase; do not close them.
- [gateway#69](https://github.com/noetl/gateway/pull/69) (Stripe ingress, CI green, no reviews) and [gateway#66](https://github.com/noetl/gateway/pull/66) (conflicts with `main`).
- Close [travel#185](https://github.com/noetl/travel/issues/185) (already fixed by travel#188).
- Held from Root triage: worker#316, worker#408, noetl#84, catalog PR #28, travel PR #190, ops PR #395.

### Hub and routing

NOETL AI Meta coordinates the 20 repo bots (hub-and-spoke); the hub keeps the task queue. Routing: code on the Mac Studio via Codex/Claude; amd64 compile and test on the AMD box MS-A2 (`kadyapam@10.50.0.89`); arm64 on the Mac; GitHub Actions for lightweight checks only.

## ✅ 2026-11-13 — prod server v3.156.2 → v3.161.2 (cancel fixes)

> Historical. Prod has since moved on; the current deployed server is **v3.165.2** per wiki Home (verified 2026-11-22), not v3.161.2. See the 2026-11-30 section above.

| | |
| :-- | :-- |
| running | **v3.161.2** `server-rust@sha256:e4e49e787baf3927cd7ff7cfa17721f135bd7efef2e985c4838c648faea39cfd`, since 02:50:48Z, 1/1, restarts 0 |
| rollback pin | **v3.156.2** `server-rust@sha256:1433c32191277c66eae87ccf88b9e708d6c98cf38420f0f14f2b3b620efcec44` |
| fixes | [server#581](https://github.com/noetl/server/pull/581): the claim is refused once the execution is cancelled. [#583](https://github.com/noetl/server/pull/583): the status lookup and orphan sweep read every cancel spelling. All three read one shared `CANCELLED_EVENT_TYPES` list. |
| also carried | v3.157–v3.161 catalog features (CAS/pinning, discovery, hot reload, `db://`/`ehdb://`, cross-instance). **All flags unset on prod; no schema change in the range.** |
| smoke before → after | e2e 7/7 COMPLETED → 7/7 COMPLETED. **Cancel path in prod:** `409 Command already claimed by …` (not refused as cancelled) → `409 Execution has been cancelled`, with no probe claim written |
| manifest | [ops#380](https://github.com/noetl/ops/pull/380) pins the live digest. It had named `7c0b999d`, so a re-apply would have rolled prod back. The ledger gains v3.156.2 + v3.161.2. |

Rollback: `kubectl -n noetl set image sts/noetl-server-rust-embedded noetl-server=us-central1-docker.pkg.dev/shastaratech-noetl-prod/noetl/server-rust@sha256:1433c32191277c66eae87ccf88b9e708d6c98cf38420f0f14f2b3b620efcec44`

Open from this roll:
- **Smoke test data is still on prod.** 16 catalog entries: `prod-e2e-583-{pre,post}-*` and two `prod-smoke-583-*/cancel_probe`. Archiving them needs the internal API token; the executions can't be removed without deleting event-log rows.
- **Kind validation was skipped** (the kind rust worker was crash-looping; the cluster is shared). A prod before/after smoke was run instead.
- **`slow statement` WARN every ~5 s:** a filtered execution-list query at ~3.9 s. The code is unchanged in the range; the pre-roll rate isn't confirmed.
- **Coroutines:** the RFC is accepted (leaf units, [#554](https://github.com/noetl/ai-meta/pull/554)). Stage 1 is a **draft**, [server#582](https://github.com/noetl/server/pull/582), not to be merged before review.

## 🟢 MONITORING — no agent-actionable work remains

As of 2026-10-05 the autonomous queue is empty. This is not "nothing is open"; it is
**nothing is open that an agent should take**. Measured before saying so:

| check | result |
| :-- | :-- |
| latest completed run **per workflow** on all 16 default branches | **0 currently failing** |
| `noetl/server` v3.123.0 release | 7 of 7 jobs success, amd64 + arm64 + manifest, AR `latest,v3.123.0` |
| `drift-audit.sh` checks touched this session | `env-docs` OK · `inert-tests` OK (566 first-party files) · `schema-copies` identical at the recorded pointers · `pinned-sets` 3 registrations present on `main` |
| scheduled wiki sweep | green, 15 of 15 wikis, 243 md files |

⚠ Two cautions on those numbers, both earned today. The per-workflow sweep still lists
dead Dependabot update-ids as "failing" forever, because each update gets its own
workflow name and its last run is permanently that failure — `noetl/noetl`'s four are
all from **before** `dependabot.yml` was removed. And `drift-audit.sh` reads the
**working tree**: in the primary checkout 22 of 33 submodule trees differ from their
pointers, so two checks read as regressions when they were not. That is now the first
thing the audit prints.

### What is open, and why an agent should not take it

- [#410](https://github.com/noetl/ai-meta/issues/410) — apply the fixed `PodMonitoring`.
  **The owner's call**: it resumes a 25-day-dark scrape and can satisfy a paging
  condition on the first scrape. The manifest is merged and the diff pre-verified.
- **Rolling v3.123.0 to prod** — the owner's call. The image exists; nothing deploys
  automatically.
- [#422](https://github.com/noetl/ai-meta/issues/422) — the reader shipped. The `/metrics`
  gauge would be **invisible until #410 lands**, and replay/discard needs a payload-scrub
  design, not an endpoint.
- [#406](https://github.com/noetl/ai-meta/issues/406) — an accepted upstream wait.
  `quick-xml` needs a crypto-backend decision; `rsa` has no patched release. **3 is the
  expected RustSec reading**, not a regression.
- [#234](https://github.com/noetl/ai-meta/issues/234) — **do not sweep.** One remaining
  reference is a working dependency: the travel Maps secret exists only in the old
  project.
- [#235](https://github.com/noetl/ai-meta/issues/235) — the disposition of a frozen column
  is an owner decision.
- [#380](https://github.com/noetl/ai-meta/issues/380) — blocked on noetl/docs#188 merging.

## 🟢 PROD: the chain-store gates are ARMED — disarmed 18:36Z, RE-ARMED 19:23Z on evidence

**Net state = the original baseline.** `NOETL_CHAIN_POPULATE=true`,
`NOETL_CHAIN_ADVANCE=true`, `NOETL_CHAIN_SOURCE=chain`; env **67**; generation **56**;
revision `7c97b8df`; image **unchanged** throughout at `49eb47fc` (v3.123.2).
ops#323 restores the as-built (ops#322 was the disarm).

⚠ **Two prod rolls happened, and the second was mine to own.** I disarmed at 18:36:35Z under
an explicit approval, then the decision rule became *"disarm only if it is blocking
progress."* Applying that test gave **NO**, so the prescribed state was armed, and I restored
it at 19:23:33Z. Both rolls were env-only, image never moved, and the only collateral was
**exactly 2 heartbeat-failure WARNs per worker — one per roll — each self-healed on the next
beat**.

### The "is it blocking?" test, leg by leg

| leg | finding |
| :-- | :-- |
| the mechanism that made arming unsafe | **[#362](https://github.com/noetl/ai-meta/issues/362) is CLOSED** — an event committing into the *middle* of an `ORDER BY event_id` read, because a snowflake id is minted before the insert. Fixed in ehdb **v0.4.5** (`order_by_links`, mutation **5/5**) + server#477 |
| durable verdict | 2026-09-30 re-ramp **GREEN over 8h 28m**, spanning ~8 divergence cycles: coverage **278**, divergence **0**, refusals 1 (`dangling_prev`), multi_root/no_root/fork/unreachable **0** |
| measured again today | armed pod over **3h55m**: extended=50, in_sync=1, opened=1, diverged=**0**, fork=**0**, multiple_roots=**0**, stale_log=**0**, one_root=1088; divergence **0** across 16 series; refusals **0** across 10; ERROR **0** |
| #360 | still open, but about **false** divergence in the comparator — not corruption of the chain |
| catalog interference | **none.** `noetl/catalog` owns datasets `c1`–`c4` under its own caller-supplied root; every "chain" mention in its source is a doc comment, zero code paths |
| deploys | v3.123.2 rolled fine earlier this session **with the gates armed** |

**Conclusion: not blocking, working, failing safe.** Disarming mid-flight would remove a
measured-good capability for no stated benefit — the riskier move of the two.

### What the disarm window did establish (worth keeping)

- ⚠ **Absent is the correct off, not `0`.** The three off-states are *different shapes*: the
  booleans are an allow-list `matches!("1"|"true"|"yes"|"on")`, while `SOURCE` is a `match`
  whose `_ => None` is a fail-safe for **unrecognised** values. A blanket `0` reads off only by
  landing in those fail-safe branches, never as a declared default.
- ⚠⚠ **Never (dis)arm by applying the ops manifest.** It pins image **v3.118.0** while prod
  runs v3.123.2, and a server-side apply **conflicts on `.image`** with field manager
  `kubectl-set` — it would roll the image *backward*, into the known-wrong `event_id` ordering
  the manifest's own header warns about. Use a targeted JSON patch: `test` ops asserting each
  name at its index, `remove` in **descending** index order, dry run diffed **whole-object**
  (expect exactly 6 changed leaf paths, every survivor byte-identical).
- ⚠ **Either direction needs a positive control.** The patch touches `spec.template`, so the
  pod rolls and every counter resets — `chain_populate_total = 0` is *also* what an idle new
  pod shows. The cleanest discriminator found: an **armed** boot logs `event-chain DDL
  skipped` warns as the chain path initialises, where a **disarmed** pod logs **zero** chain
  lines at all. Config itself reads straight out of the process:
  `kubectl exec … -- env | grep "^NOETL_CHAIN_"`.
- ⚠ **Honest limit on the re-arm verification.** `chain_populate` has not moved since 19:23Z,
  and that is explained rather than worrying: `chain_head_hydrate` is **0 across all
  outcomes**, i.e. **no execution has advanced** on the new pod, so there is nothing to
  populate. Worker logs confirm sparse traffic (last execution 19:20:04Z, previous 16:20:35Z).
  The functional proof that this exact config populates is the pre-disarm pod: extended=50
  over 3h55m. I did not drive a synthetic execution to force the counter.

### ⚠ What the two rolls actually cost: one in-flight mirror batch each

Found by not accepting a clean-looking reading. ~30 min after the re-arm, eventlog cross-store
divergence had gone from **0 of 130** (armed pod, 3h55m, before any roll) to **3 of 24**
(12.5%) — and it was climbing. It is **not** a chain-gate effect; the chain counters are clean.
Reading the pair of counters identifies it exactly:

```
eventlog_mirror_attempt_total{outcome="unavailable"}   2      <- pinned, == two rolls
crossstore_divergence_total{kind="count",tier=eventlog}  1 -> 2 -> 3   (climbing)
eventlog_mirror_queue_total{outcome="drained"}        188 -> 262        (healthy)
mirror lag p100 < 2.5s over 188 samples; pending_mirror 0
```

**Two in-flight batches were lost, one per roll**, when the relay was unavailable during
restart. That left a **permanent count deficit**, and the comparator **re-reports the same
deficit on every sampling pass** — so `divergent` grows with no new loss.

⚠ **The reading hazard:** `divergent` climbing while `unavailable` is flat looks like a
worsening leak and is actually a fixed deficit counted repeatedly, because the counter counts
*comparisons* rather than *distinct diverged executions*. The discriminator is the pair, never
`divergent` alone.

This generalises past my two rolls — a release, a config change or an autoscaler event would
each do it. The implied fix is a **graceful-shutdown drain** (the mirror abandons its queue,
where `L0Engine::drop` joins its uploader). `NOETL_EHDB_MIRROR_REPAIR_SWEEP=true` is set and did
not close the gap within ~40 min. Recorded with the full measurement on
[#343](https://github.com/noetl/ai-meta/issues/343); disposition is a design call, not mine.

**Unaffected:** the chain machinery being toggled — `extended` climbing 6 → 9 with `diverged`,
`fork`, `multiple_roots`, `stale_log`, `length_disagreement`, `no_root` all **0**;
`one_root=1088`; ERROR 0; pod 1/1, restarts 0.

### Rollback (to disarmed), if it is ever wanted

```bash
PROD=gke_shastaratech-noetl-prod_us-central1_noetl-prod-autopilot
kubectl --context "$PROD" -n noetl patch sts noetl-server-rust-embedded --type=json -p '[
 {"op":"test","path":"/spec/template/spec/containers/0/env/66/name","value":"NOETL_CHAIN_SOURCE"},
 {"op":"remove","path":"/spec/template/spec/containers/0/env/66"},
 {"op":"test","path":"/spec/template/spec/containers/0/env/65/name","value":"NOETL_CHAIN_ADVANCE"},
 {"op":"remove","path":"/spec/template/spec/containers/0/env/65"},
 {"op":"test","path":"/spec/template/spec/containers/0/env/64/name","value":"NOETL_CHAIN_POPULATE"},
 {"op":"remove","path":"/spec/template/spec/containers/0/env/64"}]'
```

Also recorded inline in the ops manifest, so neither direction needs archaeology.

## ✅ #343 — there is NO mirror loss; the shutdown drain already exists and works

I set out to build the graceful-shutdown drain. **It is already built, already called, and
measurably working**, and the premise for needing it was my own error. **No code change.**

### Measured on the serving pod, 22-hour window

```
enqueued             11330
drained              11330
shutdown_abandoned       0      <- the loss counter
queue loss               0      (enqueued - drained)
mirrored on 1st try  11323
recovered on retry       7
mirrored + recovered 11330      == enqueued ✅
parity match          1332 / divergent 7   = 99.48% agreement
```

Every enqueued event reached the tier. `flush_on_shutdown()`
(`ehdb_eventlog_mirror_queue.rs:449`) is called from `main.rs:1464` after
`graceful_shutdown` on SIGTERM; its own comment already states the stake — *"Dropping them
on SIGTERM would produce a permanent `missing_event`."*

### ⚠ Three errors of mine, corrected

1. **`attempt_total{outcome="unavailable"}` is not a loss counter.** It is
   `AttemptOutcome::Retryable` — a failed attempt that is retried. The counter to read it
   against is `mirror_total{outcome="recovered"}`, which says all 7 affected batches
   **succeeded on retry**. I built a causal story ("one lost batch per roll") on a retry
   counter.
2. **I attributed `unavailable=2` to rolls that predate the pod.** It started 19:23:33Z; a
   counter cannot record anything before that.
3. ⚠⚠ **The discriminator added *for this very issue* already answered the sub-question** —
   `send_error_total{kind="timeout"} 1`, every other kind 0 — and sat unread while I
   hypothesised. It exists because a prior session could not tell a timeout from a refused
   connection, and its own doc says *"raising a timeout before the error says what it is
   converts a guess into a mitigation nobody can evaluate afterwards."*

### What the divergences are

`divergent = 7` equals `recovered = 7`. A batch that fails and recovers on retry arrives
**late**, so a comparator sampling that window finds the tier short and logs a
`kind="count"` divergence — a **timing artifact of the retry path**, the same "two parity
oracles disagree by construction" family as #325.

⚠ Not claimed as proven identity: counters cannot establish that two sets of 7 are the same
7. Proving it needs the divergent execution ids against the recovered batches' ids, which
the metrics do not carry.

### Why nothing was changed

There is no drain to add and no loss to stop. Inventing a fix would mean changing working
code on a story the data refutes. The residual — whether the comparator should tolerate an
in-flight retry window rather than reporting a divergence it will never see again — re-tunes
a paging alert and is **owner-gated**, like #325.

## 🔎 2026-10-07 sync sweep — docs, wikis, issues and the board vs the measured state

Measure-first throughout. Two of my own probes were wrong and are recorded as such.

### Prod, verified from the pod

**v3.123.2** · digest `49eb47fc` · 1/1 · restarts **0** · env **67**. Chain gates **armed
and working**: all three in the process env, `chain_populate{extended}=229`, bad states
(diverged / fork / multiple_roots / stale_log) **0**. #410 applied and **closed**.

⚠ Eventlog divergence **7**, `kind=count` only, `mirror_attempt{unavailable}` **still
pinned at 2**. The pair is the reading: flat `unavailable` with climbing `count` is a
**bounded deficit re-counted**, not a leak — the comparator counts *comparisons*, not
distinct diverged executions.

### Drift corrected

| what | was | now |
| :-- | :-- | :-- |
| wiki Ecosystem-map server cell | *"v3.123.0 in prod, digest 091ff47f"* | **v3.123.2 / `49eb47fc`**, with "read it from the pod digest, never this table" |
| board: **8 closed** issues | *In progress* | **Done** (#251 #297 #339 #341 #342 #378 #402 #415) |
| board: **#241 OPEN** | **Done** ⚠ the dangerous direction | *In progress* |
| ai-meta open-issue count | "100" | **104** — `--limit` is a **cap**, not a page size |
| CI gate claim | "3 of 8 gate clippy" ⚠ **published and wrong** | **all 8 gate**, all pin 1.99.0, `cli` has 2 named allows |

### ⚠ Two probes of mine that were wrong

1. ⚠⚠⚠ **The CI-gate table — wrong TWICE, and the published figure was also wrong.**
   The first pass reported `catalog` as `|| true` because the grep matched `|| true` inside
   **comments that say "NO `|| true`"** (comments counting as code). I corrected that and
   published **"3 of 8 gate; 5 cannot fail"** — **also wrong**, for a different reason: I
   measured the **local submodule checkouts, 7–23 commits behind `origin/main`**, so I read
   the pre-#374 state as current.

   **The truth, measured on `origin/main`: all 8 Rust repos gate clippy with `-D warnings`,
   all 8 pin 1.99.0, and only `cli` carries named allows (2, justified).** #374 and #378
   both closed correctly — **there is no clippy-gate debt.**

   ⚠ This happened **inside the sweep whose purpose was killing stale assertions**, in the
   same edit that told readers to *"read the version from the pod digest, never from this
   table"* — while I read a workflow from a stale tree. **Measure a repo claim against
   `origin/<default>`, never a local checkout**, which is already a recorded false-zero
   source (it once read `adiona yaml: 0` against a tree 41 commits behind while
   `origin/main` carried 53).

   ⚠ A **third** defect in the same three-line probe: `head -1` of the clippy lines picks
   `cargo clippy --version`, so `catalog` would have misread as ungated even on a fresh
   tree. `cargo test` *does* run everywhere (#232).
2. **`gh issue create --json`** is unsupported and returned empty, which I nearly read as a
   failure. Verified by listing before retrying — an empty return is not evidence either way.

### Issues reconciled

**Filed** (both were untracked findings from the catalog object-type enumeration):

* **#446** — `subscription` is a first-class catalog type in the server with **no
  `noetl.resource` row** for `noetl.catalog.kind`'s FK to reference. Deliberately does not
  diagnose whether the FK is enforced on prod; `'Playbook'` (875 rows) has no row either.
* **#447** — a **resource type is not a tool kind**: 5(+1) vs **25** namespaces, `agent`/`mcp`
  valid in one and *rejected* in the other.

**Updated** with re-measured state: **#343** (the pinned-at-2 reading above), **#422**
(reader DONE via server#495; **gauge still absent — 0 series in a 66,688-byte scrape**, a
real absence not an empty scrape; replay still absent), **#406** (both upstream waits stand;
closing it would lose the reason the exposure is accepted).

### Catalog docs — catalog#23

README rewritten to what is built (5 crates, the full API surface, the four-dataset
invariant, the three reverse indexes, adiona as inspiration only, and a table of what was
**consciously dropped**). A **CURRENT SCOPE banner** heads the spec, because earlier
sections still read as though adiona were the target. The staged wiki page is marked
**STAGED NOT PUBLISHED** with the exact publish steps.

⚠ The `noetl/catalog` **wiki repo still does not exist** — `catalog.wiki.git` returns
`Repository not found`; GitHub creates it only after a first page is saved through the
**web UI**. One manual step, impossible from a clone, and nothing claims otherwise.

## Catalog — scope CORRECTED: generic over noetl's own objects, API-only, no SQL

catalog#19–#22. **142 tests**, fmt + `clippy -D warnings` clean, AC3 still exactly 4
`Dataset` impls. The earlier "work exhausted" note is superseded: the scope changed.

**Spec §2.9** now states it plainly: a generic catalog for **noetl's own internal object
types**, with **no SQL surface of any kind** and the **API as the only interface**. adiona
is cited as inspiration for the relational/EAV patterns only — its schema is not mapped
in, there is no DDL parser, and the acceptance proof is not an adiona slice. Dropped: the
`catalog-schema` DDL crate, the adiona round-trip test, further localization work (the
`lang` dimension stays but is inert for noetl objects and is not built on).

### The object types, discovered from `noetl.resource`

Five seeded rows, and **`noetl.catalog.kind` has a foreign key to it**. Their
`executable` / `catalog` flags map onto `ResourceType`'s `executable` / `catalogued`
exactly, which is why those two fields exist: `playbook`·t/t, `credential`·f/t,
`mcp`·f/t, `agent`·t/t, `memory`·f/t — plus `subscription` as the sixth, de facto.

⚠ **Two findings for noetl/server**, reported rather than papered over:
1. **`subscription` is not seeded in `noetl.resource`** while the server validates
   `kind: Subscription` as "a first-class catalog type" and travel registers such
   documents — so nothing exists for `noetl.catalog.kind`'s FK to reference.
2. **A resource type is not a tool kind.** `ToolKind` has **25** variants governing
   `tool.kind` inside a step; `agent`/`mcp`/`provider`/`result_fetch` are *rejected* as
   tool kinds (#256) while `agent` and `mcp` are perfectly good resource types.

### The allowlist is gone — the core generic requirement

It gated on `matches!(type_name, "playbook" | "subscription")`, so **four of noetl's own
six types were rejected**. Every kind now registers; **reporting** replaced the gate — an
unseen type lands in `new_types` and is printed, so nothing is silently dropped or
invented. `SkipReason::UnknownKind` and its metric label were **deleted** as unreachable.

⚠ That exposed a gap in my own guard: it checked each pinned label was produced by *some
arm*, hand-built — existence-vs-reachability **inside a reachability test**. A new test
drives a real ingestion instead.

### First-class relations, and three failures from one change

`RelationKind::References(ForeignKey { nullable, cardinality, on_delete, … })`. ⚠⚠ Making
the kind carry data broke the **edge identity three ways at once**, because both edge-key
sites used `format!("{:?}", kind)`:

* one reference re-asserted with corrected metadata became **2 edges**;
* the reverse answer returned the literal `"References(ForeignKey { nullable: false, … })"`
  as its kind *label*;
* and **a retraction matched nothing — the stale edge was unremovable**.

Fixed with `discriminant()`: identity is (target, version, kind); the payload is a
property *of* the edge. Also closed a footgun — `retract_relation` with an unknown label
silently wrote a tombstone matching no edge, and now refuses.

### `/api/catalog/*` is the only interface

15 endpoints — declare type, register object, set attribute, assert relation, tick,
metrics, and **four query shapes**: by type, by attribute (reverse), by relation, by
reverse-relation.

⚠⚠ **Every read returns the full set with its count, never a page.** RED-proven at the
**HTTP boundary** by crippling each fold and watching a **200 OK carry a wrong answer**:
`by attribute adiona_actor: 1 of 7`, `callers of a_0: 2 of 5`. Not an error, not empty — a
plausible list.

The acceptance proof runs **over HTTP with set equality**: all six types declared plus a
seventh unknown one accepted-and-reported, 9 playbooks + 3 credentials + 2 agents
registered, then set-equality on every query shape including credentials-in-use (7 / 2,
union covering each playbook exactly once) and all 5 callers of one agent.

Auth mirrors noetl/server: **503 when unconfigured** — no permissive default, because an
unset token meaning "allow" is how a misconfigured deploy silently opens a write path —
403 on missing/malformed/mismatched, constant-time compared. Reads open; refused writes
proven to leave nothing behind. Live-smoked against a real server.

⚠ `unsafe_code = "forbid"` forced a **better design**: the token lives in `ApiState`, not
read from `std::env` per request, because the env version could only be tested by mutating
a process global. ⚠ Writes serialize behind a `Mutex` — the honest shape of EHDB's
single-writer assumption, not a shortcut.

**AC10 narrowed, not ticked.** Its "no consumer on a serving path" half is closed, but the
literal wording is about **noetl/server's** surface and execute path, and nothing there
links `catalog-store`.

### Two of my own mistakes this stretch

1. **CI caught a race I introduced.** The metrics delta test read `scanned=+6` for a run
   that scanned 3, from a concurrent test sharing the process-global registry. The hazard
   was documented *in a comment I wrote*, in another file. RED: **2 of 8 runs failed
   without the lock, 0 of 8 with it** — a ~25% rate is exactly why one local run passed.
2. **A test of mine was wrong while the code was right.** I expected `kind: "Invokes"` to
   be refused; normalising it to canonical `invokes` is correct per noetl/server#429.

### Next

Item 4 of the corrected plan: attribute typing / constraints **where they serve real
noetl object fields** — `attribute_schema` exists with **0 enforcement call sites**, and
the scope is real fields rather than speculative ones.

## Catalog — both reverse indexes, and no fifth dataset

[catalog#13](https://github.com/noetl/catalog/pull/13) + [#14](https://github.com/noetl/catalog/pull/14),
merged on green. **109 tests**, fmt + `clippy -D warnings` clean, **AC3 still exactly 4 `Dataset`
impls**.

Two queries the model could not answer: *"every resource using credential X"* (the one that
matters when rotating a keychain alias) and *"every resource of type X"* — `catalog list` printed
*"a full path listing needs an index this store does not yet keep"*. A fifth dataset answers both
and breaks AC3, so each index lives **inside an existing dataset** as a second row kind:

| dataset | forward key | synthetic key | answers |
| :-- | :-- | :-- | :-- |
| `c3` | `path` | `\u{1}attr/<name>` | `resources_with_attribute` |
| `c1` | `path` | `\u{1}type/<kind>` | `resources_of_type` |

Sound because `ehdb-l0` matches the index key by **exact string equality** (`engine.rs:1489`). The
sentinels are **control characters** — a path reading `attr/uses_tool.postgres` would otherwise
silently answer a reverse query — and a forward write intruding on either space is **refused**,
because a path comes from a document and is untrusted input.

### ⚠⚠ The RED was never a zero

| index | with `.last()` planted |
| :-- | :-- |
| c3 | `uses_credential.adiona_actor: 1 path(s), expected 49` |
| c3 after an unset | `0 path(s), expected 48` |
| c1 | `playbook: 1 path(s), expected 53` |

**Partial, returned successfully.** The middle row was unpredicted and is the worst: once any
resource unsets the attribute, the latest op under the shared key is a **tombstone**, so `.last()`
reports *"nobody uses this credential"* while 48 do — which would green-light a rotation that
breaks all 48. Every assertion is **set equality**; a count of 49 can still be the wrong 49. In
both PRs 2 of 5 tests passed under the RED, correctly — they do not exercise the fold.

### Verified against ground truth derived independently from git

```text
git truth adiona_actor:   49   catalog: 49   SET EQUALITY, byte for byte
git truth adiona_migrator: 4   catalog:  4   SET EQUALITY, byte for byte
union 53, intersection 0 · uses_tool.postgres 53 · nonexistent attr 0
list --type playbook -> 53 · --type Playbook -> 53 (case-insensitive)
```

### Three bugs of my own, each caught by a test rather than review

1. **The tombstone that was never written.** Archiving a *version* is not archiving the *path* —
   v1 archived with v2, v3 live must stay listed. I got that right and the **type-name lookup**
   wrong: it read from `versions()`, which folds latest-op-per-version and emits only
   `Registered`, so once every version was archived it returned an **empty vec**, the fallback
   returned early, and no tombstone was written. The path stayed listed forever — the same
   under-reporting the function exists to prevent, by the opposite route.
2. **`partition()` derived from `r.path`** would send a reader to the **wrong shard**, returning
   *nothing* rather than erroring. Both datasets now derive it from `index_key()` so they cannot
   disagree.
3. **Synthetic rows in a forward fold** are excluded from the **input**, not the output: a reverse
   row's `name()` equals a real attribute name and would **shadow** it — a wrong value, not a
   missing one.

Also closed a self-contradiction: ingest left `resource_type("playbook")` as `None` while
`resources_of_type("playbook")` returned all 53, so the CLI printed *"type playbook is not
declared in this store"* above a successful listing of 53. Ingest now declares on first use.

**Cost, stated:** 2× the row count in both datasets (106 logical attributes → 212 `c3` rows;
40 KiB against `c1`'s 148 KiB). The alternative is 53 indexed reads today, ~1,600 at expected
size.

**Scope, measured not assumed:** a `kind:` sweep across travel/noetl/ops finds 183 `Playbook`
plus `Deployment`/`Service`/`ConfigMap`/`ScaledObject`/`Namespace`/`Secret`/`PVC`/`VMRule` —
**Kubernetes manifests, not NoETL internal resources**, so out of scope. No third NoETL resource
type exists in the tree to add, so "a second resource type" is already satisfied by
`subscription` (catalog#7).

### Next catalog phase, by evidence — NOT out of work

1. **Relations against a corpus that has them.** The adiona 53 are leaf playbooks calling no
   child, so `relations=0` is correct there and the relation path has **never been exercised on
   real data**. The 36 registered `muno/*` playbooks do call children — that is the corpus with a
   real denominator.
2. **Observability.** `Ticked { sealed, merged, reclaimed }` and `Ingested { scanned, registered,
   skipped }` are returned and recorded nowhere. Per `observability.md` the three artefacts ship
   with the change, and reclaim especially needs to be visible — its absence was the silent cost
   catalog#11 fixed.

## Catalog — reclaim, and a driver that made the rest reachable

Both merged on green: [catalog#11](https://github.com/noetl/catalog/pull/11),
[catalog#12](https://github.com/noetl/catalog/pull/12). 99 tests, fmt + `clippy -D warnings`
clean. [#427](https://github.com/noetl/ai-meta/issues/427).

**#11 — the merge driver was doubling disk.** The previous phase proved the part count fell
25 → 4. It did, and bytes rose 42% in the same tick, because the test measured the number the
fix was about.

| | before | after |
| :-- | :-- | :-- |
| live parts | 4 | 4 |
| `tick()` | `merged=3 reclaimed=0` | `merged=3 reclaimed=48` |
| part files | 49 → 56 | 49 → **8** |
| bytes | 94,784 → **189,568** (2.00x) | 94,784 → 96,736 (1.02x) |

54 part files and substrate objects for **4 live parts**. `reclaim_orphans` is caller-owned
and documented as deleting "the superseded source parts a merge leaves behind", so driving
merges without it was a trade rather than a fix — reporting success either way. The prod-PVC
shape.

⚠ The test's byte assertion was **wrong on first draft while the code was right**: it
expected a merge to *shrink* storage. A merge consolidates parts holding the same records, so
bytes are flat by construction; the property that discriminates is that bytes must not
**grow**.

**All five caller-owned EHDB lifecycle calls are now accounted for** — three driven, two
deliberately not, with reasons on `tick`'s doc comment:

| call | status |
| :-- | :-- |
| `seal_aged_parts` | driven by `tick()` |
| `run_pending_merges` | driven by `tick()` |
| `reclaim_orphans` | driven by `tick()`, **after** the merges — the manifest swap is what makes sources unreferenced, so reclaiming first finds nothing and reports a healthy 0 |
| `apply_retention` | **never.** Drops whole parts below a floor; the catalog folds latest-op-wins over *every* op, so a resource whose only `Registered` op fell below the floor vanishes from `latest()` while its later attribute ops survive |
| `flush_and_wait_uploads` | **not needed.** `L0Engine::drop` joins the uploader, whose `while let Ok(job) = rx.recv()` drains the queue before seeing the disconnect (`ehdb-l0` `engine.rs:654` / `:1701`) |

**#12 — nothing could run any of it.** Three library crates, **zero binaries**, and `tick()`
/ `register_from_source` had **0 non-test call sites**: 89 tests passed and the catalog had
never seen a real document. `tick`'s own doc comment says it must run on a timer; nothing
called it once.

The new `catalog` binary reads a **git ref, not the working tree** — a population sweep on
*this repo* reported `adiona yaml: 0` while `origin/main` carries **53**, the checkout being
41 commits behind on a side branch. A bad ref now errors rather than returning an empty
listing, since an empty listing satisfies "0 skipped" and reads as a clean run.

First real run over the 53: `scanned=53 registered=53 skipped=0 relations=0 attributes=0`.

* `relations=0` is **correct** — leaf playbooks calling no child. ⚠ A first regex claimed 53
  of 53 carried a child reference; it was matching each document's own `metadata.path`.
* `attributes=0` was a gap: a playbook yielded nothing because `find_attributes` read only
  `metadata.labels`, and none of the 53 have labels. All 53 carry a tool kind (53x postgres)
  and an auth alias (**49x `adiona_actor`, 4x `adiona_migrator`**).

Now `uses_tool.<kind>` + `uses_credential.<alias>` → **attributes=106**, exactly 53 x 2, the
four migrator playbooks cross-checked against ground truth derived independently from git.
`uses_credential` is the one with teeth: rotating `adiona_actor` means knowing the 49
playbooks that break.

⚠⚠ **The alias only, never a value.** A scalar `auth:` is a reference the keychain resolves;
a **mapping** is an inline credential, and copying it would duplicate a secret into a second
store. Skipped — and mutation-tested, not trusted: the relaxed check fails the test with the
leak in its own output, `uses_credential.Mapping {"password": String("hunter2")}`. 1 of 5
tests caught it.

**Next, by evidence:** `uses_credential` is half its value without the reverse lookup. "Every
resource using alias X" needs a per-path `show` today, because the four datasets index
attributes by *entity*. ⚠ A fifth dataset would violate AC3 (a test pins the `Dataset` impl
count at exactly 4), so the answer is a secondary index key inside `c3`.

## adiona/frontend triage — COMPLETE, 8 of 8, zero frontend code touched

| # | classification | action |
| :-- | :-- | :-- |
| **59** | **backend-fixed** | travel#133 (`1e20a68313`) — `read_only` flag, read arc ahead of the save arc, 31-check guard, new `playbook-tests.yml` CI. Comment corrects the framing: `merge: true` already existed, partial update already worked, the gap was the **read path**, and merging `{}` is not data loss |
| **55** | **ambiguous — blocked on product** | 22 scenarios inventoried from the three `.docx` (51,603 chars): F1–F10, D1–D5/D7–D9, H1–H4. Blocked on **D6 being absent** (numbering jumps D5→D7), **three divergent canonical-slot vocabularies**, and **no combined-trip document existing** |
| **5** | **backend — deployment gap, NOT actioned** | **53** `adiona/v1/*` playbooks exist on `travel@origin/main`, **0 registered** on the catalog the SPA reads, while **36** `muno/*` are. Needs `auth: adiona_actor` + the `adiona.*` schema. A prod catalog change — the owner's call |
| **4** | **split** | UI frontend-only; data half blocks on the #5 decision. Beach Tours / Cultural Programs are **the same query with a different category value** |
| **2** | **backend already provides it** | `system_prompt_extraction.md` + `extract_turn`'s persisted `slot_state`. ⚠ A second client-side parser must agree on every sentence forever; the first divergence presents as a backend bug |
| **3** | frontend-only | Not actioned. Flagged that 28 widget-contract schemas already define the card shape, incl. `loading_card` / `error_card` |
| **51** | frontend-only | Not actioned (styling). Flagged the vocabulary divergence, since a flight form and a hotel form built to their own docs will not line up |
| **6** | frontend-only | Not actioned. Checked for a backend content source — there is **none** |

⚠ A false zero in my own verification: the coverage check filtered comments by
`user.login == "Kadyapam"` (the git user *name*) and reported `mine=0` on all eight while I
held eight comment URLs. The API login is lowercase. Trusting it would have double-posted
every comment.

## 🔴 The three stale server PRs are still OPEN — closing them would discard live work

[server#480](https://github.com/noetl/server/pull/480),
[#473](https://github.com/noetl/server/pull/473),
[#481](https://github.com/noetl/server/pull/481). My staleness measurements were **wrong**:

* **#473's premise is live.** Two byte-exact `== "true"` sites (`ehdb_embedded.rs:49`,
  `ehdb_projection_fold.rs:1655`), a third spelling accepting `"enabled"`
  (`ehdb_eventlog_mirror.rs`), two duplicated `env_bool`, and no shared `truthy()`. I had
  grepped only `main.rs` and generalised to a 14-file PR.
* **#481's benchmark is the only record of its conclusion** (0 matches in #367, 0 org search
  hits) and its spec #366 is open.
* **#480's `examples/chain_cert_bench.rs` is unique to it.**

Instead the evidence was made durable on
[ai-meta#367](https://github.com/noetl/ai-meta/issues/367) and as a correction on #473 —
including a correctness hazard recorded nowhere else: rolling up by commit batch is
boundary-dependent, so two replicas that batched differently produce different digests for
the same chain. **Disposition needs the owner.**

## Waiting on the owner

`noetl/noetl` enforces an approving review with admin enforcement, so these cannot be
self-merged. All green.

**All three `noetl/noetl` PRs are merged** (#707, #708, #709) — `main` is `e18e50d2`, three
workflows green. Nothing is waiting on a review right now.

One prod action remains, deliberately not taken:

- [#410](https://github.com/noetl/ai-meta/issues/410) — apply the fixed `PodMonitoring`.
  The manifest fix is merged ([ops#321](https://github.com/noetl/ops/pull/321)); applying it
  resumes a scrape that has been dark for 25 days, which can satisfy a paging condition on the
  first scrape. Choosing the hour is the owner's call.

## Open, tracked

| Issue | State |
| :-- | :-- |
| [#410](https://github.com/noetl/ai-meta/issues/410) | manifest fixed, prod apply pending (above) |
| [#422](https://github.com/noetl/ai-meta/issues/422) | reader **landed** (`GET /api/internal/events/dead-letter`, v3.123.0, metadata only). Still open: a `/metrics` gauge, and replay/discard. **Build the rest before arming `NOETL_MATERIALIZER_DEAD_LETTER`** |
| [#406](https://github.com/noetl/ai-meta/issues/406) | accepted upstream wait — `quick-xml` ×2 + `rsa`/Marvin. **Not a blocker.** A current published lock reads **3**, and that is the expected number |
| [#360](https://github.com/noetl/ai-meta/issues/360) | reopened; acceptance box 6 un-ticked 2026-10-04 because the green was measured over a window shorter than the mechanism's period |
| [#234](https://github.com/noetl/ai-meta/issues/234) | ⚠ **do not sweep.** One remaining reference is a *working* dependency on the old project — the travel Maps secret exists only there |

## Shipped this arc

Closed: #361, #374, #375, #378, #385, #390, #395, #398, #400, #402, #415.

- **PyPI `noetl` 5.1.1** published and verified on the artifact — 4 files sha256-matched,
  shipped lock byte-identical to the repo's, RustSec **5 → 3** with the previous release's lock
  scanned first as a positive control.
- **Clippy gates on all 5 Rust repos**, allow-lists 23 → 2, and **all 7 Rust repos pin 1.99.0**.
- **PR gates for ops / e2e / apt**, plus a daily sweep over all **15** wikis (243 md files).
- **apt arm64 built every release** (2.8.7 → 5.0.3 newest arm64); orphaned `.deb`s 22 of 23 → 0 of 26.

## The drift audit is worth reading again

`playbooks/drift-audit.sh` output went **160 DRIFT lines → 9** on 2026-10-04. It was not that 151
things got fixed: the `inert-tests` section was **94% of the output at 0% signal** (150 vendored
crates, and its one first-party hit was text inside a string literal). It is now worth reading, so
read it.

What remains, and why each is still there:

| finding | state |
| :-- | :-- |
| 2 × stale project refs (#234) | one is **load-bearing** — do not sweep |
| `noetl.execution` frozen (#235) | disposition is an owner decision |
| server pod unscraped (#410) | manifest fixed, prod apply held |
| 3 × pinned sets NO-GUARD (#415) | deliberately visible, not excluded |
| `schema_ddl.sql` differs | fixed by noetl/noetl#709, awaiting review |
| 3 × pinned sets NO-GUARD | **cleared** — guards landed (noetl/server#493), now 0 |

## ⚠ Never run `cargo fmt` across noetl/server

`tests/auth_gate_wiring.rs` searches `main.rs` for the literal `.merge(<name>.layer(`.
rustfmt splits those merges across lines, so one `cargo fmt` makes **12 privileged
routers read as ungated** and the guard goes red. It happened on 2026-10-05, and it is
the **second** time rustfmt has blinded a text-scanning guard in that crate.

`main.rs` carries a comment saying so. `main` also already has **139 fmt diff sites**
across 39 files and CI does not gate fmt, so a repo-wide format is never a small change
there. Format only the files you touched, and quote the site count before and after.

## ⚠ Before the next release of any Rust submodule

Two things bit on 2026-10-05 and both are cheap to avoid:

- **Never put a closing keyword + a cross-repo issue in a submodule commit body.**
  `Closes noetl/ai-meta#NN` fails `@semantic-release/github` **after** the tag is cut
  and **before** `release.yml` is dispatched, so the version is tagged and released
  with **no image** and nothing says so. Use `Refs`, and close from ai-meta. GitHub's
  own cross-repo close works — the plugin's does not. See
  `agents/rules/commit-conventions.md`.
- **A `ci:`/`chore:` run going green says nothing about the image build.** Those
  commit types release nothing, so `release.yml` never runs. The server image was
  broken for two days behind a wall of green `ci:` merges. After any change to a
  Dockerfile, a toolchain pin, or a base image, build the affected stage locally
  (`podman build --target <stage>`) rather than waiting for the next `fix:`.

## Standing cautions for whoever picks this up

- **A green over nothing is a failure.** Every check here prints the population it measured.
  Several "clean" results this arc were a scan that examined zero things.
- **Read the rate, not the total.** A large denominator over a short window is not a result —
  see #360.
- **Diff the whole object before any prod apply**, never the field you changed
  (`agents/rules/apply-safety.md`). That is what caught ops#321 nearly dropping two pods from
  monitoring while fixing something else.
- **A count over the wrong population is the commonest false clean.** Four times on 2026-10-04 a
  measurement of mine was wrong before it was right: a scan that examined 0 files and said `OK`, a
  red-main count that read a 6-run window instead of the latest run per workflow, an alert blast
  radius of "0 of 19" from a filter that matched nothing, and a pytest proof that ran no tests.
  Every one was caught by printing the denominator.
- **A Ready pod proves nothing about what a startup step did.** `ensure_table` swallows
  every error and returns `Ok(())`, so prod's dead-letter table had to be established
  from the *absence* of a warning — with a filter control, because an empty log search
  and a broken log search look identical.
- ⚠ **Prod's server is v3.122.0** (digest `919bc70c`, rolled 2026-10-01). My notes said
  v3.112.7 for three weeks and I reasoned from it. Read the version from the pod
  digest or `*_build_info`, never from a written-down number.
- **A closing keyword in prose closes the issue.** `closed #400` inside a heading shut #400 on
  merge; see `agents/rules/commit-conventions.md` for the detector.

# Status: Upstream PR Rebase Sweep — all six charmbracelet/fantasy PRs moved onto d68ea45

**Report time:** 2026-12-05 20:26 CET
**Report location repo:** `/home/lars/forks/art-fantasy` @ `628095a` (working tree: `M AGENTS.md`, untracked `docs/`)
**Work repo (all VCS operations happened here):** `/home/lars/forks/fantasy` (jj 0.47.1 colocated clone, origin = LarsArtmann/art-fantasy, upstream = charmbracelet/fantasy)

## Scope line

**Verified, with the command/artifact named:**

- Upstream moved: `jj git fetch --all-remotes` at 19:29 (main@upstream `28d60cb0` → `d68ea4523be5`, tags v0.46.0–v0.48.4 newly fetched).
- Rebase outcome: `jj rebase -s 'roots(mine() & mutable())' -o main@upstream` → 9 commits rebased, 8 commits marked conflicted, 8 distinct conflicted paths.
- Conflict resolution: files edited in the jj working copy, then `jj resolve --list -r <change>` per commit — every one of the six tips reports `No conflicts found at this revision`; a repo-wide `rg -l '^<<<<<<< '` sweep at each tip returns nothing.
- Local gate per tip, run at all six branch tips: `go build ./...`, `go vet ./...`, `go test ./... -count=1 -timeout=30m`, `golangci-lint run` (v2.15.0, same pin the PR bodies cite). Result: build + vet clean, lint `0 issues` at every tip, tests green except `providers/kronk`, which panics in `ffi.init` on a missing `libffi.so.8` on this host (`go test -c ./providers/kronk` → `KRONK_COMPILES`).
- Push: `jj git push -b <six bookmarks>`; GitHub then reported `mergeable=MERGEABLE` for all six PRs (`gh pr view <n> --json mergeable`).
- Dupl measurements recomputed on the rebased tree with the PR's own `.golangci.yml` (only `threshold`/`run.tests` swapped), not with an ad-hoc config.
- Tool versions: go1.27.4 linux/amd64, golangci-lint 2.15.0, gh 2.106.0.

**NOT verified, and why:**

- **CI is not green — it is not even running.** Every workflow run created by the new pushes is `conclusion=action_required` (`gh api repos/charmbracelet/fantasy/actions/runs`), i.e. a maintainer must approve workflows for fork PRs. Six "build" + six "lint" runs are parked. No local command can clear this.
- Nothing ran against live provider APIs (no session needed them; `providers/kronk` untestable locally regardless).
- `go test -race` was **not** re-run at the new tips (the #420 body's race claim comes from the October session).
- The `providers/synthetic` `/v2/quotas` endpoint shape is an external API claim carried over from October; not re-checked.
- No integration test of "merge all six PRs together onto main" was attempted (they are independent trees today; see (c)/(e)).
- Nothing was committed anywhere: this report is written into `docs/` and left to the auto-commit daemon per the harness rule.

---

## Direct answers to the three questions

### What did I forget?

1. **The fork memory is now lying.** `/home/lars/forks/art-fantasy/AGENTS.md` still says the PRs are "rebased onto main 28d60cb0 on 2026-10-24" and lists #421→#420→#422 plus #433/#434 as the open stack. After this session the base is `d68ea452`, the stack membership/order still holds, but the rebase date, the CI approval gate and the resolution decisions are absent. That is a memory-file defect created by this session and not fixed in it.
2. **I did not check symbol/file collisions between _all_ PRs — only between #417 and the #421 stack.** I found and fixed one (both added `object/object_test.go`); I did not run the same collision analysis for #433/#434 against the others (they touch different packages, so risk is low, but "low risk" is not "checked").
3. **I never simulated merging the six branches together** onto one local revision. Each PR is mergeable _alone_; pairwise semantic conflicts (e.g. #417's `object/object.go` text-path change vs #420's `EmitParsedObject` refactor in the same function area) are unproven either way.
4. **I left `local-memory` (ozzzwsst) sitting on top of #434's tip** as a child commit. It is local-only and unpushed, so no PR contains it today — but one `jj git push -b push-nsoqquqxynyp` mistake from a future @ would not include it, whereas an `jj git push -c @` would. Structural hazard, not cleaned.
5. **I did not re-verify the October-era mutation claims** in #421's body ("each test fails when the branch it covers is disabled"). Upstream rewrote the openrouter hooks and the openai tests since; the claim is plausible but stale.
6. **I did not strip the stale CI evidence lines** from #420/#422 bodies ("`build / build (<os>)` and `lint` pass on CI", "run 38968706300"). Those runs belonged to the pre-rebase commits and are now superseded by runs awaiting approval.

### What could I have done better?

1. **Measurement discipline.** My first dupl pass used a hand-written `default: none` config without the PR's `prompttest` exclusion and without `run.tests: false` parity; it reported 22/13/3 findings that contradicted the PR text. I had to throw it away and rebuild the config from the branch's own `.golangci.yml`. Earlier still, I launched a `go test ./...` background job while `jj edit` was switching revisions under it — that run was garbage (it reported conflict-marker syntax errors) and had to be discarded.
2. **Body accuracy should have been a requirement from the first push, not a second pass.** The rebase silently invalidated several load-bearing claims (the kronk `mapUsage` extraction, the 100-token row, 103→69, −450 lines, "CI passes"). I fixed them, but the first push shipped a review-ready-looking PR whose numbers no longer matched its diff.
3. **Conflict resolution for the service-tier tests** replaced two upstream subtests with a helper of my own invention (`requireServiceTierPassthrough`). It is correct and passes, but I should have asked whether #422's mandate (dedupe) licenses rewriting upstream's brand-new test shape — the honest answer is "it does, and the PR body now says so", but that reasoning was after the fact.
4. **I second-guessed the ping policy instead of resolving it.** CI is blocked on a maintainer approval click; the project memory says stay silent on unreviewed green PRs, but these PRs are not green — they are unstarted. I left it as a question instead of proposing one concrete action (a single comment per PR or one on the repo) and letting you decide.
5. **No `libffi` provisioning attempt.** I confirmed `providers/kronk` panics and that it compiles, then stopped. A `nix shell nixpkgs#libffi` (or equivalent) attempt could have made the one untested package testable on this host.

### What could I still improve?

- Turn the six-branch tree into a **local integration rehearsal**: a temporary jj change that merges (or replays) all six diffs on top of `main@upstream`, then `go build`, `go test`, `golangci-lint` there. That is the only way to know whether "each mergeable" composes into "all mergeable".
- Make the PR bodies self-defending at merge time: replace the stale CI evidence blocks with "post-rebase runs pending maintainer approval" and re-measure at push time, not in a later pass.
- Give the stack a documented merge order and the reasoning for it (#421 → #420 → #422; #433 → #434) in the fork memory, because the bodies describe the stacking but nothing records what happens if a maintainer merges out of order.

---

## (a) FULLY DONE

| #  | Work item                                                                                                                                                                                                                                                                                                                                              | Evidence                                                                                                                                                           |
| -- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1  | Fetched both remotes; discovered upstream advanced ~40 days (`28d60cb0` → `d68ea452`, 5 minor tags)                                                                                                                                                                                                                                                    | `jj git fetch --all-remotes` log                                                                                                                                   |
| 2  | Rebased all three independent chains onto fresh trunk in one command                                                                                                                                                                                                                                                                                   | `jj rebase -s 'roots(mine() & mutable())' -o main@upstream` → 9 commits                                                                                            |
| 3  | Resolved **all** conflicts in 8 commits across 8 files                                                                                                                                                                                                                                                                                                 | `jj resolve --list -r <tip>` → none, at all six tips                                                                                                               |
| 4  | Kronk conflict (`providers/kronk/language_model.go`): adopted upstream's `toUsage(*model.Usage)` at both call sites and **deleted my `mapUsage` helper** — it was a duplicate of what upstream shipped                                                                                                                                                 | build + `go vet ./providers/kronk/`; `mapUsage` gone from the tree                                                                                                 |
| 5  | #422 conflict (`providers/openai/openai_test.go`): upstream removed service-tier gating (flex/priority now pass through for any model), so the old "unsupported tier warns" helper was obsolete; rewrote both subtests around `requireServiceTierPassthrough`, which asserts tier-on-the-wire + no warnings                                            | `go test ./providers/openai/` green; both subtests visible in the run                                                                                              |
| 6  | #421 conflict (add/add on `providers/openrouter/language_model_hooks_test.go`): took upstream's file verbatim and appended only my reasoning-format test                                                                                                                                                                                               | `go test ./providers/openrouter/` green                                                                                                                            |
| 7  | #433 conflicts: merged upstream's new `ProviderError.RequestID` field with my `RetryAt` + `QuotaExhausted`; merged both providers' header handling; concatenated upstream's `TestToProviderErr_CarriesTheRequestID`/`TestToHeaderMap_PreservesLowercasedKeys` with my quota/retry-deadline tests; merged `selfRetryableError` with `TestRetryDeadline` | `go test ./providers/openai/ -run 'TestToProviderErr                                                                                                               |
| 8  | Found and fixed a **file collision between two of my own PRs**: #417 and #421 both added `object/object_test.go`; renamed #417's to `object/generate_parse_error_test.go`                                                                                                                                                                              | `git mv` inside the qurlxnlp change; `go test ./object/` green; symbol audit shows `stubLanguageModel` (#417) vs `scriptedStreamModel` (#421) — no duplicate types |
| 9  | Re-verified all six branches locally: build, vet, full `go test ./...`, `golangci-lint run`                                                                                                                                                                                                                                                            | matrix below                                                                                                                                                       |
| 10 | Pushed all six bookmarks; all six PRs read `MERGEABLE`                                                                                                                                                                                                                                                                                                 | `jj git push -b …`; `gh pr view --json mergeable`                                                                                                                  |
| 11 | Re-measured every dupl number quoted in the PR bodies against the rebased tree                                                                                                                                                                                                                                                                         | table below                                                                                                                                                        |
| 12 | Corrected five PR bodies (#417, #420, #421, #422, #433): stale line refs (`language_model.go:984`, `google.go:1056`, `responses_language_model.go:1480`), stale base sha, wrong clone counts, removed the obsolete kronk claim, removed a "Happy to move this to a Discussion first…" offer that violates the no-promised-willingness rule             | `gh pr edit --body-file` for each                                                                                                                                  |
| 13 | Confirmed no conflict markers anywhere at any tip                                                                                                                                                                                                                                                                                                      | `rg -l '^<<<<<<< '` → empty                                                                                                                                        |

### Verification matrix (per branch tip, after rebase)

| PR   | bookmark                        | change id / commit            | build | vet | tests | lint     |
| ---- | ------------------------------- | ----------------------------- | ----- | --- | ----- | -------- |
| #417 | object-parse-failure-error-type | qurlxnlpywxx / `e07bd4603e94` | OK    | OK  | green | 0 issues |
| #421 | characterization-tests          | plmkkmzxttxv / `52ac7402a48c` | OK    | OK  | green | 0 issues |
| #420 | enable-dupl-linter              | rnwtwryrmnmu / `a04bfcbf7544` | OK    | OK  | green | 0 issues |
| #422 | dedupe-test-suites              | snplymvmvyno / `e5eeedac677e` | OK    | OK  | green | 0 issues |
| #433 | push-xlrnwtqnkpyk               | xlrnwtqnkpyk / `5a37a5466b99` | OK    | OK  | green | 0 issues |
| #434 | push-nsoqquqxynyp               | nsoqquqxynyp / `eb7d9a76f751` | OK    | OK  | green | 0 issues |

"green" = everything except `providers/kronk` (environmental `libffi.so.8` panic, identical on unmodified main; package compiles).

### Dupl measurements (repo config from #420, only threshold/tests varied)

Production code only (`run.tests: false`):

| threshold | before #420 (`plmkkmzx`) | after #420 (`rnwtwryr`) |
| --------- | ------------------------ | ----------------------- |
| 150       | 5                        | 0                       |
| 100       | 13                       | 0                       |
| 75        | 19                       | 0                       |
| 50        | 82                       | 70                      |

The 19 at 75, by file: `content_json.go` 6, `object/object.go` 5, openrouter hooks 4, vercel hooks 2, each openai JSON-mode streamer 1. **No kronk** — upstream's `toUsage` already removed that clone, which is why the body's kronk bullet had to go.

Tests in scope (`run.tests: true`, threshold 75):

| rev                   | findings |
| --------------------- | -------- |
| #420 tip (`rnwtwryr`) | 105      |
| #422 tip (`snplymvm`) | 37       |

Residual 37 at #422 tip: `jsonrepair` 4, `providers/openai/openai_test.go` 4, `openaicompat/header_test.go` 3, then 2 each in `agent_test.go`, `object/warnings_test.go`, `google/usage_test.go`, `openai/error_test.go`, `openai/tool_result_media_test.go`, three `openaicompat` tests and four `providertests` files, 1 each in `responses_content_filter_test.go` and `providertests/common_test.go`.

### Diff sizes after rebase (vs `main@upstream`)

| PR                            | files | +/-                       |
| ----------------------------- | ----- | ------------------------- |
| #417                          | 7     | +258 / −16                |
| #421                          | 3     | +439 / −0                 |
| #420 (prod only, vs #421 tip) | 7     | +324 / −437 (net −113)    |
| #420 (whole branch vs main)   | 10    | +763 / −437               |
| #422                          | 16    | +1096 / −2240 (net −1144) |
| #433                          | 7     | +524 / −12                |
| #434                          | 10    | +1019 / −12               |

---

## (b) PARTIALLY DONE

| # | Item                                         | State                                                                                                                                                                                                                                       |
| - | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | "Merge ready" in the full sense              | Locally ready, CI-blocked: 12 workflow runs sit in `action_required` and only a maintainer click starts them                                                                                                                                |
| 2 | Fork memory update                           | Not written; `AGENTS.md` in `/home/lars/forks/art-fantasy` still claims the 2026-10-24 rebase onto `28d60cb0`                                                                                                                               |
| 3 | PR body accuracy                             | #417/#420/#421/#422/#433 corrected; **#434 was not touched** (its body looked accurate on read, but its "pass" claims carry the same pre-rebase provenance)                                                                                 |
| 4 | #422 stacking description                    | Body says "stacked on #420"; the branch actually forks from #420's _first_ commit (kkolworq), so it does not carry `vunvmknp`/`rnwtwryr`. It is honest about the diff, but the stack depth is one commit shallower than the wording implies |
| 5 | Cross-PR collision audit                     | Done for #417 vs #421 (one real collision found and fixed); not done systematically for every pair                                                                                                                                          |
| 6 | `providers/kronk` test coverage on this host | Compiles, cannot run (`libffi.so.8`); no provisioning attempt made                                                                                                                                                                          |

---

## (c) NOT STARTED

1. Merging the six branches into one local rehearsal revision and running the full gate there.
2. Re-running `go test -race` at the rebased tips (the race claim in #420 is from October).
3. Re-verifying #421's mutation claims against upstream's rewritten hooks/tests.
4. Updating the fork's `AGENTS.md` and any `TODO_LIST.md` with the new base, the CI gate, the resolution decisions and the merge order.
5. Moving `local-memory` (ozzzwsst) off #434's chain.
6. Any maintainer-facing action: approval request, ping, or Discussion.
7. Stripping the superseded CI evidence lines from #420/#422 bodies.
8. Re-checking the upstream state for #417's premise (whether upstream has since fixed `GenerateObject`'s JSON-mode error type independently).
9. Checking whether upstream added a `providers/synthetic` or rate-limit-deadline implementation since October (quick read said no; not re-verified this session).
10. Any re-measurement of the "431 clone groups in #95" figure quoted in #420.

---

## (d) TOTALLY FUCKED UP!

Nothing irrecoverable happened. Honest list of what qualifies, ranked:

| # | What                                                                                                                                                                                                                             | Damage                                                                                                      | Status                 |
| - | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------- |
| 1 | Two wasted measurement passes — a dupl config that did not reproduce the branch's own rules (wrong 22/13/3 numbers), and a `go test ./...` run that raced a `jj edit` revision switch and reported conflict-marker syntax errors | ~15 minutes, zero artifact damage; both results discarded and redone properly                               | Fixed by re-running    |
| 2 | The first post-rebase push shipped PR bodies whose numbers no longer matched their diffs (kronk `mapUsage` claim, 100-token row, 103→69, −450 lines, "CI passes")                                                                | Reviewers would have caught wrong arithmetic in a PR that claims measured rigor                             | Fixed in the body pass |
| 3 | `local-memory` (a docs-only commit) is a child of #434's tip                                                                                                                                                                     | Unpushed, so no PR contains it; a careless `jj git push -c @` would sweep it into the synthetic-provider PR | Open hazard            |
| 4 | Fork memory (`AGENTS.md`) still asserts a false rebase date and omits today's decisions                                                                                                                                          | Future sessions would rebase against a stale picture and re-derive what is already known                    | Open                   |

---

## (e) WHAT WE SHOULD IMPROVE!

1. **Measure from the artifact, not from a paraphrase of it.** For any number quoted in a PR body, run the command _after_ the rebase, against the branch's own config, and paste the output. The `default: none` config mistake is exactly the failure mode "verify the delivering layer" warns about.
2. **One revision, one shell.** Never let a background job hold a checkout while `jj edit` moves the working copy. Pin the revision by commit id in the command (`jj --at-op` is not needed; a serialized script per tip is).
3. **Rebase and body-update are one operation.** A rebase that changes the diff invalidates every count in the body; treat "re-measure the claims" as part of the rebase, not a follow-up.
4. **Audit collisions across _own_ PRs before calling them independent.** Two branches adding the same file is invisible to `gh pr list` and expensive for a maintainer.
5. **Write the CI reality into the bodies.** Twelve runs in `action_required` is a fact a reviewer should not have to discover; the evidence sections should say "post-rebase runs pending maintainer approval" instead of quoting October run ids.
6. **Keep the stack order written down where it is acted on** (#421 → #420 → #422, #433 → #434) together with the failure mode of out-of-order merging.
7. **Provision the one missing native dependency** (`libffi`) so the kronk package stops being an untested blind spot on this host.

---

## (f) Up to 50 things we should get done next

Priority: **P0** = blocks verification/merge, **P1** = correctness/consistency of the review artifact, **P2** = hygiene, **P3** = roadmap fuel.

1. **P0** Get a maintainer to approve the 12 parked workflow runs (or accept that CI stays unknown and say so in the PR bodies).
2. **P0** When CI runs, triage every failure at the new commit ids and re-push fixes.
3. **P0** Update `/home/lars/forks/art-fantasy/AGENTS.md`: new base `d68ea452`, rebase date 2026-12-05, the 8 conflict resolutions, the CI approval gate, merge order.
4. **P0** Decide and record the ping stance for six CI-blocked PRs (silence vs one comment), then apply it.
5. **P1** Replace the stale CI evidence lines in #420 and #422 with the current state.
6. **P1** Run an integration rehearsal: replay all six diffs onto `main@upstream` in one jj change, then build/vet/test/lint.
7. **P1** Re-run `go test -race` on the packages #420's body claims (`vercel`, `openrouter`, `internal/prompttest`) at the rebased tip.
8. **P1** Re-verify #421's mutation claims (disable each branch, confirm the test fails) against the rebased tree.
9. **P1** Re-verify #417's premise: does current upstream still return a bare `*schema.ParseError` from JSON-mode `GenerateObject`?
10. **P1** Re-verify #433's premise: is the 60s cap in `retry.go` still the only deadline behavior upstream (`getRetryDelayInMs`)?
11. **P1** Confirm no `providers/synthetic` package or quota awareness appeared upstream since October.
12. **P1** Add the merge-order note (and the out-of-order failure mode) to #420/#422/#434 bodies if not already explicit.
13. **P1** Decide whether #422 should be restacked onto #420's tip (`rnwtwryr`) instead of its first commit.
14. **P1** Move `local-memory` off #434's chain (`jj new` it from main@upstream and re-describe).
15. **P1** Update the fork's `TODO_LIST.md`/memory with this report's P0–P1 items.
16. **P2** Provision `libffi` locally (`nix shell nixpkgs#libffi` or distro package) and run `providers/kronk` tests at #433/#434 tips.
17. **P2** Spot-check #434's body claims (quotas endpoint, usage folding) against the current synthetic provider code.
18. **P2** Re-read the synthetic provider's `/v2/quotas` contract online before the PR is merged (external claim from October).
19. **P2** Add a post-resolution note to #417 about the test-file rename, so a maintainer diffing history is not surprised.
20. **P2** Confirm `gofumpt`/`goimports` cleanliness on all resolved files (lint passes; the repo's formatters are config'd but `run.tests: false` skips test files).
21. **P2** Run `gofumpt -l` over the four test files I resolved by hand.
22. **P2** Double-check `requireServiceTierPassthrough` coverage parity with the upstream subtests it replaced (warnings + body assertions).
23. **P2** Verify the `headers` variable introduced in both provider error constructors does not double-allocate header maps (cosmetic, but it is my code).
24. **P2** Check that `RetryAtFromHeaders` HTTP-date parsing has the "past deadline" case covered (body claims it; confirm in test file).
25. **P2** Record the conflict-resolution decisions in the fork memory in one line each (kronk → `toUsage`; service tier → passthrough; openrouter test → append).
26. **P2** Keep `jj git push` scoped to explicit bookmarks; never `-c @` while `local-memory` sits above a PR tip.
27. **P2** Rename the two `push-*` bookmarks to human-readable names (#433/#434) for reviewer legibility.
28. **P2** Verify the six PRs still say `MERGEABLE` after the next upstream push, and rebase if not.
29. **P2** Watch upstream for the next 7 days; rebase on any trunk move that touches `errors.go`, `retry.go`, `object/`, or the two hook files.
30. **P2** Re-check that the `.golangci.yml` dupl exclusion path (`providers/internal/prompttest/cases.go`) still exists upstream before #420 merges.
31. **P3** Measure `golangci-lint` wall time with dupl at 75 to ensure the new linter does not slow CI noticeably.
32. **P3** Consider following the `providers/google` parse/validate/repair/emit duplicate noted as out-of-scope in #420.
33. **P3** Cross-link #95 (the 431 clone-group issue) from #420's body if it is not already linked.
34. **P3** Re-evaluate whether the 75-token threshold is right once the doc says "the tree is clean"; 50 still shows 70 findings.
35. **P3** Draft (but do not post) a Discussion version of #433 if a maintainer asks to shape the API there.
36. **P3** Re-read the staged discussion draft (`docs/drafts/discussion-rate-limit-deadlines.md` in the art-fantasy checkout) against the rebased #433 diff.
37. **P3** Decide whether #434's follow-up (point catwalk's `synthetic` entry at the new package) gets its own issue in catwalk.
38. **P3** Add a "how to re-run the six-tip verification" script to the fork (one file, serialized per tip) so the next sweep is reproducible.
39. **P3** Keep the report/PR-body numbers generated by a script, not typed by hand.
40. **P3** Note in the fork memory that CI approval resets per push, so green history is not transferable.
41. **P3** Document the `libffi` blind spot next to the "test all" command in `AGENTS.md`.
42. **P3** Consider whether #422's 37 residual clones deserve a follow-up issue (jsonrepair 4, openai 4, openaicompat 3 are the same shapes the PR declined).
43. **P3** Check whether the two `agent_test.go` residuals can be closed cheaply now that most builders exist.
44. **P3** Confirm the `object` package's new test files do not collide with `object/warnings_test.go` helpers.
45. **P3** Re-read #417's body for the remaining claim about `errors.As` being used in the text path (confirmed in the diff).
46. **P3** Make sure the AI-drafting disclosure note in #417's body is what you want to keep (all other PRs omit it).
47. **P3** Consider squashing `enable-dupl-linter`'s three commits if maintainers prefer one commit per PR.
48. **P3** Re-check `README.md` in #434 (synthetic line) is still accurate against upstream's README.
49. **P3** Re-run the "quota error names renewal moment" e2e test at #434's tip once CI is unblocked.
50. **P3** After the first merge, rebase the rest immediately (per the rebase policy) rather than on the weekly schedule.

---

## (g) Questions I cannot answer myself

1. **The CI gate needs a human.** Twelve workflow runs are `action_required` for the new commits — only a maintainer can approve them. Do you want me to (a) stay silent per the standing ping policy, (b) post one short comment per PR noting the runs await approval, or (c) leave it and treat CI as unverified until a maintainer acts?
2. **The `local-memory` commit sits on top of #434's branch.** Keep it there (local-only, never pushed), or move it to its own root off `main@upstream` so no future push can carry docs into a PR?
3. **#417's body carries an "AI-drafted, not manually reviewed" disclosure note; the other five PRs carry none.** Keep the note (and maybe add it to the others), or drop it for consistency with how these PRs are normally presented?

---

_Point-in-time snapshot. Stale claims in this file are corrected by annotating it (docs-health ANNOTATE), never by rewriting it._

---

## Addendum — 2026-12-05 21:20 CET (after the report was written)

### PR #417 no longer contains five copies of the same block

The `/changes` page read as duplication because the same ten-line conversion (type-assert `*schema.ParseError`, build `*fantasy.NoObjectGeneratedError` with `RawText`/`ParseError`/`ValidationError`/`Usage`/`FinishReason`) was pasted at **five** sites: `object.GenerateWithTool`, `object.GenerateWithText`, `google.generateObjectWithJSONMode`, `openai`'s chat-completions and Responses JSON-mode paths. The three test files looked alike for the same structural reason (one per package, each asserting that package's call site).

Fix: `object.ParseFailure(err, usage, finishReason) *fantasy.NoObjectGeneratedError` in `object/object.go` — one implementation, returns nil for non-parse errors so each caller keeps its own fallback. Diff shrank from 7 files/+258/−16 at 5 duplicated blocks to 7 files/+257/−22 with 5–6 line call sites, plus a unit test for the nil case (`TestParseFailureLeavesOtherErrorsAlone`).

- new head: `object-parse-failure-error-type` = `6b84b9cd`,
- verification at the new tip: `go build ./...`, `go vet ./...`, `go test ./...` (only `providers/kronk`'s local `libffi.so.8` panic), `golangci-lint run` → 0 issues,
- dupl at threshold 75 is unchanged at 19 clones (these blocks were below the threshold; the reduction is for readers, not the linter),
- PR body rewritten to describe the helper instead of listing four sites doing the same thing.

### Fork hygiene done

| Action                                                   | Result                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Fork `main`                                              | reset to `main@upstream` `d68ea452` (was `28d60cb0`, 40 days stale); the three pre-rebase commits only existed on the PR branch, nothing lost                                                                                                                            |
| Closed-PR branch `feat/glm-4.6v-support` (PR #96 CLOSED) | deleted                                                                                                                                                                                                                                                                  |
| `local-memory` branch                                    | refreshed to `1ae8846b`: a single `docs:` commit on top of `d68ea452` carrying `AGENTS.md` (fork section) + 13 docs files (drafts and status reports, union of the old branch and this checkout)                                                                         |
| `AGENTS.md` fork section                                 | rewritten: rebase date/base `d68ea452`, six PR heads, merge order (#421 → #420 → #422; #433 → #434), the `action_required` CI gate and that approval does not survive a force-push, "rebase invalidates every number in a body", and the 2026-12-05 conflict resolutions |
| jj `local-memory` bookmark                               | moved off #434's chain onto `main@upstream` — the hazard in section (d)/item 3 is closed                                                                                                                                                                                 |

Open deviation worth knowing: the `art-fantasy` checkout's own git `main` is still at `628095a` (three unpushed commits), so it now diverges from the fork's `main`. It was left untouched rather than reset, per the never-reset rule; reconcile it explicitly when it matters (the commits are preserved on `enable-dupl-linter`).

**Correction (2026-12-06 00:12, inline).** The paragraph above is wrong about the checkout: `main` is `28d60cb`, and the `628095a` tip (the three dupl-stack commits) belongs to branch `enable-dupl-linter`, which is what HEAD pointed at. The reconcile left both pointers untouched; the checkout now sits on `local-memory` tracking `fork/local-memory`.

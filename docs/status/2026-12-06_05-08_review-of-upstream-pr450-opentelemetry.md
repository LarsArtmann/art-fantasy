# Status: review of upstream PR #450 (OpenTelemetry tracing and metrics)

**Report time:** 2026-12-06 05:08 CET
**Report repo:** `/home/lars/forks/art-fantasy` @ `f9e5f58` (branch `local-memory`; untracked `docs/` at report start)
**Work repo:** `/home/lars/forks/fantasy` (jj), working copy untouched
**Reviewed:** `charmbracelet/fantasy#450` @ `3c016ede` (author hypergadam, opened 2026-11-13), base `main` 15 commits ahead
**Predecessor:** `docs/status/2026-12-06_00-12_fork-memory-and-pr417-dedupe.md`
**Session scope:** one request, "review PR #450", then this report. Nothing else was touched.

## Scope line

**Verified here, with the command named:**

- Diff read in full: `gh pr diff 450` (5 files, +685/−17: `README.md`, `agent.go`, `go.mod`, `telemetry.go` +279, `telemetry_test.go` +324).
- PR metadata, issue #418 (the issue it fixes), checks, reviews, comments: `gh pr view`, `gh issue view`, `gh pr checks`, `gh api pulls/450`.
- Build and vet at the PR head: `go build ./...`, `go vet .` in a detached worktree `/tmp/pr450` (ref `upstream/pr-450`) → clean.
- Telemetry tests: `go test . -run 'Telemetry|Instrument' -count=1 -race` → `ok`, 1.0s.
- Lint under the fork's stricter config (dupl enabled): `golangci-lint run ./` → **0 issues**.
- Merge state: `gh api pulls/450` → `mergeable: false`, `mergeable_state: dirty`, `rebaseable: false`; `git merge-tree --write-tree upstream/main upstream/pr-450` → **one conflict, `go.mod` only**; `agent.go` auto-merges.
- Drift on touched files: `git log upstream/pr-450..upstream/main -- agent.go go.mod` → `c0abb27` (kronk bump, #460).
- Tool execution inside the stream loop (finding 1): `rg 'executeSingleTool\('` → call at `agent.go:1710` inside `processStepStream`, which ranges over the stream.
- Cancelled-after-success bug (finding 2): reproduced with a throwaway test (model cancels its context, returns a valid response) → `chat mock-model status=Error`.
- Meter-only path: throwaway test for `InstrumentModel(model, nil, mp)` and `NewAgent(model, WithMeterProvider(mp), WithTools(...))` → both metrics recorded, agent run clean. This path has no test in the PR.
- Provider strings: `rg` on `providers/*` → `openai`, `anthropic`, `google`, `bedrock`, `azure`, `openrouter`, `vercel`, `kronk`; `providers/google/google.go:246` handles `google.vertex.*`.
- Semconv stability: `semconv/v1.39.0/attribute_group.go:7110-7115` marks `invoke_agent` and `execute_tool` as `Stability: development`.

**NOT verified, and why:**

- Full test suite at the PR head was not run, only the telemetry subset.
- No `go mod tidy -diff` check; the PR body claims it passes.
- The fork's `providertests` (VCR cassettes) were not run against the PR.
- CI on the PR shows only `triage` passing; the test and lint workflows did not run on this head, so "tests pass" rests on my local run alone.
- Each finding was read or reproduced in isolation; none was tested against a merged `main` + PR tree.
- Finding 1 (duration inflation) is established by code reading (tool call site inside the ranged-over stream), not by a timing measurement.
- No lint was run against the merge-resolved result, only the PR head.
- Upstream's own `.golangci.yml` was not run separately; the fork's config is a superset, so 0 issues covers it only if no fork rule is _disabled_ relative to upstream (not diffed).

---

## Direct answers to the three questions

### What did I forget?

1. **I overwrote a file in the PR worktree and had to undo it.** The lint command did `cp <fork>/.golangci.yml .` unconditionally. The PR head already carries a `.golangci.yml`, so I clobbered it, ran lint against the fork's file, and only noticed from the doubled `ls` output. Restored with `git show HEAD:.golangci.yml > .golangci.yml`; `git status --short` empty afterwards. The lint result is valid (fork config = what I intended) but the command was sloppy.
2. **I used `rm -f` and got blocked by the rm-recursive-guard hook.** The house rule is `trash`. I switched to `trash zz_review_test.go` on the second attempt. Cost: one wasted round trip, nothing lost.
3. **I used `git restore` and got blocked.** Blocked by the destructive-git hook. Correct outcome would have been `git show HEAD:…` from the start (what I ended up doing).
4. **I left a worktree and a ref behind without cleaning up.** `/tmp/pr450` (detached, clean) and `refs/remotes/upstream/pr-450` in `/home/lars/forks/fantasy` still exist. Reported in the answer, not removed.
5. **I did not check whether CI ran at all before saying "tests pass".** I ran `gh pr checks` early (only `triage`), but the summary sentence led with "all pass" and only later mentioned that upstream CI never executed on this head.
6. **I did not diff upstream's `.golangci.yml` against the fork's.** "0 issues under the fork's config" is only a superset claim if the fork disables nothing relative to upstream.
7. **I did not read the PR's review thread bodies in detail** beyond Lars's one-line conflict ping; I printed them, there was only that one comment, but I did not check the issue thread #418 for maintainer signals on where instrumentation should live (provider-level vs `LanguageModel` wrapper), which the issue explicitly leaves open.

### What could I have done better?

1. **Test against the merged tree, not the PR head.** The PR is 15 commits behind with a trivial `go.mod` conflict. Resolving it locally (merge-tree already produced a tree, `fe344d2e`) and running build + tests there would tell us whether the PR is mergeable in substance, which is the only thing blocking it. That is the single most useful thing a reviewer can add right now.
2. **Measure finding 1 instead of inferring it.** A mock whose tool sleeps 200ms would show the `chat` span duration and the histogram bucket inflating. A number is a far stronger review comment than "line 1710 is inside the loop".
3. **Check the Stream wrapper against the real agent's early-finish path.** `processStepStream` returns from inside the loop on several conditions (line 1051 `break`, callback errors). When the agent breaks out of the range loop, the wrapper's `defer o.end()` runs with `o.err == nil` and `ctx.Err() == nil`, so an aborted stream closes as a clean success. I noted this for callback errors only; I did not enumerate the other early exits.
4. **Check `Usage` pointer aliasing.** `o.usage = &response.Usage` takes the address of a field in the caller's response; in the Stream wrapper it correctly copies (`usage := part.Usage`). Harmless because `end()` runs in the same call, but inconsistent; I noticed and did not report it.
5. **Check the `attrs` slice aliasing in `modelObservation.end`** more carefully than "harmless as analysed". `append(o.attrs, errorType)` then `append(o.attrs, tokenType)` share a backing array if cap > len. Both appends happen before the token record if the duration record's append grew in place, so the token attribute could overwrite the error-type slot in the _already recorded_ duration attribute set only if the SDK retained the slice rather than copying it. The metric API copies attribute sets at `Record` time, so this is safe, but I asserted it without reading the SDK.
6. **Run the full suite.** `-run 'Telemetry|Instrument'` covers the new code; it does not prove `agent.go`'s edits broke nothing in the 100+ existing agent tests. Cost of running everything: a few minutes.
7. **Load the `github-voice` skill.** The session produced GitHub-shaped review text. I did not post, so no harm, but had the user said "post it" the draft was not in the voice profile's shape (it was structured evidence-heavy, which is the body register, so probably fine; unverified).
8. **Lead the answer with the blocker.** The PR cannot merge today. I put "needs a rebase" in the second paragraph of the summary instead of the first line.
9. **State severity against the project, not in the abstract.** For Crush (the consumer we care about), finding 1 matters: Crush streams agent steps with tool execution, so every `gen_ai.client.operation.duration` sample would be inflated by tool wall time. I did not connect the finding to the consumer.

### What could I still improve?

- Items in (e) and (f) below.

---

## a) Fully done

| Item                                                                                                         | Evidence                                                                                |
| ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| Read the complete diff (all 5 files, including the truncated middle of `telemetry.go` re-fetched separately) | `gh pr diff 450` + `sed` range for `endTelemetrySpan` … `Generate`                      |
| Read the PR body, the linked issue #418, existing review/comment state                                       | `gh pr view`, `gh issue view 418`                                                       |
| Built and vetted the PR head                                                                                 | clean                                                                                   |
| Ran the PR's telemetry tests with race detection                                                             | `ok charm.land/fantasy 1.038s`                                                          |
| Linted under the fork's stricter config                                                                      | 0 issues                                                                                |
| Determined merge state and isolated the conflict to `go.mod`                                                 | `mergeable_state: dirty`; merge-tree: 1 conflict                                        |
| Reproduced finding 2 (success recorded as error)                                                             | throwaway test → `status=Error`                                                         |
| Exercised the untested meter-only paths                                                                      | both metrics recorded, agent run clean                                                  |
| Established finding 1 by call-site location                                                                  | `agent.go:1710` inside the ranged-over stream                                           |
| Confirmed the privacy claims in code                                                                         | only `%T` for errors; no prompt/response/tool args/results referenced in `telemetry.go` |
| Delivered a 6-finding review to the user                                                                     | chat answer, structured table                                                           |
| Restored the clobbered `.golangci.yml` in the worktree                                                       | `git status --short` empty                                                              |
| Removed the throwaway test                                                                                   | `trash zz_review_test.go`                                                               |

## b) Partially done

| Item               | What is missing                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| "Tests pass"       | Only the telemetry subset ran; full suite not run at the PR head                                                               |
| "Lint passes"      | Fork config only; not diffed against upstream's, not run on a merge-resolved tree                                              |
| Merge assessment   | Conflict located (`go.mod`) but never resolved and tested locally                                                              |
| Stream-path review | Callback-error exit considered; the other early exits of `processStepStream` (plain `break` at `agent.go:1051`) not enumerated |
| Reproductions      | Findings 2 and 4 exercised; findings 1 and 3 inferred from code                                                                |
| Cleanup            | Scratch test removed; worktree `/tmp/pr450` and ref `upstream/pr-450` left in place                                            |

## c) Not started

- Posting anything to the upstream PR (deliberate: external, not requested; Lars already pinged about the conflict on the PR).
- A merge-resolved local build/test (`git merge-tree` already produced tree `fe344d2e`; nobody checked it out).
- Reading issue #418's comment thread for a maintainer position on wrapper-vs-provider placement.
- Timing measurement for finding 1.
- Checking whether Crush already wraps models or agents with otel in a way that would double-record with this PR's agent options.
- Checking whether `go.opentelemetry.io/otel/sdk` + `sdk/metric` becoming **direct** requires (they are test-only imports) is acceptable to the maintainers; it changes `go.mod` semantics for every consumer (same pinned version as before, since both were already indirect).
- Memory update in `AGENTS.md` (nothing learned here is enduring project context; the review itself is not memory).

## d) Totally fucked up

Nothing unrecoverable. Three self-inflicted, fully recovered mistakes:

1. **Clobbered `.golangci.yml` in the PR worktree** with an unconditional `cp`. Recovered via `git show HEAD:…`. The lint result stands because the fork config is the one I meant to run.
2. **`rm -f` blocked by hook.** Replaced with `trash`. No data lost.
3. **`git restore` blocked by hook.** Replaced with `git show HEAD:… > file`. No data lost.

Pattern across all three: I reached for a blunt command when a read-then-write was the right shape, and the hooks caught two of the three. The one they did not catch (the `cp`) is the one that actually modified a file.

## e) What we should improve

**In the PR (upstream-facing, would go into a review comment if Lars decides to post):**

1. **Finding 1, stream duration inflation (Medium).** The `chat` span ends when the iterator finishes; in agent streaming that is after tools ran. Options: end the span on `StreamPartTypeFinish`/`Error` and keep only a cheap forwarder after; or record the duration metric at the finish part while leaving the span open. Either way, document it. Fix belongs in `instrumentedModel.Stream`.
2. **Finding 2, `o.err = o.ctx.Err()` on non-stream calls (Low, confirmed bug).** Restrict the fallback to the stream paths, or set `o.err` only when `err != nil` in `Generate`/`GenerateObject`. One-line fix.
3. **Finding 3, provider name mapping (Low).** `google.vertex.*` → `gcp.vertex_ai` instead of `gcp.gen_ai`; decide whether `kronk`/`vercel` are left raw (semconv has no value) or mapped to `openai`-compatible names.
4. **Finding 4, test gaps (Low).** Add meter-only tests for `InstrumentModel` and the agent; add a test for a stream aborted by a callback error asserting the `chat` span's status.
5. **Finding 5/6, nits.** Span kind for `invoke_agent`; `gen_ai.usage.*` totals on `agent.step`/`invoke_agent`; step index attribute.
6. **Rebase.** Trivial `go.mod` conflict only; `agent.go` auto-merges. The PR is otherwise in good shape and its privacy posture is exactly right.

**In our process:**

7. Never `cp` a config into a checkout without checking whether one exists there; prefer `golangci-lint run -c <path>`, which needs no copy at all.
8. For any PR review where `mergeable_state` is `dirty`, resolve the merge locally and test the result before writing the report. Merge-tree gives the tree for free.
9. Run the full suite, not a subset, when the PR edits a core loop file (`agent.go`).
10. Lead every review answer with the merge blocker.
11. Report worktree/ref leftovers in the cleanup step, not only in prose.
12. `trash` and `git show HEAD:…` are the house shapes; stop reaching for `rm` and `git restore` first.

## f) Next tasks (ranked, top first)

**PR #450 itself**

1. Resolve the `go.mod` conflict locally on top of `upstream/main` and run build + full test + lint on the merged tree; record the result.
2. Measure finding 1 with a 200ms tool under agent streaming; capture the `chat` span duration and the histogram sample.
3. Enumerate every early exit of `processStepStream` and assert the `chat` span status for each with a scratch test.
4. Decide, with Lars, whether to post the review upstream (and in which register: full findings table vs. the one blocking bug + rebase note).
5. If posting: load `github-voice` and `verify-before-filing` first; both exist precisely for this.
6. Read issue #418's thread for a maintainer position on wrapper-vs-provider placement before posting anything about placement.
7. Check whether the direct `otel/sdk` + `sdk/metric` requires (test-only) are a concern to maintainers; if so, the fix is a `telemetrytest` sub-package or `go.mod` stays as is.
8. Check Crush's current otel usage for double-recording risk against `WithTracerProvider` on agents.

**Repo hygiene from this session**

9. Remove the `/tmp/pr450` worktree (`git worktree remove /tmp/pr450`) when the review is concluded.
10. Drop `refs/remotes/upstream/pr-450` in `/home/lars/forks/fantasy` once no longer needed.
11. Reconcile the untracked `docs/` in this checkout (git status showed `?? docs/` at session start and still at report time) with the `local-memory` branch, as the previous report intended.
12. Resolve the two `git stash` entries noted in the predecessor report (stash@{0} is redundant with the memory commit).
13. Diff upstream's `.golangci.yml` against the fork's and record in `AGENTS.md` whether the fork config is a strict superset.

**Carried over from the predecessor report (not touched this session)**

14. Re-run `go test -race` at the six PR tips (#417, #420, #421, #422, #433, #434).
15. Re-run the mutation checks (each new test fails with its branch disabled) at the rebased tips.
16. Merge the six PRs into one local revision to prove they compose.
17. Check whether the 12 `action_required` fork workflow runs have been approved; if not, note it in TODO_LIST.
18. Check #417 for a review since 2026-12-06 00:12.
19. Check #420/#421/#422 for reviews since the rebase sweep.
20. Check #433/#434 for reviews; the rate-limit merge chain (#433 → #434 → crush bump → catwalk switch) is blocked on it.
21. Verify the synthetic 429 `Retry-After` probe from `AGENTS.md` when quota is exhausted; drop the caveat if headers exist.
22. Locate the real upstream PR template before any discussion post (two guessed paths 404'd).
23. Keep the ping policy: silent on green unreviewed PRs; revisit date 2026-10-31 has passed, so decide explicitly whether to revise the policy.
24. Re-clone-durability: confirm both `AGENTS.md` copies (`art-fantasy` and `fantasy`) are byte-identical on the shared sections.
25. Confirm `docs/drafts/discussion-rate-limit-deadlines.md` is still accurate against the current #433 head.
26. `providers/kronk` `libffi.so.8` panic on this host: record the Nix fix or mark the package untestable locally in `AGENTS.md`.

**Quality follow-ups on the fork's own work**

27. The dupl threshold question: #420 enables dupl; confirm 19 remaining clones at threshold 75 are all intentional (corpus/table-driven).
28. Re-verify the `enable-dupl-linter` branch commit `628095a` is contained in `local-memory` history or merged; the branch is still checked out in this checkout's HEAD lineage.
29. Update `TODO_LIST.md` in `/home/lars/forks/fantasy` with the #450 review outcome once a decision on posting is made.
30. Update `FEATURES.md`/`ROADMAP.md` only if the fork decides to ship a patched telemetry ahead of upstream (not recommended; wait for #450).

**Telemetry follow-ups (if #450 lands)**

31. After merge: bump fantasy in Crush and evaluate `WithTracerProvider` wiring end to end.
32. Validate the span names (`invoke_agent`, `agent.step`, `chat {model}`, `execute_tool {name}`) against the backend dashboards before relying on them.
33. Confirm the histogram bucket boundaries (duration up to 81.92s, tokens up to 67M) fit Crush's real traffic.
34. Decide whether Crush wants `InstrumentModel` or agent options as the single recording point (README says: never both).
35. Confirm `error.type = %T` is enough for dashboards, or whether Crush wants `errors.Is`-stable sentinel names.

**Upstream ecosystem**

36. Watch `semconv/v1.39.0`: both GenAI agent operations are `development` stability; the schema URL pin is what makes the attribute names safe.
37. otel `v1.47.0` is now a direct dependency; add it to the dependency-sweep list.
38. Track the `c0abb27` kronk bump (#460) for interaction with the fork's kronk provider changes, if any.
39. Re-check `go 1.27.4` toolchain pin in `go.mod` against the fleet's pinned Go.

**Docs and memory**

40. Write the "how to review an upstream PR in this fork" procedure into `AGENTS.md` (worktree under `/tmp`, `upstream/pr-<n>` ref, merge-tree first, fork lint config via `-c`, `trash` for scratch files).
41. Record in `AGENTS.md` that `git restore` and `rm -f` are hook-blocked in this checkout and what the replacements are (it is in the global file; the project file could name the local consequence).
42. Archive/annotate this report's predecessor items that are now done (docs-health ANNOTATE mode).
43. Keep `docs/status/` reports free of "happy to" phrasing; scan the last three reports once.

**Triaged out (listed for completeness, not recommended now)**

44. Writing a competing telemetry implementation in the fork. No: #450 is close and its privacy stance is correct.
45. Filing an upstream issue about finding 1 before the author rebases. No: it belongs in review comments on the PR.
46. Adding telemetry tests to `providertests` with VCR cassettes. Not yet: wait for the API surface to settle post-merge.
47. Re-cloning either checkout. No: the 2026-10-24 re-clone already wiped uncommitted work once.
48. Force-pushing anything in the fork. No.
49. Posting the rate-limit discussion. No: ping policy, post only when a maintainer asks.
50. Closing #418 manually. No: closes on merge of #450.

## g) Questions I cannot answer myself

1. **Should this review be posted upstream on PR #450, and in what shape?** Options: (a) full 6-finding table as a review, (b) only the blocking items (rebase note is already there; the confirmed `ctx.Err()` bug and the duration inflation), (c) nothing, since Lars is a frequent contributor but the author has been unresponsive to the conflict ping since 2026-11-13. I can draft in Lars's voice but cannot decide the social call.
2. **If the author stays unresponsive, do you want the fork to carry a rebased + fixed version of this PR** (new PR replacing #450, or a fork-only branch feeding Crush)? That changes what "done" means for items 1-8 in (f).
3. **Is the untracked `docs/` directory in this checkout meant to be committed to `local-memory`?** `git status` shows `?? docs/` both at session start and now, while `local-memory` is the memory branch. I can commit it, but I cannot tell whether it is deliberately uncommitted scratch or the intended content of the next memory commit.

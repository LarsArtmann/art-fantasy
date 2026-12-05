# Fantasy Development Guide

## Commands

- **Build**: `go build ./...`
- **Test all**: `task test` or `go test ./... -count=1 -timeout=30m`
- **Test single**: `go test -run TestName ./package -v`
- **Lint**: `task lint` or `golangci-lint run`
- **Lint fix**: `task lint:fix`
- **Format**: `task fmt` (uses `gofumpt`, not `gofmt`)

## Style Notes

- Prefer `cmp.Or` for defaults
- Struct tags `json`, `description`, `enum` drive schema generation
- `charm.land/x/vcr` for HTTP test recording (not go-vcr)

## Project Layout

- `/` — Core package `fantasy`: Provider, LanguageModel, Agent, Content, Tool, errors, retry
- `/providers/{openai,anthropic,google,bedrock,azure,openrouter,openaicompat,vercel,kronk}`
- `/object` — Typed structured outputs: `object.Generate[T]`, `object.Stream[T]`
- `/schema`, `/jsonrepair` — JSON schema generation and repair utilities
- `/providertests` — Integration tests with VCR cassettes in `testdata/`

## Testing

- Env vars: `FANTASY_<PROVIDER>_API_KEY`, loaded from `.env` via godotenv
- VCR recorder injected as `http.Client` transport

## Fork & Upstream Workflow (charmbracelet/fantasy)

- All VCS work happens in the jj clone `/home/lars/forks/fantasy` (origin = LarsArtmann/art-fantasy fork, upstream = charmbracelet/fantasy). This checkout (`art-fantasy`) is read/research only for code; edits allowed only to `AGENTS.md`/`docs/`. It was re-cloned 2026-10-24, wiping uncommitted files — this section plus `docs/` is the durable fork memory, and it is mirrored to the fork's `local-memory` branch (the jj clone's `AGENTS.md` and any `TODO_LIST.md` there are upstream files, not this memory).
- Fetch at every session start: `jj git fetch --all-remotes`.
- Fork hygiene: fork `main` mirrors `main@upstream` (reset 2026-12-05 to `d68ea452`); work lives only on PR branches; `local-memory` carries memory; closed-PR branches get deleted.
- Six open PRs, all rebased onto `main@upstream` `d68ea452` on 2026-12-05 (commit ids in the status report): #417 `object-parse-failure-error-type` (6b84b9cd), #421 `characterization-tests` (52ac7402), #420 `enable-dupl-linter` (a04bfcbf), #422 `dedupe-test-suites` (e5eeedac), #433 `push-xlrnwtqnkpyk` (5a37a546), #434 `push-nsoqquqxynyp` (eb7d9a76). Merge order: #421 → #420 → #422, and #433 → #434; the bodies name the stacking, GitHub cannot show it as a base because the parent branch lives only in the fork.
- **CI does not run by itself on this fork.** Every workflow run on a pushed branch sits in `action_required` until a maintainer approves it (`gh api repos/charmbracelet/fantasy/actions/runs`), and approval does not survive a force-push. "CI-green" history from an earlier commit proves nothing about the current tip; verify locally (build/vet/test/lint) and say "runs pending approval" instead.
- Rebase: `jj rebase -s 'roots(mine() & mutable())' -o main@upstream` moves every chain at once; `jj rebase -b <bookmark> -d main@upstream` moves one family. Verify locally before pushing. `jj git push --deleted` cannot be combined with `--bookmark`.
- **Rebase invalidates every number in a PR body.** After a rebase, re-measure clone counts, line counts and diff sizes against the branch's own `.golangci.yml` and rewrite the body in the same pass (2026-12-05: five bodies needed it).
- Conflict resolutions that must not be re-derived (2026-12-05): kronk usage fold → upstream's `toUsage`, my `mapUsage` deleted; openai service-tier tests → upstream dropped model gating, so they assert pass-through via `requireServiceTierPassthrough`; openrouter hooks test → upstream owns the file, mine appends one test; #433 → upstream's `RequestID` and my `RetryAt`/`QuotaExhausted` coexist; #417's `object/object_test.go` was renamed `object/generate_parse_error_test.go` because #421 adds that path; #417's five copies of the error conversion collapsed into `object.ParseFailure`.
- **Rebase policy**: rebase immediately when a check is red or the PR conflicts; otherwise at most weekly or when pushing new commits.
- **Ping policy**: stay silent on unreviewed green PRs (#359 pinged 3×, waited 6+ weeks; #400 merged day 14 with zero pings; #419/#423 merged in 0–3 days unprompted). It does not cover the CI-approval gate: those PRs are not green, they are unstarted, and that open question is listed in `docs/status/2026-12-05_20-26_upstream-pr-rebase-sweep.md`.
- **Rate-limit initiative**: merge chain is #433 → #434 → crush bumps fantasy → catwalk switches. Discussion body staged at `docs/drafts/discussion-rate-limit-deadlines.md` (post only when a maintainer asks; first locate the real PR template — two guessed paths 404'd). No local stopgap exists: released fantasy caps header-driven delays at 60s.
- **Synthetic quota probe** (run on a host with the key while quota is exhausted; whether 429s carry Retry-After is UNVERIFIED):
  `curl -si -H "Authorization: Bearer $(cat /run/secrets/synthetic_api_key)" https://api.synthetic.new/v1/chat/completions -d '{}'`
  Key path comes from `programs.crush-config.providers.synthetic.apiKeyFile` (default secretsDir `/run/secrets`); if Retry-After headers exist, no code change needed — drop the caveat here.

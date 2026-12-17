# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md), [SECURITY.md](SECURITY.md), and affected docs.
2. Run focused standalone Go tests for the affected package.
3. Identify owned dependencies and reverse dependants of the affected package.
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.
The root module's decisions and conformance boundary are recorded in the
[specification decision register](docs/specification-decisions.md).

Mutation testing is optional and developer-local, not a PR prerequisite.

Do not fork shared verification workflows, add permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

This library remains experimental and unsuitable for production integrity or
confidentiality. Ordinary verification, stable APIs and published versions do
not resolve the accepted backend, transcript, cancellation, mutable-global or
side-channel limitations in [SECURITY.md](SECURITY.md).

Use Go 1.27.2 for verification; the public module minimum remains Go 1.27.0.
Standalone tests need no sibling repositories:

```bash
GOWORK=off go test ./... -count=1 -timeout=3m
```

No services, test tags or goal ledger are prerequisites. The existing hosted
386 storage-width job remains jointly required with the other CI jobs; it
checks accounting/update conversions, not cryptographic soundness or native
production support.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.
CI also runs a 10,000-iteration fuzz smoke for each of the 23 declared fuzz
targets.

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

The selected cheap state-input regression runs once within two minutes without
race instrumentation or a cryptographic backend campaign. It checks batch,
scratch and result-budget refusals, including the exact resource kind and
temporary-byte accounting:

```bash
GOWORK=off go test ./internal/statemodel -run '^TestSnapshotEnforcesOperationBudgetsBeforeAllocation$' -count=1 -timeout=2m
```

Normal tests run saved fuzz seeds, not active exploration. For a changed
state-transition input boundary, select one target; optional local mutation should
stay in one affected package:

```bash
GOWORK=off go test ./internal/statemodel -run '^$' -fuzz '^FuzzSnapshotTransitions$' -fuzztime=2s -timeout=2m
```

Agent-run Go commands must use and remove a task-owned disposable `GOCACHE`.

Interoperability needs the pinned Rust toolchain and Cargo sources, Go, jq,
Git, diff and shasum; reference and fixture checksums/refusals remain intact.
Run it with `scripts/check-interoperability.sh`. See
[docs/development.md](docs/development.md). Report unavailable or failed
selected checks without implying production security or release readiness
from the ordinary route.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.

# Development and Verification

[Documentation index](README.md) · [Repository entry](../README.md)

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`,
glippy, govulncheck and gosec, with tools pinned in `tools/go.mod`:

```sh
GOWORK=off go test ./... -count=1 -timeout=3m
scripts/check.sh
```

Required also retains the existing 386 accounting job. A sibling checkout or
goal ledger is not required for standalone Go contribution.

The selected local input-budget regression is
`TestSnapshotEnforcesOperationBudgetsBeforeAllocation` in `./internal/statemodel`,
count one with a two-minute timeout. It asserts batch/scratch/result resource
refusals and exact accounting, without a cryptographic campaign or manufactured
race requirement.

Normal tests run saved fuzz seeds, not active exploration. Select one affected
target for a two-second run as shown in [CONTRIBUTING.md](../CONTRIBUTING.md);
package-local mutation is optional for a named risk, not a universal edit gate.
CI runs a 10,000-iteration fuzz smoke for each of the 23 configured targets.

Verkle-specific interoperability remains a package-owned check:
[`scripts/check-interoperability.sh`](../scripts/check-interoperability.sh)
invokes the pinned Go and Rust reference harnesses in
[`interoperability/`](../interoperability/). The reference source and fixture
checksums in [`specification/sources.json`](../specification/sources.json) are
part of those verification contracts.

Pinned Go/Rust interoperability requires Cargo, `rustc`, `jq`, Git, `diff` and
`shasum` in addition to Go. These checks concern the fixed
research profile; they do not resolve the accepted cryptographic limitations
or establish production suitability. [SECURITY.md](../SECURITY.md) remains the
authority for experimental containment and deferred remediation.

Choose the next guide in the [documentation index](README.md)
or return to the [repository entry](../README.md) for installation and ownership.

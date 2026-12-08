# PatchGate Beta Shadow Smoke

Maintainer-owned consumer smoke repository, not an external pilot.

This proposed smoke uses the exact security-fix candidate commit
[`2797d3e10a1eed4bc70e48ff696ed8e2dde1d1aa`](https://github.com/daichunghy/patchgate/commit/2797d3e10a1eed4bc70e48ff696ed8e2dde1d1aa)
from [PatchGate PR #87](https://github.com/daichunghy/patchgate/pull/87).
It is not a published release or an adoption claim.

## Acceptance

- A same-repository pull request invokes the immutable Action with the built-in
  GitHub token, `fail-on: never`, and Check Run delivery enabled.
- There is no checkout or execution of contributor files, no PAT or repository
  secret, and no change to required checks.
- Because the default token cannot read Administration data, an incomplete
  native-control snapshot must yield `evidence_missing` rather than readiness.
- Inspect the resulting Check Run on the exact PR head SHA; a neutral result
  is expected for snapshot rejection. A passing workflow alone does not prove
  Check Run delivery or a complete receipt.

The smoke verifies a bounded, non-blocking delivery path only. It does not
validate full native controls, fork behavior, merge queues, or external use.

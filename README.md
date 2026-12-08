# PatchGate Beta Shadow Smoke

Maintainer-owned consumer smoke repository, not an external pilot.

This proposed smoke uses the exact same-head delivery fix candidate commit
[`6346f782bf973b4145817756e76933dcfafb425c`](https://github.com/daichunghy/patchgate/commit/6346f782bf973b4145817756e76933dcfafb425c)
from [PatchGate PR #92](https://github.com/daichunghy/patchgate/pull/92).
It is not a published release or an adoption claim.

## Acceptance

- A same-repository pull request invokes the immutable Action with the built-in
  GitHub token, `fail-on: never`, and Check Run delivery enabled.
- There is no checkout or execution of contributor files, no PAT or repository
  secret, and no change to required checks.
- Because the default token cannot read Administration data, an incomplete
  native-control snapshot must yield `evidence_missing` rather than readiness.
- Run the same workflow twice and require exactly one Check Run across attempts.
- Inspect the resulting Check Run on the exact PR head SHA; a neutral result
  is expected for snapshot rejection. A passing workflow alone does not prove
  Check Run delivery or a complete receipt.

The smoke verifies a bounded, non-blocking delivery path only. It does not
validate full native controls, fork behavior, merge queues, or external use.

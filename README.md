# PatchGate Beta Shadow Smoke

Maintainer self-test repository for the
[`v0.1.0-beta.4`](https://github.com/daichunghy/patchgate/releases/tag/v0.1.0-beta.4)
PatchGate Action, pinned to the full release commit SHA in the
[shadow workflow](.github/workflows/patchgate-shadow.yml).

Purpose: validate the live consumer path — workflow trigger, API snapshot,
receipt emission and Check Run delivery — from a repository that is **not**
the PatchGate source repository. This is a maintainer smoke, not a consented
external pilot and not adoption evidence.

# Complete external project archive

Owner-approved scope: 2026-12-01. Separate complete external project snapshots from verified reusable `modules/`. This policy is proposed; no project is admitted by this file. The existing Guardian policy remains mandatory.

## Admission requirements
- Owner approval names exact upstream repository; pin full commit SHA and verify tree and file hashes, including submodules and LFS objects where present. Preserve all source, licenses, notices and attribution; record upstream release/ref and acquisition date. If full preservation is not possible or legal, HOLD; never label a partial copy complete.
- Public redistribution rights must be confirmed for all included files and assets; record root and component licenses, obligations and restrictions. Do not archive model weights, secrets, customer data, credentials, or production data. If these are tracked upstream, HOLD rather than silently exclude files from a claimed complete copy.
- Stage outside the public vault in an isolated environment. Do not execute upstream CI, hooks, installers or scripts until reviewed. Use read-only credentials, sandbox tests, bounded resources and no production access. Record actual secret/dependency/security scan results, exact build/test commands and logs, portability evidence, independent reviewer and known blockers.
- Prefer immutable source snapshots under `projects/<slug>/<commit>/source/`, with a sibling `manifest.json` and evidence references. Do not activate upstream workflows in the vault. Do not merge into main until a dedicated project admission check and independent approval are enforced; existing module checks are not a substitute.
- Keep pending intake in `projects/intake/`, clearly marked as records only, not code availability. Librarian must search actual files and manifest and report verified availability, not infer it from intake records.
- Reuse requires a separate target-project authorization, license compatibility review and test. Never modify upstream or silently update existing snapshots.

See [intake issue #3](https://github.com/overurdream-collab/business-code-vault/issues/3). No snapshot has been copied or tested as part of this policy proposal.

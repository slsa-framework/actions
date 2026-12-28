# SLSA actions

GitHub Actions for producing and verifying SLSA attestations.

| Action | Purpose |
|---|---|
| [`attest/actions`](attest/actions) | Watches a GitHub Actions run and attests the artifacts it produced, with [slsa-attester](https://github.com/slsa-framework/attester). Use it through the [`attest_actions.yml`](.github/workflows/attest_actions.yml) reusable workflow, which signs with this repository's trusted identity |
| [`slsa_with_provenance`](slsa_with_provenance) | Generates SLSA source provenance for a push, with the SLSA Source Tool |
| [`store_note`](store_note), [`get_note`](get_note) | Store and read attestations in the commit's git notes |
| [`install/verifier`](install/verifier) | Installs [slsa-verifier](https://github.com/slsa-framework/verifier), verified against its own release provenance |
| [`verify/build`](verify/build) | Verifies a SLSA build provenance attestation and the artifacts it is about |
| [`verify/source`](verify/source) | Verifies a SLSA source provenance attestation, from a file or a commit's git note |
| [`verify/vsa`](verify/vsa) | Verifies a SLSA Verification Summary Attestation and the verifier that issued it |

The actions in the table are composite actions: pin them by commit SHA, pass
inputs through `with:`, and see each action's README for its inputs and
outputs.

The reusable workflow that signs the attestation is not a composite action.
Call it at a release tag that contains it (`v0.2.0` or later), never a branch:
the ref is recorded in the signing certificate and is part of the identity
consumers verify. A commit SHA pin works too, but then consumers must pin that
SHA; see [Pinning and versions](docs/migration-generator.md#pinning-and-versions).

Coming from slsa-github-generator or slsa-verifier? See the
[migration guide](docs/migration.md).

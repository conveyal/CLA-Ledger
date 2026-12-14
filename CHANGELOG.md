# Changelog

## v1.0.1 - 2026-12-14

- The contributor check comment now lists each unmapped commit with its Git
  author name, explains that the author email is not on a GitHub account, and
  gives the two fixes. It also states that `Co-authored-by` trailers, including
  AI coding assistants, are not checked. Author names are sanitized display text
  and never establish coverage.
- Commit metadata is now validated when GitHub cannot map a commit author.
- Added a GitHub Pages signing page and signing instructions in the README.
- Documented the `pull_request_target` policy for CLA checks.
- No workflow input or record-format changes. Consumers upgrade by changing
  both `v1.0.0` references in their caller workflow to `v1.0.1`.

## v1.0.0 - 2026-11-10

- Finalized the unsigned pre-release agreement as `v1.0` and removed draft labels.
- Updated canonical paths, signing instructions, and test fixtures for `v1.0`.
- Named EBP US Inc. as the legal party and license recipient, with authorized
  Conveyal maintainers accepting records on its behalf. Coverage remains limited
  to open-source projects in the Conveyal GitHub organization.
- Clarified that one accepted signature per CLA version covers all current and
  future Conveyal open-source repositories, independently of workflow or refresh
  enrollment. Made the general setup guide repository-neutral.
- Defined covered projects as public repositories in the Conveyal GitHub
  organization, replacing "open-source repository", and updated the signature
  record wording to match.
- Restored the Apache-style patent termination: licenses terminate only for an
  entity that sues over the Contribution or project. EBP may sublicense the
  patent license to recipients of the covered project.
- Restored CSA terms: the "Submitted" definition and "Not a Contribution"
  exclusion, the limit on licensed rights and trademark exclusion, the moral
  rights waiver, the full warranty disclaimer, signature withdrawal and decline,
  signer representations, and the entire-agreement clause.
- Removed corporate authorization records. Every contributor signs an individual
  record; `sign.ts` no longer accepts `--individual`, `--corporate`,
  `--organization`, or `--authorized-id`, and validation rejects corporate paths.
- Signature records now link to the agreement and state its SHA-256 hash instead
  of embedding its text, which keeps signing links short at any agreement length.
- Added `cla/exempt.json`, read from the trusted base branch. Listed accounts,
  initially EBP US Inc. employees, need no signature record. A malformed list
  fails the check closed.

## v0.0.1 — 2026-10-08

First tooling release. Consumers must grant `checks: write` and require the
explicit `Conveyal CLA` check on the PR head. Automatic refresh additionally
needs a `workflow_dispatch` input named `pr_number`; use the complete caller
in [SETUP_PROJECT.md](SETUP_PROJECT.md).

- Added a shared individual-record renderer, `--editor-url`, and opt-in
  personalized signing comments. The maintainer-account browser prototype passed;
  outsider forking remains a rollout check.
- Added the commit-bound `Conveyal CLA` check and fresh-dispatch evaluations.
- Added accepted-record refresh through an enrolled-project allowlist and a
  scoped GitHub App. App installation and credentials are required to enable refresh.
- Verified native editor signing, maintainer acceptance, automatic fresh
  evaluation on the unchanged contribution commit, and comment replacement
  in `conveyal/cla-test`. Testing with an account without write access remains
  required before the production onboarding pilot.
- Selected `v0.0.1` for the first tooling release, independently of agreement versions.

## Initial implementation

- Adapted the Cloud Security Alliance CLA-Ledger under CC BY 4.0 for Conveyal.
- Added an organization-wide CLA and GitHub-native
  individual/corporate record formats.
- Added trusted-base signature validation and fail-closed contribution checks.

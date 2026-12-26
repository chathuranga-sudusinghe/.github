# Changelog

## v1.4.0

Activate the solo review and citation policies published in v1.3.0.

- Record central activation of the v1.3.0 solo review and citation policies and local activation of the solo review policy for this repository. See the [activation record](docs/adoption.md#v130-policy-activation-record) for the effective date and known gaps. [Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25)
- Keep the policy requirements unchanged from v1.3.0. Each other repository still needs its own local activation record for the solo review policy.

## v1.3.0

Adopt AI Agent Governance Framework v3.3.0, publish the solo review and citation policies, and expand the shared Code of Conduct.

- Adopt AI Agent Governance Framework v3.3.0 for this repository, effective 2026-12-26. See the [activation record](docs/adoption.md#v330-activation-record) for the decision, open credential gap, and tool restrictions. [Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25)
- Document the [solo-project review path](docs/repository-security.md#independent-ai-review-for-solo-projects). Once activated, it requires a read-only review by an authorized AI tool that had no role in the implementation, applicable checks, and recorded Owner approval. Independent human review becomes optional for solo projects. Collaborative projects keep their human peer-review requirements. [Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25)
- Add [citation, reference register, and verification evidence requirements](GOVERNANCE.md#references-and-verification-evidence) for all governed projects. [Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25)
- Expand the shared [Code of Conduct](CODE_OF_CONDUCT.md) with explicit scope, expected and unacceptable behavior, and fair and proportionate moderation. The private reporting contact and escalation route are unchanged. [Issue #24](https://github.com/chathuranga-sudusinghe/.github/issues/24)

Publishing this release does not activate the solo review or citation policies. The citation and evidence requirements take effect when the Owner records central activation. Projects pinned to an earlier version keep their recorded baseline until they adopt the new version or record an approved exception. The solo review policy also requires local activation in each repository and takes effect on the date recorded there. Until then, existing baselines and review requirements apply.

Related work: [PR #26](https://github.com/chathuranga-sudusinghe/.github/pull/26), [PR #27](https://github.com/chathuranga-sudusinghe/.github/pull/27), [PR #28](https://github.com/chathuranga-sudusinghe/.github/pull/28), [PR #29](https://github.com/chathuranga-sudusinghe/.github/pull/29), and [PR #30](https://github.com/chathuranga-sudusinghe/.github/pull/30).

## v1.2.0

Document risk-based review and framework adoption for applicable personal engineering projects.

- Define review paths for low-risk solo work and collaborative changes, with independent human review where required. See the [review procedure](docs/repository-security.md#risk-based-change-review).
- Define when projects adopt the AI Agent Governance Framework and the AI/ML Engineering Framework, with approved version pins, local verification, and acceptance. See [framework adoption](GOVERNANCE.md#framework-adoption).
- Add project initialization, migration, and recovery guidance. Make the [README](README.md) the governance entry point and record decisions in the [adoption record](docs/adoption.md#issue-18-review-policy-and-framework-adoption).

The Owner accepted the implementation. Central policy activation and repository-specific activation require separate decisions. The Issue #14 review gate remains in force until its replacement is approved, verified, and activated.

Related work: [Issue #18](https://github.com/chathuranga-sudusinghe/.github/issues/18) and [PR #19](https://github.com/chathuranga-sudusinghe/.github/pull/19).

## v1.0.0

Initial stable baseline for the personal GitHub community-health repository.

- Adopt AI Agent Governance Framework v3.0.1 and document its project instructions, review process, and verification record. See the [adoption record](docs/adoption.md).
- Establish shared community policies, copyright and licensing guidance, contributor access procedures, and a repository security baseline. See the [policy directory](README.md) and [setup and audit checklist](docs/repository-setup-checklist.md).
- Introduce a shared bug or documentation issue form, an issue chooser with blank issues and security and support routes, and a pull request template. Existing local templates retain precedence. See the [template rollout checklist](docs/repository-setup-checklist.md#template-pilot-rollout).

The baseline applies to repositories owned by the personal account. Vora Open Research and organization-owned repositories are outside its scope. The collaborative terms for `retail-demand-framework` and existing repository licenses remain in effect. Repository permissions, branch protections, and template overrides are managed and verified separately.

Related work: [#1](https://github.com/chathuranga-sudusinghe/.github/issues/1), [#3](https://github.com/chathuranga-sudusinghe/.github/issues/3), and [#6](https://github.com/chathuranga-sudusinghe/.github/issues/6).

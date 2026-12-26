# Repository governance

[Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe) retains final authority over direction, access, change acceptance, merges, releases, licensing, deployment, publication, and intellectual property decisions for repositories owned by `chathuranga-sudusinghe`, subject to applicable rights and agreements. Vora Open Research and all organization-owned repositories are outside this policy. Assess rights separately for `retail-demand-framework` and obtain any required collaborator consent.

## Classify before sharing

| Project classification | Operating policy |
| --- | --- |
| Private proprietary | Keep confidential implementations private. Grant approved access only when the available permission level and agreements meet the project's needs. |
| Public portfolio with reserved rights | Publish eligible existing repositories in place after the [publication gate](docs/repository-setup-checklist.md#in-place-public-release-readiness). Preserve engineering history and hosted records wherever disclosure is legally and securely permissible. State the project and asset permissions. Keep confidential material private. |
| Explicitly licensed open source | Publish the approved license and its scope. Retain upstream notices, third-party terms, and existing grants. |
| Collaborative | Establish authority and rights per asset before access, licensing, reuse, or release. Record contributors, agreements, and unresolved questions privately. |

A repository is eligible for proprietary portfolio publication when it belongs to the personal account `chathuranga-sudusinghe`, qualifies for the public portfolio with reserved rights classification, and has verified ownership of the original material proposed for proprietary licensing and verified permission to disclose every other asset in scope. Apply the sole-owned designation rules where applicable. Keep collaborative and excluded projects outside this procedure, and withhold confidential material from disclosure.

### Sole-owned designation

A sole-owned project is one in which Chathuranga Sudusinghe holds the copyright economic rights in the project’s original material, whether created directly or validly assigned, and retains repository governance authority. This designation is separate from the repository classifications above. An open-source project can be sole-owned while its existing license remains in effect. Upstream and third-party assets keep their own ownership and terms. The collaborative project `retail-demand-framework` is assessed separately.

Chathuranga Sudusinghe confirms the designation from the rights records and states it in the project README or local copyright notice. State the assignment requirement there before accepting contributions. Refer unclear terms for clarification before submission or acceptance. Accepting a contribution grants no repository governance authority. A signed assignment of the applicable copyright economic rights in new original work is required before acceptance. Preserve the contributor’s attribution and applicable moral rights. Apply existing licenses and third-party terms to material they cover. See the [contributor access policy](docs/contributor-access.md#onboard).

Classify individual assets separately when a repository contains mixed material. Follow the [intellectual property policy](docs/intellectual-property.md) before publication or a license change.

Keep `enterprise-ai-ml-engineering-framework` deferred for separate assessment. The existing exclusions for Vora Open Research, organization-owned repositories, and the separate rights process for `retail-demand-framework` apply to portfolio publication.

## Contributions and releases

- Use an issue for scoped work and record acceptance criteria before implementation. External pull requests target the integration branch specified by the project, normally `dev`. Use non-closing issue references. For example, use `Refs #3` for this repository’s centralized policies. Chathuranga Sudusinghe closes issues manually once the acceptance criteria, review, and required checks are satisfied.
- `dev` is the default and integration branch for this repository and the baseline branch model for personal projects. Verify each project's live configuration. `main` is reserved for stable releases. For release pull requests to `main`, verify the incoming commits, review, required checks, resolved conversations, and release evidence before merging, tagging, or publishing.
- Release pull requests, protected branch merges, and authorization of releases and deployments are reserved to `chathuranga-sudusinghe`. Contributors may propose and review work. Where GitHub permits public PR creation, a contributor can still open a PR to a protected branch. Apply the policy at review and merge, and enforce update and tag restrictions through supported [repository controls](docs/repository-security.md).
- Determine the staffing model and applicable policy revision before selecting a review path. Solo projects governed by activated Issue #25 follow the [independent AI review procedure](docs/repository-security.md#independent-ai-review-for-solo-projects). Independent human review is optional under that solo policy. Collaborative projects retain their human peer-review requirements. Projects on an earlier approved baseline follow the review procedure recorded for that baseline.
- Review provides evidence for acceptance. Chathuranga Sudusinghe makes the acceptance decision and operates protected merges, protected tag creation, releases, and publication. Keep the affected decision pending while any applicable review, check, or host rule is unsatisfied.
- Before release or operational reliance for consequential AI use or scientific claims, obtain the review required by the project's applicable policy. Collaborative work requires qualified independent human review of the relevant domain before that release or reliance. Before publishing code, data, models, artifacts, or results, verify sharing rights, attribution, evidence, and known limitations. Record consequential decisions and corrections in the affected project.
- For an in-place private-to-public change, Chathuranga Sudusinghe approves the exact disclosure scope and operates the visibility change after documented [Owner-led legal and licensing due diligence](docs/intellectual-property.md#proprietary-portfolio-licensing-standard-v10), the security review required by the project's applicable policy, and verification of the [publication gate](docs/repository-setup-checklist.md#in-place-public-release-readiness). Keep the repository private while any required evidence or material legal, licensing, confidentiality, or security finding is unresolved.

## References and verification evidence

These requirements take effect when the Owner accepts the exact released revision and records that acceptance as the central activation decision under the [verification and activation procedure](docs/repository-setup-checklist.md#review-policy-verification-and-activation). Projects pinned to an earlier version follow their recorded baseline until they adopt the new version or record an approved exception. [Issue #25 adoption status](docs/adoption.md#issue-25-citation-and-evidence-candidate)

Every project governed by this policy must use reliable, authoritative sources for material technical claims and decisions. This requirement applies to solo, team, group, and enterprise projects. Cite each source in the document where the claim or decision appears. Verify that the source is current and applicable to the project's version and circumstances. Follow the [source verification procedure](docs/repository-setup-checklist.md#source-and-evidence-checks). See the [pinned governance baseline](docs/references.md#framework-v330-adoption-sources).

Maintain `docs/references.md` as the project reference register. For each source, record the publisher, source link, version or publication date when available, relevant section, verification date, and where and how the project uses it. Update the register in the same pull request as any new or changed citation. Preserve historical entries for sources that are superseded, withdrawn, or no longer cited.

Record the revision reviewed, what was verified, the commands or procedures used, the observed results, and outstanding gaps in the pull request or a linked project record. Keep sensitive evidence in an approved private record and use redacted references in public materials.

## AI agent operations

Any AI assistance follows the operational instructions approved for that project. See [AGENTS.md](AGENTS.md) and the [adoption record](docs/adoption.md) for role assignment, scope approval, acceptance, and restricted Git and GitHub operations.

## Framework adoption

Use this central `.github` repository as the governance entry point for applicable new and existing personal projects. Apply the ownership, rights, collaboration, confidentiality, security, publication, and organizational boundaries above. GitHub displays supported community defaults as a fallback. Each project approves its framework pins, installs its local instructions, and verifies its technical controls through the [project adoption procedure](docs/repository-setup-checklist.md#project-initialization-and-migration).

| Authority | Responsibility |
| --- | --- |
| Central `.github` policy | Repository governance, review, security, and mandatory framework adoption. |
| AI Agent Governance Framework | AI tool authority, permissions, oversight, and operational safeguards. |
| AI/ML Engineering Framework | Technical methods, lifecycle, architecture, engineering requirements, and evidence. |
| Adopting project | Applicability, approved versions and commit pins, local requirements and implementation, verification, and acceptance. |

**AI agent governance.** This requirement applies when an AI tool assists with a project's engineering work, including implementation, review, or validation. Before using the affected tool path, the project must adopt and verify project-specific governance under an Owner-approved AI Agent Governance Framework release and exact commit. Keep the operative instructions and mandatory safeguards in the project's applicable instruction chain.

**AI/ML engineering.** A project that develops, evaluates, deploys, or maintains material AI/ML functionality must adopt an Owner-approved released AI/ML Engineering Framework version. Assess materiality from the role AI/ML plays in the project's behavior, deliverables, or claims. Examples include software that relies on model outputs and research that reports model evaluation results. Using AI tools to assist other engineering work triggers the agent-governance requirements above. Record the Owner's applicability decision under the [project procedure](docs/repository-setup-checklist.md#project-initialization-and-migration). The portfolio publication deferral for `enterprise-ai-ml-engineering-framework` applies to publication. Adoption applicability needs its own decision.

**Activation and version changes.** The Owner activates an exact central policy revision through the [verification and activation procedure](docs/repository-setup-checklist.md#review-policy-verification-and-activation). That decision establishes the central requirements for the approved scope. The Owner separately approves each project's verified framework adoption and each repository's local review activation. Follow the [Issue #25 effective-date rule](docs/repository-setup-checklist.md#issue-25-solo-policy-effective-date) for the solo policy. Keep existing approved baselines effective until their verified replacements take effect. When an applicable project lacks a verified baseline or approved release, follow the [pending adoption procedure](docs/repository-setup-checklist.md#pending-adoption).

The central policy can take effect before an approved AI/ML Engineering Framework v3.0.0 release. Mandatory adoption of that version requires an Owner-approved stable release, verification of its tag and exact commit, an Owner decision on applicability, migration and activation conditions, and project-specific verification and acceptance. See the [framework source and release status](docs/references.md#issue-18-framework-adoption-sources).

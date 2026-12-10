# Personal GitHub policies

This `.github` repository is the starting point for engineering and repository governance across applicable new and existing personal projects owned by [Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe). Vora Open Research and all organization-owned repositories have independent governance and licensing. `retail-demand-framework` is a collaborative ownership and licensing exception.

## Start here

- **Starting a project or migrating an existing one?** Check [repository classification and scope](GOVERNANCE.md#classify-before-sharing), then use [project initialization and migration](docs/repository-setup-checklist.md#project-initialization-and-migration) to identify the applicable requirements, record approved framework versions, and plan local verification. The checklist includes an [Engineering and Governance section](docs/repository-setup-checklist.md#engineering-and-governance-readme-section) for project READMEs.
- **Preparing or reviewing a change?** Use the [contribution and release policy](GOVERNANCE.md#contributions-and-releases) and the project's current review rules. This repository follows the [existing sole-maintainer procedure](docs/repository-security.md#independent-review-for-sole-maintainer-repositories). The [Issue #18 candidate](docs/repository-security.md#risk-based-change-review) uses change risk and affected controls to determine the review required, with an Owner-reviewed path for eligible low-risk solo work and independent human review for collaborative and higher-risk changes.

## How governance is organized

| Where to look | Responsibility |
| --- | --- |
| [Central repository policy](GOVERNANCE.md) | Repository governance, security, review, and when framework adoption applies. |
| [AI Agent Governance Framework baseline](docs/references.md#governance-sources) | AI tool authority, permissions, oversight, and operational safeguards. |
| [AI/ML Engineering Framework](docs/references.md#issue-18-framework-adoption-sources) | Technical engineering methods, lifecycle, architecture, and engineering evidence. |
| [Adopting project](docs/repository-setup-checklist.md#project-initialization-and-migration) | Applicability, approved pins, local instructions and controls, verification, and acceptance. |

## Policy directory

| Policy | Use it for |
| --- | --- |
| [Governance](GOVERNANCE.md) | Repository classification, decision authority, contributions, and releases |
| [Copyright](COPYRIGHT.md) and [intellectual property](docs/intellectual-property.md) | Reserved rights, applicable licenses, permissions, and infringement |
| [Contributor access](docs/contributor-access.md) | Onboarding, agreements, confidential access, and offboarding |
| [Repository security](docs/repository-security.md) and [setup checklist](docs/repository-setup-checklist.md) | Control selection, configuration, and evidence |
| [Conduct](CODE_OF_CONDUCT.md), [contributions](CONTRIBUTING.md), [security reporting](SECURITY.md), and [support](SUPPORT.md) | Community participation and reporting |
| [References](docs/references.md) | Sources, applicability, and verification limits |

## GitHub defaults

GitHub can display this public `.github` repository's [code of conduct](CODE_OF_CONDUCT.md), [contribution guide](CONTRIBUTING.md), [security policy](SECURITY.md), and [support guidance](SUPPORT.md) in public and private repositories owned by the account. GitHub metadata confirms `dev` as the default branch for this repository. Verify live delivery of the updated policies after publication. GitHub first looks for each supported file in the destination repository. Where several locations are supported, the order is `.github/`, the repository root, then `docs/`. The fallback appears on supported GitHub surfaces and stays outside destination Git history, downloads, and clones. [GitHub default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)

Each project manages its README, licenses and asset notices, `AGENTS.md`, local `COPYRIGHT.md` or `GOVERNANCE.md` where needed, specialized templates, `CODEOWNERS`, workflows, security controls, and private agreements and access records. GitHub does not inherit `AGENTS.md`, `COPYRIGHT.md`, `GOVERNANCE.md`, or `LICENSE` through community defaults. The inherited policies link to the central documents. Their display creates no signed agreement or technical enforcement and leaves existing licenses and third-party rights in effect.

### Issue and pull request templates

The Issue #6 pilot adds a [bug or documentation problem form](.github/ISSUE_TEMPLATE/bug_or_docs.yml), an [issue chooser configuration](.github/ISSUE_TEMPLATE/config.yml) with blank issues and security and support links, and a [pull request template](.github/pull_request_template.md). Use the affected project's integration branch for contributions, normally `dev`. Release pull requests to `main` remain under the existing release policy.

A valid local issue template or local chooser configuration in `.github/ISSUE_TEMPLATE/` replaces the inherited issue-template set, including its contact links. A supported local PR template takes precedence over the shared PR template. GitHub enforces issue-form required fields only in public repositories. PR checklist text is editable. Apply review and merge requirements through the project's existing controls. [GitHub defaults](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) · [GitHub form schema](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema)

Before publishing the pilot on `dev`, confirm the inheritance scope and exclusions using the [rollout checklist](docs/repository-setup-checklist.md#template-pilot-rollout). A project with specialized intake maintains its own forms and any contact routes it still needs.

## AI agent governance

- **This repository** uses the v3.0.1 agent-governance baseline documented in [AGENTS.md](AGENTS.md) and the [adoption record](docs/adoption.md). See that record for verified paths and evidence gaps. Each project approves its own pin and verifies its effective instructions and controls through the [pinned adoption procedure](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/ff14ec65e23bdb44577a995c3c21a4aef453d753/docs/project-adoption.md), which requires authorized access.
- **Issue #18** is a [policy candidate](docs/adoption.md#issue-18-review-policy-and-framework-adoption). The Issue #14 review gate remains in force. The adoption record tracks the [review dispositions](docs/adoption.md#issue-18-technical-review-disposition), verification, Owner acceptance, central activation, and this repository's separate review activation.
- **AI/ML Engineering Framework v3.0.0** is under development. Mandatory adoption depends on an approved stable release and the [project adoption and activation requirements](GOVERNANCE.md#framework-adoption).

## Personal profile

GitHub renders the [live personal profile README](https://github.com/chathuranga-sudusinghe/chathuranga-sudusinghe/blob/main/README.md) from the public username-named repository. The [copy here](profile/README.md) is a reference snapshot. The `.github/profile/README.md` rendering convention applies to organization profiles. [Personal profile requirements](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) · [Organization profile requirements](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile)

The initial community policies drew on [Vora Open Research's community documentation](https://github.com/vora-open-research/.github) for context.

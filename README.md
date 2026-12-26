<h1 align="center">Personal GitHub Policies</h1>

<p align="center"><strong>Community standards and engineering governance</strong></p>

Shared community policies, contribution guidance, and repository setup procedures
for applicable personal GitHub projects owned by [Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe).

> **Framework status:** See the [effective framework record](docs/adoption.md#effective-framework)
> for this repository's approved pin, framework procedures, and adoption decisions.

## Contents

- [Overview](#overview)
- [Start here](#start-here)
- [How governance is organized](#how-governance-is-organized)
- [Policy directory](#policy-directory)
- [GitHub defaults](#github-defaults)
- [AI agent governance](#ai-agent-governance)
- [Personal profile](#personal-profile)

## Overview

This repository is the governance starting point for applicable new and existing
personal GitHub projects. Use it to find the policies for setting up a project,
submitting a change, or reporting a concern. Vora Open Research and all
organization-owned repositories have independent governance and licensing.
`retail-demand-framework` is a collaborative ownership and licensing exception.

## Start here

- **Starting a project or migrating an existing one?** Check [repository classification and scope](GOVERNANCE.md#classify-before-sharing), then use [project initialization and migration](docs/repository-setup-checklist.md#project-initialization-and-migration) to identify the applicable requirements, record approved framework versions, and plan local verification. The checklist includes an [Engineering and Governance section](docs/repository-setup-checklist.md#engineering-and-governance-readme-section) for project READMEs.
- **Preparing or reviewing a change?** Use the [contribution and release policy](GOVERNANCE.md#contributions-and-releases) and the project's recorded review baseline. See the [adoption record](docs/adoption.md#issue-25-citation-and-evidence-candidate) for the solo review candidate and its activation requirements.

## How governance is organized

| Where to look | Responsibility |
| --- | --- |
| [Central repository policy](GOVERNANCE.md) | Repository governance, security, review, and when framework adoption applies. |
| [AI Agent Governance Framework](docs/adoption.md#effective-framework) | Effective version and authoritative procedures for AI tool use. |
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

- **This repository** follows [AGENTS.md](AGENTS.md) and the [effective framework record](docs/adoption.md#effective-framework). That record links the applicable upstream procedures and records verification evidence.
- **Issue #18** records the earlier [risk-based review and framework adoption candidate](docs/adoption.md#issue-18-review-policy-and-framework-adoption). Issue #25 replaces its proposed low-risk-only solo review path for projects that activate the new policy. The framework adoption guidance and risk-based review depth still apply. The Issue #14 review gate applies while its baseline is in force.
- **[Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25)** proposes citation and evidence requirements and a solo review procedure. After local activation, solo projects require independent AI review, applicable checks, and Owner approval. Independent human review is optional. See the [adoption record](docs/adoption.md#issue-25-citation-and-evidence-candidate) for the Owner's decision and transition.
- **AI/ML Engineering Framework v3.0.0** was recorded as under development as of 2026-12-10. Mandatory adoption depends on an approved stable release and the [project adoption and activation requirements](GOVERNANCE.md#framework-adoption). [Recorded status and limits](docs/references.md#issue-18-framework-adoption-sources)

## Personal profile

GitHub renders the [live personal profile README](https://github.com/chathuranga-sudusinghe/chathuranga-sudusinghe/blob/main/README.md) from the public username-named repository. The [copy here](profile/README.md) is a reference snapshot. The `.github/profile/README.md` rendering convention applies to organization profiles. [Personal profile requirements](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) · [Organization profile requirements](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile)

The initial community policies drew on [Vora Open Research's community documentation](https://github.com/vora-open-research/.github) for context.

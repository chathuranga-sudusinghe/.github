# References

Sources were checked on 2026-12-07 for this documentation-only repository. Published vendor pages may change independently of installed builds. Keep prior entries when adding a new edition or tool surface. The [adoption record](adoption.md) tracks candidate decisions and evidence.

## Governance sources

| Publisher and source | Edition and sections | Use and limits |
| --- | --- | --- |
| Chathuranga Sudusinghe, private [AI Agent Governance Framework](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/tree/ff14ec65e23bdb44577a995c3c21a4aef453d753) | Release v3.0.1, 2026-11-29. README, changelog, [core §§1–13](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/ff14ec65e23bdb44577a995c3c21a4aef453d753/docs/governance-core.md), [adoption §§1–5](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/ff14ec65e23bdb44577a995c3c21a4aef453d753/docs/project-adoption.md), [tool governance](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/ff14ec65e23bdb44577a995c3c21a4aef453d753/docs/ai-tool-governance.md) | Authoritative for operational instructions, clause mapping, branch roles, review and evidence. The release tag matched the pinned commit in GitHub's authenticated comparison and in a local read-only lookup. The Owner confirmed private visibility. Use an Owner-approved read-only path for the pinned procedures. |

## GitHub platform sources

| Publisher and source | Published section | Use and limits |
| --- | --- | --- |
| GitHub, [Default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) | About default files, supported file types and repository requirements | Public source repository, per-file fallbacks, location precedence, destination visibility, and exclusion from destination clones and packages. Local inspection only for this candidate. |
| GitHub, [Personal profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) and [organization profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile) | Personal prerequisites and adding a public organization profile README | Distinguishes the live username-repository README from the organization's `profile/` convention. |
| GitHub, [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) | Linked issues, pull requests and closing keywords | Describes default-branch closure, commit-message keywords and manual links. Live closure settings and merged behavior remain pending. |
| GitHub, [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request) | Review approval and author restrictions | GitHub excludes PR author self-approval. The applicable review requirements and availability of eligible human reviewers remain pending verification. |
| GitHub, [Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) and Apache Software Foundation, [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | License location and redistribution conditions, Apache-2.0 January 2004 | Repository-level license inclusion and applicable notices. This adoption makes no licensing decision for any repository or third-party material. |
| GitHub, [Reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) | Creating and calling a reusable workflow | A consuming repository defines a caller. No workflow was introduced. |
| GitHub, [Private vulnerability reporting settings](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository), [private reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately), and [reporting abuse](https://docs.github.com/en/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam) | Repository enablement, private submission, and reporting a user | Supports the README's per-repository guidance and verifies the destinations used by the preserved security and conduct policies. No live settings were verified. |

## Tool sources

| Publisher and source | Published section | Tool surface and use |
| --- | --- | --- |
| OpenAI, [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [agent security](https://learn.chatgpt.com/docs/agent-approvals-security), and [rules](https://learn.chatgpt.com/docs/agent-configuration/rules) | Discovery and byte budget, protected paths, network access, command rule scope | Codex Desktop with bundled CLI reported as `0.171.0-alpha.13`. Current docs provide candidate behavior for comparison. The applied limit, active instruction chain, sandbox coverage and separate connector controls remain unverified. |
| Anthropic, [Project memory](https://code.claude.com/docs/en/memory) and [permissions](https://code.claude.com/docs/en/permissions) | When Claude Code reads AGENTS.md, project instruction modes and deny rules | The prior reviewer reported Claude Code `2.1.325`. The documented discovery path requires v2.1.277 or later, subject to mode and parent instruction files. Recheck effective session behavior. |

## Project and profile sources

- [Issue #1](https://github.com/chathuranga-sudusinghe/.github/issues/1) and the Owner's 2026-12-07 approval in the implementation conversation identify the scope, approved pin and acceptance gates. The issue is public. Keep nonpublic control evidence in the Owner's approved record.
- Chathuranga Sudusinghe's public [personal profile README](https://github.com/chathuranga-sudusinghe/chathuranga-sudusinghe/blob/main/README.md), Git blob `1e8a72e2d8e25aa7e461aaa968a6b32ccdd06a6f`, is the source of the [local reference copy](../profile/README.md). Verified against the public default branch for this review.
- [Vora Open Research community documentation](https://github.com/vora-open-research/.github), public README blob `10d0bde5013e476b82090fcc199c8efeae4d82bd`, is historical context for the initial policies. A reuse licence was not established by this review. This candidate neither imports Vora text nor makes a licensing claim about Vora material.

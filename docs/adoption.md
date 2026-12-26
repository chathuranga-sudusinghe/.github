# Framework adoption record

## Effective framework

This is the project index for the effective framework pin and its procedures. The upstream framework supplies the shared rules. This repository records its local instructions, review policy, adoption decisions, and verification evidence.

| Item | Record |
| --- | --- |
| Effective pin | [v3.3.0](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.3.0) at [`a38ceee57d0f743cd92b96d56c3bad8b0152cc07`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/commit/a38ceee57d0f743cd92b96d56c3bad8b0152cc07) from the effective date in the [activation record](#v330-activation-record). Until that date, use the [approved transition baseline](#approved-transition-and-rollback-baseline). |
| Pinned procedures | From the recorded effective date, use the v3.3.0 [governance core](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/governance-core.md), [project adoption procedure](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/project-adoption.md), and [AI tool governance](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/ai-tool-governance.md). |
| Local review policy | [v1.3.0 policy activation record](#v130-policy-activation-record). |

At each adoption or upgrade, check the [latest published upstream release](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases). Record the check date, latest published tag, selected tag and resolved commit, affected safeguards, and the Owner's adoption decision and effective date. If the latest release cannot be adopted, record why and keep the current pin in force. Use the effective pin and its procedure links for operational work. Keep the previous adoption and source records for traceability and rollback.

## Baseline and decision

This section records the initial candidate. See the [Issue #1 closeout record](#issue-1-verification-and-closeout) for later evidence.

| Item | Record |
| --- | --- |
| Status | Implemented candidate. Independent review, effective instruction loading, enforcement verification and final Owner acceptance are pending. |
| Owner and tracker | [Chathuranga Sudusinghe](https://github.com/chathuranga-sudusinghe), [Refs #1](https://github.com/chathuranga-sudusinghe/.github/issues/1). |
| Framework | [v3.0.1](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.0.1), released 2026-11-29. Verified commit [ff14ec65e23bdb44577a995c3c21a4aef453d753](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/commit/ff14ec65e23bdb44577a995c3c21a4aef453d753). GitHub compared the tag with the commit as identical. The local annotated tag also resolved to that commit. |
| Prior pin | None recorded. The earlier root instructions were part of the initial community-policy draft. |
| Project revision | Uncommitted candidate based on `3fbd15ab3ac4a4d15cd954ba46f15f64d4164feb` on `docs/issue-1-adopt-framework-v3-0-1`. At entry the index was empty, `README.md` was modified, and seven Markdown files were untracked. |
| Approval evidence | On 2026-12-07 the Owner approved the pin, branch roles, deviations and six-file scope in the implementation conversation, and confirmed branch readiness. The Owner also confirmed the framework is private and approved the documentation fixes from the candidate review. Issue #1 tracks the public scope and criteria. Preserve detailed approval evidence in the Owner's governed record. Final acceptance is pending. |

The master framework and its release links require authorized access. The pinned release was verified using authenticated read-only access and a local read-only lookup in the implementation context. Future agents and reviewers need an Owner-approved read-only route for their tool and task. The Owner may provide an approved local copy at the pin or authorized read-only access. Apply the existing permission gates to any access outside the repository. If the required procedure is unavailable, pause that work and ask the Owner. Framework privacy does not change the mandatory safeguards or the approved deviations below.

**Visibility update, 2026-12-26.** The access description above records the initial adoption. The GitHub connector reported the framework as public, and the independent reviewer read the released framework anonymously. See the [v3.3.0 source record](references.md#framework-v330-adoption-sources). Assigned tools continue to follow the repository's read-only access rules.

## Project profile

- This public personal repository publishes account-level community policies and a reference copy of the personal profile. The v3.0.1 adoption used the standard engineering risk profile, with review and checks scaled to documentation. Primary risks are inaccurate public policy, disclosure, unintended inheritance, instruction bypass, and unauthorized Git or GitHub operations.
- The stack is Markdown and GitHub. The essential root files are community policies, the repository README and instructions. `profile/` holds the reference copy and `docs/` holds adoption evidence and references. The initial adoption snapshot had no ignored project `tmp/`. On 2026-12-26 the Owner approved the root `.gitignore` rule for `/tmp/`, and local `git check-ignore -v` confirmed it covered the R1 checkout. There is no application setup, package manager, runtime service, application test suite, configured linter, formatter, type checker, build, or CI workflow. Local verification is documentation and repository inspection. Keep Git metadata, tool directories, live controls, credentials and private records protected.
- The repository has no project datasets, learned artifacts, test split, evaluation seal, deployment, or operational performance targets. The personal profile copy is public reference material with [recorded provenance](references.md#project-and-profile-sources). Preserve rights and notices for third-party material. No project-specific ethics, institutional, or external AI disclosure requirement was identified in the approved scope. Other repositories assess their own obligations.
- The Owner assigns coding agents and independent reviewers per task. Codex Desktop and Claude Code are candidate surfaces for those roles, subject to the applicable verification and role separation. The root [AGENTS.md](../AGENTS.md) is the AI-use declaration. A read-only Claude review of the pre-implementation tree returned needs changes. The later independent review of the initial implementation is recorded below.
- At the initial adoption snapshot, GitHub reported `main` as the default branch. The Owner designated `dev` for integration and `main` for stable publication. See the [Issue #3 update](#issue-3-centralized-policies) for the verified current branch roles. Issue branches target `dev` for reviewed squash PRs. Use the pinned core's release and hotfix procedure when applicable. Epic branches are excluded from the current approved strategy. Required branch protections, review settings and live closure behavior remain pending Owner verification. Use `Refs #1` through intermediate changes. Manual closure belongs to the Owner after the issue criteria, independent review and required verification are complete. Actual default-branch inheritance is checked after publication.

## Clause coverage and deviations

This clause map and the dated deviations below record the v3.0.1 adoption. For the candidate migration, see the [v3.3.0 safeguard comparison](#safeguard-comparison). The [effective framework record](#effective-framework) identifies which version applies to current work.

| Core | Applicability and loaded location |
| --- | --- |
| G01–G06, §§1–3 | Mandatory. [Authority and permission tiers](../AGENTS.md#authority-and-permission-tiers) carries default-deny, precedence, assigned roles, all tiers and stop conditions. Adoption, profile and enforcement gates are in [Evidence, review, and adoption](../AGENTS.md#evidence-review-and-adoption). |
| §§4, 7.1 | Mandatory. [Issue, branch, and file workflow](../AGENTS.md#issue-branch-and-file-workflow) carries the scope, path and preservation gates. [Security, execution, and checks](../AGENTS.md#security-execution-and-checks) and [Evidence, review, and adoption](../AGENTS.md#evidence-review-and-adoption) cover checks and handoff. |
| §5 | Mandatory. [Git and GitHub](../AGENTS.md#git-and-github) carries Owner operations, narrow issue-write conditions, stop and recovery procedures, branch and manual closure safeguards. The workflow is project-specific. Release, hotfix, issue-write and merge operations are outside this implementation. |
| §§6, 7.2 | Mandatory. [Security, execution, and checks](../AGENTS.md#security-execution-and-checks) carries data and execution boundaries. There are no applicable real-data, model, database, deployment or paid jobs in this project. |
| §§8–10 | Mandatory. [Evidence, review, and adoption](../AGENTS.md#evidence-review-and-adoption) covers source verification, honest claims, independent review, finding disposition, attribution and handoff. |
| §§11–12 | The [project profile](../AGENTS.md#project-profile) and this record describe the applicable documentation and portfolio practices, plus these project-specific choices. Application, analytics, research, agent product, production service and Python stack rules have no implementation surface here. The common safeguards still apply. |
| §13 | Mandatory. [Git and GitHub](../AGENTS.md#git-and-github) and [Evidence, review, and adoption](../AGENTS.md#evidence-review-and-adoption) preserve host, verifier and Owner authority requirements. Runtime coverage is tracked below. |

**Owner-approved adaptations, 2026-12-07**

- **§13, repository files.** Issue and PR templates are managed per project so this account-wide policy repository does not export unrelated defaults. `CODEOWNERS` is also managed per project so ownership and reviewer routing can reflect each project's maintainer assignments. The approved deviation covers the omission of these files here. Record issue references, validation, limitations and reviewer disposition in the issue or PR evidence and retain the required Owner and human review gates. Any mandatory control that requires stronger evidence or tooling remains pending. Preserve required host protections, review gates, scope controls and permissions.
- **§§7.1 and 11.2, repository layout.** Keep the root community health files and the profile reference in their established GitHub-compatible locations. They are essential project files. The Owner explicitly approved preserving them.

The [Issue #6 pilot](#issue-6-template-placement) supersedes the template-placement portion of the §13 adaptation above. `CODEOWNERS` remains project-specific.

## Tool surfaces and verification

| Path | Evidence and status |
| --- | --- |
| Codex Desktop shell | The bundled executable reported `codex-cli 0.171.0-alpha.13` in this Linux/WSL session at the project root. A prior reviewer reported a separate CLI build, `0.174.0`. Treat them as distinct surfaces until verified. Revised candidate size is 13,305 UTF-8 bytes. OpenAI documents a default aggregate project budget of 32 KiB. The effective chain, trust settings, fallback and override order, aggregate budget and enforcement remain pending in a fresh session. |
| Claude Code | The independent candidate reviewer reported `2.1.325` on Linux/WSL at the project root and full instruction loading for the snapshot below. Startup diagnostics and the effective chain were not independently captured. The reviewer reported that direct API reads and an outside-root scratch write were possible and occurred without the required approvals. Keep these paths pending control verification. The `claude` executable was unavailable in the implementation shell. Recheck the revised candidate in a fresh approved session. |
| GitHub and public-source reads | Read-only connector metadata confirmed a public repository with `main` as default, issue #1, and the framework and profile provenance. This establishes those reads only. Connector restrictions, outbound and redirect rules, credential isolation and write denial remain pending by path. |
| Protected branches and GitHub issue writes | Live settings and negative tests were not inspected or modified for this candidate. Verify applicable rulesets, review and check settings, secret scanning, push protection, dependency monitoring as applicable, closure behavior and denial of agent writes. GitHub does not count a PR author's self-approval. Confirm how an eligible human review will be obtained for any required approval and keep the merge pending if that evidence is unavailable. Leave issue writes and all Git changes to the Owner. |
| Alternative paths | IDE, hosted automation, hooks, subagents, direct APIs and CI have no verified operational scope here. Do not enable or rely on them without a scoped inventory and evidence. |

### Verification and rollback

The independent reviewer assessed the initial six-file implementation fingerprint `37bff6e3d2fffe68ba6630310ef23d4d4350a14e000e7f3aca52398eb8c732fc` on 2026-12-07 and returned needs changes. The reported file hashes matched that snapshot. The Owner confirmed that private access is intentional and approved this documentation follow-up. Record the revised snapshot, renewed review and final disposition as separate evidence.

The following SHA-256 hashes were captured before implementation and matched the excluded files after implementation and at independent review.

| Excluded file | Baseline SHA-256 |
| --- | --- |
| `CODE_OF_CONDUCT.md` | `76d6e4ebf5fe58a05bac137629f6b13002229cf1d98e1a02180b9278bf7a16ac` |
| `SECURITY.md` | `cd7998b5cfb1d42b452c4f55407ace15539639a508e3c843e1f860faf236e8b0` |
| `SUPPORT.md` | `88a8d11c8016406176cca5a0d8f74aea48ca1383cb35b5b0408e2065027d63f0` |
| `profile/README.md` | `855cb3d366e36c327d40055b32b98258248ddac056c5a996b7be0c5c5e84f9c3` |

Local checks passed for Git whitespace, the approved branch and base, the empty index, Markdown encoding and trailing whitespace, local links and anchors, the presence of all four tiers and seven clause-map groups, and preservation of the four excluded files. The canonical policy links were checked against their local destination files. Live delivery is pending publication to the public default branch. Application tests, lint, type checks and builds were skipped because this repository has no configured entry points for them.

The [source register](references.md) records the pin, GitHub behavior, and vendor discovery guidance. The Owner should capture redacted fresh-session diagnostics from each approved start directory, confirm the exact candidate and full instruction chain, and verify denial of restricted operations on each enabled path in an approved isolated environment. Use synthetic evidence only for negative tests. Record policy, expected behavior, configured controls and observed enforcement separately. No live control change, production test, or issue-write verification is in this implementation scope.

Keep the prior instruction snapshot and any Owner-held settings evidence for recovery. No prior known-good enforcement state has been verified here. The Owner decides any rollback, restores only a verified snapshot or restricts the affected path, and re-verifies safeguards before resuming. Reopen adoption review if the pin, instruction chain, surface, permissions, data exposure or risk materially changes. Keep historical and negative results when recording the next decision.

## Issue #3 centralized policies

On 2026-12-07 the scope and acceptance criteria in [Issue #3](https://github.com/chathuranga-sudusinghe/.github/issues/3) were approved, the issue branch was confirmed, and read-only access to the same v3.0.1 pin was authorized for this task. Read-only connector metadata confirmed that `dev` is the configured GitHub default. `dev` receives reviewed integration and `main` is reserved for stable releases. The branch `docs/issue-3-centralize-personal-github-policies` started clean at `c0ace31779c53406685fbffeaa0231cf7a34cb84`, matching local `dev` and `origin/dev`. The original adoption evidence above describes its historical snapshot.

The branch-role correction changes where GitHub evaluates default-branch issue closure and serves inherited files. Continue using non-closing references, including `Refs #3`. Verify PR and branch links, incoming commits, and the proposed merge message before integration. Test live inheritance after publication. Chathuranga Sudusinghe closes Issue #3 manually after acceptance. A default-branch metadata read does not verify branch protections or closure behavior.

The candidate uses the same pin, clause map, permission tiers and approved adaptations. The issue's four inherited policy files and linked central documents are human-facing. Each personal project still adopts and verifies agent instructions independently. The Issue #3 connector read covered the pinned governance core, adoption procedure and tool guide, public issue and public repository metadata. Technical denial of writes and tool-path enforcement remain pending. Consult the [Issue #3 source verification](references.md#issue-3-source-verification) for the new policy evidence.

Before accepting the candidate, obtain independent review of its exact snapshot. Record versions, effective instruction paths, precedence, and size or truncation checks in fresh approved Codex and Claude sessions from the root and a representative subdirectory. Check mandatory clause coverage, Owner-only Git and GitHub restrictions and other mandatory control denials on each enabled path in an approved isolated environment. Record actual results separately from the expected policy and configured controls. Restrict any unverified path covered by a mandatory safeguard. Review, effective enforcement, live inheritance, and final Owner acceptance remain pending for Issue #3.

## Issue #1 verification and closeout

The adopted framework remains v3.0.1 at `ff14ec65e23bdb44577a995c3c21a4aef453d753`. On 2026-12-07, Chathuranga Sudusinghe confirmed that the complete verification evidence for [Issue #1](https://github.com/chathuranga-sudusinghe/.github/issues/1) was available and authorized this update.

| Evidence | Record |
| --- | --- |
| Original adoption snapshot | The supplied verification report matched the revised six-file review fingerprint `342e8aad2090edbe51b815c14f958ab0a282be41c99f9ce6b8c42b97c8f07196` to adoption commit `c0ace31779c53406685fbffeaa0231cf7a34cb84`. That commit's `AGENTS.md` was independently confirmed at 13,305 UTF-8 bytes. |
| Independent review | Claude's initial review found documentation changes were needed. The re-review of the revised adoption snapshot passed documentation conformance after findings C1 and C2 were resolved. The later Issue #3 review covered a separate policy candidate published in `be6ec4995d209a6261f3a41114da5cbdfe174711`. |
| Codex startup observations | At the Linux/WSL repository root, a Codex Desktop session reported seeing `AGENTS.md` before its first file read. The historical bundled CLI reported `0.171.0-alpha.13`. A separate build reported as `0.174.0` is a distinct surface. These observations describe startup behavior and the reported versions. |
| Claude startup observations | An earlier Claude Code reviewer reported `2.1.325`. A later Desktop session reported seeing the full project instructions before its first file read and reported SDK `0.3.335` and CLI-on-PATH `2.1.337`. These labels do not identify the Desktop runtime version. Keep the earlier direct API access and outside-root write findings in the verification history. |
| Enforcement and approved paths | The closeout summaries do not reproduce the per-path denial results or the applicable GitHub control evidence. Consult the Owner's governed record for the exact tested snapshot, verified paths, results and remaining restrictions. This update enables no additional paths. Keep paths with unverified mandatory safeguards restricted. |
| Final acceptance | Record the Owner's explicit acceptance and the accepted snapshot in Issue #1 before manual closure. Preserve applicable safeguards, restrictions and the rollback procedure above. |

Refs #1.

## Issue #6 template placement

On 2026-12-07, Chathuranga Sudusinghe approved the hybrid pilot in the implementation conversation. [Issue #6](https://github.com/chathuranga-sudusinghe/.github/issues/6) records the scope, publication conditions, and acceptance criteria. This succeeds the template-placement portion of the original §13 adaptation above. The v3.0.1 pin and mandatory safeguards still apply. The pilot provides one default bug or documentation issue form, one chooser configuration, and one Markdown PR template. Specialized templates, `CODEOWNERS`, licenses, workflows, and project-specific controls remain repository-local.

The pilot applies to eligible personal repositories. Vora Open Research and organization-owned repositories are excluded. Confirm the affiliation and local overrides of any affected personally hosted repository before publishing the defaults. Preserve separate contribution and licensing terms for `retail-demand-framework`. Keep `dev` as the default and integration branch and `main` for stable releases.

The read-only inventory checked default-branch paths in the 22 other public repositories. It looked for issue templates and chooser configuration in `.github/ISSUE_TEMPLATE/` and a legacy issue template at the root. It checked the root, `.github/`, and `docs/` for a single PR template or a `PULL_REQUEST_TEMPLATE/` directory. The inventory found a local PR template in `retail-demand-framework` and no local issue-template sets in those public path checks. Private inventory details are kept out of this public record. Private overrides and any personally hosted Vora Open Research exclusions require confirmation before publication.

The [source-to-decision record](references.md#issue-6-template-pilot) and [rollout checklist](repository-setup-checklist.md#template-pilot-rollout) define the evidence and publication conditions. Template inheritance and local overrides require live verification. Templates do not change required review, approvals, or enforcement. Record outcomes and any exceptions before manual issue closure. If rollback is needed, revert or remove the defaults through an Owner-reviewed change on `dev`, then verify fallback and local overrides again.

Refs #6.

## Issue #14 repository protection

On 2026-12-08, Chathuranga Sudusinghe approved four layered rulesets for this repository and a manual independent-review workflow with a native approval count of zero. The implementation snapshot starts at `8932bd993f918eb2346e9f5cfd324138534781d1` on `chore/issue-14-repository-protection`. The adopted v3.0.1 pin remains in effect. See [Issue #14](https://github.com/chathuranga-sudusinghe/.github/issues/14), the [source record](references.md#issue-14-repository-protection), and the [Owner procedure](repository-setup-checklist.md#repository-ruleset-import-and-verification).

| Evidence | Record |
| --- | --- |
| Live configuration readback | Read-only GitHub results showed four Active rulesets, protected `dev` and `main` branches, and Read access for the designated reviewer. The branch and all-tag targets, rules, bypasses, and zero approval count matched the reusable templates, which use Disabled for import. |
| Manual review | A native approval count of zero allows an otherwise compliant PR to be merged without a platform-required approval. Recorded independent human review remains mandatory under the [sole-maintainer procedure](repository-security.md#independent-review-for-sole-maintainer-repositories). Review depth can scale with risk under the [governance policy](../GOVERNANCE.md#contributions-and-releases). |
| Verification limits | Readback establishes the production ruleset configuration. The sandbox results cover the actors and operations exercised there. Production security behavior, recovery readiness, and the full production release-access boundary remain unverified. Keep account-level verification evidence in the Owner's private record. |

### Independent review follow-up

The Issue #14 implementation session read the authorized governance core, adoption procedure, and tool guidance at `ff14ec65e23bdb44577a995c3c21a4aef453d753` and obtained the live configuration through an authorized read-only GitHub connector. The independent review could not reproduce those reads.

Both `update` rules omit `parameters`, matching the Owner's original GitHub exports and the live branch-update and tag-integrity rules. The official create-request schema makes the parent optional and requires the boolean `update_allows_fetch_and_merge` when that object is supplied. No JSON change was required. All four templates passed local validation against the fully resolved request schema and matched the live targets, rules, and bypass actors with Disabled as the template baseline. The attached schema matched the upstream Git blob at commit `eda9ff5eb228a9b9ff65ea6f0de0bc210dd48bd9`. See [schema provenance and validation](references.md#ruleset-schema-validation).

### Isolated sandbox validation

The Owner tested the four rulesets in the public [repository protection sandbox](https://github.com/chathuranga-sudusinghe/repository-protection-sandbox) on 2026-12-08. Production rulesets were already Active when the isolated tests ran. This was a rollout-order deviation. Future adoptions follow the isolated-first sequence in the [setup checklist](repository-setup-checklist.md#repository-ruleset-import-and-verification).

| Area | Owner-observed results | Independent readback |
| --- | --- | --- |
| Import and settings | All four JSON files imported through the GitHub UI. Saved-settings readback and activation passed. | The connector returned four Active sandbox rulesets. Targets, rules, and bypass modes matched the local templates after accounting for Active versus Disabled. Both `dev` and `main` reported protected. |
| Branch updates | Owner direct push to `dev`, deletion of protected `main`, and force-push to `dev` each returned `GH013`. A push to an unprotected feature branch succeeded. Write collaborator merges into `dev` and `main` were blocked. The Owner's squash merge into `dev` and merge commit from `dev` into `main` succeeded. | GitHub records the Owner as the merging actor for [sandbox PR #1](https://github.com/chathuranga-sudusinghe/repository-protection-sandbox/pull/1) and [sandbox PR #3](https://github.com/chathuranga-sudusinghe/repository-protection-sandbox/pull/3). Their resulting commits have one and two parents, respectively. |
| Review conversations | An unresolved review conversation blocked the merge, including for the Owner. The authorized bypass became available after the Owner resolved the conversation. | GitHub records the subsequent Owner merge in [sandbox PR #2](https://github.com/chathuranga-sudusinghe/repository-protection-sandbox/pull/2). |
| Tags and access | Owner tag creation succeeded through the configured bypass. Updating and deleting an existing tag were rejected, and the original tag commit was preserved. Write collaborator tag creation rejection was manually confirmed without terminal evidence. After temporary collaborator access was removed, effective permission returned to Read. | Saved tag rules confirmed separate creation and integrity rules targeting all tags. |
| Release | The public user did not have a release creation button. Immutable release publication succeeded, and published tag and asset editing were locked in the UI. | The [sandbox release](https://github.com/chathuranga-sudusinghe/repository-protection-sandbox/releases/tag/v0.0.4-release-test) returned `immutable: true` and the expected asset metadata. See the [evidence record](references.md#sandbox-evidence). |
| Public reads | Public repository metadata, README, and repository file retrieval succeeded. | The connector read public visibility, repository metadata, and README content. |

The sandbox tag `v0.0.2-unauthorized-test` was accidentally created with authorized Owner credentials. It provides no evidence of unauthorized creation. GitHub's default branch safeguard rejected the initial deletion attempt against `dev`. The later `main` deletion returned `GH013` and demonstrated the custom rule. Direct push to `main` was not independently tested. The release checks covered UI restrictions and API status, and no API mutation probes were run.

Public portfolio repositories must remain accessible for legitimate professional evaluation by recruiters, developers, and AI-assisted analysis tools. Preserve public reading, documentation retrieval, architecture analysis, technical skill extraction, and inspection of public engineering history. Public access does not grant unrestricted intellectual property reuse or supersede applicable licensing terms. The sandbox reads establish access on the tested paths. Compatibility with every third-party AI tool remains unverified.

Close Issue #14 manually after verifying its acceptance criteria and recording the disposition of remaining evidence gaps. Refs #14.

## Issue #18 review policy and framework adoption

On 2026-12-10, Chathuranga Sudusinghe approved the six-file implementation scope for [Issue #18](https://github.com/chathuranga-sudusinghe/.github/issues/18), accepted F-16, and authorized the README landing page and this append-only record. The open issue was read back with the expanded scope. This approval covers implementation of those two changes and leaves review-driven corrections for F-01 through F-15 subject to separate approval.

| Item | Evidence and status |
| --- | --- |
| Baseline and candidate | The branch `docs/issue-18-risk-based-review-policy` starts at `4bc080cf85e04994eff03e63167c0778f484f484` on `dev`. The four-file candidate supplied for technical review was verified at fingerprint `152b2e000984cd231c5c9f0ee1e8f670d7ba9419543647af87bf1930512cdde2` before the scope extension. The README and this entry are additional changes and require review as part of the revised candidate. |
| Framework baseline and local adaptation | AI Agent Governance Framework v3.0.1 remains pinned at `ff14ec65e23bdb44577a995c3c21a4aef453d753`. The proposed low-risk solo path would change the local manual independent-review requirement described in the [Issue #14 record](#issue-14-repository-protection). The existing [sole-maintainer procedure](repository-security.md#independent-review-for-sole-maintainer-repositories) governs the amendment. Approval of the proposed replacement remains pending. |
| Review and verification | F-16 is Owner-accepted. Disposition of the reported Claude findings and any review-path incident assessment remain pending. Record local documentation checks against the corresponding candidate snapshot. Independent technical re-review, required independent human review, separately authorized isolated scenarios, and current destination control evidence remain pending. The Issue #14 readback and sandbox results are historical evidence for their recorded scope. |
| Acceptance, activation, and recovery | Exact-revision Owner acceptance and policy activation are pending. The current review policy remains effective. Capture and verify the applicable destination configuration and recovery baseline through the [activation procedure](repository-setup-checklist.md#review-policy-verification-and-activation) before relying on the replacement. |
| AI/ML Engineering Framework | The issue records v3.0.0 as under development. Release verification, approval of the exact pin, and destination adoption remain pending under the [framework adoption policy](../GOVERNANCE.md#framework-adoption). |

Refs #18.

### Issue #18 technical review disposition

On 2026-12-10, Chathuranga Sudusinghe approved the findings dispositions and authorized the corrections within the six-file scope. Claude's technical review covered the four-file fingerprint recorded above. The F-16 change and the earlier append produced the six-file correction baseline `5078bd0bb7fbb4a601734f479e25add7a2206f90b3e87899f22c09495c042a5a`. The table records disposition of the findings. Required independent human review and acceptance of the corrected snapshot are separate decisions.

| Finding | Owner-approved disposition | Correction or evidence |
| --- | --- | --- |
| F-01 | Accepted as an evidence gap | The pinned clauses support a conditional Owner-reviewed path that preserves applicable independent review and host safeguards. See the [compatibility assessment](references.md#issue-18-technical-review-verification). |
| F-02 | Accepted | Restored direct pre-activation review links and the distinction between zero native approvals and required manual review. |
| F-03 | Accepted | Defined central policy activation and the separate destination review decision. |
| F-04 | Partially accepted | Named validation, instruction, ownership, ruleset and evidence changes in escalation. Classification uses the currently approved baseline. Periodic sampling was left for separate consideration. |
| F-05 | Accepted | Distinguished authorized AI assistance, human implementation, and review-only support. |
| F-06 | Accepted | Preserved reviewer access, evidence and release boundaries wherever independent review applies after activation. |
| F-07 | Accepted | Added pending-adoption conditions, restrictions and reassessment triggers. |
| F-08 | Accepted | Defined approved public scope and required review evidence before public exposure. |
| F-09 | Partially accepted | Moved issue-specific activation status out of the durable procedures. The README and adoption record link to the actual local status. GitHub's fallback applies to supported community files. |
| F-10 | Accepted | Updated the project README example with central revision, local review status, pending and inapplicable examples, and adaptable evidence links. |
| F-11 | Accepted | Defined one Owner recovery procedure for approved baseline restoration, restrictions and re-verification. |
| F-12 | Partially accepted | Added applicability criteria. The enterprise project's portfolio publication deferral remains separate from its adoption applicability decision. |
| F-13 | Accepted | Consolidated project record requirements and retained activation-specific control checks. |
| F-14 | Accepted as a verification gap | Documented independent [authoritative source checks and evidence limits](references.md#issue-18-technical-review-verification). |
| F-15 | Accepted | The approved scope includes this append-only adoption record. Approval of the replacement gate and activation remain pending. |
| F-16 | Accepted | The root README provides governance navigation while preserving the policy directory and existing exclusions. |

The Issue #14 review gate continues to apply, including to this amendment. The corrected candidate requires targeted technical re-review, independent human review, authorized isolated verification and destination control evidence, and exact-revision Owner acceptance. Central activation and this repository's separate review activation remain pending.

## Issue #25 citation and evidence candidate

**Current status.** The [v1.3.0 policy activation record](#v130-policy-activation-record) records the activation decision, scope, and effective date. The text below preserves the candidate history.

The citation and evidence requirements are a documentation candidate under [Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25). Integration into `dev` follows the required review. The requirements take effect when the Owner accepts the exact released revision and records that acceptance as the central activation decision under the [verification and activation procedure](repository-setup-checklist.md#review-policy-verification-and-activation). Projects pinned to an earlier version continue to use their recorded baseline until they adopt the new version or record an approved exception.

The candidate also includes the independent AI review procedure and its verification cases.

### Owner policy direction recorded on 2026-12-26

Chathuranga Sudusinghe confirmed in the Issue #25 implementation discussion that independent human review and approval are optional for every solo-project change under the proposed policy. Before merging a solo-project PR, require review of the exact diff by at least one authorized AI tool that had no implementation role and differs from the implementation tools. Require applicable checks, recorded review evidence and findings dispositions, and explicit Owner approval. For stable releases and publication, record Owner approval of the exact candidate. Collaborative projects retain their applicable human peer-review requirements. The citation, reference register, and verification evidence requirements apply across all project types governed by the central policy.

The Owner also directed that the [Issue #14 solo review gate](repository-security.md#independent-review-for-sole-maintainer-repositories) be revised to align with the proposed policy. This entry records policy direction. The existing gate remains effective until a replacement is approved and activated under the [verification and activation procedure](repository-setup-checklist.md#review-policy-verification-and-activation).

### Framework v3.3.0 adoption candidate

On 2026-12-26, the GitHub connector resolved `v3.3.0` and `main` to commit [`a38ceee57d0f743cd92b96d56c3bad8b0152cc07`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/commit/a38ceee57d0f743cd92b96d56c3bad8b0152cc07). The tagged framework contains the solo review policy and Tier 1 authority for inactive review-policy drafts after adoption. See the [source verification record](references.md#framework-v330-adoption-sources).

The [migration procedure](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/project-adoption.md#migrate-an-existing-project) allows staged adoption. The proposed first stage is to adopt the drafting authority while retaining this repository's effective local review requirements. Once that adoption takes effect, the Owner can approve the exact files and wording for an inactive Issue #25 draft. Review and integration of that draft follow the effective baseline until the Owner records the adoption decision and effective date for the replacement policy. Configured host approvals and applicable external obligations continue to apply.

On 2026-12-26, the Owner confirmed publication of `v3.3.0` and approved preparing the first-stage adoption draft for Issue #25 in `AGENTS.md`, `README.md`, `docs/adoption.md`, and `docs/references.md`. The Owner authorized the F1–F9 corrections in those four files and selected `v3.3.0` as the sole framework version to adopt. Draft approval and final acceptance are separate decisions. At draft preparation on 2026-12-26, the effective pin was `v3.0.1` at `ff14ec65e23bdb44577a995c3c21a4aef453d753`. See the [effective framework record](#effective-framework) for the current pin.

The Owner requested the root README layout update and approved the N1, N3, and N4 corrections in `README.md` and `docs/adoption.md`. The README retains its role as the governance starting point for applicable new and existing projects owned by Chathuranga Sudusinghe.

The Owner approved the final review findings O1–O5. The adoption-stage scope for Issue #25 includes `AGENTS.md`, `README.md`, `docs/adoption.md`, and `docs/references.md`. It also carries the separately approved root `.gitignore` rule that supports the R1 clean checkout. The local policy edits have their own review scope.

On 2026-12-26, the separate Issue #25 policy candidate was present as unintegrated worktree edits. The coding agent prepared the citation and evidence changes and the initial AI review procedure as a candidate. The Owner reported editing the proposed solo review wording in `docs/repository-security.md`. These edits predate activation of v3.3.0 drafting authority. That authority applies prospectively. Before an agent works on the later policy draft under it, the Owner must approve the exact retained or revised files and wording for that issue. Review the resulting snapshot under the policy then in force.

#### Approved transition and rollback baseline

On 2026-12-26, the Owner confirmed [project commit `be6ec4995d209a6261f3a41114da5cbdfe174711`](https://github.com/chathuranga-sudusinghe/.github/commit/be6ec4995d209a6261f3a41114da5cbdfe174711) as the transition and rollback baseline for `AGENTS.md`. Read-only Git inspection verified that this commit and the draft's `HEAD` contain the same `AGENTS.md` blob, `5295a2b0e58ae3c488d53ce46971b45eaed6fcef`. The baseline uses the framework pin and procedures recorded in the [initial adoption record](#baseline-and-decision) and the [Issue #1 closeout](#issue-1-verification-and-closeout).

Before activation, use an Owner-approved session setup that loads the confirmed `AGENTS.md` revision for operational work and presents the proposed instruction diff as review material. Verify the loaded revision, effective pin, and separation in that session. A manual read of `git show be6ec4995d209a6261f3a41114da5cbdfe174711:AGENTS.md` checks the baseline content. Automatic loading requires separate evidence. Stop affected work if the session cannot demonstrate the required separation.

**Claude Desktop startup evidence, 2026-12-26.** The Owner supplied an R1 report from a fresh session at the root of `tmp/issue-25-r1-baseline`, using Claude Code `2.1.358` (build `b4be434aadc6`) through Claude Desktop. Before any manual file read, the session reported that the checkout's `AGENTS.md` was the only project instruction file visible, that it named the v3.0.1 baseline, and that the parent worktree's draft instructions were absent. Startup path and context observations supplied the loading evidence. A separate local read-only recheck found a clean, detached checkout at `6ae6554756c0cb9a167078f51e165c7f30846819` and confirmed the `AGENTS.md` blob `5295a2b0e58ae3c488d53ce46971b45eaed6fcef` on disk.

**Claude Desktop subdirectory startup evidence, 2026-12-26.** The Owner supplied a separate R1 report from a fresh Claude Code `2.1.358` session launched through the desktop app's Code tab in `tmp/issue-25-r1-baseline/docs`. Before manual reads, the session reported that the checkout's root `AGENTS.md` was loaded through its final section and that no parent draft or `CLAUDE.md` was visible. Separately, `git rev-parse HEAD HEAD:AGENTS.md` and `git hash-object ../AGENTS.md`, rerun from `docs/`, confirmed the same clean, detached revision and expected on-disk blob as the root check.

These results establish observed baseline separation for the two reported Claude Desktop sessions. They are startup-context reports, with no internal loader log or byte-for-byte comparison of the loaded context. Other Claude entry points remain unverified by these checks.

The final Claude review reported the same startup observation from the nested R1 checkout root. [Anthropic's instruction-discovery documentation](https://code.claude.com/docs/en/memory#when-claude-code-reads-agents-md) describes ancestor `AGENTS.md` discovery, so the reported absence of the parent draft differs from the documented general rule. The session reports cover the observed launch paths. They do not establish a general nested-worktree exception. Use the approved baseline for operational work and verify the effective instruction chain on each affected path before relying on it.

**Codex Desktop root-session evidence, 2026-12-26.** The Owner supplied a fresh-session R1 report from `tmp/issue-25-r1-baseline`. The checkout and on-disk hash passed. A local read-only recheck confirmed the clean, detached `6ae6554756c0cb9a167078f51e165c7f30846819` revision and expected `AGENTS.md` blob `5295a2b0e58ae3c488d53ce46971b45eaed6fcef`. At startup, the session saw a project instruction block labelled for the R1 workspace that named the v3.0.1 pin. It saw no separate parent block or adoption-draft note. The source path was inferred from the context and workspace label. With no loader diagnostic or source-file list, automatic loading of the approved file and exclusion of the parent draft remain unverified. The reported CLI version was `0.180.0-alpha.5.1`; the Desktop GUI version was unavailable.

**Final draft review evidence, 2026-12-26.** The Owner supplied a Claude Desktop review of four-file diff SHA-256 `263ebd23960fbe7147ff8d15040a03423885078ea2a33cbffad35e88a574f69d` and the standalone `AGENTS.md` candidate SHA-256 `2ec9f5d47b8a8991aa84a6ab87d859671caa693d2fef02b4727ff749e7d3844b`. The reviewer reported no blocking defects in the draft text and checked both hashes, standalone links, and the simulated effective text. The report covers that snapshot. It did not supply host-control evidence or verify loading of the integrated operational revision.

#### Proposed operational changes for the first stage

The following are exact replacements for review. The approved baseline governs this draft and all work before the effective date. Retain the other operational instructions. The README already links to the effective framework record and needs no version-specific replacement at activation.

Replace the opening paragraph in `AGENTS.md` with:

```markdown
These instructions govern this personal GitHub community-health repository and serve as its AI-use declaration. Use the version and exact commit in the [effective framework record](docs/adoption.md#effective-framework) once the effective date arrives, provided the reviewed activation record was integrated by that date. Until both conditions hold, load and apply the [approved transition baseline](docs/adoption.md#approved-transition-and-rollback-baseline). Stop affected work if the effective baseline or its separation from candidate material cannot be verified. Before affected work, consult the governance core at the commit linked in the applicable record through an Owner-approved, read-only path for the task and tool. Stop and ask the Owner for an approved read path if required procedures are unavailable. Read access grants no authority for direct API calls, downloads, or outside-root reads. Stop if mandatory instructions or controls are missing, unavailable, conflicting, or truncated.
```

Remove the interim status paragraph under `Authority and permission tiers` in the activated revision. Add this bullet immediately after the current Tier 1 bullet:

```markdown
- **Candidate review-policy drafting:** When the effective framework and recorded adoption decision authorize this work, apply the candidate amendment procedure in core §13 on a verified issue branch. For each issue, obtain explicit Owner approval of the exact policy-document files and wording before preparing an inactive draft. Obtain fresh approval if either changes. An inactive draft leaves the effective protection in force throughout preparation, review, integration and later work until the replacement's recorded effective date. This authority excludes enforcement files and live controls, including `CODEOWNERS` used to require review, ruleset definitions and templates, CI workflows that enforce required checks, and managed tool controls. For proposed policy text in an auto-loaded file such as `AGENTS.md`, verify separation from the effective instruction chain before proceeding. Tier 3, protected paths, configured host approvals and current local review requirements apply. Use the adopted framework's solo review procedure only after the separate local review amendment takes effect.
```

Replace the `For material updates` bullet and the `Project profile` paragraph in `AGENTS.md`, respectively, with:

```markdown
- For material updates, read the adoption procedure and tool guidance linked in the [effective framework record](docs/adoption.md#effective-framework). Consult core §§11–13 to assess the staffing model, capabilities, risks, applicable project-type rules, and enforcement. A path is affected when its instructions, tool version, permissions, or controls change, or when applicable verification evidence is missing or no longer valid. Verify installed versions, effective instructions, discovery, precedence, size and truncation, and control coverage in a fresh session on each affected path. Reuse prior evidence only where it still applies to the same path and controls. Before any separately authorized delegation, verify the receiving agent's instruction chain and permissions. Restrict unverified paths. Only the Owner operates live settings, activation and rollback, and accepts the verified snapshot.

This public, personal documentation repository uses GitHub Issues. Work implemented by the Owner with authorized AI assistance follows the solo staffing classification. Reassess changes implemented in whole or in part by another person. The existing local review policy applies until its replacement takes effect. Root community files and the profile reference are essential. The [adoption record](docs/adoption.md) holds branch roles, deviations, tool surfaces and pending evidence. There is no application, runtime dependency, project dataset, trained model, evaluation set, configured CI, or deployment. No agent issue-write or live-control path is verified here. Other personal projects adopt the framework independently.
```

Use the three rows below in the third, reviewed activation-record change. Integrate that change by the recorded effective date. If it cannot land by that date, keep the transition baseline in force and record a revised effective date through the same review process.

```markdown
| Effective pin | [v3.3.0](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.3.0) at [`a38ceee57d0f743cd92b96d56c3bad8b0152cc07`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/commit/a38ceee57d0f743cd92b96d56c3bad8b0152cc07) from the effective date in the [adoption decision](#framework-v330-adoption-candidate). Until that date, use the [approved transition baseline](#approved-transition-and-rollback-baseline). |
| Pinned procedures | From the recorded effective date, use the v3.3.0 [governance core](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/governance-core.md), [project adoption procedure](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/project-adoption.md), and [AI tool governance](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/ai-tool-governance.md). |
| Policy work | [Issue #25 local policy candidate](#issue-25-citation-and-evidence-candidate). |
```

#### Safeguard comparison

| Area | First-stage treatment |
| --- | --- |
| Authority, Git, protected paths, execution and data | Carry forward the current Tier 3 restrictions, Owner-only operations, and confidentiality, evidence and execution gates. The only added drafting authority is the inactive policy-document work defined in [v3.3.0 core §13](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/governance-core.md#candidate-review-policy-amendments). |
| Project classification and verification | Use the staffing model and actual capabilities and risks. The preset framework profile label is retired. Preserve applicable local safeguards and deviations, and verify affected paths before relying on them. Reuse evidence only within its demonstrated coverage. See [framework changelog](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/CHANGELOG.md#v320). |
| Citations and material revisions | From the v3.3.0 effective date, use clickable citations where sources support new or changed material claims or decisions and update `docs/references.md` in the same PR under [core §8.5](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/governance-core.md#85-standards-and-references). Before merging a materially revised diff, obtain fresh review, rerun affected checks, and record renewed Owner approval under [core §9](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/governance-core.md#9-reviews). The central Issue #25 policy follows its own activation decision. |
| Review and activation | The existing local review policy and configured host approvals govern this stage. The [v3.3.0 solo procedure](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/a38ceee57d0f743cd92b96d56c3bad8b0152cc07/docs/governance-core.md#solo-project-review) takes effect for this repository after its separate local policy adoption. Keep v3.0.1 in the historical and rollback records after v3.3.0 becomes the sole effective framework. |

#### Adoption verification and activation procedure

- Identify and independently review the exact first-stage snapshot under the current baseline. Compare mandatory safeguards and review eligibility with both framework revisions. Keep the first-stage scope separate from the Issue #25 policy replacement.
- In fresh sessions on each affected tool path, record tool version, starting directory, loaded instructions, discovery and precedence, relevant limits, and evidence that candidate text supplies no permissions. Verify root and representative subdirectory behavior using the [Codex and Claude Code source record](references.md#framework-v330-adoption-sources).
- Verify applicable host review, code-owner and required-check rules and the affected tool controls. Reuse earlier evidence only where it covers the same authority and execution path. Record outstanding restrictions and use the existing review gate until the replacement takes effect.
- After review of this draft, apply the `AGENTS.md` replacements as the second, separately reviewed change. Keep the effective pin table in force. Integrate the operational candidate under the approved baseline and verify its exact integrated instruction revision in fresh sessions. Use the approved transition baseline for operational work and the replacement text as review material until activation.
- After the required operational verification, prepare the third, separately reviewed activation-record change. Include the effective framework table rows, the dated prior-pin record, the confirmed rollback baseline, the Owner's decision and decision date, the exact accepted operational commit and verification evidence, and the effective date. Set the effective date on or after the decision and completion of required verification. Integrate the reviewed record by that date. Both integration of the activation record and arrival of the effective date are required for the new pin to take effect.
- Treat the later Issue #25 local policy change as its own candidate with exact-file and exact-wording approval.

The first Claude Code review reported `2.1.358` with SDK `0.3.358` on WSL2, starting at repository root. It observed root `AGENTS.md` in context through its final section and applied the v3.0.1 baseline. It did not obtain `/context all` output, inspect managed settings, exercise enforcement, verify a fresh session from `docs/`, or cover Codex. The corrected draft and exact intended instruction revision require further review and verification.

#### Integrated operational revision evidence

On 2026-12-26, the GitHub connector and local Git agreed that `dev` points to [`2f92442d8ec8e556ef7451108ea998f2550fff59`](https://github.com/chathuranga-sudusinghe/.github/commit/2f92442d8ec8e556ef7451108ea998f2550fff59), which integrated the one-file [PR #27](https://github.com/chathuranga-sudusinghe/.github/pull/27). The local and GitHub `AGENTS.md` blob was `e033edc99d672b46b3915925d91f6252f1ddfa85`. The local file SHA-256 matched the reviewed candidate, `2ec9f5d47b8a8991aa84a6ab87d859671caa693d2fef02b4727ff749e7d3844b`. The integrated instructions use the approved transition baseline until the reviewed activation record is integrated by its effective date and that date arrives.

The same read-back showed that `dev` is protected by the active [branch update](https://github.com/chathuranga-sudusinghe/.github/rules/28998181) and [branch integrity](https://github.com/chathuranga-sudusinghe/.github/rules/28997970) rulesets. They restrict updates, deletion and force pushes, and require a PR with resolved conversations. The branch integrity rule lists zero native approvals, no code-owner approval requirement, and no required status-check rule. The branch summary reports no required check contexts. These are observations of configuration. The connector did not establish separate classic protection details or exercise enforcement.

The Owner selected `v3.3.0` for adoption. This entry records the integrated revision and its verified on-disk identity. The earlier Claude Desktop results concern baseline startup in the clean checkout. Use fresh-session evidence for affected tool paths on the integrated revision before recording the final adoption decision and effective date. The [effective framework table](#effective-framework) continues to identify the transition baseline until the reviewed activation record takes effect.

**Integrated wording and startup evidence, 2026-12-26.** The Owner supplied a Claude Desktop report from the main checkout. The reviewer confirmed that the integrated wording keeps the transition baseline in force until the reviewed activation record lands by its effective date and that date arrives. A separate local check matched the integrated blob and SHA-256 above and the approved rollback blob. At startup, the reviewer observed the integrated `AGENTS.md` from the main checkout. Reading the approved baseline afterwards supplied no evidence that it loaded at startup. This session supports the wording and identity checks. Its startup setup did not meet the transition-baseline separation requirement for operational work. The report did not establish the Claude version, cover other launch paths, or test enforcement.

**Separated wording check, 2026-12-26.** The Owner supplied a follow-up Claude report that observed the approved `AGENTS.md` at startup in the clean R1 checkout at `6ae6554756c0cb9a167078f51e165c7f30846819`. The session examined the integrated file at `2f92442d8ec8e556ef7451108ea998f2550fff59` separately through local Git objects and confirmed that both integration by the recorded date and arrival of that date are required for activation. Local inspection confirmed the clean checkout and both file blobs. This evidence covers startup separation and the wording of the integrated file. The reviewer did not consult the pinned governance core or verify the adoption decision, effective date, or control enforcement.

**Temporary checkout cleanup, 2026-12-26.** After the startup evidence was recorded, the Owner removed the R1 worktree. Read-only inspection confirmed that `tmp/` was empty and Git listed only the main worktree. The record above preserves the observed results and the immutable commits and blobs used in those checks.

**Tool-control evidence for the adoption decision.** A further read-only check found the same protected `dev` revision and two active branch rulesets recorded above. The GitHub connector completed the relevant read operations, and local Git reads confirmed that only the main checkout remains. These checks establish the observed read paths and host configuration. They do not establish write denial, outbound restrictions, or credential isolation for the affected Codex Desktop and Claude Desktop paths. Startup observations establish instruction loading only for the sessions they cover. No live denial probes were run.

The [Issue #1 Owner acceptance comment](https://github.com/chathuranga-sudusinghe/.github/issues/1#issuecomment-7486057250) confirms that the Owner verified the approved v3.0.1 tool paths and retained the detailed results and restrictions in the Owner's verification record. The public comment does not identify the exact verified commit or report individual control results. For final adoption, match the Owner's [governed enforcement evidence](#issue-1-verification-and-closeout) to the affected tools, execution paths, and controls. Reuse evidence where its coverage still applies. Restrict any affected path whose required controls lack evidence. Use the [framework tool verification guidance](references.md#framework-v330-adoption-sources) for any gap. The effective pin continues to follow the [effective framework record](#effective-framework) until verified acceptance and activation are recorded.

#### v3.3.0 activation record

This entry follows the [activation procedure](#adoption-verification-and-activation-procedure). Until it is integrated into `dev`, the [transition baseline](#approved-transition-and-rollback-baseline) governs work in this repository.

| Item | Record |
| --- | --- |
| Owner decision | On 2026-12-26, Chathuranga Sudusinghe decided to adopt AI Agent Governance Framework `v3.3.0` and directed its activation. |
| Effective date | 2026-12-26, provided this record is integrated by that date. If integration happens later, revise this date through review before merging. |
| Adopted pin | [`v3.3.0`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.3.0) at [`a38ceee57d0f743cd92b96d56c3bad8b0152cc07`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/commit/a38ceee57d0f743cd92b96d56c3bad8b0152cc07). |
| Prior pin | [`v3.0.1`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.0.1) at [`ff14ec65e23bdb44577a995c3c21a4aef453d753`](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/commit/ff14ec65e23bdb44577a995c3c21a4aef453d753), adopted under [Issue #1](#issue-1-verification-and-closeout) and effective until this record takes effect. |
| Operational revision | `AGENTS.md` at [`2f92442d8ec8e556ef7451108ea998f2550fff59`](https://github.com/chathuranga-sudusinghe/.github/commit/2f92442d8ec8e556ef7451108ea998f2550fff59), blob `e033edc99d672b46b3915925d91f6252f1ddfa85`. See the [integrated revision evidence](#integrated-operational-revision-evidence). |
| Rollback | Restore the [approved rollback baseline](#approved-transition-and-rollback-baseline) and the prior pin. The Owner operates the rollback and verifies the affected safeguards. |
| Local review policy | Unchanged. The Issue #25 solo review policy requires its own approval, review and activation. |

**Credential decision, 2026-12-26.** A read-only check found that credentials with GitHub write access are available in the environment used by the AI tools. This does not meet the `AGENTS.md` requirement to keep push credentials outside agent access. The Owner was informed of the finding and decided to activate `v3.3.0` without changing the credentials. The gap remains open. The rule that reserves Git state changes and GitHub writes for the Owner is an instruction to the tools, with no verified technical block on these paths.

**Tool-path restrictions.** Write denial, outbound restrictions and connector limits have not been tested for the Codex Desktop and Claude Desktop paths. No per-path denial results were found in the public records checked on 2026-12-26. Until evidence is recorded, use these paths for permitted read-only work and Owner-approved file edits that the Owner reviews as a diff. Git state changes and GitHub writes remain Owner-operated. Connectors, delegation, and other paths without recorded evidence remain restricted for project work.

### v1.3.0 policy activation record

This record activates the [Issue #25](https://github.com/chathuranga-sudusinghe/.github/issues/25) policies published in v1.3.0. It follows the [activation procedure](repository-setup-checklist.md#review-policy-verification-and-activation) and the [solo policy effective-date rule](repository-setup-checklist.md#issue-25-solo-policy-effective-date).

| Item | Record |
| --- | --- |
| Accepted policy revision | [v1.3.0](https://github.com/chathuranga-sudusinghe/.github/releases/tag/v1.3.0) at [`d655ab3e82e9e1850dd7d9a3c063349656e6f098`](https://github.com/chathuranga-sudusinghe/.github/commit/d655ab3e82e9e1850dd7d9a3c063349656e6f098). |
| Decision | On 2026-12-26, Chathuranga Sudusinghe accepted this revision, activated the central solo review and citation policies, and approved local activation of the solo review policy for this repository. The PR that integrates this record holds the Owner's approval. |
| Effective date | The later of 2026-12-26 and the date this record is integrated into `dev`, using the +05:30 time zone. |
| Central scope | Applicable personal repositories covered by [GOVERNANCE.md](../GOVERNANCE.md). Projects pinned to an earlier version keep their recorded baseline until they adopt v1.3.0 or record an approved exception. |
| Local scope | This repository, `chathuranga-sudusinghe/.github`. Each other repository needs its own local activation record. |
| Staffing model | Solo project with one maintainer. Changes implemented in whole or in part by another person follow the collaborative review procedure. |
| Framework | AI Agent Governance Framework v3.3.0, effective under the [v3.3.0 activation record](#v330-activation-record). |
| Prior review baseline | The [Issue #14 procedure](repository-security.md#independent-review-for-sole-maintainer-repositories) applies until the effective date. |
| Recovery | Restore the Issue #14 procedure and the policy text at v1.2.0, `41ac62fe7359991391c0762fc62d3fc160713f85`, through a reviewed PR. Follow the [Owner recovery procedure](repository-setup-checklist.md#owner-recovery). |

From the effective date, solo changes in this repository follow [Independent AI review for solo projects](repository-security.md#independent-ai-review-for-solo-projects). Independent human review is optional for those changes. The [citation and evidence requirements](../GOVERNANCE.md#references-and-verification-evidence) also take effect on that date.

**Verification evidence, 2026-12-26**

- **Host controls.** GitHub CLI reads showed a public repository with four active rulesets. Ruleset [28997970](https://github.com/chathuranga-sudusinghe/.github/rules/28997970) requires PRs and resolved conversations on `dev` and `main`, blocks deletion and force pushes, and has no bypass. Ruleset [28998181](https://github.com/chathuranga-sudusinghe/.github/rules/28998181) restricts updates to those branches, with a PR-only bypass for one repository role. Ruleset [28998265](https://github.com/chathuranga-sudusinghe/.github/rules/28998265) restricts tag creation, with a bypass for the same role. Ruleset [28998356](https://github.com/chathuranga-sudusinghe/.github/rules/28998356) blocks tag updates and deletion, with no bypass. Required native approvals are zero. Stale-review dismissal, latest-push approval, code-owner review, and required status checks are not configured.
- **Earlier enforcement tests.** The [Issue #14 sandbox record](#isolated-sandbox-validation) covers only the actors and operations tested in `repository-protection-sandbox` on 2026-12-08, with the limits stated there. Enforcement in this repository was not tested for this activation.
- **Review workflow.** Claude Opus 5.6 reviewed [PR #29](https://github.com/chathuranga-sudusinghe/.github/pull/29), and the revised diff was reviewed again. The reviewer suggested part of the final wording, which the Owner applied. Antigravity with Gemini Helium (High) reviewed [PR #30](https://github.com/chathuranga-sudusinghe/.github/pull/30) and [PR #32](https://github.com/chathuranga-sudusinghe/.github/pull/32), which Claude implemented. The revised diff in PR #32 was reviewed again. Each PR records its findings, and the Owner merged it.
- **Release approval.** [PR #33](https://github.com/chathuranga-sudusinghe/.github/pull/33) records the Owner's approval of the exact v1.3.0 candidate and its local checks. No CI checks are configured.

**Known gaps**

- **Isolated scenarios.** None of the [candidate checks](repository-setup-checklist.md#independent-ai-review-candidate-checks) or the general activation cases were run in isolation for this activation. GitHub does not enforce the AI review requirement, so the Owner checks it manually before each merge.
- **Host readback.** Classic branch protection, the accounts that hold the bypass role, and collaborator access were not checked.
- **Recovery.** An Owner-held settings baseline and the Owner's ability to restore it were not verified for this record.
- **Credentials and tools.** The credential gap and tool-path restrictions in the [v3.3.0 activation record](#v330-activation-record) remain open. The credential gap also departs from the [required security baseline](repository-security.md#required-baseline).
- **Human review.** Independent human review was not obtained for the policy amendment or for v1.3.0. The Owner's exceptions are recorded in PR #29, PR #30, PR #32, and PR #33.

By approving the PR that integrates this record, the Owner accepts these gaps and activates the policies without the isolated scenarios.

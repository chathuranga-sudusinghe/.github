# Framework adoption record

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

## Project profile

- This public personal repository publishes account-level community policies and a reference copy of the personal profile. The standard engineering risk profile applies, with review and checks scaled to documentation. Primary risks are inaccurate public policy, disclosure, unintended inheritance, instruction bypass, and unauthorized Git or GitHub operations.
- The stack is Markdown and GitHub. The essential root files are community policies, the repository README and instructions. `profile/` holds the reference copy and `docs/` holds adoption evidence and references. There is no ignored project `tmp/`, application setup, package manager, runtime service, application test suite, configured linter, formatter, type checker, build, or CI workflow. Local verification is documentation and repository inspection. Keep Git metadata, tool directories, live controls, credentials and private records protected.
- The repository has no project datasets, learned artifacts, test split, evaluation seal, deployment, or operational performance targets. The personal profile copy is public reference material with [recorded provenance](references.md#project-and-profile-sources). Preserve rights and notices for third-party material. No project-specific ethics, institutional, or external AI disclosure requirement was identified in the approved scope. Other repositories assess their own obligations.
- The Owner assigns coding agents and independent reviewers per task. Codex Desktop and Claude Code are candidate surfaces for those roles, subject to the applicable verification and role separation. The root [AGENTS.md](../AGENTS.md) is the AI-use declaration. A read-only Claude review of the pre-implementation tree returned needs changes. The later independent review of the initial implementation is recorded below.
- At the initial adoption snapshot, GitHub reported `main` as the default branch. The Owner designated `dev` for integration and `main` for stable publication. See the [Issue #3 update](#issue-3-centralized-policies) for the verified current branch roles. Issue branches target `dev` for reviewed squash PRs. Use the pinned core's release and hotfix procedure when applicable. Epic branches are excluded from the current approved strategy. Required branch protections, review settings and live closure behavior remain pending Owner verification. Use `Refs #1` through intermediate changes. Manual closure belongs to the Owner after the issue criteria, independent review and required verification are complete. Actual default-branch inheritance is checked after publication.

## Clause coverage and deviations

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

---
layout: post
title: "Beyond the Score: OpenSSF Scorecard, OSPS Baseline and Evidence-Based Governance"
date: 2026-12-25 18:00:00 +0530
categories: open-source security governance
tags: [Open Source, OpenSSF, Scorecard, OSPS Baseline, Software Supply Chain, Security Governance, DevSecOps]
---

When an organisation evaluates an open-source dependency, a familiar question appears: **how secure is the project behind this package?**

A single score can be a useful starting point. It can help teams compare projects, identify weak practices, and decide where to investigate further. But an aggregate number rarely answers the questions an engineering or governance team eventually needs to resolve:

- Which specific security practices were evaluated?
- What evidence supports each result?
- Which requirements were not evaluated?
- How old is the assessment, and which commit did it examine?
- Can the result be mapped to the organisation's own security baseline?

Recent developments in [OpenSSF Scorecard](https://github.com/ossf/scorecard) make this distinction particularly relevant. Scorecard v5.7.0, released on 19 November 2026, introduced two experimental capabilities: an MCP server for querying published Scorecard results and a conformance mode that evaluates repositories against the Open Source Project Security (OSPS) Baseline.

This article explains what changed, how to try the new capabilities, and what enterprise teams should—and should not—infer from the results.

## First, what does Scorecard measure?

[OpenSSF Scorecard](https://scorecard.dev/) is an automated tool that evaluates security practices in open-source projects. Its checks examine areas such as branch protection, code review, dependency pinning, signed releases, dangerous workflow patterns, and known vulnerabilities.

The traditional output includes individual check results and an aggregate score. The score is useful for quickly identifying projects that may need closer attention. The individual checks are more useful when a team wants to understand why a project received its result and what could be improved.

This distinction matters. Two projects can have similar aggregate scores while having very different weaknesses. A project with weak release integrity controls presents a different concern from one with limited maintenance activity.

Scorecard's own documentation describes checks as heuristic signals. They can produce false positives and false negatives, and the project explicitly does not present the score as a definitive report or universal requirement.

For enterprise use, treat the score as a triage signal. Use the underlying check evidence to make a decision.

Reference: [OpenSSF Scorecard — Project goals and non-goals](https://github.com/ossf/scorecard).

## What changed in Scorecard v5.7.0?

The 19 November 2026 release introduced two developments worth understanding.

### 1. An MCP server for published Scorecard results

Scorecard v5.7.0 added an experimental `scorecard mcp` command. It exposes published Scorecard results and check documentation to Model Context Protocol (MCP) clients.

This allows a compatible AI assistant to answer questions such as:

- What is the published Scorecard result for this repository?
- Why did a particular check receive its result?
- What remediation guidance is associated with that check?
- How do the published results for two repositories compare?

The important operational detail is that the MCP server reads existing published results. It does **not** run a new repository scan. The answer is therefore bounded by the availability and freshness of the published data.

Scorecard's release notes say that responses include the commit, scan date, and Scorecard version associated with the result. Those details should be retained when an answer is used in an engineering review.

The feature is experimental. Teams should validate the returned data against the underlying Scorecard result and repository state before using it in a formal decision.

To register the server with a compatible MCP client, the release documentation gives this example:

```bash
claude mcp add scorecard --scope user -- scorecard mcp
```

The command assumes that the Scorecard binary is already installed and available in the environment. Other MCP clients have their own configuration approach.

References: [Scorecard v5.7.0 release notes](https://github.com/ossf/scorecard/releases/tag/v5.7.0) · [Scorecard MCP documentation](https://github.com/ossf/scorecard/blob/main/docs/mcp.md).

### 2. OSPS Baseline conformance mode

The second change is more directly relevant to enterprise governance.

The [Open Source Project Security (OSPS) Baseline](https://baseline.openssf.org/) is a set of security controls for open-source projects. Controls are organised by maturity level and category. The baseline is intended to provide a practical minimum set of requirements appropriate to a project's maturity.

Scorecard v5.7.0 introduced an experimental conformance mode that evaluates a repository against a security catalog such as the OSPS Baseline.

Instead of returning only check scores, it reports a result for each evaluated requirement. The documented result states include:

| Result | Interpretation |
|---|---|
| PASS | The available evidence satisfies the requirement |
| FAIL | The available evidence indicates the requirement is not satisfied |
| UNKNOWN | The evaluation cannot determine the result |
| NOT_APPLICABLE | The requirement does not apply in the evaluated context |
| NEEDS_REVIEW | Human review is required |

The output also records the probe findings that support the result. Requirements without a Scorecard mapping are listed as not evaluated.

That last distinction is essential. A report containing several PASS results is not evidence that the entire baseline has been satisfied. It only describes the requirements that were actually evaluated.

## Try the conformance mode

The release documentation provides this example:

```bash
scorecard --repo=github.com/ossf/scorecard \
  --catalog=osps-baseline \
  --profile=maturity-1 \
  --format=json
```

The options mean:

- `--repo` identifies the repository to evaluate.
- `--catalog` selects the security catalog.
- `--profile` selects the applicable maturity profile.
- `--format` selects the output representation.

The documentation currently lists OSPS Baseline catalog release `v2026.08.28` and the profiles `maturity-1`, `maturity-2`, and `maturity-3`. When the catalog version is omitted, Scorecard uses the newest version included in that build and records the version used. For repeatable governance assessments, explicitly pinning the catalog version is preferable.

For example:

```bash
scorecard --repo=github.com/ossf/scorecard \
  --catalog=osps-baseline@v2026.08.28 \
  --profile=maturity-1 \
  --format=json \
  --output=scorecard-osps.json
```

The initial v5.7.0 implementation evaluates the primary-branch protection requirements OSPS-AC-03.01 and OSPS-AC-03.02. It does not evaluate every OSPS Baseline control.

Conformance mode is experimental. Scorecard warns that its options and output may change or be removed. Its documentation also states that the results are heuristic signals to inform a human decision, not a certification.

References: [Scorecard conformance documentation](https://github.com/ossf/scorecard/blob/main/docs/conformance.md) · [OSPS Baseline current version and controls](https://baseline.openssf.org/) · [OSPS Baseline release notes](https://baseline.openssf.org/release_notes.html).

## Why the move from scores to evidence matters

The interesting development is not simply another output format. It is the separation of **observations**, **evaluation rules**, and **governance conclusions**.

Consider a repository where branch protection is enabled.

A useful assessment should preserve at least three layers:

1. **Observation:** What did the tool inspect? For example, whether the primary branch is protected and whether changes require pull requests.
2. **Requirement evaluation:** How do those observations map to a specific OSPS Baseline requirement and version?
3. **Decision:** Does the evidence satisfy the organisation's policy, and who accepted any exception or unresolved result?

These layers should remain distinguishable in an enterprise evidence store. If a policy changes, the organisation may need to re-evaluate the same observations against a new requirement set. If a repository changes, the evidence should be refreshed.

A score alone cannot preserve this full decision context.

## A practical enterprise operating model

Teams can introduce repository security evidence without turning every dependency review into a compliance project.

A simple operating model can start with five steps.

### Step 1: Define the policy scope

Choose the projects and repositories that matter to the organisation. Define which maturity profile and baseline version apply.

Avoid treating every external project as if it had the same risk or maturity expectations. A small utility library and a critical authentication component may warrant different review depth.

### Step 2: Collect evidence with context

Run Scorecard or consume its published results. Retain:

- Repository identity.
- Commit or revision assessed.
- Scan timestamp.
- Scorecard version.
- Catalog and baseline version, where applicable.
- Individual check or requirement results.
- Supporting probe evidence.
- Requirements that were not evaluated.

The repository and revision are important. Evidence without a clear subject and timestamp is difficult to reproduce or compare.

### Step 3: Separate failure from uncertainty

A FAIL result and an UNKNOWN result need different handling.

A failure indicates that the available evidence points to a requirement not being met. An unknown result indicates that the evaluation could not establish the answer. A requirement that has not been mapped by the tool is a coverage gap, not a pass.

Keep these states distinct in reports and dashboards. Combining them into one generic red or green status removes useful information.

### Step 4: Route findings to an owner

Assign a responsible team or maintainer to each actionable finding. Record the expected corrective action, due date, exception rationale, and review owner.

For external open-source dependencies, the consuming organisation may not control the upstream repository. Its response may involve accepting a documented risk, selecting an alternative, contributing an improvement, or applying additional controls in its own build and deployment process.

### Step 5: Reassess when the evidence changes

Repository security posture is not static. Branch protection, release processes, maintainership, and workflows can change.

Define a refresh cadence and event-based triggers. Examples include onboarding a new critical dependency, a major release, a security incident, or a change in the organisation's baseline.

Keep historical results so reviewers can distinguish an actual improvement from a change in tool version, catalog version, or evaluation coverage.

## Where Scorecard fits in a broader software assurance workflow

Scorecard and OSPS Baseline address the security posture of the upstream project and its development practices. They answer a different question from a software composition analysis tool that identifies packages in an application and correlates them with vulnerability advisories.

An enterprise programme needs both perspectives.

| Question | Evidence source |
|---|---|
| Which open-source components are in the application? | SBOM and dependency inventory |
| Is a component version associated with a known advisory? | Vulnerability and advisory intelligence |
| Which upstream project security practices were observed? | OpenSSF Scorecard |
| How do those observations map to a selected security baseline? | OSPS Baseline conformance assessment |
| Which application modules are affected? | Dependency graph and application inventory |
| Was a proposed upgrade compatible with the application? | Build, unit-test and regression-test evidence |

These sources should be correlated, but their conclusions should not be conflated. A strong upstream Scorecard result does not establish that a particular package version is free of known vulnerabilities. An advisory match does not, by itself, prove that an application is exploitable. A baseline conformance result does not certify the complete software supply chain.

This is also a useful architectural lesson from building software assurance platforms: retain the source evidence, preserve the context in which it was generated, and make the evaluation logic explicit. A dashboard should allow an engineer to move from a summary to the underlying evidence and understand what remains unknown.

## Limitations and questions to ask before adoption

Before using Scorecard conformance output in a governance process, consider these limitations:

- **Coverage is partial.** The v5.7.0 conformance implementation maps only a subset of OSPS Baseline requirements. Unmapped controls remain unevaluated.
- **The feature is experimental.** Output schemas and options may change. Avoid making it the sole evidence source for a mandatory control without a validation plan.
- **Results are point-in-time.** A published MCP result may describe an earlier scan and commit. Check its provenance before acting on it.
- **Checks are heuristic.** Automated observations need review, especially where repository configuration cannot fully express the intent of a control.
- **A project assessment is not an application assessment.** It says something about the upstream repository's practices, not the exact component version, build, or runtime behaviour in your product.
- **A conformance result is not certification.** Do not describe a partial PASS report as proof that a project or supplier is certified against the entire baseline.

These limitations do not reduce the usefulness of the tools. They define the boundaries within which the evidence can be interpreted responsibly.

## A small exercise for engineering teams

Choose one open-source repository that is important to an application you maintain.

1. Review its published [OpenSSF Scorecard result](https://scorecard.dev/).
2. Pick two or three checks that matter to your organisation, such as branch protection, signed releases, or pinned dependencies.
3. Read the check documentation and inspect the evidence behind the result.
4. If you are testing v5.7.0, run the experimental OSPS Baseline conformance command and note which requirements are evaluated and which remain outside the current mapping.
5. Record the repository revision, scan date, Scorecard version, and baseline version alongside your assessment.

The exercise should produce a short evidence record, not just a score copied into a spreadsheet.

## What comes next?

OpenSSF Scorecard v5.7.0 shows a useful direction for open-source security tooling: moving from a single summary score towards structured evidence that can be interpreted against explicit requirements.

For enterprise teams, the practical lesson is to keep the evidence and its context. Use scores for triage, requirement-level results for structured assessment, and human review for decisions that affect production software and supplier risk.

In the next article in our *Building Blocks of Open Source Security* series, we will return to the component inventory and explore **Syft**: how it discovers packages, generates SBOMs, and why the scan target matters.

## References

1. [OpenSSF Scorecard v5.7.0 release — 19 November 2026](https://github.com/ossf/scorecard/releases/tag/v5.7.0)
2. [OpenSSF Scorecard — Conformance mode documentation](https://github.com/ossf/scorecard/blob/main/docs/conformance.md)
3. [OpenSSF Scorecard — Roadmap](https://github.com/ossf/scorecard/blob/main/docs/ROADMAP.md)
4. [Open Source Project Security (OSPS) Baseline](https://baseline.openssf.org/)
5. [OSPS Baseline — Release notes](https://baseline.openssf.org/release_notes.html)
6. [OpenSSF Scorecard — Project repository and documentation](https://github.com/ossf/scorecard)

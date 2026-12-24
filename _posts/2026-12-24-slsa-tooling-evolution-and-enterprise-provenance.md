---
layout: post
title: "SLSA Tooling Is Evolving: What Enterprise Teams Should Do About Build Provenance"
date: 2026-12-24 20:00:00 +0530
categories: open-source security
tags: [Open Source, SLSA, Software Supply Chain, Build Provenance, OpenSSF, DevSecOps]
---

Software supply-chain security has spent the last few years moving from policy statements to verifiable evidence. Teams now generate software bills of materials, sign release artifacts, and publish build provenance. The next challenge is making that evidence consistently verifiable across repositories, build systems, package registries, and deployment environments.

A timely change makes this challenge concrete: the SLSA project is evolving its tooling. In a December 9, 2026 update, the Open Source Security Foundation (OpenSSF) announced that `slsa-github-generator` and `slsa-verifier` are being deprecated in favour of a new, more composable toolchain.

For enterprise engineering teams that already use these tools—or are planning a provenance programme—this is a useful moment to review what provenance actually proves, how verification should work, and how to manage a tooling transition without interrupting delivery.

## What changed in the SLSA project?

The SLSA project says the legacy generator and verifier have carried a “no longer actively maintained” notice since August 2026. The December announcement makes the direction explicit: development is moving to a set of foundations and composable tools rather than maintaining the earlier products as the centre of the ecosystem.

The announcement also makes an important operational distinction:

- Existing provenance produced by the old tools remains valid.
- Existing reusable workflows continue to run for now; the announcement says this remains the case until GitHub retires something they depend on.
- New development is moving to the replacement tooling.
- The project recommends migrating producers to the attester reusable workflow in `slsa-framework/actions`.
- Consumers can move to the new verifier, which is designed to read provenance produced by the old generator.

This is a migration, not an instruction to discard historical attestations or stop releases immediately.

The new tooling is organised as a stack:

1. **Specifications and definitions** — the SLSA specification and shared protobuf definitions for attestation formats.
2. **Developer libraries** — libraries for generating, signing and verifying attestations, plus conformance validation.
3. **Command-line tools** — attester, verifier and source tooling built on those libraries.
4. **Composable services** — reusable workflows and composite actions that connect the tools to CI systems.

The architectural shift matters. A project can use the libraries or command-line tools directly, while another can adopt the reusable GitHub Actions. The layers are intended to remain independently usable.

Source: [The Next Chapter: What Comes After slsa-github-generator and slsa-verifier — OpenSSF, 9 December 2026](https://openssf.org/blog/2026/12/09/the-next-chapter-what-comes-after-slsa-github-generator-and-slsa-verifier/).

## Why build provenance deserves a place in enterprise controls

An SBOM answers a question about composition: which components are represented in a software artifact? Build provenance answers a different question: how was a particular artifact produced, and which source and build process does the producer claim are associated with it?

That distinction is essential. A package inventory can identify a dependency and support vulnerability matching. Provenance can provide evidence about the build that produced an artifact. Neither replaces the other.

A useful provenance record should be evaluated against the artifact digest and the policy that the consumer expects. In practical terms, an enterprise verification policy should establish at least:

- **Artifact identity:** does the attestation refer to the exact digest being consumed?
- **Source identity:** does the recorded source repository and revision match an approved source?
- **Builder identity:** was the artifact produced by an accepted build platform or workflow identity?
- **Build parameters:** are the relevant build inputs and invocation details consistent with policy?
- **Signature and trust:** can the attestation be cryptographically verified against the expected identity and trust roots?

A valid signature alone is insufficient. It establishes that an attestation was signed under a particular identity and trust model. The organisation must still decide whether that identity, source, builder and build context are authorised.

Likewise, provenance is not a declaration that source code is harmless, dependencies are free of known vulnerabilities, or the resulting binary behaves correctly. It is one evidence layer in a wider assurance process.

## The enterprise impact of a more composable verifier

The new SLSA verifier is described as more than a replacement binary. The project says it will calculate SLSA levels from a catalogue of controls expressed in YAML and CEL, rather than relying on checks hardcoded into the Go implementation. It also introduces a known-builder registry that initially includes seven builders.

This direction has several implications for platform and security teams.

### 1. Treat policy as a maintained asset

A verification result is only as useful as the policy behind it. Teams should version their accepted builder identities, source repositories, workflow references and required provenance properties alongside application delivery configuration.

A policy change should be reviewed like a security-control change. Record who changed it, why it changed, which repositories it affects, and how the new policy was validated.

### 2. Separate evidence production from evidence consumption

A build pipeline produces an artifact and its attestation. A deployment or release pipeline consumes the artifact and verifies the evidence. Keeping these responsibilities distinct makes it easier to apply consistent verification across different build systems and environments.

It also avoids a common design weakness: trusting an artifact simply because the same workflow that built it reports success. The consuming system should independently verify the evidence against its own policy.

### 3. Do not assume attestations live in one place

The SLSA announcement says the new tools do not prescribe a single storage location. Depending on the producer and distribution path, consumers may need to discover attestations through package registries, GitHub release assets, or the GitHub artifact attestations API.

This has a direct effect on platform design. Attestation discovery should be an explicit capability, with clear rules for associating evidence to an artifact digest. A system that searches only one storage location will create gaps when teams use different release mechanisms.

### 4. Preserve compatibility during migration

The new verifier's ability to read provenance generated by the old toolchain creates a practical migration path. Enterprises can move verification first, validate it against existing release evidence, and then migrate producers in controlled stages.

That reduces the pressure to coordinate every repository and release pipeline in one large change.

## A practical migration plan

The following sequence is a recommended enterprise approach based on the project's published migration direction. It is an implementation recommendation, not a requirement imposed by SLSA.

### Step 1: Build an inventory of current provenance

Identify repositories using `slsa-github-generator`, workflows invoking `slsa-verifier`, artifact types covered, and where attestations are stored. Record the current builder identity, source reference and artifact digest conventions.

Do not start by changing every workflow. First establish which releases produce provenance and which downstream systems actually verify it.

### Step 2: Test the new verifier against existing releases

Select representative artifacts from different repositories and release paths. Verify their existing provenance with the new verifier and compare the results with the current control expectations.

Include negative tests: an unexpected source revision, an unapproved builder identity, a mismatched artifact digest, or a missing attestation should fail according to policy. A migration test that checks only successful releases is incomplete.

### Step 3: Define and review the verification policy

Write down the identities and properties that make a build acceptable. Keep the policy in version control and require review for changes. Make exceptions explicit, scoped and time-bound rather than silently weakening the default.

### Step 4: Migrate producers incrementally

Replace legacy generator workflows with the attester reusable workflow from `slsa-framework/actions`, following the project's migration guide. Start with a small number of representative repositories, confirm the resulting attestations can be discovered and verified, then expand.

Keep the build itself and the provenance-generation step observable as separate stages. This makes failures easier to diagnose.

### Step 5: Integrate verification at consumption boundaries

Run verification before artifacts enter trusted release channels or deployment environments. The verifier should receive the exact artifact being consumed and evaluate it against the organisation's policy.

For container images, for example, make sure the digest used for verification is the same digest later deployed. Avoid verifying a mutable tag and deploying whatever that tag points to later.

### Step 6: Measure coverage and exceptions

Track more than the number of repositories with a provenance workflow. Useful measures include:

- Percentage of release artifacts with discoverable provenance.
- Percentage of consumed artifacts that pass independent verification.
- Number of repositories using approved builder identities.
- Number and age of policy exceptions.
- Verification failures grouped by missing evidence, identity mismatch, digest mismatch and policy violation.

These measures show whether provenance is actually influencing release and deployment decisions.

## Where provenance fits with SBOM and vulnerability intelligence

Enterprise assurance needs several forms of evidence to answer different questions:

| Evidence | Primary question | What it cannot establish alone |
|---|---|---|
| SBOM | What components are present? | Whether the artifact came from an approved build |
| Vulnerability intelligence | Which known issues may affect those components? | Whether the artifact was built through a trusted process |
| Build provenance | How and from what source was this artifact built? | Whether the source or dependencies are free of vulnerabilities |
| Signature verification | Was this evidence or artifact signed under a verifiable identity? | Whether that identity is authorised by enterprise policy |
| Build and test results | Did defined checks pass for this build? | Whether every production behaviour is correct |

These controls become stronger when they are correlated by immutable artifact identity. A package name and version are useful for inventory, but a digest provides a precise handle for linking an artifact to its attestation and verification result.

For a dependency-assurance platform, this also suggests a useful separation of responsibilities: component identity and advisory assessment belong to the inventory and vulnerability-intelligence layer; provenance verification belongs to artifact trust; compatibility and regression testing belong to remediation validation. They should share evidence without collapsing into one ambiguous “secure” status.

## The bigger lesson: trust must be verifiable at the point of use

The SLSA tooling evolution is a reminder that software supply-chain security is an operating capability, not a one-time CI configuration. Tooling changes, builders evolve, attestations move between storage systems, and policies need maintenance.

The practical response is to build a migration path that preserves historical evidence, tests the new verifier against real releases, makes trust policy explicit, and verifies the exact artifact at the point where it is consumed.

For enterprise teams, the target should be straightforward: every important release has discoverable provenance, every consuming system can verify it independently, and every trust decision can be explained from recorded evidence.

That is how build provenance moves from a badge in a pipeline to a control that engineering and security teams can rely on.

## References

1. [OpenSSF: The Next Chapter — What Comes After slsa-github-generator and slsa-verifier (9 December 2026)](https://openssf.org/blog/2026/12/09/the-next-chapter-what-comes-after-slsa-github-generator-and-slsa-verifier/)
2. [SLSA Framework — GitHub Actions and migration resources](https://github.com/slsa-framework/actions)
3. [SLSA Specification — Provenance](https://slsa.dev/spec/v1.1/provenance)
4. [GitHub documentation — Using artifact attestations to establish provenance](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance)

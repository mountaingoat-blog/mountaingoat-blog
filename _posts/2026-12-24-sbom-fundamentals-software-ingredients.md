---
layout: post
title: "SBOMs Explained: A Practical Introduction to Software Ingredients"
date: 2026-12-24 21:00:00 +0530
categories: open-source security
tags: [Open Source, SBOM, Software Supply Chain, SPDX, CycloneDX, DevSecOps]
---

Modern applications are assembled from hundreds—or sometimes thousands—of software components. A service that looks like one deployable unit may include application code, open-source libraries, framework modules, operating-system packages, and dependencies pulled in by other dependencies.

When a vulnerability is disclosed in one of those components, teams first need to answer a basic question: **where are we using it?**

That question is difficult to answer reliably when component information is scattered across source repositories, build files, container images, spreadsheets, and individual engineering teams.

A Software Bill of Materials (SBOM) helps establish that inventory. It is a structured record of the software components associated with a particular software product or artifact. This article introduces the concept, explains the information an SBOM should carry, and shows how engineering teams can start working with one.

## What is an SBOM?

Think of an SBOM as an ingredients list for software.

A food label identifies ingredients. An SBOM identifies software components: libraries, packages, frameworks, operating-system packages, and other software that make up an application or artifact.

A useful SBOM is more than a flat list of names. It can describe:

- The component name and version.
- The supplier or author, where known.
- A stable identifier for the component.
- Relationships between components.
- Checksums or other identifying information.
- The tool and process used to create the inventory.
- The software product or artifact the inventory describes.

The Cybersecurity and Infrastructure Security Agency (CISA) describes an SBOM as a nested inventory of software components. Its updated minimum-elements guidance also puts emphasis on how the SBOM was generated, the coverage it provides, and the practices used to maintain and distribute it.

The important idea is that an SBOM gives teams structured component visibility. That visibility can then be connected to vulnerability information, licensing data, ownership records, and remediation workflows.

Reference: [CISA — Minimum Elements for a Software Bill of Materials (2025)](https://www.cisa.gov/resources-tools/resources/minimum-elements-software-bill-materials-sbom).

## Why do engineering teams need one?

Consider a service that uses a logging library. The application team may have added the library directly, or it may arrive through a framework or another dependency.

A security advisory is published for a particular range of that library's versions. The engineering team now needs to establish:

1. Which applications contain the affected component?
2. Which version is present in each application?
3. Is the component a direct or transitive dependency?
4. Which application module or deployable artifact contains it?
5. Which released versions need further assessment?

Without a reliable inventory, teams spend time searching repositories and reconstructing dependency relationships. An SBOM provides a repeatable starting point for that investigation.

SBOMs are useful beyond vulnerability response. They can support open-source licence reviews, software procurement, incident response, supplier transparency, and component lifecycle management.

## Direct and transitive dependencies

One of the first concepts to understand is the difference between direct and transitive dependencies.

**Direct dependency:** a component explicitly declared by the application or module.

**Transitive dependency:** a component brought into the application through another dependency.

For example:

```text
application
└── web-framework (direct)
    └── logging-library (transitive)
        └── utility-library (transitive)
```

The application directly declares the web framework. The framework brings in the logging library, which in turn depends on the utility library.

All three components can matter during vulnerability assessment. Looking only at the application's top-level dependency declarations can miss components that are actually included further down the dependency tree.

A useful SBOM should therefore capture component relationships and, where the generation process supports it, transitive dependencies. CISA's 2025 guidance calls for coverage of all components, including transitive dependencies, and says there is no minimum dependency depth.

## What does a good SBOM contain?

The exact fields depend on the format and the generation tool. For practical enterprise use, the following information is a useful starting point:

| Information | Why it matters |
|---|---|
| Component name | Human-readable component identification |
| Version | Helps assess affected version ranges |
| Supplier or publisher | Adds context about component origin |
| Package URL (PURL) or other identifier | Helps distinguish similarly named packages |
| Dependency relationship | Shows how components relate to one another |
| Checksums | Helps identify the exact file or artifact represented |
| SBOM creation timestamp | Helps assess the age of the inventory |
| Generator and generation context | Explains how the inventory was produced |
| Subject or target artifact | Identifies the software the SBOM describes |

A component name alone is often insufficient for reliable matching. Different ecosystems can contain packages with similar names. A version alone can also be ambiguous when the ecosystem or package namespace is missing.

Package URLs (PURLs) provide a standard way to identify packages across ecosystems. For example:

```text
pkg:npm/lodash@4.17.21
pkg:maven/org.apache.logging.log4j/log4j-core@2.20.0
```

These identifiers carry ecosystem and namespace information alongside the package name and version. That makes them useful when correlating inventory records with vulnerability databases and other package intelligence sources.

## SPDX and CycloneDX: the two formats to know

An SBOM is the inventory concept. SPDX and CycloneDX are two widely used standards for representing that information in machine-readable form.

### SPDX

[SPDX](https://spdx.dev/) originated in open-source licence and software supply-chain information. It has evolved to represent packages, files, relationships, licensing information, and other software metadata. SPDX is an international standard, ISO/IEC 5962.

### CycloneDX

[CycloneDX](https://cyclonedx.org/) is an OWASP project focused on software supply-chain and application security use cases. It represents components and dependency relationships and supports additional security-related information.

Both formats are used across the software ecosystem. The right choice depends on the tools and processes that need to produce and consume the SBOM.

A practical enterprise decision is to define which formats the organisation can ingest, validate, store, and exchange. Avoid making a format choice that only one team or one scanning tool can consume.

## Hands-on: generate your first SBOM

You can start with an existing project directory or a container image. [Syft](https://github.com/anchore/syft) is an open-source tool that can inspect filesystems and container images and generate SBOMs in formats including SPDX and CycloneDX.

For a project directory, run:

```bash
syft dir:. -o table
```

This displays a human-readable summary of the packages Syft discovers.

To write a CycloneDX JSON SBOM:

```bash
syft dir:. -o cyclonedx-json=sbom.cdx.json
```

To write an SPDX JSON SBOM:

```bash
syft dir:. -o spdx-json=sbom.spdx.json
```

You can inspect the generated file with a JSON viewer or a command-line tool such as `jq`. For example, with a CycloneDX JSON document:

```bash
jq -r '.components[] | [.name, .version, .purl] | @tsv' sbom.cdx.json
```

The exact fields present depend on the document and the components discovered. Review the output rather than assuming every package has complete supplier, licence, or identifier information.

This is an introductory exercise, not a complete production SBOM process. A directory scan reflects what the tool can discover from that directory. A release pipeline should decide which target represents the software being delivered, validate the resulting document, and retain it with the corresponding release evidence.

For more detail, see the [Syft getting-started guide](https://oss.anchore.com/docs/guides/sbom/getting-started/).

## What an SBOM can—and cannot—tell you

An SBOM is an important source of evidence, but its value depends on its scope, accuracy, and freshness.

| An SBOM can help answer | An SBOM alone cannot establish |
|---|---|
| Which components were identified? | Whether a component has an exploitable vulnerability |
| Which versions were recorded? | Whether the application is actually vulnerable at runtime |
| Which dependency relationships were captured? | Whether the build process was trustworthy |
| Which software artifact does the inventory describe? | Whether the artifact is authentic or correctly signed |
| When and how was the inventory generated? | Whether every component was successfully discovered |

There are several practical limitations to keep in mind:

- **Coverage depends on the scan target.** A source directory, build output, filesystem, and final container image can expose different component sets.
- **Detection has limits.** Some components may be difficult to identify, especially when metadata is missing, files are bundled, or software is copied into an image without package-manager records.
- **An SBOM can become stale.** A new release or dependency update should have a corresponding updated inventory.
- **Different tools can produce different results.** Their discovery methods, ecosystem support, configuration, and target scope can vary.
- **A package match needs further assessment.** Vulnerability intelligence, affected-version rules, reachability or usage context, and application testing provide additional evidence.

The generation context matters. A source-level SBOM describes what was identified before or during the build from source and dependency metadata. A post-build or analysed SBOM describes what a tool identified in the resulting artifact. These inventories answer related but different questions.

For critical software, teams should document which type they generate and why. They should also define how often inventories are refreshed and how corrections are handled.

## Bringing SBOMs into an engineering process

Generating an SBOM once is a useful experiment. Operating SBOMs as an engineering capability requires a repeatable process.

A practical starting point is:

1. **Choose the subject.** Decide whether the inventory represents a source project, a build output, a container image, or a released artifact.
2. **Generate for each release.** Associate each released version with its own SBOM.
3. **Validate the document.** Check that it parses, includes expected metadata, and identifies the intended subject.
4. **Preserve the evidence.** Store the SBOM with release metadata and make it retrievable by artifact identity.
5. **Ingest it centrally.** Make component records available to vulnerability, licence, ownership, and remediation workflows.
6. **Track quality.** Measure missing versions, unidentified packages, incomplete relationships, stale inventories, and generation failures.

The central platform should preserve the relationship between the SBOM and the artifact it describes. A package name and version are useful for component analysis; an artifact digest helps identify the exact build output to which the inventory belongs.

CISA's guidance also highlights operational practices such as frequency, depth, known unknowns, distribution, and access. These are important because an SBOM programme is not just a file-generation exercise. It is a process for producing, maintaining, sharing, and using component information.

## Where we go next

An SBOM gives us the inventory model. The next question is how to generate that inventory consistently across real projects, languages, package managers, and container images.

That is where component discovery tools become important.

In the next article, we will look at **Syft**, an open-source SBOM generator: how it scans directories and container images, how it identifies packages across ecosystems, and how to choose the right scan target and output format.

The goal of this series is to build understanding one component at a time—starting with the inventory, then moving into vulnerability intelligence, artifact trust, and eventually an integrated software assurance process.

## References

1. [CISA — Minimum Elements for a Software Bill of Materials (2025)](https://www.cisa.gov/resources-tools/resources/minimum-elements-software-bill-materials-sbom)
2. [Australian Cyber Security Centre — 2026 Minimum Elements for an SBOM](https://www.cyber.gov.au/publication/2026-minimum-elements-for-a-software-bill-of-materials-sbom)
3. [SPDX — Specification and project resources](https://spdx.dev/)
4. [CycloneDX — Specification and project resources](https://cyclonedx.org/)
5. [Anchore Syft — Getting Started](https://oss.anchore.com/docs/guides/sbom/getting-started/)
6. [CISA — SBOM resources](https://www.cisa.gov/sbom)

# Secure Development Requirements for Libraries

Version 0.15 (draft), 2026-12-18

## 1. Purpose

This set of documents gives the requirements that a library repository MUST meet so that its
process, and the library it publishes, meet common security standards, with the least extra effort
for the person who maintains it. It is generic: it applies to any library repository, whatever the
product or the organisation.

It is for repositories that publish a library, package, plug-in or other component that other
software builds on, and that are maintained voluntarily, however many people take part, with most of
the work done by code agents. Applications use the separate set for applications.

A library that is used only by its owner's own applications and libraries MAY be kept private (a
**private library**). For a private library, LIB-12 to LIB-17 and the open source licence of DEP-08
do not apply (marked "n/a: private library" in the checklist), it is published only to a private
registry that the owner controls (LIB-01), and it does not claim OSPS Baseline Level 1 (section 8).
All other requirements apply. A public library depends only on publicly available components, so
that anyone can build it and its tests can run on every contribution.

The set has two kinds of content:

- **Requirements** (document 01): few, all MUST, each with a clear owner (person, agent or CI). Most
  of the person's part is done once per repository.
- **Guidance for code agents** (document 02 and the second part of annex A1): detailed, not a
  checklist, and costs the person nothing. It tells the agents how to do a good job.

Libraries developed under this set are not developed to a functional safety standard. A user who
uses one in developing a safety-related system decides whether it needs to be qualified for that
use.

## 2. The Documents

| Document | Applies | Ids |
|----------|---------|-----|
| [01 Requirements](01-requirements.md) | always | GOV, SRC, DEP, BLD, TST, VUL, LIB, AGT |
| [02 Guidance for code agents](02-agent-guidance.md) | always (guidance, not requirements) | (none) |
| [A1 Kotlin and Gradle annex](A1-kotlin-multiplatform-annex.md) | the repository uses Kotlin (Multiplatform or JVM only) and Gradle | KMP |
| [Adoption guide](adoption-guide.md) | how to bring a repository into line, and the person's steps | (none) |

The ids are the same as in the set for applications, so that an id means the same subject in both;
the level and the detail can differ, because this set is written for volunteers.

Where support for a library is ever offered commercially, or the library is maintained by an
organisation and not by volunteers, it follows the set for applications instead, without document
05 (applications and services) and without the voluntary maintenance profile, together with the
library-only requirements of this set (the LIB requirements of document 01, and KMP-21 of annex
A1). For an id that is in both sets, the text of the set for applications applies.

Third-party dependencies, including the language runtime and its standard library, are not required
to meet these requirements: they are checked when added (DEP-03) and scanned (DEP-05).

## 3. Requirement Wording

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119 and RFC 8174 (they have this
meaning only when written in capitals). All requirements in document 01 are MUST or MUST NOT.

A requirement that is not met is marked "not met" in the checklist, with a target date. The reason,
the risk and the plan are written in the private record (section 5), which the owner accepts and
can show on request. In a private repository the record MAY be the checklist itself.

Each requirement has an id, a level, a short title, the requirement, who does it, often the
**evidence** that shows it is met, and the **sources** it comes from (section 7). Ids are stable
across versions: a requirement that is removed keeps its id unused.

## 4. Working Model

1. **The person asks for the work** and stays responsible for it. The owner of the repository is
   always a person.
2. **A code agent session writes the change** in its own sandbox, with credentials limited to the
   task, following documents 01 and 02.
3. **A separate code agent session reviews the change** (SRC-05). It is given the change, its reason
   and these documents, not the reasoning of the session that wrote it. A session never reviews its
   own change. A sub-agent of the writing session is not a separate session.
4. **The person approves** only what document 01 names: new runtime dependencies, changes to CI,
   publishing or agent configuration, and quarantined tests. The person also starts releases,
   publishes advisories, and does the one-off settings. Document 01, "The Person's Part", lists all
   of it.

## 5. Public Repositories

Each repository's reference to this set (GOV-03) and its filled-in checklist are meant to be
published in the repository, so that anyone can see that it complies. Publishing them must not
weaken the security it shows (GOV-09, GOV-10, VUL-09, AGT-18):

- **Public**: the reference to the set, the status of each requirement, links to public evidence (CI
  results, published SBOMs, signatures, `SECURITY.md`), target dates for open items.
- **Private**: reasons and plans for open items, vulnerabilities before their fix is released, names
  and contacts of people beyond public handles, internal systems, and who uses the software.
- **Not named in public**: customers, programmes, sectors or organisations that use the software.
  That is why these documents cite only general standards, never sector-specific ones.

### The Private Record

The private record holds what a public repository must not show (GOV-09, GOV-10, VUL-09,
AGT-18). It holds:

- the gap assessment and the task list from the adoption (adoption guide);
- the reason, the risk and the plan for each open item, and the reason for each "n/a" that is not
  obvious from the requirement;
- assessments of vulnerability reports and fixes that are not yet public, where the hosting
  platform's private security advisories do not hold them (VUL-09);
- decisions whose reasons carry private context; the public text records only the decision
  (AGT-18);
- any other detail that these documents send to it.

It is kept in a private repository that the owner controls. One private repository MAY hold the
records of all of the owner's repositories, with a folder for each. Only the owner and the agent
sessions that work on the public repository have access (SRC-02), every account with access uses
multi-factor authentication (SRC-03), and it holds no secrets (SRC-07). Agent sessions that work on
the public repository MAY read and write it, and never copy from it into public text (AGT-18). Its
name and location are not written in any public repository, issue, merge request or commit message
(GOV-09); the public checklist says only that reasons are kept privately. The owner shows it on
request to someone with a need to see it, for example an auditor, or a user who has to assess a
risk.

## 6. Terms

- **Repository**: the version-controlled source of one library, with its build and release
  configuration.
- **Owner** or **person**: the person accountable for the repository (GOV-01).
- **Code agent**: an AI assistant that reads, writes, builds, tests or commits code. An **agent
  session** is one run of a code agent with its own context and workspace.
- **Agent extension**: an MCP server, plug-in, skill, hook or other component that adds tools,
  instructions or automatic actions to a code agent.
- **Release**: a version published to the registry, or given to anyone outside the development team.
- **Dependency**: any third-party component used to build, test or run the library, including build
  plug-ins, CI actions and AI models.
- **Secret**: a password, token, private key, API key or other credential.

## 7. Sources

The requirements and the guidance are derived from these public standards and guides. Where a source
is a management system standard (ISO 27001), the requirements here are one way of meeting its
controls for software development; they do not replace an organisation's own policies.

| Short name | Source |
|------------|--------|
| ISO 27001 | ISO/IEC 27001:2022, Information security management systems, Annex A |
| ISO/IEC 29147, 30111 | Vulnerability disclosure; vulnerability handling processes |
| ISO/IEC 5230, 18974 | OpenChain licence compliance; OpenChain security assurance |
| ISO/IEC 20246 | Work product reviews |
| IEC 62443-4-1 | Secure product development life cycle requirements |
| SSDF | NIST SP 800-218, Secure Software Development Framework 1.1 (practices PO, PS, PW, RV). Version 1.2 (SP 800-218 Rev. 1) was still a draft when this version was written; its practice ids may differ |
| SLSA | Supply-chain Levels for Software Artifacts 1.2 (build and source tracks) |
| OSPS Baseline | OpenSSF Open Source Project Security Baseline, version 2026.08.28 (section 8) |
| OWASP SCVS | OWASP Software Component Verification Standard |
| ASVS 5.0 | OWASP Application Security Verification Standard 5.0 |
| CWE | MITRE Common Weakness Enumeration, including the CWE Top 25 (document 02) |
| OWASP LLM | OWASP Top 10 for LLM Applications 2026 (document 02) |
| EU CRA | Regulation (EU) 2024/2847 (Cyber Resilience Act), Article 14, Annexes I and II |
| GDPR | Regulation (EU) 2016/679, Article 25 (data protection by design and by default) |
| BSI TR-03183-2 | German Federal Office for Information Security, Technical Guideline on SBOMs, version 2.1.0 |
| CycloneDX, SPDX | SBOM formats |

## 8. OSPS Baseline Level 1

A public library that meets document 01 meets all 24 controls of Level 1 of the OpenSSF Open Source
Project Security Baseline (OSPS Baseline), version 2026.08.28. Its checklist MAY say so, for example
"Meets OSPS Baseline 2026.08.28 Level 1". The table gives, for each control, the requirement that
covers it. The control texts are short paraphrases; the OSPS Baseline itself is the authority.

| OSPS control | Short paraphrase | Requirement |
|--------------|------------------|-------------|
| OSPS-AC-01.01 | MFA for access to sensitive resources of the repository | SRC-03 |
| OSPS-AC-02.01 | New collaborators get the lowest rights by default | SRC-02 |
| OSPS-AC-03.01 | Direct commits to the main branch are blocked | SRC-04 |
| OSPS-AC-03.02 | Deleting the main branch needs explicit confirmation | SRC-04 |
| OSPS-BR-01.01 | CI sanitises and validates untrusted metadata | BLD-04 |
| OSPS-BR-01.03 | CI on untrusted code has no privileged credentials | BLD-04 |
| OSPS-BR-03.01 | Official addresses only over encrypted channels | LIB-01 |
| OSPS-BR-03.02 | Distribution channels authenticated and encrypted | LIB-01 |
| OSPS-BR-07.01 | No unencrypted secrets stored in version control | SRC-07, SRC-08 |
| OSPS-DO-01.01 | User guide for all basic functions | LIB-13 |
| OSPS-DO-02.01 | Guide for reporting defects | LIB-14 |
| OSPS-GV-02.01 | Public place to discuss changes and problems | LIB-14 |
| OSPS-GV-03.01 | Contribution process explained, or contributions not accepted | LIB-15 |
| OSPS-LE-02.01 | Source code licence is OSI or FSF approved | DEP-08 |
| OSPS-LE-02.02 | Licence of released assets is OSI or FSF approved | DEP-08 |
| OSPS-LE-03.01 | Licence kept in a `LICENSE` or `COPYING` file | DEP-08 |
| OSPS-LE-03.02 | Licence included with released assets | DEP-08 |
| OSPS-QA-01.01 | Repository publicly readable at a static address | LIB-12 |
| OSPS-QA-01.02 | Public record of all changes, who made them and when | LIB-12 |
| OSPS-QA-02.01 | Repository contains the list of direct dependencies | DEP-02 |
| OSPS-QA-04.01 | Several repositories are listed | LIB-17 |
| OSPS-QA-05.01 | No generated executables in version control | LIB-16 |
| OSPS-QA-05.02 | No unreviewable binaries in version control | LIB-16 |
| OSPS-VM-02.01 | Documentation contains security contacts | GOV-01, VUL-01 |

The other requirements of document 01 go beyond Level 1. Some of them meet controls of Levels 2 and
3 (for example signing, SBOM, required tests, private reporting and advisories), but a library does
not claim those levels: Level 2 expects at least two maintainers and a response timeframe, which
this set does not ask of volunteers (LIB-11). The requirements on code agents (AGT) and on public
text (GOV-10) have no OSPS control.

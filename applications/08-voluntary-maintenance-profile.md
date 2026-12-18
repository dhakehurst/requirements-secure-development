# 08 Voluntary Maintenance Profile

Part of the Secure Development Requirements for Applications, version 0.13 (draft), 2026-12-18. Read
the [README](README.md) first: it gives the wording rules, the working model, the terms and the
sources.

## Scope

The requirements of documents 01 to 03, 05, 06 and 07 are written for an application maintained by
an organisation or with commercial support. An application that is maintained voluntarily (README,
section 6) MAY follow this profile instead, whatever the number of people who take part, so that
nothing more is asked of volunteers and one person working with code agents is always enough. An
application maintained by an organisation, or whose support is offered commercially, does not use
it (MAINTAINING.md, D18). The choice is recorded (GOV-03).

Under this profile:

1. The requirements listed under "Requirements That Stay MUST" keep their level. Every other MUST
   of those documents counts as SHOULD. Requirements of documents 06 and 07 in the list apply only
   where those documents apply.
2. Where "Relaxed Requirements" gives a replacement for a requirement, the replacement is met
   instead of the text in its document, whatever the level of that requirement under this profile.
3. A SHOULD that is not met needs a short recorded reason (README, section 3).

The profile keeps what protects users and the repository most: control of the repository and of
releases, review of every change and person review of security changes, no secrets, the main secure
coding rules, verified and scanned dependencies, signed releases with an SBOM, vulnerability
handling, secure defaults, the rules for code agents and for public repositories, and the main rules
for software that uses language models. What it relaxes is what a volunteer cannot promise: fixed
periods and time limits, a second person, paid services and a large ongoing documentation effort.
In particular code signing of installers (APP-08, KMP-22) is a SHOULD, because it needs paid
certificates.

A claim that the software meets a standard does not hold under this profile (README, section 1).

## Relaxed Requirements

Recurring duties are tied to events, such as a release, instead of the calendar (MAINTAINING.md,
D16), and no response or fix times are promised (MAINTAINING.md, D4).

| Id | Under this profile |
|----|--------------------|
| GOV-04 | The checklist is reviewed before each major release; there is no yearly review. |
| GOV-06 | The training, or recorded self-study, is refreshed at least every two years. |
| DES-03 | The threat model and the security requirements are reviewed on the changes listed and before each major release; there is no yearly review. |
| SRC-02 | Access is checked when someone is given it or leaves the work; there is no periodic review. |
| SRC-04 | Where all changes are pushed with one person's account, the protection requires the review check of SRC-12 instead of an approval. |
| SRC-05 | No approval by a code owner is needed. The review by a separate agent session or a person, recorded as SRC-12 says, is enough (MAINTAINING.md, D7). |
| SRC-12 | Where all changes are pushed with one person's account, the check takes the place of a required approval, because the hosting platform does not let an account approve its own merge request. The separation of author and reviewer then rests on the review record and on the agent rules (AGT-05, AGT-15). |
| SRC-13 | The copy is updated before each release, and restoring it is tried before each major release. |
| DEP-06 | Known vulnerabilities in dependencies are fixed on a best-effort basis (VUL-10), or have a recorded assessment. |
| DEP-10 | Where no automated check runs, dependencies are checked for new versions before each release. |
| DEP-13 | The register is reviewed before each release. |
| BLD-06 | A release-only signing key MAY be kept in the CI system's protected secrets instead of an HSM or KMS (MAINTAINING.md, D14), never in the repository; its use is logged. |
| CHG-03 | An emergency change MAY be merged once the automated checks and the review check (SRC-12) have passed. The person review follows before the next release, and the reason is recorded. |
| VUL-02 | There is no time limit for acknowledging a report. |
| VUL-04 | Does not apply: no fix times are guaranteed (VUL-10). |
| VUL-10 | The security policy says that reports are handled on a best-effort basis and that no response or fix time is guaranteed. |
| AGT-20 | The owner samples agent reviews before each release, instead of each month. |

## Requirements That Stay MUST

| Id | Level | Requirement | Document | Status | Evidence or reason |
|----|-------|-------------|----------|--------|--------------------|
| GOV-01 | MUST | Named owner (a person) | 01 | | |
| GOV-03 | MUST | Applicable documents recorded | 01 | | |
| GOV-05 | MUST | Exceptions recorded | 01 | | |
| GOV-09 | MUST | Public compliance record | 01 | | |
| GOV-10 | MUST | No user or sector information in public repositories | 01 | | |
| GOV-11 | MUST | Check before making anything public | 01 | | |
| DES-02 | MUST | Threat model | 01 | | |
| DES-05 | MUST | Data minimisation, data flows recorded | 01 | | |
| SRC-02 | MUST | Least-privilege repository access | 01 | | |
| SRC-03 | MUST | Multi-factor authentication | 01 | | |
| SRC-04 | MUST | Protected branches | 01 | | |
| SRC-05 | MUST | Every change reviewed by another session or person | 01 | | |
| SRC-06 | MUST | Person approves security settings | 01 | | |
| SRC-07 | MUST NOT | No secrets in repository or files | 01 | | |
| SRC-08 | MUST | Secret scanning | 01 | | |
| SRC-12 | MUST | Review recorded as a required check | 01 | | |
| SRC-14 | MUST | Developer computers secured | 01 | | |
| COD-02 | MUST | Input validation | 01 | | |
| COD-03 | MUST | Parameterised queries and commands | 01 | | |
| COD-04 | MUST NOT | No execution of untrusted code | 01 | | |
| COD-05 | MUST | Vetted cryptography only | 01 | | |
| COD-07 | MUST NOT | No secrets in logs | 01 | | |
| DEP-01 | MUST | Trusted dependency sources | 01 | | |
| DEP-02 | MUST | Pinned and verified dependencies | 01 | | |
| DEP-03 | MUST | New dependencies approved | 01 | | |
| DEP-05 | MUST | Vulnerability scanning | 01 | | |
| DEP-06 | MUST | Dependency vulnerabilities fixed in time | 01 | | |
| DEP-08 | MUST | Licences known and notices delivered | 01 | | |
| DEP-09 | MUST | SBOM per release | 01 | | |
| BLD-02 | MUST | Releases built in CI | 01 | | |
| BLD-04 | MUST | Least-privilege CI | 01 | | |
| BLD-06 | MUST | Signed artefacts with checksums | 01 | | |
| BLD-09 | MUST | Person approves releases | 01 | | |
| BLD-12 | MUST NOT | No debug features in releases | 01 | | |
| BLD-13 | MUST | Pre-releases | 01 | | |
| TST-01 | MUST | Automated tests block merges | 01 | | |
| CHG-02 | MUST | Security changes marked and checked | 01 | | |
| VUL-01 | MUST | Security policy | 01 | | |
| VUL-02 | MUST | Reports acknowledged and assessed | 01 | | |
| VUL-10 | MUST | Response expectations stated | 01 | | |
| VUL-05 | MUST | Security advisories | 01 | | |
| VUL-09 | MUST | Coordinated disclosure | 01 | | |
| PRD-01 | MUST | Secure defaults | 01 | | |
| PRD-02 | MUST | Security documentation for users | 01 | | |
| APP-03 | MUST | Authorisation, source rights kept | 05 | | |
| APP-04 | MUST | TLS and listening interfaces | 05 | | |
| APP-05 | MUST | Secrets at run time only | 05 | | |
| AGT-03 | MUST | Agents sandboxed, least privilege | 02 | | |
| AGT-05 | MUST NOT | No changes to protected settings or releases | 02 | | |
| AGT-06 | MUST NOT | No weakening of checks | 02 | | |
| AGT-08 | MUST | Read content is data, not instructions | 02 | | |
| AGT-14 | MUST | Stop and ask before irreversible steps | 02 | | |
| AGT-18 | MUST | Agents keep private context out of public text | 02 | | |
| AGT-19 | MUST | Agent extensions vetted | 02 | | |
| AGT-20 | MUST | Owner samples agent reviews | 02 | | |
| AI-02 | MUST | External content untrusted (prompt injection) | 06 | | |
| AI-03 | MUST | Model output validated | 06 | | |
| AI-06 | MUST | Data sent only to approved models | 06 | | |
| AI-07 | MUST NOT | No secrets in prompts | 06 | | |
| TQS-01 | MUST | Intended use and status stated | 07 | | |
| TQS-10 | MUST | Invalid input reported | 07 | | |

# Adoption Guide for Existing Repositories

Part of the Secure Development Requirements for Applications, version 0.13 (draft), 2026-12-18. Read
the [README](README.md) first: it gives the wording rules, the working model, the terms and the
sources.

## Purpose

Most repositories exist before these requirements are applied to them. This guide says how to bring
an existing repository into line in stages, without stopping other work, and in a way that a code
agent can carry out. A repository that follows this guide is compliant from the first stage: every
requirement it does not yet meet has a recorded exception with a plan and a date (GOV-05).

New repositories do step 1 of stage 1 (which documents apply, recorded under GOV-03), and from then
on work as in stage 3: they meet the requirements from the first commit. They need no baselines and
no catch-up work.

## Stage 1: Gap Assessment

For a public repository, the owner first sets up the private record (README, section 5): a
private repository, or a folder for this repository in an existing one, with access only for the
owner and the agent sessions that work here. Its name is never written in
public.

1. Decide which documents apply (README, section 2), and whether the voluntary maintenance profile
   (document 08) is used, and record it (GOV-03).
2. Copy the checklists of those documents into the repository (for example
   `docs/security/compliance-checklist.md`).
3. Fill in each line from what can be seen in the repository: build files, CI configuration, scan
   results, documentation and history. Give the evidence (a file path, a setting, a link) for each
   "met".
4. Settings that are held by the hosting platform and not in the repository (multi-factor sign-in,
   branch protection, access lists, CI secrets, registry accounts) are checked by the owner, or by
   an agent that has been given read access to those settings for this purpose. An agent that cannot
   see a setting marks the line "not checked" and lists it for the owner; it does not guess.
5. For each MUST that is not met, write an exception (GOV-05) with a target stage and date.
6. The owner reviews and accepts the result.
7. In a private repository, the checklist and exceptions are committed. In a public repository, the
   gap list, the exceptions and the proposed tasks go into the private record (GOV-09); the public
   checklist, with status and target dates only, is committed after stage 2, so that it starts with
   few open items.

A code agent doing the assessment does not change any code or setting in this stage, and in a public
repository it does not post its findings in a public issue, comment or merge request (AGT-18). Its
output is the filled-in checklist, the exceptions, and a list of proposed tasks for stages 2 to 4.

## Stage 2: Quick Wins (Days)

These need little code and close the most common gaps. Each is a separate reviewed change.

- Owner named, `SECURITY.md` with a reporting channel and support statement (GOV-01, VUL-01).
- Agent instruction file that points to these requirements (AGT-01): for example an `AGENTS.md` that
  links the documents at the full commit hash of GOV-03, never a copy, and a `CLAUDE.md` that
  contains only `@AGENTS.md`, for agents that read that file.
- Branch protection, multi-factor sign-in, least-privilege access and CI token rights (SRC-02 to
  SRC-04, BLD-04), with the review recorded as a required check (SRC-12; see "The Review Check"), on
  the main branch and on any in-work branches. Done by the owner (SRC-06). Check first that the
  hosting plan provides them (see "Private Repositories and Hosting Plans").
- Secret scanning on every push, and once over the whole history. Any secret found is revoked and
  replaced first (SRC-07, SRC-08).
- Dependency versions pinned and verified, CI actions pinned by commit hash (DEP-02).
- Vulnerability scan and SBOM in CI (DEP-05, DEP-09).
- Formatter, linter and static analysis turned on in CI, with a baseline (see stage 3) so that they
  pass from the start; compiler warnings as errors turned on module by module (COD-08, TST-03,
  QCR-01).
- Repository backup set up (SRC-13), developer computers checked (SRC-14), and agent extensions in
  use listed and approved (AGT-19).

Repository backup (SRC-13), for example: a CI job pushes a mirror (`git clone --mirror`, then `git
push --mirror`) to a private repository on a second Git host, or to storage that the owner controls.
The job runs on a monthly schedule, or, under the voluntary maintenance profile (document 08), as a
separate step of the release workflow. It holds one credential, kept in CI secrets, that can write
only to the copy, and it has no publishing rights (BLD-04). Issues and merge requests are exported
with the platform's export feature or API. The restore test clones the copy into an empty directory
and runs the build (BLD-01). Where the copy is kept goes in the private record of a public
repository (GOV-09).

## Private Repositories and Hosting Plans

Some hosting plans do not offer every platform feature for private repositories. For example, on
GitHub (as of November 2026), protected branches for the private repositories of a personal account
need GitHub Pro; secret scanning, push protection, code scanning and dependency review for private
repositories need GitHub Secret Protection or GitHub Code Security, which are sold only with
organisation plans; and CI minutes for private repositories are limited each month. Check the plan
before stage 2. Where a feature is missing:

- Branch protection (SRC-04) has no workaround: use a plan that provides it, or record an exception.
- Secret scanning, static analysis and dependency scanning (SRC-08, TST-03, DEP-05) can run as free
  tools in CI (for example gitleaks, Semgrep or detekt, OSV-Scanner), within the CI minutes
  available. Builds for several targets use minutes quickly, so check that the minutes are enough
  before relying on them.
- On GitHub, public repositories get these features without a paid plan.

## Stage 3: New Changes Meet the Rules

From this stage, every new change meets the requirements, while existing problems are worked off.

- **Baselines.** Existing findings of static analysis, linters, compiler warnings and code measures
  are recorded in a baseline file committed to the repository. CI fails only on findings that are
  not in the baseline. The baseline may only shrink: a change that adds entries to it needs the same
  approval as an exception. Where a compiler has no baseline file (for example the Kotlin compiler,
  KMP-10), warnings as errors is turned on module by module, and the list of modules not yet
  switched is the baseline; it may only shrink.
- **Dependency vulnerabilities** already known are triaged at once. Where VUL-04 applies they get
  fix dates under it, counted from the day of the assessment; otherwise they are fixed on a
  best-effort basis (VUL-10).
- **Changed code is brought up to standard.** When a change touches a file, findings in the code it
  changes are fixed in the same change or have an issue; tests are added for the behaviour it
  changes (QCR-03).
- **Process requirements** (reviews, change records, release checks, release notes) apply to every
  change and release from this stage.

## Stage 4: Catch-Up Work

The remaining gaps become ordinary tasks in the issue tracker, each linked to its exception, and are
worked on in this order (in a public repository, tasks that describe open security gaps are kept in
the private record, not in public issues) unless the owner decides otherwise:

1. Fix baseline findings of critical and high severity.
2. Write the threat model of the existing design (DES-02) and the security requirements (DES-01).
   Measures that the threat model shows to be missing become tasks.
3. Add tests for security-relevant code (TST-02) and requirements traceability (QCM-01).
4. Add fuzz tests for parsers of untrusted input (TST-05).
5. Bring the documentation up to date (PRD-02, QDO-01 to QDO-03).
6. Work off the rest of the baseline, by severity.

When an exception's work is done, the exception is closed and the checklist line becomes "met".

## Prompts for the Agent

Copy these into the agent session, one stage at a time. Replace `<URL of this repository>` with the
address of this requirements repository, `<commit>` with the full commit hash of the version to
follow (for example the latest commit of this repository's main branch), and `<x.y>` with the
version given at the top of the set's README at that commit.

Stage 1, gap assessment:

```text
This repository will follow the Secure Development Requirements for Applications, version <x.y>:
<URL of this repository>/tree/<commit>/applications
Read README.md and adoption-guide.md at that commit, then the documents that apply (README,
section 2), including A1-kotlin-multiplatform-annex.md if this repository uses
Kotlin. Do not copy the requirement texts into this repository.

Do stage 1 of the adoption guide (gap assessment) only:
- Propose which documents apply and whether the voluntary maintenance profile is used.
- Fill in their checklists from what you can see in the repository, with evidence for each "met".
- Mark settings you cannot see (MFA, branch protection, access, CI secrets, registry accounts) as
  "not checked". Do not guess.
- Draft an exception (GOV-05) with a target stage and date for each MUST that is not met, and
  list the proposed tasks for stages 2 to 4.
Change no code or settings, and post nothing public. Give me the result here for review.
```

Stage 2, after the owner has accepted the result of stage 1:

```text
Do stage 2 of the adoption guide: one reviewed merge request per quick win, the CI checks first.
```

Stages 3 and 4:

```text
From now on, every change meets the requirements (stage 3 of the adoption guide). Work through the
stage 4 tasks in order of their target dates, one reviewed merge request each, and update the
checklist and exceptions as items are met.
```

## Requirements That Apply Only Going Forward, or Only Once

- **Only going forward**: SBOM, provenance and signatures per release (DEP-09, BLD-06, BLD-07),
  release notes (BLD-10), review records (SRC-05). Earlier releases are not rebuilt to add them,
  unless a user needs it.
- **Once, looking back**: the secret scan of the whole history (SRC-08), the check that the
  repository holds no sensitive data (SRC-11), the licence check of existing dependencies and copied
  code (DEP-08, DEP-11).

## Adopting on an In-Work Branch

Where the adoption is done on an in-work branch (SRC-04), users see none of it until the release
that brings it into the main branch. The hosting platform shows the security policy (VUL-01) and
the checklist of the main branch, and runs scheduled workflows (for example the weekly
vulnerability scan of DEP-05) from the main branch only. Requirements met by a release (DEP-09,
BLD-06, BLD-07) cannot be met before the first release made with them. Until then, the checklist
names the branch it was checked against, and those requirements are "partly", with the first
release as the target date.

## Working With Code Agents

A large part of this work suits code agents. Give each agent session one task from the list, with
this guide, the applicable documents and the current checklist. Follow the working model of the
README: one session writes the change, a separate session reviews it, and the owner approves
anything that changes security settings or makes a release. Keep changes small: one quick win or one
catch-up task per merge request.

The reviewing session is a session of its own, never a sub-agent of the writing session. Agents
ask the owner questions in the conversation, one at a time, not in merge request text, which
records only decisions already made (AGT-18).

## The Review Check

Where the reviewing session can set a status on the merge request, the review sets the review check
directly (SRC-12). Where it cannot (for example where an agent's access to the hosting platform
refuses status and check writes), a required CI job is the review check instead:

- The reviewer posts its record as a merge request comment that starts with a fixed heading (for
  example `## Review record`). The record names the reviewer session (by a link or identifier) and
  model and the full hash of the head commit it reviewed, lists each finding with its severity and a
  fix, and ends with a last line that is exactly `Result: approve` or `Result: changes requested`.
- The job reads the latest such comment from an account with write access, ignoring comments from
  other accounts. It passes only if the record names the current head commit and its last line is
  exactly `Result: approve`. Anything else fails, including an approval with conditions.
- The job runs on every new commit, so a new commit, a merge from the target branch included, fails
  until it is reviewed again. After posting a record, the reviewer starts the job again (for example
  by re-running its failed run).
- The job only reads: it has a read-only token, uses no secrets, and treats the comment text as data
  that is never put into a shell command (BLD-04). It is changed only with the person's
  approval (SRC-06).

Where all changes are posted with one account, the platform cannot tell the author from the
reviewer. The separation then rests on the record naming the reviewer session, which is a session of
its own and never a sub-agent of the writing session, and on the agent rules. This is allowed only
under the voluntary maintenance profile (document 08); otherwise the review check is added to the
approval by a code owner, and does not replace it (SRC-05).

## Kotlin: Regenerating Dependency Verification Data

Regenerating `gradle/verification-metadata.xml` (annex A1, KMP-02) has traps that cost time:

1. Write SHA-256 checksums first, refreshing what is cached, then add PGP verification, then trust
   each key only for the group or component it signs, not for every artefact.
2. A PGP-only pass writes no checksums for the artefacts whose signatures it checked, so the SHA-256
   pass is still needed.
3. A key that is in the keyring but not trusted for an artefact fails the build: trust it for that
   component, or rely on the checksum.
4. Gradle adds entries but does not remove entries that are no longer used. Remove them in the same
   change, so that the file stays reviewable.
5. Artefacts for other operating systems (for example the Node.js and Binaryen downloads of JS and
   wasm targets) are not resolved on the computer that writes the file. Add their checksums by hand,
   from the checksums their publishers publish.

Check the option names in the Gradle documentation of the version in use.

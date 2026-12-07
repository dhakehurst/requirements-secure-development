# Adoption Guide for Library Repositories

Part of the Secure Development Requirements for Libraries, version 0.14 (draft), 2026-12-07. Read
the [README](README.md) first: it gives the wording rules, the working model, the terms and the
sources.

## Purpose

This guide says how to bring a library repository into line with document 01, in a way that code
agents can do nearly all of, and that needs the person for about an hour of settings, once. New
repositories follow the same steps before their first release.

## Step 1: Gap Assessment (Agent)

Give an agent session document 01, this guide and read access to the repository. It:

1. Fills in the checklist of document 01 from what it can see: build files, CI configuration, scan
   results, documentation and history, with the evidence (a file path, a setting, a link) for each
   "met".
2. Marks settings that it cannot see (multi-factor sign-in, branch protection, access lists, CI
   secrets, registry accounts, private vulnerability reporting) as "not checked", and lists them for
   the person. It does not guess.
3. Writes a list of tasks for step 3, and the list of person steps for step 2 that are still open.

It changes no code or setting in this step. In a public repository it does not post its findings in
a public issue, comment or merge request (AGT-18); the filled-in checklist and the task list go into
the private record until step 4.

## Step 2: The Person's Settings (Once)

These are the person's part of document 01 that is done once. On GitHub they are all on the
repository's and the account's settings pages.

1. Multi-factor authentication on every account that can write to the repository, the CI system or
   the registry (SRC-03).
2. Access: only the people who need it, and admin for as few as possible (SRC-02).
3. Private vulnerability reporting turned on (VUL-01).
4. Secret scanning and push protection turned on where the platform offers them (SRC-08). On GitHub
   they are free for public repositories.
5. CI token permissions read-only by default (BLD-04). Repository public, unless it is a private
   library (LIB-12).
6. Signing key created and stored only in the CI system's protected secrets; publishing credentials
   scoped to this library in CI secrets, or trusted publishing set up (BLD-06, LIB-01).
7. Agent environment without publishing or signing credentials (AGT-03).
8. Issue tracker turned on, for defect reports and public discussion (LIB-14).
9. Decide whether public contributions are accepted; an agent writes the answer into
   `CONTRIBUTING.md` (LIB-15).
10. Branch protection on the main branch and on any in-work branches (for example one rule for the
    main branch and `inwork-*`), requiring the checks of SRC-04, with deletion and force pushes
    blocked and no bypass. Do this after step 3 has added the checks, so that their names exist.
11. A private repository for the private record (README, section 5), or a folder for this repository
    in an existing one, with access only for the person and the agent sessions that work here. Its
    name is never written in public. Do this first, since step 1 writes to it.

## Step 3: The Agents' Work

Each item is a separate, reviewed change. Agents MAY do them in any order, but the CI checks come
first so that the later changes are checked.

- CI workflows that quote or validate values that others can set before using them (BLD-04).
- CI workflow with the tests for every target and every module (TST-01), secret scanning on every
  push and once over the whole history (SRC-08), the vulnerability scan (DEP-05), and the review
  check (SRC-05; see "The Review Check"). A secret found in the history is reported to the person,
  who revokes and replaces it first.
- For a build tool plug-in or a compiler plug-in: the supported versions of the build tool and the
  compiler stated in the user guide, and functional tests in CI that apply the plug-in in a real
  build with the lowest and the highest of them (TST-01, LIB-13; for Kotlin, A1 KMP-13).
- Dependencies pinned and verified, CI actions pinned by commit hash, only trusted repositories
  (DEP-01, DEP-02).
- SBOM produced by the build and published with each release (DEP-09).
- Release workflow: built in CI, signed, with checksums, publishing only from the release job,
  started by the person (BLD-02, BLD-06, LIB-01).
- `SECURITY.md` with the reporting channel, the "best effort" statement and the supported versions;
  owner named (GOV-01, VUL-01, LIB-11).
- Licence in a `LICENSE` file and included with each release, dependency licences checked, notices
  delivered (DEP-08). The repository contains the list of direct dependencies (DEP-02).
- User guide, how to report defects, `CONTRIBUTING.md`, and the list of repositories if there are
  several (LIB-13 to LIB-15, LIB-17).
- Binaries removed from the repository, or, for a build tool wrapper, checked by CI (LIB-16).
- A check that the library makes no hidden network calls, writes or telemetry (LIB-07).
- Agent instruction file pointing to documents 01 and 02 and, for Kotlin, annex A1 (document 02,
  section 1): for example an `AGENTS.md` that links the set at the full commit hash of GOV-03, never
  a copy, and a `CLAUDE.md` that contains only `@AGENTS.md`, for agents that read that file.
- The checklist (for example in `docs/security/compliance-checklist.md`), with the set's version
  (GOV-03), and the OSPS Baseline Level 1 claim (README, section 8).
- Existing findings of static analysis, linters and compiler warnings are recorded in a baseline
  file committed to the repository, so that CI fails only on new findings. The baseline may only
  shrink: a change that adds entries says why in the merge request, and the review checks it
  (AGT-06). Where a compiler has no baseline file (for example the Kotlin compiler, KMP-10),
  warnings as errors is turned on module by module, and the list of modules not yet switched is the
  baseline.

When the CI checks exist, the person does item 10 of step 2 (branch protection).

The guidance of document 02 is not part of the adoption: agents apply it to every change from now
on, and improve existing code when they work on it.

## Step 4: Publish the Checklist

When the items of steps 2 and 3 are done, the person agrees the checklist and an agent commits it
(GOV-09). Anything still not met is "not met" with a target date, and its reason stays in the
private record.

## Adopting on an In-Work Branch

Where the adoption is done on an in-work branch (SRC-04), users see none of it until the release
that brings it into the main branch:

- The hosting platform shows the security policy and the checklist of the main branch, and runs
  scheduled workflows (for example the weekly vulnerability scan of DEP-05) from the main branch
  only. They take effect when the in-work branch is merged into it.
- Requirements met by a release (DEP-09, BLD-06, LIB-01, LIB-03, and LIB-13 "after each release")
  cannot be met before the first release made with them.

Until then, the checklist names the branch it was checked against, and the requirements above are
"partly", with the first release as the target date. The OSPS Baseline Level 1 claim is made at
that release. The first release after the adoption is made soon, so that users get it.

## After Adoption

The person's ongoing part is listed in document 01, "The Person's Part": approve new runtime
dependencies and changes to CI, publishing or agent configuration; start releases; handle
vulnerability reports on a best-effort basis and publish advisories; approve quarantined tests;
set access when someone joins or leaves; and keep the issue tracker turned on. Everything else is
done by agents and CI.

## The Review Check

Where the reviewing session can set a status on the merge request, the review sets the review check
directly (SRC-05). Where it cannot (for example where an agent's access to the hosting platform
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
  that is never put into a shell command (BLD-04). It is changed only with the person's approval.

Where all changes are posted with one account, the platform cannot tell the author from the
reviewer. The separation then rests on the record naming the reviewer session, which is a session of
its own and never a sub-agent of the writing session, and on the agent rules.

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

## Prompts for the Agent

Copy these into the agent session, one step at a time. Replace `<URL of this repository>` with the
address of this requirements repository, `<commit>` with the full commit hash of the version to
follow (for example the latest commit of this repository's main branch), and `<x.y>` with the
version given at the top of the set's README at that commit.

Step 1, gap assessment:

```text
This repository will follow the Secure Development Requirements for Libraries, version <x.y>:
<URL of this repository>/tree/<commit>/libraries
Read README.md, 01-requirements.md, 02-agent-guidance.md and adoption-guide.md at that commit,
and A1-kotlin-multiplatform-annex.md if this repository uses Kotlin. Do not copy
them into this repository.

Do step 1 of the adoption guide (gap assessment) only:
- Fill in the checklist of document 01 from what you can see in the repository, with evidence
  for each "met".
- Mark settings you cannot see (MFA, branch protection, access, CI secrets, registry accounts,
  private vulnerability reporting) as "not checked". Do not guess.
- List the tasks for step 3 and the person steps for step 2 that are still open.
Change no code or settings, and post nothing public. Give me the checklist and both lists here.
```

Step 3, after the person has done items 1 to 9 of step 2:

```text
Do step 3 of the adoption guide: one reviewed merge request per item, the CI checks first.
```

Step 4, when every item is met or has a target date:

```text
Do step 4 of the adoption guide: add the checklist, and the reference to the set (README of the
requirements repository, "Using This Set") to this repository's README.
```

## Private Repositories and Hosting Plans

Some hosting plans do not offer every feature for private repositories. For example, on GitHub (as
of November 2026), protected branches for the private repositories of a personal account need GitHub
Pro; secret scanning, push protection and code scanning for private repositories need paid add-ons
that are sold only with organisation plans; and CI minutes for private repositories are limited each
month. Branch protection has no workaround. Secret and dependency scanning can run as free tools in
CI (for example gitleaks and OSV-Scanner). Public repositories get these features without a paid
plan.

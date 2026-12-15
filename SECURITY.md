# Security Policy

This repository holds requirement texts that other repositories, and their code agents, follow. A
problem in the texts can therefore be a security problem for those repositories.

## What to Report Privately

- Text that would lead a repository or a code agent to weaken its security, for example a
  requirement that allows something unsafe, or wording that an agent could misread as permission.
- Signs that the repository has been tampered with: a change, commit or tag that its owner did not
  make.
- A weakness in `tools/check.py` or the CI workflow.

Errors that do not affect security (a wrong reference, an outdated source, unclear wording) can be
reported in a public issue or pull request.

## How to Report

Use the hosting platform's private vulnerability reporting: on GitHub, the "Report a vulnerability"
button on the repository's Security tab. Do not open a public issue for a problem of the kind
above.

## What to Expect

The repository is maintained voluntarily. Reports are handled on a best-effort basis, and no
response or fix time is guaranteed. A fix is made as a new commit; earlier commits are never
changed, so a repository that refers to an earlier commit moves its reference to the fixed one.

## Supported Versions

Only the latest version of each set gets fixes. Drafts (below 1.0) are referred to by commit hash,
so a fix is a newer commit on the main branch.

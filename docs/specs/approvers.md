# Who approves changes to this repository

## Problem

More people now open pull requests. An approval from anyone with write access
was enough to merge, so being allowed to propose a change and being allowed to
approve it were the same thing.

## Decision

- Lars, Gijs and Philip approve changes to our code repositories (Lars,
  2026-12-21). One of the three is enough, for the whole repository.
- Write access stays as it is. Others can still open pull requests and review.
- We name people instead of a group for now, so the file is readable on its own
  (Lars, 2026-12-21: "maybe mention specific people for now instead of
  groups"). GitHub has one such file per repository, so changing an approver
  means a pull request in each of them.
- This repository keeps the same three approvers. Gijs asked in review to limit
  it to Lars and Gijs; Lars decided on 2026-12-22 to keep Lars, Gijs and Philip.

## What is left

After this merges, turn on "Require review from Code Owners" for `main`. The
file has no blocking effect until then.

## How to validate

- The file shows no errors: `gh api repos/gl-ventures/xfa-keycloak-login-hint-mapper/codeowners/errors`
- With the setting on, a pull request approved only by someone else stays
  blocked with "Code owner review required".

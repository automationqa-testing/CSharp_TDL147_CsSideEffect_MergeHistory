# CSharp TDL-147 cs-side-effect merge-history validation

Branch: `CS_TDL147_MERGE_HISTORY_CSONLY`

Validation repo for [TDL-147](https://testable.atlassian.net/browse/TDL-147):
the `cs-side-effect` whitebox check lists files from `git log -n20` but takes
the changes from `git diff HEAD~20 HEAD`. On a merge-heavy history the two
ranges do not match, so every change comes back empty while the task reports
success.

## How this repo forces the mismatch (zero overlap)

This is the usual merge-up / backport pattern:

1. Three features (`discount`, `shipping`, `tax`, 7 files each) were first
   applied to this branch directly (one squash commit per feature, early in history).
2. The original feature branches, carrying the same changes as 7 separate
   commits each (dated 2026-12-15), were merged into this branch with `--no-ff` as
   the LAST three commits. The merges bring no new file content because this branch
   already has it.
3. Between those two points this branch has 17 plain commits
   (`src/Plain01.cs` .. `src/Plain17.cs`).

Result on this branch:

| Command | What it covers | Files |
| --- | --- | --- |
| `git log -n20` | 3 merge commits + the 17 newest branch commits (walks every parent) | `Discount*.cs`, `Shipping*.cs`, `Tax*.cs` |
| `git diff HEAD~20 HEAD` | the first-parent range, whose only net change is the 17 plain commits | `Plain01.cs` .. `Plain17.cs` |

The two file sets share nothing. A tool that lists files from `git log -n20`
and reads their changes from `git diff HEAD~20 HEAD` finds every change empty
(17 of 17 listed files), exactly as reported on Polly.

## Verify

```
git log -n20 --name-only --pretty=format: | sort -u | grep -v '^$'
git diff HEAD~20 HEAD --name-only
```

PASS after the fix: the check reports the changes of the commits that
`git log -n20` lists, and warns when a result is empty.
FAIL: every change is empty and the task says success.

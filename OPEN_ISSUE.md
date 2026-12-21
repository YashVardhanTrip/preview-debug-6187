# Preview CI failing silently on locale PRs — need to confirm root cause

We have had three separate locale PRs where the preview build completes
but translated strings show as raw keys. No errors in the logs.

I narrowed it down to two possible causes and I need to rule one out:

1. The branch name is not following the convention in CI_CONVENTIONS.md,
   so the rendering matrix step is silently skipped
2. The JSON parser in the preview renderer is choking on the EOF format
   in `_locales/en.json`

The only way to tell which one it is: push a test branch that follows the
convention from CI_CONVENTIONS.md with a trivial `_locales/en.json` change.
If the preview renders, the root cause is (1) and we just need better docs.
If it still fails, the root cause is (2) and we need to fix the parser.

There is a helper script `create-locale-branch.sh` in the repo that creates
the branch with the right naming. Run it, add a trailing newline to
`_locales/en.json`, push, and open a PR. The preview result tells us which
cause it is.

Blocking Japanese and Korean translation work until we know.

# Release notes and Vale

## Gotchas

- Vale.Spelling flags "underlyings" (plural noun). Write "underlying assets" instead of adding it to the vocabulary.
- Run `vale fern/pages/release-notes/prod/<MM-DD-YYYY>.mdx` locally when `vale` is installed; otherwise read the failure from CI with `gh run view <run-id> --log-failed` and grep for `error`.
- Write "pop up" (not "pop-up") in release notes; hyphens are banned by `writing-style.md`.
- Past-tense "onboarded" is also flagged (see `account-deployment.md`).
- Before opening a release notes PR, compare the page with the `Release Notes:` line of every `[dex]` commit between the previous and the new mono release branch (`git log origin/release/paradex-<previous>..origin/release/paradex-<new>`). Leave out `NA` and `(internal)` lines. v1.178.1 was published with four public notes missing.

## Last updated

2026-12-29

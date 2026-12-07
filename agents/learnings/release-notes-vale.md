# Release notes and Vale

## Gotchas

- Vale.Spelling flags "underlyings" (plural noun). Write "underlying assets" instead of adding it to the vocabulary.
- Run `vale fern/pages/release-notes/prod/<MM-DD-YYYY>.mdx` locally when `vale` is installed; otherwise read the failure from CI with `gh run view <run-id> --log-failed` and grep for `error`.
- Write "pop up" (not "pop-up") in release notes; hyphens are banned by `writing-style.md`.
- Past-tense "onboarded" is also flagged (see `account-deployment.md`).

## Last updated

2026-12-01

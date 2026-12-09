# Winnie PR and Netlify preview smoke test

Tracking issue: #95.

This file is an intentionally small documentation-only change to test the isolated contributor review workflow. Its presence proves the `winnie` branch contains a Winnie-specific change beyond the inherited PR #87 baseline.

Expected review path: `winnie` -> Draft PR into `stefan` -> automated checks -> Netlify PR Deploy Preview -> manual approval (no merge in this test).

Important baseline: the `winnie` branch was originally created from unmerged PR #87 head `f00730ad77de1c572f9331e5e69322a9cd7b7938`. The PR into `stefan` includes those inherited product changes until PR #87 is integrated into `stefan`; do not treat them as Winnie's contributions or merge this test PR without carefully resolving the dependency.

The Angular and responsive GitHub Actions workflows on this branch have also been updated to run for PRs targeting `stefan`.

Expected behaviour: no application interface changes from this test file; keep this PR Draft and do not merge automatically.

# Agent notes

- Landing: a maintainer's `lgtm` comment is the approval (agents never post
  `lgtm` or approve). Once checks are green, land with
  `gh pr merge <N> --admin --squash --match-head-commit <sha>`; no second
  approver.

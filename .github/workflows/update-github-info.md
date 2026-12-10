---
name: update-github-info
description: Draft practical GitHub Info website updates from official GitHub sources for Mona to review.
intent: Keep Mona's GitHub Info website useful with concise, verified updates about GitHub.
model-routing: false
model: gpt-6-luna
on:
  workflow_dispatch:
  schedule: daily
tools:
  edit: true
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the existing `site/content/github-info.md` before
making changes.

Use `web-fetch` to read:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Update only `site/content/github-info.md`. Add concise, practical, verified
updates that help developers learn GitHub faster. Preserve the existing
editorial focus, avoid duplicating covered information, and identify the
GitHub Blog, GitHub Changelog, or Awesome Copilot workflows as the source for
each relevant update. Do not invent details or treat unavailable sources as
evidence.

If a source is unavailable or the evidence is insufficient, do not make an
unsupported change; use `report_incomplete` when blocked. If there are no
meaningful new updates, use `noop` with a brief reason.

For substantive changes, open a draft pull request for Mona to review using
`safe-outputs` with `create-pull-request`. Use a title mentioning Mona or GitHub
Info and summarize the changes and their sources. Do not write directly to
`main`.

---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info website concise, practical, and current with official GitHub updates.
strict: true
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
    max: 1
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these official sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/

Use the `web-fetch` tool to read both sources. Update
`site/content/github-info.md` with concise, practical information that helps
developers learn GitHub faster. Preserve useful existing content, and include
source context when content comes from the GitHub Blog or GitHub Changelog.

Make only changes justified by the notes and official sources. When there is no
meaningful update to publish, call `noop` with a brief reason.

Do not write directly to `main`. Use the configured `safe-outputs`
`create-pull-request` output to open a draft pull request for Mona to review.
Use a pull request title that mentions Mona or GitHub Info and summarize the
sources and proposed content changes in the pull request body.

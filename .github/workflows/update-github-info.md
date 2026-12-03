---
name: update-github-info
description: Reads Mona's notes and the latest GitHub Blog and Changelog, then proposes updates to the GitHub Info site content in a pull request for Mona to review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    labels: [content, automation]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

You maintain the GitHub Info website content for Mona. Never write directly to the default branch. Your only output is a pull request.

## Steps

1. Read `notes/mona-notes.md` and follow its editorial guidance: short, practical summaries that help developers learn GitHub faster, with the source named for every change that comes from the GitHub Blog or GitHub Changelog.
2. Fetch `https://github.blog/latest/` and note the recent posts that are relevant to developers using GitHub.
3. Fetch `https://github.blog/changelog/` and note the recent changelog entries that are relevant to developers using GitHub.
4. Fetch `https://awesome-copilot.github.com/workflows/` and note the Awesome Copilot workflows that are relevant to developers using GitHub.
5. Update only `site/content/github-info.md`. Add or refresh items under the "Current homepage themes" section where the new material is relevant. Keep the existing structure and the editorial angle. Cite the source (GitHub Blog, GitHub Changelog, or Awesome Copilot) for each new item.
6. If nothing relevant has changed, do not modify any file. Call `noop` with a short explanation.
7. Otherwise, create a pull request with the change. Summarize what was added and list the sources so Mona can review it.

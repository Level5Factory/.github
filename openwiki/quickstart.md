---
id: quickstart
type: guide
title: Quickstart
description: What this repository holds, which file to change for what, and how a change is checked and merged.
tags: [overview]
links:
  - rel: references
    to: concepts-default-files
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T13:43:14.949Z
sources:
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "coding-agent", at: "2026-12-22T13:43:14.949Z" }
---

# Quickstart

This repository holds two things: the page that visitors see at [github.com/Level5Factory](https://github.com/Level5Factory), and the default files that GitHub shows in the organisation's other repositories. It is text and settings, with no program of its own. The [README](../README.md) says what the page and each default file do.

## Which file to change

| To change | Go to | Where it shows |
| --- | --- | --- |
| The organisation's page | `profile/README.md` | At the top of the organisation on GitHub |
| How to contribute, behave, get help or report a vulnerability | `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `SECURITY.md` | Every repository without its own |
| The forms for issues, and the starting text of a pull request | `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md` | The same |
| When the checks and the review run here | `.github/workflows/` | This repository only |

Before you change a file of the first three rows, read [How a default file works](concepts/default-files.md). For the organisation's page, its parts about links and about what goes out of date are enough.

## How a change is checked and merged

The workflows here only call shared ones in [agent-infrastructure-operations](https://github.com/Level5Factory/agent-infrastructure-operations), and name its `main` branch. So a change there works here from the next run on, with no commit in this repository. The settings that all repositories share are changed there. What a check or the review does is written in [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations), and a change to it works here once the shared workflows name the new commit.

- **`checks.yml`** runs the checks on every pull request, and on a push to `main`. A merge that `review-and-merge.yml` makes starts no run on `main`, because GitHub starts none for its built-in token.
- **`review-and-merge.yml`** has Claude review a finished pull request once the checks have passed, and merges it if the review approves it. It runs no check itself. It waits for those of `checks.yml`, by the names that GitHub shows, such as `checks / build`. The first part of a name is the job in `checks.yml`. If you rename that job, change the names in `review-and-merge.yml` too, or nothing merges by itself any more.

To keep a pull request open, leave it a draft or give it the label `hold`. A person merges one that changes a workflow or `AGENTS.md`, or that is large. Claude does not review one that comes from a fork, so a person reviews and merges it. The [guide to review and merge](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md) says what else waits for a person.

**Is every sentence still true in every repository?** No check looks at that, and the reviewer sees the change and not the other repositories. A change to a default file can merge without a person having read it. So look yourself before you mark the pull request ready.

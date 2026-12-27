---
id: concepts-default-files
type: concept
title: How a default file works
description: How the files here reach other repositories, what replaces them there, and which parts go out of date.
tags: [community files, templates]
links:
  - rel: part-of
    to: quickstart
verified:
  - by: openwiki/0.11.0
    at: 2026-12-27T14:17:15.426Z
sources:
  - id: openwiki-source-7ddd532074a33ef91da2f06e
    resource: repo://.github/ISSUE_TEMPLATE/bug_report.yml
  - id: openwiki-source-f8e8188abb602ea7e1d7b060
    resource: repo://.github/ISSUE_TEMPLATE/change_request.yml
  - id: openwiki-source-a3ef188491b69d9ba48062e2
    resource: repo://.github/ISSUE_TEMPLATE/config.yml
  - id: openwiki-source-4c4764c4061be877fa700b04
    resource: repo://.github/ISSUE_TEMPLATE/question.yml
  - id: openwiki-source-0d5df468a7c16665346e58dc
    resource: repo://CODE_OF_CONDUCT.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-c2e310931e49c79472073721
    resource: repo://copies.toml
  - id: openwiki-source-56c0ce6f84d9708500572050
    resource: repo://profile/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-3a44815832a872f4778f822b
    resource: repo://SECURITY.md
  - id: openwiki-source-cde19dd319803f87cdd94078
    resource: repo://SUPPORT.md
generated: { by: "coding-agent", at: "2026-12-22T13:43:14.949Z" }
---

# How a default file works

`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, the issue forms with their `config.yml`, and the pull request template are defaults. GitHub shows each of them in every repository of the organisation that has none of its own. GitHub copies nothing, so a change here is a change in all of those repositories. [GitHub's guide](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) has the rules for such files.

The other files are not defaults: the organisation's page in `profile/`, the workflows, and this repository's own `README.md`, `AGENTS.md` and licences. The [quickstart](../quickstart.md) says which file to change for what.

## The text has to be true everywhere

What is true for one repository belongs in that repository. Where they differ, the texts give way:

- `CONTRIBUTING.md` says that a repository's own `README.md` or `AGENTS.md` wins.
- `SECURITY.md` says that fixes are made on the default branch, and that older releases are covered only where a repository says so.
- `SUPPORT.md` sends the reader to the README and the issues of the repository that the question is about. Only somebody who does not know which one fits is sent to the issues of this one.

## Some are copies themselves

The three issue forms and the starting text of a pull request come from [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations). `copies.toml` names each file and the commit that it was taken from. So change them there, and take the new version from there. They name no repository and hold no link, because other repositories have the same copies. `config.yml`, with the links beside the forms, belongs to this repository. The [guide to the forms](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/issue-forms.md) says more.

## What replaces a default

A repository replaces a default by adding its own file. The folder `.github/ISSUE_TEMPLATE/` goes as a whole. With one form of its own, or only a `config.yml`, a repository gets neither the forms here nor the links beside them. A licence cannot be a default, so each repository needs its own.

## No e-mail address is given

Neither `SECURITY.md` nor `CODE_OF_CONDUCT.md` has an e-mail address. Each names a way on GitHub instead:

| | First | Otherwise |
| --- | --- | --- |
| A vulnerability | **Report a vulnerability** in the affected repository, which only the sender and the maintainers can read | An issue that says only that there is a security report |
| A person's conduct | **Report content**, in the menu of the comment, issue or pull request. Where GitHub offers it, **Report to repository admins** then reaches the maintainers | To reach the maintainers privately, an issue that says only that a private channel is needed |

Everybody can read such an issue. So when you edit either file, keep the request to leave every detail out of it.

## The issue forms

| Form | Label | What must be filled in |
| --- | --- | --- |
| Report a problem | `bug` | What happened, what was expected, how somebody else can see it, and the version |
| Suggest a change | `enhancement` | What the person wants to do |
| Ask a question | `question` | The question |

An issue without a form is allowed too. Each form, and the starting text of a pull request, reminds the writer that everybody can read it in a public repository. The page for choosing a form also links to `SECURITY.md` and `SUPPORT.md`.

The checks only see whether a form can be read as YAML, not whether GitHub accepts it as a form. So when you take a new version of a form, open it on GitHub, on your branch, before you mark the pull request ready. GitHub can show there what is wrong with it.

## Links

Links in the profile and in the forms' `config.yml` have to be full addresses, because GitHub shows them outside this repository.

## What goes out of date

Some lines in these files describe things that live in other repositories, so somebody has to follow a change there by hand. No check notices them.

- **The table in `profile/README.md`, and the sentence below it**, when a public repository is added, renamed or gets its first content. The table also says how far each one is.
- **The links under "Start here" in `profile/README.md`.** Some go to a heading or a file in another repository, and break when it is renamed there.
- **How a pull request is reviewed and merged**, in `CONTRIBUTING.md`. The shared workflows decide that.
- **How to see that a repository follows the lifecycle**, also in `CONTRIBUTING.md`. It names the file `lifecycle-adoption.yaml`, which comes from [agentic-lifecycle](https://github.com/Level5Factory/agentic-lifecycle).

This wiki goes out of date too, when a file that it describes changes. The [README](../../README.md) says how it is brought up to date. The tool sees only changes in this repository, so also read again what these pages say about the shared workflows and about GitHub.

# Level5Factory on GitHub

Level5Factory's public profile, and the default files for its public repositories. GitHub shows a default file in every repository that has none of its own.

| File | What it does |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The page at [github.com/Level5Factory](https://github.com/Level5Factory) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to propose and make a change, for people and agents |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | How to behave, and how to report a problem |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability privately |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | The forms for problems, changes and questions, and the links beside them |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The starting text of a pull request |
| [`copies.toml`](copies.toml) | Says where the forms and the starting text come from. Change them there, not here |

## Changing these files

- A change here reaches every repository that relies on the default, so keep the text true for all of them. What is true for one repository belongs in that repository.
- A repository replaces a default by adding its own file. If it has an issue form or a `config.yml` of its own, GitHub uses nothing from `.github/ISSUE_TEMPLATE/` here.
- Licences cannot be shared this way. Each repository needs its own.
- Use full addresses for links in the profile and in the issue forms' `config.yml`, because GitHub shows them outside this repository.
- When a public repository is added, renamed or gets its first content, update the table in `profile/README.md` and the sentence below it.
- The [wiki](openwiki/quickstart.md) says how a change is checked and merged, and more about each of these points. It is generated from the files here, so do not edit it by hand. After a change, bring it up to date in a pull request of its own. `python3 COMMON/tools/wiki.py begin` starts that and says which statements to look at again, where `COMMON` is a clone of [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations). The other steps are in its [guide to the documentation](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/documentation.md).

## Licence

Licensed under either of the Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE)) or the MIT licence ([LICENSE-MIT](LICENSE-MIT)), at your option (SPDX: `MIT OR Apache-2.0`).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 licence, shall be dual licensed as above, without any additional terms or conditions.

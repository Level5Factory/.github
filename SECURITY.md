# Security policy

This policy covers every Level5Factory repository that has no `SECURITY.md` of its own.

## Report a vulnerability

Please do not describe a vulnerability in a public issue, pull request or discussion.

1. Open the affected repository's **Security** tab and choose **Report a vulnerability**. Only you and the maintainers can see the report.
2. If the repository does not offer that button, open an issue that says only that you have a security report. Leave out every detail. A maintainer will arrange a private place for it.

In the private report, include:

- the repository, and the version or commit;
- what an attacker could do;
- the steps that show it, with the smallest example you have;
- a fix, if you can suggest one.

If you find a leaked password, token or key, report it the same way and do not try to use it.

## Which versions are covered

Fixes are made on the default branch. Older releases are covered only where a repository says so.

## Agents and prompts

Many of these repositories hold prompts, rules and tools that agents act on. A way to make an agent ignore its rules, leak information or act outside its permissions by following one of these files counts as a vulnerability.

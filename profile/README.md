# Level5Factory

Level5Factory works on what AI agents need to do real projects well: a lifecycle to follow, checks on what they say and do, and tools that keep shared work in order.

| Repository | What it is | Where it stands |
| --- | --- | --- |
| [agentic-lifecycle](https://github.com/Level5Factory/agentic-lifecycle) | One lifecycle for projects where agents do the research, the development and the project management. It says who does each step, who decides whether the step is finished, and what happens when it fails. | Usable, and still being refined |
| [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations) | Small tools for repositories where several agents and people work at once: releases, checks, review and merge, branch clean-up, and sharing out the work. | Usable, and still growing |
| [agent-cognition](https://github.com/Level5Factory/agent-cognition) | A light engine that helps agents do better work, with any vendor's model. | Early, and usable: it runs a project's own checks to prove an agent's work, and measures what helps |
| [agent-verifier](https://github.com/Level5Factory/agent-verifier) | Verification and validation for any agent's workflow, against rules chosen in configuration. | An early version: it checks files, changes, pushes, messages and an agent's tool calls, and comes with its first packs of checks |
| [agent-memory](https://github.com/Level5Factory/agent-memory) | Memory for agents, with any vendor's model: what was decided, what was tried, what is true and what works. | An early version: it keeps decisions and the log of past runs, finds them again, and checks an action against rules |
| [prompt-engineering](https://github.com/Level5Factory/prompt-engineering) | A tool, called prompteng, that cuts a long instruction file for an AI agent into small prompts, and gives the agent only those that fit each message. | Early, and usable: it runs on your own computer, with no account and no network |

One more has only just been set up: [agent-verifier-packs](https://github.com/Level5Factory/agent-verifier-packs), for more packs of checks.

## Start here

- **To run a project with agents,** follow the steps in the [agentic-lifecycle README](https://github.com/Level5Factory/agentic-lifecycle#follow-it-in-your-project).
- **To check that an agent's work is really done,** install the command from [agent-cognition](https://github.com/Level5Factory/agent-cognition#check-an-agents-work).
- **To keep a busy repository in order,** pick a tool from [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations#readme). Each one works alone.
- **To give your agents a memory,** follow the [short guide of agent-memory](https://github.com/Level5Factory/agent-memory/blob/main/docs/START.md).
- **To shorten what your agents read each time,** [try prompteng](https://github.com/Level5Factory/prompt-engineering#try-it). The example changes nothing outside its own folder.
- **To check an agent's work against rules of your own,** [try agent-verifier](https://github.com/Level5Factory/agent-verifier#try-it). Its [architecture](https://github.com/Level5Factory/agent-verifier/blob/main/docs/ARCHITECTURE.md) and [roadmap](https://github.com/Level5Factory/agent-verifier/blob/main/docs/ROADMAP.md) say how it works and what comes next.

## Take part

[Contributing](https://github.com/Level5Factory/.github/blob/main/CONTRIBUTING.md) · [Getting help](https://github.com/Level5Factory/.github/blob/main/SUPPORT.md) · [Reporting a vulnerability](https://github.com/Level5Factory/.github/blob/main/SECURITY.md) · [Code of conduct](https://github.com/Level5Factory/.github/blob/main/CODE_OF_CONDUCT.md)

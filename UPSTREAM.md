# Upstream

This repository is a **copy** (not a GitHub fork) of the `main` branch of
[agno-agi/agno](https://github.com/agno-agi/agno), which contains the Agno
agent framework and the **AgentOS** runtime.

| | |
|---|---|
| Upstream repo | https://github.com/agno-agi/agno |
| Branch | `main` |
| Commit | `741001f87c719fb5469b522fffc16c81895592cf` |
| Commit date | 2026-12-04 |
| Copied on | 2026-12-05 |
| Upstream licence | Apache License 2.0 (see `LICENSE`) |

## Why a copy and not a fork

A copy gives us a normal, independent repository: we can change visibility,
transfer ownership, delete it, add collaborators, and use our own CI, branch
protection and release settings without inheriting the upstream's fork
restrictions.

## Keeping in sync with upstream

```bash
git remote add upstream https://github.com/agno-agi/agno.git   # one time
git fetch upstream main
git merge upstream/main        # or: git rebase upstream/main
```

## Attribution

All original code remains Copyright Agno AG and the Agno contributors, licensed
under Apache-2.0. `LICENSE` and any `NOTICE` files are kept unchanged. New work
added in this repository is our own and is licensed the same way unless stated
otherwise.

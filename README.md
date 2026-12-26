# project-overview

An overview of the owner's software projects: for each one, a sum-up and a timeline, fed by
git and by automation, and linked into the tooling around it (the agents' desk with its
input and output, previews, links to observability for the services that keep running, and
actions). It is meant to be fluid and to change as the programs change.

Design documents live here as viewable HTML pages, so the documentation is shown by the
system it documents.

In the Constellate design this is the topic "Software projects", and it may one day become
Constellate's "Software projects" service. For now it is only a framework.

## What is here

| Path | What it holds |
|---|---|
| `projects/<name>/` | One folder per project: its sum-up, the owner's decisions, open questions and documents. See `projects/README.md`. |
| `docs/` | Documents that span projects: self-contained HTML pages, layered from overview to concepts to details. |
| `docs/friction/` | Friction notes the agents write. |
| `.claude/agents/` | The shared agent fleet (git submodule, `Atomtomate/agents`). |
| `.claude/agents.local.md` | This project's answers to the fleet. |
| `CLAUDE.md` | The working agreement. |

## Setting up a checkout

```
git submodule update --init .claude/agents
git config core.hooksPath .githooks
```

The hook fills the submodule in new worktrees. A cloud session needs `Atomtomate/agents`
attached too.

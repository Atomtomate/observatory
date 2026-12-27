# Observatory

One place that shows the owner's software projects: what each one is, what happened in it lately,
and whether what it runs is healthy. It is a program for all of their projects.
[Constellate](https://github.com/Atomtomate/constellate) is one entry in it, healthy or not.

Nothing is built yet. What belongs here and what does not is in [`ROLE.md`](ROLE.md).

## Setting up a checkout

```
git submodule update --init .claude/agents
git config core.hooksPath .githooks
```

The hook fills the submodule in new worktrees. A cloud session needs `Atomtomate/agents`
attached too; it is private.

# CLAUDE.md: the working agreement

## The project

Observatory shows the owner's software projects and whether they are healthy. Its role is in
[`ROLE.md`](ROLE.md), which every project of the owner's Constellate has. Nothing is built yet.
Build nothing until the owner asks for it.

## Nothing private in here

This repository is public. No personal data, names, private links or addresses of servers go into
a file, a commit or a pull request.

## How the owner works

- Ask before major decisions, and give a recommendation. Ask at most three questions at a time.
  Keep messages short, because the owner follows several sessions.
- They prefer diagrams and tables to paragraphs.
- One feature branch per task, ending in a draft pull request. Never commit to `main`.
- The owner is on a budget. Do the reading and writing yourself, use at most one helper agent, and
  run no workflows.
- Write the owner's decisions as theirs, paraphrased and dated. Mark what a session worked out as
  the session's.
- A repository holds a self-contained piece of code, not a collection of documents (the owner,
  2026-12-27). Documents here are only those about this program.

## The shared design

What all projects share is in Constellate's
[`docs/design/`](https://github.com/Atomtomate/constellate/blob/main/docs/design/README.md). At the
start, compare the "Follows" line of `ROLE.md` with its
[list of changes](https://github.com/Atomtomate/constellate/blob/main/docs/design/changes.md).

## The agent fleet

`.claude/agents/` is the shared fleet (`Atomtomate/agents`, a git submodule), and
`.claude/agents.local.md` is this project's overlay. Implementation goes through the fleet.
Without `.claude/agents/pr-review.md` there is no review, so fill the submodule first
(`git submodule update --init .claude/agents`). A change to the agents goes to the agents'
coordinator, never into this repository.

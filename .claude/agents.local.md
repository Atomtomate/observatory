# `agents.local.md`: this repository's answers to the generic fleet

The agents in `.claude/agents/` are the shared fleet (a git submodule) and know nothing about
this repository. A definition that says "read `../agents.local.md`" means this file.

## File ownership

This project has no code yet, so no implementer is used. Documents in `docs/` are written by
`doc-writer`. `projects/` is written by the coordinator.

## The contract, and the order

None yet. If this project becomes Constellate's "Software projects" service, the contract
will be a committed OpenAPI file (Constellate ADR-0006).

## The architecture standard

None yet: there is no code.

## Where direction and the record live

- Decisions, open questions and documents: `projects/<name>/`, by the rules in `projects/README.md`. Documents that span projects: `docs/`.
- Friction notes: `docs/friction/`. Handoffs: none yet.

## Sessions

- Coordinator: the session titled "Coordinator Project overview", started 2026-12-25.
- Desk: none yet.
- Documentation session: none yet. Pages folder: `docs/`.
- Standing reviewer: the agents' coordinator (a project without its own).
- Boards: none.
- Scheduled tasks: none.
- Pre-approved kinds of change: none.
- Exempt from `pr-review`: none.
- Busy mode: off
- Facts and permissions the owner gave: the agent fleet is mounted here (2026-12-25).

## Review reports and modes

| Mode | When | Plan | Who builds |
|------|------|------|-----------|
| small | docs, project records and config changes | none | the coordinator |
| large | none yet | | |

Session size: one session per pull request. `autoCompactWindow` is set in
`.claude/settings.json`. The coordinator does the mechanical work.

## Invariants the reviewer enforces

- The owner's decisions are paraphrased and dated, and are never mixed with a session's
  reading (`projects/README.md`).
- Ids in `projects/` are never reused (`projects/README.md`).

## Anti-patterns of this project

## Toolchain

None yet.

## The running stack, and walking the product

There is none.

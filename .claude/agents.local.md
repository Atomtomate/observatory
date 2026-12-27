# `agents.local.md`: this repository's answers to the generic fleet

The agents in `.claude/agents/` are the shared fleet (a git submodule) and know nothing about
this repository. A definition that says "read `../agents.local.md`" means this file.

## File ownership

This project has no code yet, so no implementer is used.

## The contract, and the order

None yet.

## The architecture standard

None yet: there is no code.

## Where direction and the record live

- What the project is and what is open: `ROLE.md`. What all projects share: Constellate's
  `docs/design/`.
- Friction notes: `docs/friction/`. Handoffs: none yet.

## Sessions

- Coordinator: the session titled "Project overview: coordinator" (2026-12-25).
- Desk: none yet.
- Documentation session: none yet.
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
| small | documents and config changes | none | the coordinator |
| large | none yet | | |

Session size: one session per pull request. `autoCompactWindow` is set in
`.claude/settings.json`. The coordinator does the mechanical work.

## Invariants the reviewer enforces

- Nothing private in this public repository (`CLAUDE.md`).
- The owner's decisions are paraphrased and dated, and never mixed with a session's reading
  (`CLAUDE.md`).

## Anti-patterns of this project

## Toolchain

None yet.

## The running stack, and walking the product

There is none.

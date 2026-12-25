# CLAUDE.md: the working agreement

## The project

An overview of the owner's software projects (see `README.md`). Only the framework exists
for now. Build nothing more until the owner asks for it.

## How the owner works

- Ask before major decisions, and give a recommendation: a question with no leaning hands the
  work back. Ask at most three questions at a time. Keep messages short, because the owner
  follows several sessions.
- They prefer diagrams and tables to paragraphs. Documents follow the guideline in
  `.claude/agents/documentation/documentation.md`: layered views, one self-contained HTML
  file, and readable at 400, 720 and 1280 px.
- One feature branch per task, ending in a draft pull request. Never commit to `main`.
- The owner is on a budget. Do the reading and writing yourself, use at most one helper
  agent, and run no workflows.
- Write the owner's decisions as theirs, paraphrased and dated. Mark what a session worked
  out as the session's.

## The agent fleet

`.claude/agents/` is the shared fleet (`Atomtomate/agents`, a git submodule), and
`.claude/agents.local.md` is this project's overlay. Implementation goes through the fleet.
Without `.claude/agents/pr-review.md` there is no review, so fill the submodule first
(`git submodule update --init .claude/agents`). A change to the agents goes to the agents'
coordinator, never into this repository.

## Taking in material

Material from sessions, artifacts and pull requests comes in only when the owner asks
("take in X"). It is sorted into `projects/<name>/` by the rules in `projects/README.md`. Raw
transcripts are not stored.

## Staying open to becoming a service

Constellate's ADR-0006 says how its parts talk: HTTP with JSON against a committed OpenAPI
file, broadcasts in the CloudEvents envelope, a permanent address for everything, and each
service owning its data. Nothing here should rule that out. Every record and every document
keeps a stable id, and ids are never reused. Nothing has to be built for it yet.

## Privacy

This repository is private. Anything copied from it into a public repository (for example
`Atomtomate/constellate`) must leave out people, tools named as the owner's, and private
links.

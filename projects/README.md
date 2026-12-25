# projects: one folder per project

Each of the owner's projects has a folder here, named after its repository
(`constellate/`, `boardgame-tracker/`, …). Inside it go whatever files that project needs,
added only when they are needed. The usual ones:

| File or folder | What it holds |
|---|---|
| `README.md` | The sum-up: what the project is, its repository, its coordinator session |
| `decisions.md` | The owner's decisions, paraphrased and dated (table: id, date, decision, source) |
| `questions.md` | Open questions (table: id, question, about, when) |
| `docs/` | The project's design documents as HTML pages |

Material from a session, artifact or pull request comes in when the owner asks ("take in
X") and is sorted into the folders of the projects it concerns. Raw transcripts are not
stored: each entry names its source.

- What a session worked out is marked as the session's, never mixed with decisions.
- Ids are stable and never reused: `D-001` for decisions and `Q-001` for questions, numbered
  per project. A decision that replaces another says which one. An answered question names
  the decision that answered it.
- Anything that spans projects goes in this repository's top-level `docs/`.

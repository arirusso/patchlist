# patchlist

A plain-text format for how a music studio's gear is cabled together, published as a draft and meant to become a standard. Design started Nov 23, 2026.

- `docs/spec.md` holds the design: settled decisions, findings from real files, open decisions. Record new decisions and findings there.
- `docs/agent-brief.md` is the short version for chat agents writing a file. Keep it in step with the spec.
- `README.md` is the simple front page: what it is, an example, links down. Each fact lives at one level.

## Writing

- Say "cabling", not "wiring", which suggests power or internal wiring.
- Write about consumers in general ("a program that needs X would …"), not about any one program. A consumer's own decisions, such as where it keeps the file, belong in its repo.

## Workflow

Changes reach `main` only through pull requests that the maintainer reviews. Personal notes for Claude Code live in `CLAUDE.local.md`, which is git-ignored; keep anything about the maintainer there, not in tracked files. Commits written by Claude Code carry a `Co-Authored-By: Claude` trailer.

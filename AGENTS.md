# Repository Guidelines

## Fork scope

`nisavid/utilyze` is a fork of `systalyze/utilyze`. Ivan's instructions govern
issue and pull-request work in this fork. Issues, pull requests, and comments
in the upstream repository require explicit direction.

Bring upstream changes in through a hop: a pull request from a short-lived
branch cut at the exact upstream commit, merged with a merge commit so that
upstream commits keep their identity. Never squash or rebase a hop. Squash the
fork's own pull requests.

## Conventions

- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit
  messages and pull request titles in this fork, even though upstream does not.
- Keep repository-level agent instructions in this file. Do not add a
  `CLAUDE.md`.

## Agent skills

### Issue tracker

Create issues in `nisavid/utilyze` on GitHub, verify their linked Linear
counterparts in workspace `nisavid`, team `IDV`, then manage them in Linear
where supported. Read `docs/agents/issue-tracker.md` before tracker work.

### Triage labels

Use the shared canonical triage labels. Read `docs/agents/triage-labels.md`
before applying or changing them.

### Domain docs

Use a single domain context: root `GLOSSARY.md` and `docs/adr/`. Read
`docs/agents/domain.md` before exploring, planning, or editing.

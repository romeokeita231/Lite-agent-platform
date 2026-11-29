# AGENTS.md

Operating notes for agents working in this repository.

## Agent skills

### Issue tracker

Issues and specs live as GitHub issues, managed with the `gh` CLI.
See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles use their default label names.
See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root.
See `docs/agents/domain.md`.

## Status

Implementation complete and runnable: the platform, example Policy and local demo stack
live in this repo. The 27 ADRs under `docs/adr/` remain the spec and `README.md` is the
entry point. Read the ADR covering the area before proposing a change to it, and say which
ADR a change contradicts.

## Branching

Feature work branches from `spec/platform-v1`, the integration branch. Local `main` is stale
and must not be used as a base.

## Language

Design docs, ADRs, `README.md` and `GLOSSARY.md` are written in Chinese. Code, comments,
identifiers, test names and commit messages are English.

## Local environment (Windows)

- Go 1.26 toolchain. Docker for Postgres.
- This repo sits inside `project-for-jobs/`, which is **not** a git repo and holds a second,
  unrelated project. Never `git add` anything from the parent directory.
- `origin` is `github.com/romeokeita231/Lite-agent-platform`. A global
  `url.https://gh-proxy.com/…insteadOf` rewrite routes HTTPS git traffic through the proxy;
  `gh` talks to `api.github.com` directly.
- Push over `ssh://git@ssh.github.com:443/romeokeita231/Lite-agent-platform.git`. The HTTPS
  remote goes through the proxy, which grants no write access.
- Because the remote host is the proxy, `gh` cannot infer the repo inside this clone and
  fails with *none of the git remotes … point to a known GitHub host*. Set
  `GH_REPO=romeokeita231/Lite-agent-platform` or pass `-R romeokeita231/Lite-agent-platform`
  to every `gh` command.
- Secrets live in environment variables only. Nothing credential-shaped gets committed;
  `.env*` is ignored.

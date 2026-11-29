# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root, or
- **`GLOSSARY-MAP.md`** at the repo root if it exists: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/docs/adr/` for context-scoped decisions.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

This repo is **single-context**:

```
/
├── GLOSSARY.md
├── README.md
├── docs/adr/          ← ADRs 0001–0027, the spec of the runtime
├── cmd/               ← the platform binary (serve, keygen, seed, demo) and policy-example
└── internal/          ← ledger, model gateway, tools, policy client, HTTP API,
                         embedded console, demo supervisor, seed
```

The implementation lives in `cmd/` and `internal/`. The ADRs remain the spec, so they carry
more weight here than in a repo where the code is the source of truth.

## This repo's ADR conventions

- One decision per file, numbered in sequence, never renumbered or deleted.
- Written in Chinese prose. Code, identifiers, commit messages and test names are English.
- Front matter is a single `Status:` line, normally `Status: accepted`.
- A decision that changes an earlier one does **not** get a new ADR rewriting history: the
  new ADR states what it supersedes, and the old one gains a `Status:` note pointing forward
  (see 0001 → 0005 → 0008).

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_

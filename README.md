# workbench-__MODULE_SHORT__

<!-- TODO: one paragraph — what this module is for, in the reader's terms. -->

## Why use it

<!-- TODO: 3–6 bullets, each a problem this module solves. -->

## Install

Needs [workbench-core](https://github.com/GingerGraham/workbench-core) only.

```sh
wb add __MODULE_SHORT__
```

New to workbench? Start with [Getting started](https://github.com/GingerGraham/workbench-core/blob/main/docs/guide/getting-started.md).

## Quick start

<!-- TODO: the shortest useful path, as commands with one-line comments. -->

## What it does

<!-- TODO: one ### per concept, 2–5 sentences, ending with a link to its docs/ page. -->

## Guides

| Page | Read it when | In the shell |
|---|---|---|
| [Reference](docs/reference.md) | You want every command, alias, installer and setting. | `wb module docs __MODULE_SHORT__ reference` |

## Works with

<!-- TODO: other modules this one pairs with, and what the pairing gives you. Absolute links. -->

## Requirements

<!-- TODO -->

## Working on this module

See [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md) and [SECURITY.md](SECURITY.md).

---

## Using this template

This repo is a GitHub template — generate a new repo from it (the "Use
this template" button, or `gh repo create --template
GingerGraham/workbench-template`) rather than `git clone`-ing it
directly. Only "Use this template" generation produces a fresh repo with
no shared git history, which is what fires the `push` event
`.github/workflows/template-bootstrap.yml` listens for.

On the new repo's first push, that workflow substitutes
`__MODULE_OWNER__`/`__MODULE_REPO__`/`__MODULE_SHORT__` throughout the
tree, commits the result, and deletes itself — no manual step required.
**Do this before** applying the standard module branch ruleset
(mirroring the other `workbench-*` repos) to the new repo: a freshly
generated repo has no ruleset yet, so the bootstrap workflow's direct
push to `main` works; once a ruleset blocking direct pushes is in
place, it won't.

Everything in this template ships unconditionally, including `hooks/` —
delete what your module doesn't need rather than the reverse. This
section, and the rest of this README below the divider above, only
makes sense in the template itself — replace it with your module's own
documentation once bootstrap has run.

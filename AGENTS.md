# Agent guidelines

## What this repo is

The Wazoo company handbook: the team roster, Discord agents, working norms, and
the contributing path, plus a small wiki of company facts in `wiki/`.
Slow-changing content by design. This repository is public.

Tooling, environments and deploy detail do not belong here. Working rules live
in `wazootech/workspace` and decisions in `wazootech/memory`; link to them
instead of restating them. See
[where content goes](https://github.com/wazootech/workspace/blob/main/AGENTS.md#where-content-goes).

## How to work here

- Read [README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md) before
  working anywhere in the org.
- Treat docs here as durable company context. Keep claims precise and avoid
  inventing policy, strategy, or commitments.
- Preserve existing document structure and naming conventions.
- Use sentence-case markdown headings and avoid decorative headings.
- In `wiki/`, keep one page per entity with prefixed frontmatter, as in
  `wiki.yml`. Link to other repositories by their GitHub address, because these
  pages are also read outside this repository.
- Run `bun fmt --no-script`, then `wiki check` and `wiki render --check`
  ([@wazootech/wiki](https://www.npmjs.com/package/@wazootech/wiki)).
- Before finishing, check links and summarize the documents changed.

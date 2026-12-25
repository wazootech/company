# Wazoo company handbook

Wazoo is built by a small team of people and AI agents working side by side.
This repository is the handbook for how the team runs: who does what, the norms
we hold, and how a newcomer (human or agent) gets up to speed. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the onboarding path.

It contains no product code and no product docs. Product information lives in
[wazootech/wazootech](https://github.com/wazootech/wazootech) (the map of the
platform) and [docs.wazoo.dev](https://docs.wazoo.dev). This repo changes
rarely. If a page here needs frequent edits, its content probably belongs
somewhere else. The workspace guide defines
[which repository owns what](https://github.com/wazootech/workspace/blob/main/AGENTS.md#where-content-goes).

## The team

Each member of the company has their own team of AI agents. The agents are
documented per person under [team/](team/README.md), named by GitHub username, so anyone
can see what already exists before building something new.

| Person            | Role                                   | GitHub                                                 | Agents                                                 |
| ----------------- | -------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------ |
| Ethan Davidson    | Founder. Leads marketing and outreach. | [@EthanThatOneKid](https://github.com/EthanThatOneKid) | [team/EthanThatOneKid](team/EthanThatOneKid/README.md) |
| John Carlo Manuel | Lead engineer. Leads engineering.      | [@johncmanuel](https://github.com/johncmanuel)         | [team/johncmanuel](team/johncmanuel/README.md)         |
| Jeff Kazzee       | Developer relations engineer.          | [@Jeff-Kazzee](https://github.com/Jeff-Kazzee)         | Not listed yet                                         |

Ethan's core agents run as Grok Bots, each acting on GitHub through its own
GitHub App. Skydive, their earlier home, shuts down in January 2027
([workspace#95](https://github.com/wazootech/workspace/issues/95)).

Route work to the person who owns it, or to the narrowest of their agents. If
you are not sure which of Ethan's agents fits, route it to Hero.

## Discord agents

A second family of agents lives in the Wazoo Discord, built as agent houses.
Each has its own repository with its persona and rules:

- [Data](https://github.com/wazootech/data), the developer-support agent
  (private)
- Computer, the team's general assistant. Its configuration is moving to
  [bots](https://github.com/wazootech/bots) (private), and it will run on
  [Computer](https://github.com/wazootech/computer), our open source runtime
  for team bots
- [Dude](https://github.com/wazootech/dude), comic relief for the admin team
  (private)

Discord bots post in their own lanes. A bot that starts drifting into another
bot's lane gets pointed back; this handbook is the tiebreaker.

## How we dogfood

Wazoo's tooling runs on Wazoo before it runs on anyone else. Day to day that
happens in [wazootech/workspace](https://github.com/wazootech/workspace), whose
[AGENTS.md](https://github.com/wazootech/workspace/blob/main/AGENTS.md) holds the working rules. The company
wiki is at [brain.wazoo.dev](https://brain.wazoo.dev), for the team only. It
includes this handbook.

TypeScript is the core language, and our packages publish to
[npm](https://www.npmjs.com) as `@wazootech/*`. Each repository says how to build and test it.
The skills we build with are in [wstack](https://github.com/wazootech/wstack).

## How we work

These norms apply to every team member, human or agent.

- One writer per fact. Point at where something lives instead of copying it.
- Gates before push. Run the repo's own formatter, linter and tests, chained
  with `&&` so a failed check stops the chain. A red gate is fixed, not pushed
  through.
- All green means zero pending, not zero failing. Watch checks to completion
  before reporting done.
- Verify from the primary source before describing anything: status, numbers,
  rosters. A summary or a subagent report is a snapshot, not the truth.
- Secrets never persist. Not in chat, not in files, not in logs. Keys come from
  Infisical; ask Ethan for one.
- Who may merge is set by the [workspace merge rule](https://github.com/wazootech/workspace/blob/main/AGENTS.md#merging-and-escalation).

## Contributing

New to the team? Start with [CONTRIBUTING.md](CONTRIBUTING.md).

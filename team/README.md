# Team agents

Each member of the company has their own team of AI agents, and only that member
can reach them. Each member documents their own agents here, in a folder named
for their GitHub username, so others can see what already exists before building
something new.

- [Ethan Davidson (@EthanThatOneKid)](EthanThatOneKid/README.md)
- [John Carlo Manuel (@johncmanuel)](johncmanuel/README.md)

Each member adds their own page.

A member's folder may also keep a
[Botfile 1.1](https://github.com/wazootech/botfile) manifest for each agent,
named `<agent>.botfile.yaml`, linked from that member's page.

## What the bots repository is

The private [bots](https://github.com/wazootech/bots) repository is separate. It
holds Wazoo's own instances of
[wazootech/computer](https://github.com/wazootech/computer), the open source
runtime for team bots, one folder per bot. Those instances may overlap with the
personal agent teams documented here later; how is not decided yet.

## Template

Copy this into `team/<github-username>/README.md`. Keep to stable facts; this
handbook changes rarely.

```markdown
# <Name> (@<github-username>)

One line on who this person is, if useful.

## Agents

| Agent   | Charter                                | GitHub identity   |
| ------- | -------------------------------------- | ----------------- |
| <Agent> | <What the agent does and does not do.> | `<app-name>[bot]` |

## Recurring automations

- <Agent>: <automation name>, <cadence>. <What it does.>

## Routing

How to send work to this person's agents, and which agent is their default
router.
```

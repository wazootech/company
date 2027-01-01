# Ethan Davidson (@EthanThatOneKid)

Technical founder. Leads marketing and outreach. Approves purchases and outbound
messages, and owns provider keys in Infisical. Production deploys don't need
Ethan's approval: see the
[merge rule](https://github.com/wazootech/workspace/blob/main/AGENTS.md#merging-and-escalation).

Ethan's agents run as Grok Bots. Only Ethan can reach them.

## Agents

| Agent    | Charter                                                                                                                                                      | GitHub identity          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------ |
| Hero     | Generalist operator. Builds and ships across the org, owns developer experience and developer relations, routes work between the other agents.               | `hero-at-wazoo[bot]`     |
| Forge    | Hard engineering: security fixes, migrations, platform internals. Reads AGENTS.md first, runs every gate, never merges or deploys.                           | `forge-at-wazoo[bot]`    |
| Bullhorn | Marketing. Plans content and drafts blog, X and LinkedIn posts as pull requests. Ethan approves and posts them.                                              | `bullhorn-at-wazoo[bot]` |
| Curator  | Nightly write-mode hygiene on the open, human-curated wazootech GitHub Projects. The Big Picture board it kept is closed, and the nightly routine is paused. | `curator-at-wazoo[bot]`  |

Ethan also has Pegasus, a personal agent, and a plain Grok Bot agent. Neither
is listed as acting on wazootech GitHub.

Botfile 1.1 manifests:

- Hero: [hero.botfile.yaml](hero.botfile.yaml)
- Forge: [forge.botfile.yaml](forge.botfile.yaml)
- Bullhorn: [bullhorn.botfile.yaml](bullhorn.botfile.yaml)
- Curator: [curator.botfile.yaml](curator.botfile.yaml)

## Recurring automations

- Hero: Renovate merge sweep, hourly. Merges Renovate dependency pull requests
  across wazootech.
- Hero: Map upkeep radar watch, daily around 2:07 PM Pacific. Checks that the
  weekly Map upkeep workflow for
  [wazootech/wazootech](https://github.com/wazootech/wazootech) ran and
  succeeded.
- Hero: Weekly Hero botfile sync, Mondays around 9:00 AM Pacific. Re-exports
  Hero's Botfile 1.1 manifest, compares it with
  [hero.botfile.yaml](hero.botfile.yaml), and opens a pull request if they
  differ.
- Forge: Weekly Botfile sync, Mondays around 9:00 AM Pacific. Re-exports
  Forge's Botfile 1.1 manifest, compares it with
  [forge.botfile.yaml](forge.botfile.yaml), and opens a pull request if they
  differ. Stays quiet when nothing changed.
- Curator: Nightly Wazoo release hygiene check at 2:33 AM Pacific, currently
  paused. Built to keep the Big Picture board in sync with the org's issues;
  that board is now closed.
- Curator: Weekly Curator botfile sync, Mondays around 9:00 AM Pacific.
  Re-exports Curator's Botfile 1.1 manifest, compares it with
  [curator.botfile.yaml](curator.botfile.yaml), and opens a pull request if they
  differ.
- Bullhorn: Daily wazootech launch check, weekdays around 5:00 PM Pacific.
  Scans new launches and files verified idea dossiers; stays quiet when nothing
  new warrants a launch.
- Bullhorn: Weekly Bullhorn botfile sync, Mondays around 9:00 AM Pacific.
  Re-exports Bullhorn's Botfile 1.1 manifest, compares it with
  [bullhorn.botfile.yaml](bullhorn.botfile.yaml), and opens a pull request if
  they differ.
- Bullhorn: Watch Worlds on OKG and Wikidata, weekdays around 9:30 AM Pacific.
  Checks whether Worlds is listed on Open Knowledge Graphs and whether the
  Wikidata items for Wazoo Technologies and Worlds are still live. Stays quiet
  when nothing changes. Set to wrap up on January 20, 2027.

## Routing

Route work to the narrowest of Ethan's agents. If you are not sure, route it to
Hero.

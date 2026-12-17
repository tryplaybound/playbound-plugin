# Playbound plugin for Claude

One install gives Claude the Playbound connector and five skills that say when and how to use it.

| Skill | Use it when |
| --- | --- |
| `playbound` | Anything about outbound Plays and what they produced. Starts with "what should I do next?" and points to the others. |
| `pre-send` | Before a Play runs: check the list, the messages, the spend and overlap. Checks only until the person says go. |
| `film-review` | After runs: is the Play working, why is it behind, bench it, scale it or change it. |
| `report` | A client report, a weekly or monthly summary, or what Playbound's calls led to. |
| `account-prep` | Before writing to or calling one company, and saving what people there said. |

The connector is the hosted Playbound MCP server at `https://www.tryplaybound.com/mcp`. The plugin holds no key and no secret: the first time Claude uses it, you sign in to Playbound in your browser.

## Read-only unless you say otherwise

When you sign in, Playbound asks whether to "Also let it make changes". Leave it unticked and Claude can only read, check lists (without stamping) and check messages. Tick it to allow changes such as stamping a run, saving an account note or creating a report. Even then:

- viewers can't make changes;
- an owner can turn agent writes off for the whole workspace in Settings;
- a key can be limited to some clients;
- hard stops, when an owner turns them on, hold a run until a person approves it.

The skills tell Claude to say which of these stopped a change, and to stop there.

## Install

In Claude Code:

```text
/plugin marketplace add tryplaybound/playbound-plugin
/plugin install playbound@playbound
```

Or from a copy of this repository: `claude --plugin-dir <path to it>`.

Without the plugin, you can still connect Playbound in Claude under Settings, Connectors, Add custom connector, with the same address, and copy `skills/` into `~/.claude/skills/`.

The files in this repository are under the MIT license (see `LICENSE`). Playbound itself is not.

## Check it

```bash
claude plugin validate .
```

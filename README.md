# Playbound plugin for Claude

Playbound is the referee for your outbound: it checks a Play before it runs, keeps score to closed revenue, and says what to scale, what to bench and why. It never sends anything.

One install gives Claude the Playbound connector and five skills that say when and how to use it.

| Skill | Use it when |
| --- | --- |
| `playbound` | What Playbound is and can do (a short answer, your workspace, then starting questions for your role), anything about outbound Plays and what they produced, and "what should I do next?". Points to the others. |
| `pre-send` | Before a Play runs: is it clear to run (Play health), then the list, the messages, the spend, overlap and the early read. Also sets up a Scrimmage, a test that splits your list into groups to see what's really working. Checks only until the person says go. |
| `film-review` | After runs: is the Play working, why is it behind, its early read, what a Scrimmage showed, what the team decided in the huddle, how your playbook's claims score, and the call: bench it, scale it or change it. |
| `report` | A report for a client or your business, a weekly or monthly summary, how the playbook did, what Playbound's calls led to, and Playbound's return: what those calls were worth against what you paid. |
| `account-prep` | Before writing to or calling one company, and saving what people there said. |

The connector is the hosted Playbound MCP server at `https://www.tryplaybound.com/mcp`. The plugin holds no key and no secret: the first time Claude uses it, you sign in to Playbound in your browser.

## What it can change

When you sign in, Playbound asks whether to "Also let it make changes". Untick it and Claude can read results and check messages, and change nothing. Leave it ticked and Claude can also check lists and stamp a run, log events, and ask a person for a yes. For anything more, a workspace admin picks a profile for the connection in Playbound, under Settings, Agents and connections:

| Profile | What Claude can do |
| --- | --- |
| Read only | Read results, Play health, early reads, the playbook scorecard, Scrimmages and the huddle; check a message |
| Agent pre-run | What an agent needs around a run: check lists, messages and the budget, log what was sent, and ask a person for a yes |
| Agency reports | Read results and make client reports (agency workspaces) |
| Admin | Every tool |

An admin can also turn single tools on or off. Even then:

- viewers can't make changes;
- an owner can turn agent writes off for the whole workspace in Settings;
- a connection can be limited to some clients;
- hard stops, when an owner turns them on, hold a run until a person approves it;
- a decision or a Scrimmage that Claude proposes waits for a person to confirm it in Playbound.

The skills tell Claude to say which of these stopped a change, and to stop there.

## What it sends and where

- **What it runs:** nothing on your computer. The plugin is text (the skills), an icon and the address of one connector. It has no hooks, scripts or background programs. If the connector isn't available, a skill may suggest the Playbound command-line tool, which you install and run yourself.
- **What it sends:** the name of the Playbound tool Claude calls and its inputs, to `https://www.tryplaybound.com/mcp` and nowhere else. For a list check, that includes the contacts you ask it to check. Your conversation isn't sent.
- **What it fetches:** the answers from that same address: your Playbound workspace's own data.
- **What Playbound does with it:** see the [privacy policy](https://www.tryplaybound.com/privacy).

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

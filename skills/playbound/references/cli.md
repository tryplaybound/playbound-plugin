# Playbound CLI

Use the CLI when the Playbound tools aren't connected. Add `--json` whenever you will read the output. Once it is installed, sign in with `playbound auth login --key <api-key>` (the person enters their own key), or set `PLAYBOUND_API_KEY`. The same rules apply as with the tools: one client per task, only numbers the CLI returned, check only first.

| Task | CLI |
| --- | --- |
| Which clients exist | `playbound clients list --json` |
| What to do next for a client | `playbound brief --client <id> --json` (its `nextCalls`) |
| Everything to know before building a Play | `playbound brief --client <id> --json` |
| Check a list before a run (check only) | `playbound check contacts.csv --play deepline:<slug> --client <id> --json` |
| Stamp the kept contacts to a run, once the person says go | `playbound check contacts.csv --play deepline:<slug> --client <id> --stamp keep --out keep.csv` |
| Plays hitting the same people | `playbound overlap --client <id> --json` |
| Results by Play | `playbound attribution --client <id> --since 30d --json` |
| By version, signal or segment | `playbound attribution --by version` (or `--by signal`, `--by industry`, `--by title`) |
| Split credit across Plays | add `--model linear` or `--model u_shaped` |
| Less credit for company-only matches | add `--assisted half` or `--assisted none` |
| One Play in detail | `playbound plays perf deepline:<slug> --client <id> --json` |
| One company's history | `playbound journey <domain> --client <id> --json` |
| Accounts back on the website, visitors no Play reached, visit lift per Play | `playbound visitors --client <id> --json` |
| Which Plays bring customers who stay and grow | `playbound retention --client <id> --json` |
| AI search: share of voice, what AI says, who it names instead | `playbound ai-search show --client <id> --json` |
| Pull new data from connected tools now | `playbound sync --client <id>` |
| What Playbound wrote to your tools: each tool's fields, and one connection's recent writes | `playbound writes` (or `playbound writes vitally --client <id>`) |
| Run Playbound as a local MCP server | `claude mcp add playbound -- npx -y playbound mcp` (add `--writes` for write tools) |
| Check a message before it ships | `playbound check-message message.txt --json` |
| What people at a company said | `playbound notes <domain> --client <id> --json` |
| Save what someone said | `playbound note <domain or email> "what they said" --topic pain --title "VP Sales" --client <id>` |
| Spend | `playbound costs --client <id> --json` |
| Are stamps landing | `playbound doctor --client <id> --json` |
| Client report link | `playbound report create --client <id> --month 2026-12 --share` |
| Push events | `playbound ingest events.json --client <id>` |
| Stamp snippet for a Play | `playbound stamp init` |

`playbound check` checks only unless you pass `--stamp keep`. Use it only when the person says the run is going ahead.

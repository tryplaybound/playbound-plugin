# Starting questions by role

After the short answer to "what is Playbound?", ask the person's role and offer three or four of the questions under it. Put them in the workspace's words, read from `kind` in `get_workspace`: "your business" and a team's name for `kind: "inhouse"`, and a client's name or "my clients" only for `kind: "agency"`. Each question names the tools that answer it, for you, not for them.

If their role isn't here, pick the nearest one. If they'd rather not say, offer the first question under each of the first three roles.

## Head of Sales or sales leader

- What should I scale, bench or change this week, and why? (`get_next_call`, `find_underperformers`, `get_play_diagnosis`)
- Which Plays turned into closed-won revenue, not just replies? (`get_attribution`)
- What did each meeting cost, by Play, against our target? (`get_attribution`, `get_play_target`)
- Which calls we made paid off, and which didn't? (`get_what_changed`)
- What were Playbound's calls worth this quarter against what we pay for it? (`get_playbound_return`)

## RevOps or GTM operations

- Can I trust these numbers? Is any connection failing or any source missing stamps? (`list_integrations`, `check_stamps`, `get_alerts`)
- Is anything broken right now, worst first? (`get_alerts`)
- What are we spending, by Play, tool and month? (`get_cost_summary`)
- How is credit being given, and is any option changing it? (`get_client_options`)

## GTM engineer or Play builder

- Check this list before I run it. (`check_list`, check only)
- Will this run push the Play past its target? (`check_run_budget`)
- Brief me before I build the next Play: who to target and what's behind. (`get_client_brief`)
- Did my last version work better than the one before? (`get_play_changelog`)

## SDR or outbound manager

- Which accounts we reached are back on the website with no meeting yet? (`get_visitors`)
- Check this message before it goes out. (`check_message`)
- Which buying signals actually earn meetings? (`get_signals`)
- Are two Plays hitting the same accounts? (`get_overlap`)

## Founder or CEO

- In five lines: is outbound earning revenue, and what should we do next? (`get_next_call`, `get_attribution`)
- Which Plays bring customers who stay and grow? (`get_retention`)
- Where is our edge: which kinds of companies say yes most? (`get_observed_icp`)

## Marketing

- What do AI answers say about us, and which brands do they name instead? (`get_ai_search`)
- Which signals and segments book meetings, so we can aim content there? (`get_signals`, `get_observed_icp`)
- Which accounts are warming up on the website? (`get_visitors`)

## Agency owner or account lead (only when `get_workspace` says `kind: "agency"`)

- Which of my clients' Plays are spending without earning? (`list_clients`, `find_underperformers`)
- Is anything broken across my clients right now? (`get_alerts`)
- Make a report for one client for last month. (`create_report`, after a yes)

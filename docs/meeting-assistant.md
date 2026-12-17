# Meeting assistant

[Back to the README](../README.md)

**Role:** Keeps the sales team's meetings visible in Slack. It replaced a bot that posted the whole week's calendar, which nobody read.
**Engine:** rules in n8n. No language model. It reads the shared meetings table the outcome engine writes.

## Four parts

| Part | What it does |
|---|---|
| **Digest** | Every evening on weekdays: today's outcomes and tomorrow's meeting count per rep, with the first meeting time. Sunday: a weekly report with a simple bar, the no-show trend, a rep table and next week's count per day. A thread lists meetings with missing data (no deal, not in the CRM, no outcome yet), links them and tags their owners |
| **Slash command** | `today`, `week`, `free`, a teammate's name, `share`, `help`. `free` checks live calendar availability. Replies are private unless shared |
| **Slack list** | A read-only mirror of the meetings table, grouped by week. Synced a few minutes after each outcome run, with a hash to detect changes |
| **Dashboard canvas** | This week, the last four weeks, open items from the last four weeks, and the next seven days. Rebuilt with the digest |

## Details

- **Classification** of each meeting (sales, partner, customer success) is rule-based: partner domains, a support booking page, or a customer with won deals and no open ones. Internal meetings are dropped.
- Every row links to the meeting's summary in Slack.
- The slash command checks which workspace a request comes from and only replies to Slack's own response address.
- Old rows are pruned from the table after twelve weeks.

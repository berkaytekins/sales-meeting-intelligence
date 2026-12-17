<!-- Layer: Convert -->
# Sales Meeting Intelligence

> **TL;DR:** Automates the life cycle of a sales meeting. A rule engine fills in the meeting outcome from evidence, a summarizer turns the transcript into a structured summary in Slack and the CRM, a qualification brief extracts CRM fields backed by verbatim quotes, and a Slack assistant keeps the team's week visible.

`4 components` · `no LLM in the outcome engine` · `every extracted value quote-backed` · `100+ tests` · part of the [AI Growth Stack](https://github.com/berkaytekins/ai-growth-stack)

```mermaid
flowchart LR
  CAL[Calendar and<br/>video meetings] --> OE[Outcome engine<br/>rules, no LLM]
  OE --> CRM[(CRM meeting outcome)]
  OE --> TBL[(Shared meetings table)]
  TBL --> MA[Slack assistant<br/>digest · command · list · dashboard]
  TR[Transcript] --> SUM[Summarizer<br/>classify, summarize]
  SUM --> SL[Slack summary<br/>with feedback buttons]
  SUM --> NOTE[(CRM notes)]
  NOTE -. recap note is evidence .-> OE
  TR --> QB[Qualification brief<br/>quote-grounded extraction]
  QB --> LAD{Per-field ladder<br/>shadow · suggest · auto}
  LAD --> CRM
```

## Why I built it

After a sales call, three things are supposed to happen: the outcome gets logged, the notes get written, and the deal fields get updated. In practice reps skip all three, so the CRM says a meeting is still "scheduled" weeks later, managers cannot see what was said, and qualification fields stay empty. I wanted each of those jobs done from evidence the meeting already leaves behind: attendance data, the transcript, and the follow-up in the calendar.

## The approach

**Use the cheapest tool that is reliable, and never overwrite a person.** The outcome is a deterministic decision, so it is a rule engine with no model at all. The summary needs language, so it is one model call with a strict structure. Field extraction is where a model is most tempting and most dangerous, so every value must come with a verbatim quote that is found in the transcript by code, and each field earns write access on its own through a ladder of measured agreement. Across all of it, a value a rep set is never overwritten.

## Components

| Component | What it does | Engine |
|---|---|---|
| [Outcome engine](docs/outcome-engine.md) | Sets completed, no-show, rescheduled or canceled on every customer meeting from attendance, recap notes and follow-up meetings | Rules in n8n, no LLM |
| [Summarizer](docs/summarizer.md) | Transcript to a structured summary in Slack, plus summary and transcript notes on the deal | Claude Sonnet, one call |
| [Qualification brief](docs/qualification-brief.md) | Extracts qualification fields from the transcript, each with a verbatim quote; a per-field permission ladder | Claude Sonnet with structured output, validated by code |
| [Meeting assistant](docs/meeting-assistant.md) | Daily wrap and weekly report, a slash command, a read-only Slack list and a dashboard canvas | Rules in n8n, no LLM |

Details on how they connect: [docs/architecture.md](docs/architecture.md).

## Guardrails

- **The rep's value always wins.** A ledger records every value the engine writes. A field counts as the engine's own only if the ledger's last write equals the current value. Anything else was set by a person and is never touched.
- **Unsure means manual.** When the evidence is not clear, the outcome is left for the rep. A rule that misfired once (marking a meeting no-show when nobody joined the link) is switched off behind a flag.
- **Quotes are checked by code, not trusted.** Every extracted value needs a verbatim quote of at most 30 words. Code finds the quote in the transcript, allowing for speech-to-text differences. If it is not there, the value is dropped.
- **Fill empty fields only.** The brief never overwrites a filled field. A different existing value is surfaced as a conflict, not written. Some fields (stage, owner, amount, country, outcome) are never proposed at all.
- **Write access is earned per field.** Shadow, then suggest, then auto, each step gated by days, decisions and at least 85% agreement. Two weak weeks drop a field one level. Silence never counts as approval.
- **Dry run and a master switch.** The outcome engine has one switch that turns every write into a logged decision only.
- **Internal and private meetings are skipped.** Meetings with only internal participants, or with an opt-out tag in the subject, are never summarized.
- **A watchdog.** If no run completes for a while, or a run reports errors, a direct message goes out, and a recovery notice follows.

## Walkthrough

A fake meeting, from calendar to CRM.

1. **The meeting ends.** Twenty minutes later the outcome engine picks it up. The calendar shows an external invitee, so it is a customer meeting. Attendance reports show the rep and the customer overlapped for more than five minutes.
2. **Outcome.** The CRM value is still "scheduled", so it is not a rep's value. Teams says held, so the engine writes completed with high confidence and records it in its ledger. It also writes the attendance evidence and customer minutes.
3. **Summary.** The transcript appears. The summarizer matches the participants to a contact, company and open deal, classifies the meeting as sales, and makes one model call. The summary goes to Slack with buttons to open the deal, rate the summary or log it to a different deal. Two notes go on the deal: the summary and the full transcript, each with a hidden marker so the meeting is never logged twice.
4. **Brief.** The qualification brief extracts fields for the open deal. "Team size: 4" comes with the quote "we're four people on the sales side"; code finds it in the transcript and maps it to the CRM's range. "Current tool" has a quote that is not in the transcript, so it is dropped. The fields are still in shadow mode, so both proposals are logged and nothing is written.
5. **Later that week**, the rep changes the outcome to rescheduled by hand. The engine sees a value it did not write and never touches it again.
6. **Sunday**, the weekly report in Slack shows the team's meetings, the no-show trend and a thread of meetings with missing data, tagging their owners.

## Stack

n8n (self-hosted, code nodes with tested JavaScript libraries, data tables) · Microsoft Graph (calendar, Teams attendance, transcripts, free/busy) · HubSpot · Slack (Block Kit, slash commands, interactivity, Lists, canvases) · Claude Sonnet · Python build scripts that generate and deploy the workflows

---
*Tool showcase. The code is private; this repo explains what the tool does and how it works.*

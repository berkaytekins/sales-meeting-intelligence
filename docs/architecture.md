# Architecture

## End to end

```mermaid
sequenceDiagram
  participant G as Calendar and Teams
  participant OE as Outcome engine
  participant T as Meetings table
  participant SU as Summarizer
  participant QB as Qualification brief
  participant C as CRM
  participant S as Slack

  loop every 10 minutes in working hours
    OE->>G: calendar, attendance, recordings
    OE->>C: contact, meeting, deals, notes
    OE->>C: outcome (if not set by a rep)
    OE->>T: one row per customer meeting
  end
  loop every 5 minutes
    SU->>G: new transcripts
    SU->>C: classify by contact, company, deal
    SU->>S: structured summary
    SU->>C: summary note and transcript note
  end
  SU->>QB: transcript of a meeting with an open deal
  QB->>C: proposals by field level (log, ask, write)
  T->>S: daily wrap, weekly report, list, dashboard
```

## One shared table

The outcome engine writes one row per customer meeting into a shared table on every run, even when CRM writes are switched off. The daily digest, the slash command, the Slack list and the dashboard all read that table. There is one source of truth for "what meetings happened this week", and every view agrees with every other.

Each row also links to the meeting's summary in Slack, matched by the meeting thread and the nearest start time.

## How the components feed each other

- The summarizer's CRM note is **evidence for the outcome engine**: a recap note close to the meeting start means the meeting happened.
- The outcome engine's meeting classification (sales, partner, customer success) decides which rows the assistant reports.
- The brief runs only on meetings the summarizer matched to an open deal.

## Build and deploy

Each workflow is generated, not hand-built:
- The logic lives in plain JavaScript libraries with unit tests.
- A build script embeds those libraries into the workflow's code nodes and deploys the workflow through the n8n API.
- A sandbox build sends every write to an echo endpoint and test tables, so a change can run end to end against live inputs without touching the CRM.
- The outcome engine was ported from an earlier Python version. Test fixtures are generated from the Python reference to prove the new engine makes the same decisions.

## Failure handling

- **No retries inside a run.** A rate limit or server error leaves that meeting unknown, and the next run, ten minutes later, picks it up.
- **A failed write fails the run**, so it is visible in n8n and in the run log.
- **Run log:** one row per run with counts of set, skipped and manual decisions, writes applied and errors.
- **Watchdog:** a separate workflow sends a direct message if no run has completed for over half an hour, if a run reported errors, or if the watchdog itself missed checks. It repeats while the problem lasts and sends a recovery notice.
- **The summarizer fails open on classification:** if the CRM lookup errors, the meeting is summarized anyway rather than lost.

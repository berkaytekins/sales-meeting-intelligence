# Qualification brief

[Back to the README](../README.md)

**Role:** Extracts qualification fields for an open deal from the meeting transcript, each backed by a verbatim quote, and writes them only as far as each field has earned.
**Engine:** Claude Sonnet with a strict structured-output schema, validated by code · **Status:** built and tested as a library; it starts in shadow mode.

## Fields

Sixteen fields, each with a **ceiling**: the highest level it may ever reach.

| Ceiling | Examples |
|---|---|
| Auto | Monthly volume, team size, average deal size, current tool, decision maker, number of platform users, urgency, project types |
| Suggest | Motivation, plan fit, billing frequency, pricing acceptance, procurement status, next step |
| Never proposed | Deal stage, owner, amount, country, meeting outcome |

Field types are enums, ranges, multi-selects and text. For a range, the model returns a number and code maps it to the CRM's bucket.

## Extraction rules

- Only runs for a meeting matched to an **open** deal.
- Takes only what the customer said, or a seller's statement the customer clearly confirmed.
- Every filled value needs a verbatim quote of at most 30 words.
- A range becomes its midpoint, a yearly figure is divided by twelve, and if the customer said two different things the last one wins.

## Quote-grounded validation

```mermaid
flowchart TB
  Q[Value with quote] --> N[Normalize transcript and quote<br/>accents, case, punctuation,<br/>remove timestamps and speaker labels]
  N --> E{Exact match?}
  E -->|yes| OK[Keep value,<br/>timestamp from the matching line]
  E -->|no| F{Quote at least 3 words, and<br/>60% of its 3-word chunks<br/>found in the transcript?}
  F -->|yes| OK
  F -->|no| DROP[Drop value, record the reason]
```

- Removing speaker labels means a person's name can never count as evidence.
- The fuzzy match allows for speech-to-text differences. Quotes shorter than three words must match exactly.
- The timestamp comes from where the quote is in the transcript. The model is never asked for one.
- Reasons for dropping: missing quote, quote not in transcript, invalid option, invalid number.

## What happens to each proposal

| Result | When |
|---|---|
| **same** | The CRM already has this value |
| **conflict** | The field has a different value. Never written, shown to the rep |
| **write** | The field is at auto level and empty. Capped per run, and a fixed share of writes is still sent for review, chosen by deterministic sampling |
| **ask** | The field is at suggest level. Approving it in Slack writes it |
| **log** | The field is in shadow. Shown, and any decision is only recorded |
| **skip** | The deal was rejected by sales |

## The permission ladder, per field

```mermaid
stateDiagram-v2
  [*] --> Shadow
  Shadow --> Suggest: 14+ days, 10+ decisions in 28 days, 85%+ agreement
  Suggest --> Auto: 14+ days, 20+ decisions in 28 days, 85%+ agreement, ceiling is auto
  Auto --> Suggest: two weeks in a row below 85%
  Suggest --> Shadow: two weeks in a row below 85%
```

- This is the stack-wide shadow mode rule applied per field instead of per agent. A field that is easy to extract can reach auto while a hard one stays in shadow.
- A field whose ceiling is suggest never goes auto. If a ceiling is lowered, the field drops with it.
- Only weeks with enough decisions count toward a demotion, and a weekly check counts once even if it runs daily.
- Pinned fields never move. Every level change resets the clock and is announced in Slack.

## How agreement is measured

- **In Slack:** approve agrees, reject disagrees, an edit is compared with the proposal.
- **In the CRM:** the first change by a person (not an integration or a workflow) within 21 days of the proposal.
- **By type:** a range agrees if the decided range contains the proposed number. A multi-select agrees if every proposed item is in the decided set. Text is compared after normalization.
- **Silence is not approval.** With no decision after 21 days, a proposal expires and is left out of the agreement rate.

## Tests

Unit tests cover the ladder (promotion, ceilings, demotion), quote matching (case folding, speech-to-text differences, made-up text, speaker labels), validation, range mapping, decisions read from CRM history, the action plan and review sampling.

# Outcome engine

[Back to the README](../README.md)

**Role:** Sets the outcome of every customer meeting in the CRM: completed, no-show, rescheduled or canceled.
**Engine:** rules in n8n. No language model.

## Schedule

| Run | When | Window |
|---|---|---|
| Intraday | Every 10 minutes in working hours | One day back, eight days ahead. Meetings that ended less than 20 minutes ago wait |
| Weekly | Monday morning | Four weeks back, two weeks ahead, to catch late evidence |
| Manual | A protected webhook | Dry run unless the request asks to apply |

A master switch turns every write into a logged decision only.

## Evidence

1. **Calendar.** Each tracked rep's meetings. A meeting needs at least one external invitee to count as a customer meeting. Vendor senders and some non-sales subjects are excluded.
2. **Attendance.** Every attendance session that overlaps the meeting slot, merged per person. From that: minutes for the host, the customer and other colleagues, and how long the team and the customer were in the call together.
3. **Recap note.** A summary note on the deal, written within a few minutes of the meeting start.
4. **A later meeting** with the same contact within 30 days.
5. **The deal card.** If a person changed the deal's "last meeting outcome" by hand after the meeting, that value is used for the meeting.

Attendance becomes one result: **held** if the team and the customer overlapped for at least five minutes and the customer was in the call for at least five minutes, otherwise **no-show**. Canceled and not-yet-ended meetings are labeled as such. With no data, unknown.

## Decision order

```mermaid
flowchart TB
  S[Meeting] --> RN{Recap note?}
  RN -->|yes, value empty or engine's own| C1[Completed]
  RN -->|yes, rep set a value| SK1[skip]
  RN -->|no| FU{In the future?}
  FU -->|yes| SK2[skip]
  FU -->|no| REP{Value set by a rep?}
  REP -->|yes| SK3[skip: the rep wins]
  REP -->|no| CAN{Canceled in calendar?}
  CAN -->|yes| X[Canceled]
  CAN -->|no| HELD{Recording or<br/>attendance says held?}
  HELD -->|yes| C2[Completed]
  HELD -->|no| NS{Attendance says no-show?}
  NS -->|yes, and a later meeting exists| R[Rescheduled]
  NS -->|yes| N[No-show]
  NS -->|no| M[Manual: left for the rep]
```

If the proposed value equals the current value, nothing is written.

### The rule that was switched off
"Nobody joined the link, not even the rep" used to mean no-show. A meeting that was split across several sessions was wrongly marked, so the rule is now behind a flag and off. Those meetings go to manual instead. Attendance sessions are also merged per person since then.

## Never overwriting a rep

- Every write goes into a ledger: meeting, old value, new value, time, source and run.
- A value is the engine's own only if the ledger's last write for that meeting equals the current CRM value.
- Any other non-empty value (other than "scheduled") belongs to a person and is skipped, even when a recap note exists.
- A value copied from the deal card is recorded with its own source, so it counts as a person's value and is never overwritten later.

## Extra writes

- **Attendance evidence** and **customer minutes** on two custom meeting fields. These are facts, not judgments, so they are written regardless of the outcome.
- **Owner correction:** if a meeting was held, the host did not attend and another colleague did, the meeting owner becomes that colleague.

## Idempotency

- Each run recomputes from live data, and writes only what changed.
- Decisions are stored per meeting and updated in place.
- When several reps see the same calendar event, the duplicates are collapsed, preferring the organizer's copy.

## Tests

Unit tests for the decision function, the meetings table and the watchdog, with fixtures generated from the earlier Python version so both engines are proven to agree.

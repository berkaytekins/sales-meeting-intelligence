# Design decisions

## ADR-1: The outcome engine uses no model
- **Context:** Whether a meeting happened is a question about evidence, not language.
- **Decision:** A deterministic rule engine with a fixed decision order. When the evidence is unclear, the result is "manual" for the rep.
- **Trade-off:** Some meetings stay manual that a model might have guessed. Every automatic outcome can be explained by one rule.

## ADR-2: The rep's value always wins
- **Context:** An automation that overwrites people's corrections loses their trust within a week.
- **Decision:** A ledger of every value the engine wrote. A value is the engine's own only if the ledger's last write equals the current value. Everything else is a person's, including values copied from the deal card, and is never touched, even when a recap note exists.
- **Trade-off:** If a rep sets a wrong value, it stays wrong. That is their call.

## ADR-3: A rule that misfired is switched off, not patched in place
- **Context:** "Nobody joined" once marked a meeting split across several sessions as a no-show.
- **Decision:** The rule went behind a flag and was turned off. Those meetings go to manual. Attendance is now merged across sessions per person.
- **Trade-off:** More manual outcomes until the rule is proven again.

## ADR-4: No retries inside a run
- **Context:** Rate limits from the calendar and the CRM are common, and retries inside a ten-minute run pile up.
- **Decision:** A failed lookup leaves the meeting unknown. The next run fixes it. A failed write fails the run, and a watchdog alerts.
- **Trade-off:** A few meetings are decided ten minutes later.

## ADR-5: Quotes are validated by code
- **Context:** A model asked to cite evidence will sometimes invent a quote that sounds right.
- **Decision:** Every extracted value needs a verbatim quote. Code finds it in the normalized transcript, with a fuzzy match for speech-to-text noise. No match, no value. Timestamps come from the transcript, never from the model.
- **Trade-off:** Some true values are dropped because the customer said them in a way that is hard to quote. A missing field is better than a wrong one.

## ADR-6: Write access is earned per field, not per agent
- **Context:** Some fields, like team size, are easy to extract. Others, like procurement status, are hard. One ladder for the whole agent would hold the easy fields back or push the hard ones too far.
- **Decision:** Each field climbs from shadow to suggest to auto on its own measured agreement, up to a ceiling set by a person. Two weak weeks drop it a level.
- **Trade-off:** More state to track, and slower overall rollout. Each field is trusted exactly as much as it has earned.

## ADR-7: One table feeds every view
- **Context:** A digest, a command, a list and a dashboard that each query the calendar would disagree with each other.
- **Decision:** The outcome engine writes one meetings table on every run, even when CRM writes are off. Every view reads it.
- **Trade-off:** The views are only as fresh as the last engine run, which is ten minutes.

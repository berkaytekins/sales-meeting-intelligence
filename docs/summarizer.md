# Summarizer

[Back to the README](../README.md)

**Role:** Turns a meeting transcript into a structured summary in Slack, and logs the summary and the transcript on the deal.
**Engine:** n8n for the pipeline, Claude Sonnet for one summary call · **Status:** live.

## Pipeline

1. **Poll.** Every five minutes, list new transcripts for the tracked reps. Failed meetings get a limited number of retries. A slash command runs the same path by hand for a given meeting and deal.
2. **Gate.** Skip meetings where everyone is internal, and meetings whose subject carries an opt-out tag such as `[private]`. A manual run always goes ahead.
3. **Classify.** Match external participants to contacts, their email domains to companies (ignoring free mail), then to deals:
   - **sales:** an open or lost deal in a sales pipeline,
   - **customer success:** a won, renewal or churn deal, or a customer company,
   - **business development:** a partner, reseller, investor or vendor,
   - **unknown:** no trace in the CRM.

   A config decides which types are summarized for whom. Meetings that are not summarized get a one-line notice. If the CRM lookup fails, the meeting is summarized anyway.
4. **Prepare.** Download the transcript and normalize it.
5. **Summarize.** One model call with a cached system prompt.
6. **Post and log.**

## Summary structure

Fixed English headings, at most 250 words:

| Section | Content |
|---|---|
| Header | Title, date, participants |
| Summary | One sentence |
| Fit | How well the customer fits, from a fixed set of labels |
| Products and interest | Only products the customer reacted to |
| Commercial | Budget, authority, timeline, package and pricing, and what was not covered |
| Needs and pains | In the customer's terms |
| Aha moments | What landed |
| Next steps | Only explicit commitments |
| Product comments | Up to three: feature request, bug, friction, integration, pricing or competitor, each with a timestamp |

The prompt's first rule: a hallucination is the worst failure, so omit rather than guess.

**Language:** a meeting held in Turkish gets a Turkish body. Any other language gets an English body, translated in the same call. Headings are always English.

## Output

- **Slack:** one message per meeting, with buttons to open the deal, rate the summary as helpful or not (one vote per person, stored), and log it to a different deal if the match was wrong. The transcript itself is not posted to Slack.
- **CRM:** two notes on the deal, the summary and the full transcript. Each carries a hidden marker, so the same meeting is never logged twice.
- **Run log:** status, meeting type, skip reason, and tokens and cost per run.

## Choices

- One call that summarizes and translates, instead of two.
- Product comments inside the summary, instead of a separate thread nobody opened.
- Buttons instead of emoji reactions, so feedback is structured.
- No local transcript archive. Keeping transcripts anywhere but the CRM was a risk with no use.

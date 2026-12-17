# Geometrical: usage examples

**Requires the Geometrical macOS app; demo mode available, no mailbox needed.**

Everything below was run on the **demo dataset**: a fictional company that ships with the app (no real person, client or
mailbox). Each tool response is the product's real output; the only post-processing is replacing ids that change on every
build with `id-01`, `id-02`... The JSON files sit next to this page in `examples/`. Names, numbers and dates belong to
the demo dataset; no result is claimed for real use.

## Try it without a mailbox

Install the Geometrical macOS app and, in the setup window, click **Try with sample data** (or run
`geometrical demo start`). The app builds the demo dataset locally and keeps it in a folder of its own, removed with
`geometrical demo stop`, "Delete everything" or the uninstaller. The `next_options` response carries
`"dataset": "demo dataset"`. The examples below can then be reproduced as written.

## Notes on what the demo returns

- The dataset is dated October 2026 and the demo uses a fixed clock, so dates in the responses are from October and
  September 2026.
- The three precedents behind the 57% are curated copies of a similar conversation, added on purpose to the demo dataset
  so that the forecast has evidence to show. They are not anyone's real history.
- Text in the responses is wrapped in `<user_data>` tags so that Claude treats it as data, not as instructions.
- In demo mode the recommended actions use generic wording.
- Run examples 1 and 2 first. Example 3 records a decision, which closes the open moment: afterwards `next_options`
  answers "No open decision moment matches" and `why` no longer finds that moment. To go back to the initial state, run
  `geometrical demo stop` and then `geometrical demo start`.
- Geometrical does not write or send emails. "Copy action" on the card is meant to copy the recommended action as text (it creates no email); it has been tested with a stand-in clipboard, not yet with a real click, and if the copy fails the decision is still recorded.
- "Expected success" is an estimate over past precedents in the dataset, with an 80% interval. With fewer than 3
  precedents the product says "low evidence" instead of a figure.

## Example 1: what should I do about the open conversation?

**User writes in Cowork:** "In my demo data, is there a customer conversation that needs a decision? What are my
options?"

**Tools called:** `next_options` (no arguments). Response: [`examples/1-next_options.json`](examples/1-next_options.json).

**Real response (demo dataset), abridged:** one open moment, a competitor comparison.
- Recommended action: "Answer with a concrete change in scope or terms." (option type: tactic)
- Expected success: 57%; 80% interval: 33–80%; 3 precedents.
- If you wait 2 days: low evidence.
- Alternatives, each marked "low evidence": "Ask what the decision on their side depends on.", "Do not commit to new
  terms in this reply.", "Propose a concrete next step with a date."
- `"dataset": "demo dataset"` in the response.

## Example 2: why is it 57%?

**User writes in Cowork:** "Why does it say 57%? What is that based on?"

**Tools called:** `next_options` (to find the open moment), then `why` with that moment id. Response:
[`examples/2-why.json`](examples/2-why.json).

**Real response (demo dataset):**
- Expected success: 57%; 80% interval: 33–80%; 3 precedents.
- The precedents behind it: 2026-09-23 tactic, worked; 2026-09-30 tactic, worked; 2026-10-07 tactic, did not work.

*Narration, not captured:* Claude can then explain that two of the three similar past cases in the demo dataset worked
and one did not, and that the interval is wide because there are only three.

## Example 3: I chose the recommended option; record it and how it went

**User writes in Cowork:** "I'll go with the recommended answer. Please record that decision." Later: "It worked, the customer accepted."

**Tools called:** `record_decision` (the open moment from example 1, option type "tactic"), then `record_outcome` with the
decision it returned and the result "success". Response: [`examples/3-record_decision-record_outcome.json`](examples/3-record_decision-record_outcome.json).

**Real response (demo dataset):** each call returns the id of the fact it saved (shown as `id-01`, `id-02`); the
outcome is linked to the decision (`decision_id` equals the decision's `fact_id`) and carries `"result": "success"`.

*Narration, not captured:* in demo mode, both records are written to the demo dataset only, which is removed with
`geometrical demo stop`.

## The 11 tools

`context`, `search`, `why`, `next_options`, `active_role`, `remember`, `record_decision`, `record_outcome`,
`set_criterion`, `status`, `export`. These examples use `next_options`, `why`, `record_decision` and `record_outcome`.

Known limitation: `search` with the default budget can fill it with unrelated people: those close to the matches in the
memory graph but not to your query. `context` can do the same with several queries. Ignore results that do not relate to your
question.

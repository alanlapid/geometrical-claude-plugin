---
name: next-best-options
description: How to present Geometrical's next best options for a decision, with percentages and intervals, without overstating them. Use after `next_options` or when `context` returns an open decision moment. Requires the Geometrical app for macOS.
---

# Next best options

`next_options` returns open decision moments, each with a headline option, alternatives, a percentage, an 80%
interval and a count of precedents.

- Lead with the headline option and its percentage as "worked in N of M similar cases", never as a promise.
- Give the interval next to the figure (for example "62%, likely between 48% and 75%").
- When `low_evidence` is true (fewer than 3 precedents), say "low evidence" plainly and do not rank on the figure.
- Offer one or two alternatives, then the cost of waiting if the result includes it.
- To justify a recommendation call `why` with the moment id and quote the precedents it lists.
- The user decides. After they choose, offer `record_decision` with the moment id and option type; later, ask how
  it ended and use `record_outcome`.
- Do not invent percentages, precedents or deadlines that the tool did not return.
- When the user asks what to do, what their options are or how to handle a decision, call `next_options` first.

# User Research — Portfolio Health Score

This case study wasn't run against real Nubra users, so treat the personas below as **hypotheses to
validate**, built from public trader-behavior patterns in the Indian F&O market (SEBI retail F&O
participation data, community forums like TradingQnA and r/IndianStreetBets, and Nubra's own stated
feature set) rather than primary interviews. In a real internship, step one would be turning these into
5–8 actual user calls before the PRD is finalized.

## Persona 1 — Priya, the active multi-leg trader

- 29, works a full-time job, trades options 3–4 times a week around market open and close.
- Runs iron condors and calendar spreads, typically 4–8 open legs at once across 2–3 underlyings.
- Currently uses Nubra's strategy builder to construct positions but checks margin and P&L in separate
  tabs, mentally reconciling risk.
- **Core need:** a fast, trustworthy answer to "is my book okay?" without reconstructing it by hand every
  time she has a spare two minutes between meetings.
- **Quote (synthesized from forum patterns):** "I know roughly what I'm exposed to, but 'roughly' is how
  people get margin calls."

## Persona 2 — Arjun, the newer F&O trader

- 24, six months into trading options, mostly single-leg calls/puts and occasional spreads.
- Doesn't yet have the mental model to know what "too concentrated" or "too much delta" means in
  practice — learns by hindsight after a bad week.
- **Core need:** not more data, but a translation layer — a plain-language explanation of *why* his
  position is risky, so the number teaches him something rather than just alarming him.
- **Quote (synthesized):** "I only found out I was way overexposed to one stock after it moved against
  me. I didn't even think to check."

## Research questions for a real validation pass
1. When you last felt surprised by a loss or margin call, what would have had to be visible earlier for
   that not to happen?
2. Walk me through how you currently check your portfolio risk today — which screens, in what order?
3. If you saw a single risk score, what would make you trust it vs. ignore it?
4. How much alerting is too much? Where's the line between "useful nudge" and "notification I mute"?
5. Would you want the score to just describe risk, or also suggest what to do about it?

## Key insight driving the PRD
Both personas point to the same gap despite different skill levels: **risk understanding is currently an
assembly task the trader does manually**, and the failure mode is different by experience — Priya's cost
is wasted time and second-guessing; Arjun's cost is not knowing to look at all. A single score with
transparent, drill-down reasoning serves both: fast for Priya, educational for Arjun.

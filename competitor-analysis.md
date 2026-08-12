# Competitor Analysis — Portfolio-Level Risk Visibility

Scope: how do other Indian trading/investing platforms surface portfolio risk to F&O traders today?
Based on publicly available app info, help docs, and product marketing as of August 2026 — not hands-on
account testing, so treat specifics as directional.

| Platform | Portfolio-level risk view | Alerts | Notes |
|---|---|---|---|
| **Zerodha Kite** | Margin utilization shown per-position and in the funds tab; no single consolidated risk score | Price/order alerts, not risk-driven | Strong at execution and raw data (Console for deeper analytics), but risk synthesis is left entirely to the trader |
| **Sensibull** (options-focused, integrates with brokers incl. Zerodha) | Has a "Strategy" P&L payoff view per strategy, and portfolio Greeks in some views | Limited proactive risk alerting | Closest existing analogue to what we're proposing, but scoped to strategy-level, not a single account-wide health signal |
| **Groww** | Margin and holdings shown separately; F&O tooling is comparatively lighter | Basic price alerts | Positioned more for the equity-first / beginner F&O crowd; less relevant as a direct competitor for advanced risk tooling |
| **Dhan** | Shows margin, and has an "Option Chain" and analytics-forward positioning; some portfolio-level Greeks exposure | Order/price alerts | Marketed heavily on speed and analytics depth; a plausible fast-follower if Nubra ships this first |

## Where the gap is

Every platform surveyed exposes the *inputs* to portfolio risk (margin, positions, sometimes Greeks) but
none combine them into a single, explainable score with proactive threshold-based alerting. Sensibull
comes closest at the individual-strategy level but doesn't roll it up across a trader's whole book.

## Implication for Nubra

This is a genuine differentiation opportunity, not a catch-up feature — it plays to Nubra's existing
strengths (tick-level option chain data, multi-leg builder, pledge & collateral management already give
the underlying data this feature needs) rather than requiring net-new data infrastructure. The main
product risk isn't technical feasibility, it's getting the explainability and alert-tuning right so it
reads as trustworthy rather than gimmicky — which is why the PRD treats those as first-class requirements,
not polish.

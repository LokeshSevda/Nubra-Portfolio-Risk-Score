# PRD — Portfolio Health Score & Smart Risk Alerts

**Author:** Product Intern candidate case study · **Status:** Draft for review · **Target surface:** Nubra web + mobile app

---

## 1. Problem

Nubra gives traders powerful tools to *construct* positions — multi-leg strategy builder, tick-level
option chain data, multi-strike charts. It gives them almost nothing to understand the *state* of the
book once those positions are live.

An options trader running 4–6 concurrent strategies today has to mentally track:
- How much of their margin is actually free vs. committed
- Whether one underlying now accounts for most of their exposure
- Whether the book's net delta has drifted from what they intended after a series of adjustments

None of this is wrong information Nubra hides — it's scattered across the positions tab, the margin
screen, and the trader's own memory. The cost shows up as risk discovered too late: a margin call, a
concentrated loss, or a directional bet the trader didn't consciously choose.

## 2. Goal

Give every trader with open positions a single, glanceable read on portfolio risk, backed by the three
drivers that move it, plus proactive alerts when any driver crosses a threshold the trader controls.

### Non-goals (out of scope for this PRD)
- Automated position adjustment or hedging execution
- Cross-broker portfolio aggregation
- Options strategy recommendations ("what to buy") — this is a risk *lens*, not a signal generator

## 3. Target users

See [`user-research.md`](user-research.md) for full personas. In short:
- **Primary:** active multi-leg options traders (Priya persona) — 5+ open legs, checks positions multiple
  times a day, currently reconstructs risk manually.
- **Secondary:** newer F&O traders (Arjun persona) — fewer positions, but the highest downside from not
  understanding margin and concentration risk until it's a problem.

## 4. Success metrics

| Metric | Definition | Target (90 days post-launch) |
|---|---|---|
| Feature adoption | % of eligible traders (≥2 open positions) who open the Health Score screen at least once/week | 35% |
| Alert-to-action rate | % of triggered risk alerts followed by a position or margin action within 30 min | 20% |
| Time-to-insight | Median time from opening the app to viewing portfolio risk state | ↓ from ~90s (manual) to <10s |
| Support tickets | Margin-call and "why was I liquidated" tickets from active F&O traders | ↓ 15% |
| Retention proxy | 30-day retention of traders who engage with Health Score ≥3 times in week 1 vs. those who don't | Directionally higher (tracked, not gated) |

## 5. Functional requirements — MVP

### 5.1 Health Score
- Single 0–100 score computed from three weighted sub-scores: **Margin Utilization**, **Concentration
  Risk**, **Directional Exposure (net delta)**.
- Visual banding: Healthy (70–100), Watch (40–69), At Risk (0–39), with color and label — never color alone.
- Score recalculates on any position change and at minimum every 60 seconds during market hours.

### 5.2 Risk breakdown
- Tapping/clicking the score expands into the three drivers, each with its own mini-score, current value,
  and a one-line plain-language explanation (e.g., "62% of your margin is committed to RELIANCE options").
- Each driver links to the relevant existing screen (positions, margin) rather than duplicating it.

### 5.3 Smart Alerts
- Trader sets thresholds per driver (or accepts sensible defaults: margin >75%, single-underlying
  concentration >40%, net delta beyond a self-defined band).
- Alerts fire in-app and via push; each alert states the driver, the current value, the threshold crossed,
  and a suggested next step (e.g., "Review position" deep link) — never an auto-action.
- Alerts are rate-limited: max one alert per driver per 15 minutes to avoid noise.

### 5.4 History
- 7-day sparkline of the Health Score so a trader can see whether risk is trending up or down, not just
  where it is right now.

## 6. Functional requirements — V2 (explicitly deferred)
- Configurable score weighting (let power users reweight the three drivers)
- Portfolio-level "what-if" simulator (preview score impact of a hypothetical trade before placing it)
- Team/advisor view for RIAs managing multiple client books

## 7. Non-functional requirements
- Score computation must not add perceptible latency to the positions screen (<200ms).
- Must work correctly for portfolios mixing equity, futures, and options legs.
- Thresholds and score logic must be auditable — a trader can see *why* the score is what it is, not just
  the number (builds trust; this is a trading app, not a black box).

## 8. Risks & open questions
- **Risk of false confidence:** a "Healthy" score could make a trader complacent about tail risk (e.g.,
  gap-up/gap-down moves) that a static score can't capture. Mitigate with a persistent disclaimer and
  scenario-shock context in V2.
- **Alert fatigue:** default thresholds need real usage data to tune; ship with conservative defaults and
  instrument threshold-edit behavior from day one.
- **Open question:** should the score be visible to all users by default, or opt-in during rollout? Leaning
  opt-out (on by default) since the cost of *not* seeing it is asymmetric — recommend A/B testing framing,
  not just presence.

## 9. Rollout plan
1. **Internal dogfood** with the product/trading team's own paper/live accounts — 1 week.
2. **Beta** to a cohort of high-activity F&O traders (opted in via in-app banner) — 2 weeks, instrumented
   for adoption and alert-to-action metrics.
3. **General availability**, on by default for all F&O-enabled accounts, with an easy way to collapse the
   widget for traders who don't want it.

## 10. Appendix
- Competitor benchmarking: [`competitor-analysis.md`](competitor-analysis.md)
- User flows: [`user-flows.md`](user-flows.md)
- Wireframes: [`../wireframes/`](../wireframes/)

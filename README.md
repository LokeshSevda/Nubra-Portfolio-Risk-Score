# Portfolio Health Score & Smart Risk Alerts
### A product case study for Nubra, built for the Product Intern application

This repo is a self-initiated product case study, not an official Nubra deliverable. I picked a real gap
in Nubra's current feature set — multi-leg options traders have no single view of how risky their
book actually is — and worked it the way I'd want to work it as a Product Intern: research the user,
benchmark competitors, write the PRD, wireframe the flow, and build a clickable prototype so the idea
is testable instead of theoretical.

## Why this feature

Nubra already gives traders multi-strike charts, tick-level option chain data, and a multi-leg strategy
builder — the tools to *build* complex positions. What's missing is a fast answer to "how much trouble
am I in right now?" once those positions are live: margin utilization creeping up, one stock dominating
the book, or net exposure quietly flipping direction after a series of adjustments. **Portfolio Health
Score** turns that into one glanceable number plus the three drivers behind it, with alerts before the
trader finds out the hard way.

## What's in this repo

| Path | What it is |
|---|---|
| [`docs/PRD.md`](docs/PRD.md) | Full product requirements doc — problem, goals, success metrics, scope, functional requirements, rollout plan |
| [`docs/user-research.md`](docs/user-research.md) | Two trader personas and the research questions/insights behind them |
| [`docs/competitor-analysis.md`](docs/competitor-analysis.md) | Benchmarking against Zerodha Kite, Groww, Sensibull, and Dhan |
| [`docs/user-flows.md`](docs/user-flows.md) | Core user flows as Mermaid diagrams |
| [`wireframes/`](wireframes/) | Low-fidelity wireframes for the three key screens |
| [`prototype/index.html`](prototype/index.html) | Clickable, self-contained prototype — open it in any browser, no build step |

## Running the prototype

No install needed — it's a single static HTML file with mock data.

```bash
open prototype/index.html      # macOS
# or just double-click the file / drag it into a browser tab
```

## Process

1. **Framed the problem** from Nubra's own JD and public product pages — where does the current feature
   set stop short for an active options trader?
2. **Wrote two personas** and the questions I'd actually want to ask them in a research call.
3. **Benchmarked four competitor apps** on how (or whether) they surface portfolio-level risk today.
4. **Wrote the PRD** the way I'd want a founding PM to hand it to engineering — scoped, metric-driven, MVP
   vs. V2 called out explicitly.
5. **Wireframed** the three screens the flow actually needs, then **built the highest-fidelity one** as a
   working prototype so the idea can be clicked through, not just read.

## About me

I'm applying for the Product Intern role at Nubra. This project reflects how I'd want to spend the
internship: close to the trader, close to the data, and comfortable moving between research, writing,
and just enough hands-on build to make an idea concrete.

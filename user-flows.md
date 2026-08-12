# User Flows — Portfolio Health Score

## Flow 1 — First-time discovery

```mermaid
flowchart TD
    A[Trader opens Nubra app] --> B[Positions tab]
    B --> C{Has ≥2 open positions?}
    C -- No --> D[Health Score widget hidden]
    C -- Yes --> E[Health Score widget shown at top of Positions tab]
    E --> F[Trader taps widget]
    F --> G[Health Score detail screen: score + 3 driver breakdown]
    G --> H[Trader taps a driver, e.g. Concentration Risk]
    H --> I[Deep link to filtered Positions view for that underlying]
```

## Flow 2 — Alert-triggered action

```mermaid
flowchart TD
    A[Margin utilization crosses trader's threshold] --> B[Push notification + in-app alert]
    B --> C[Trader taps alert]
    C --> D[Health Score detail screen, Margin driver expanded]
    D --> E{Trader decides}
    E -- Adjust position --> F[Deep link to relevant position]
    E -- Add funds --> G[Deep link to funds/margin screen]
    E -- Dismiss --> H[Alert marked seen, threshold unchanged]
```

## Flow 3 — Threshold configuration

```mermaid
flowchart TD
    A[Health Score detail screen] --> B[Trader taps Alert Settings]
    B --> C[Sees default thresholds per driver]
    C --> D{Edit a threshold?}
    D -- Yes --> E[Adjust slider/input, save]
    D -- No --> F[Keep defaults]
    E --> G[Confirmation toast: Alerts updated]
    F --> H[Return to Positions tab]
    G --> H
```

## Notes on scope
- Widget visibility is conditional (Flow 1, node C) so traders with a single simple position aren't shown
  a score that isn't meaningful yet — avoids noise for low-intent users.
- Every alert (Flow 2) resolves to either a deep link into an existing screen or a dismiss — deliberately
  no in-flow auto-action, consistent with the PRD's non-goal of automated adjustment.

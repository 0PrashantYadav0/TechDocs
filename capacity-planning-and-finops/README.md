# Capacity Planning & FinOps

Capacity planning decides how much to run. FinOps decides whether it was worth the money. They
usually sit with different teams, and each one undoes the other's work. This module treats them
as one loop: measure the safe limit, forecast demand, provision with headroom you can explain,
attribute the cost, then lower it without removing what keeps the system up. It goes past the
introductions in [load testing & capacity](../performance-engineering/load-testing-and-capacity.md)
and [deployment & cost](../architecture-patterns/deployment-and-cost.md).

## Contents

| # | Topic | File | Level |
|---|-------|------|-------|
| 0 | The map (this file) | *(here)* | L3 · Intermediate |
| 1 | Fundamentals: binding constraints, Little's Law, queueing, USL, headroom math | [capacity-and-cost-fundamentals.md](./capacity-and-cost-fundamentals.md) | L3 · Intermediate |
| 2 | Demand forecasting: drivers, peaks, trends, seasonality, launches, forecast error | [demand-forecasting.md](./demand-forecasting.md) | L4 · Advanced |
| 3 | Provisioning & autoscaling: lag, metrics, HPA, right-sizing, stateful limits | [provisioning-and-autoscaling.md](./provisioning-and-autoscaling.md) | L4 · Advanced |
| 4 | Cost allocation & unit economics: effective cost, tags, shared clusters, anomalies | [cost-allocation-and-unit-economics.md](./cost-allocation-and-unit-economics.md) | L4 · Advanced |
| 5 | Cost optimization: waste, transfer, storage, commitments, spot, architecture | [cost-optimization.md](./cost-optimization.md) | L4 · Advanced |

---

## How to read this module

- **Chapter 1** is the arithmetic. Read it first, since every later chapter uses the safe limit
  and the headroom table.
- **Chapter 2** turns business plans into load numbers with a range attached.
- **Chapter 3** turns load into running capacity, and covers the databases that autoscaling
  can't help.
- **Chapter 4** makes cost visible per team and per unit of business. Start here if the bill is
  the problem and nobody knows whose it is.
- **Chapter 5** is how to cut it, in an order that doesn't lock in waste.

```mermaid
flowchart LR
    F["Fundamentals<br/>(queueing, headroom)"] --> D["Forecasting<br/>(drivers, ranges)"]
    D --> P["Provisioning<br/>(autoscaling,<br/>right-sizing)"]
    P --> A["Allocation<br/>(owners, unit cost)"]
    A --> O["Optimization<br/>(waste, rates,<br/>design)"]
    style F fill:#e7f3ff,stroke:#004085
    style D fill:#fff3e0,stroke:#e65100
    style P fill:#d4edda,stroke:#28a745
    style A fill:#f3e7ff,stroke:#6f42c1
    style O fill:#f8d7da,stroke:#dc3545
```

## Related modules

- [performance-engineering/](../performance-engineering/README.md): the load tests that produce
  the safe limit.
- [system-design-fundamentals/back-of-envelope.md](../system-design-fundamentals/back-of-envelope.md):
  estimates for systems that don't exist yet.
- [observability-and-reliability/slos-and-error-budgets.md](../observability-and-reliability/slos-and-error-budgets.md):
  the targets that define "safe".
- [containers-and-orchestration/production-patterns.md](../containers-and-orchestration/production-patterns.md):
  probes, requests, and limits.
- [cloud-and-serverless/cloud-architecture-patterns.md](../cloud-and-serverless/cloud-architecture-patterns.md):
  disaster recovery tiers and what each costs.
- [global-traffic-management/](../global-traffic-management/README.md): headroom for a lost region.
- [multi-tenant-architecture/](../multi-tenant-architecture/README.md): cost per tenant and noisy
  neighbours.

## The one idea

> **Every idle resource should have a reason and an owner.** With both, it's headroom. Without
> them, it's waste. Capacity planning supplies the reason, FinOps supplies the owner, and you
> can't safely cut a bill until you have the two together.

Start with [capacity-and-cost-fundamentals.md](./capacity-and-cost-fundamentals.md). **Next >**

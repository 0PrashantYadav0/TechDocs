# Cost Allocation & Unit Economics: Who Spent It, and Was It Worth It

[< Back](./provisioning-and-autoscaling.md) | [Index](./README.md) | [Next: Cost Optimization >](./cost-optimization.md)

---

The bill went up 18% this month. Is that bad? If orders went up 30%, it's excellent. If they
were flat, something is wrong, and you need to know whose service it is. A total can't answer
either question.

FinOps is the practice of getting cost data to the engineers whose decisions create the cost,
soon enough for them to act. The FinOps Foundation describes three phases: inform, optimize,
operate. This chapter is inform and operate. The [next one](./cost-optimization.md) is optimize.
The order matters, because optimizing costs nobody owns doesn't last.

```mermaid
flowchart LR
    I["Inform<br/>(allocate, report,<br/>unit cost)"] --> O["Optimize<br/>(waste, rates,<br/>architecture)"]
    O --> P["Operate<br/>(budgets, anomalies,<br/>reviews)"]
    P --> I
    style I fill:#e7f3ff,stroke:#004085
    style O fill:#d4edda,stroke:#28a745
    style P fill:#fff3e0,stroke:#e65100
```

## Which cost number?

A cloud bill has several, and people comparing different ones will argue for an hour.

| Number | What it is | Use for |
|--------|-----------|---------|
| List | Public on-demand price, no discounts | Measuring how much discounts saved |
| Billed | What the invoice charges in that period | Paying it, cash flow |
| Amortized or effective | Upfront and commitment fees spread over the usage they cover | Everything engineers look at |
| Blended (AWS) | Averaged rate across an organization | Nothing new |

Use effective cost for team reports. With billed cost, the team that happened to run on the day
you prepaid a commitment gets a terrifying spike, and the rest look free.

[FOCUS](https://focus.finops.org/) is an open specification for billing data. AWS, Azure, Google
Cloud, and Oracle export it, with the same column names, including `BilledCost`, `EffectiveCost`, and
`ListCost`. If you're building reports now, build on it.

## Allocation

Every line of the bill should map to an owner. Use the coarsest boundary that works:

1. **Separate accounts, projects, or subscriptions.** One team or service per account. Cost
   separation comes free and nobody can forget it.
2. **Tags and labels.** For resources that share an account.
3. **Usage-based split.** For shared clusters and databases.
4. **A fixed rule.** For support plans and central networking.

Keep the tag set small enough to enforce. Four is plenty:

| Tag | Example | Answers |
|-----|---------|---------|
| `team` | `payments` | Who do I talk to? |
| `service` | `checkout-api` | What is it? |
| `env` | `prod`, `staging`, `dev` | Does it need to run at 3am? |
| `expires` | `2026-12-31` | Can I delete it? Optional, for temporary things |

Set them in the infrastructure code rather than by hand:

```hcl
provider "aws" {
  region = "ap-south-1"
  default_tags {
    tags = {
      team    = "payments"
      service = "checkout-api"
      env     = "prod"
    }
  }
}
```

Enforce with a check in CI or a policy that rejects untagged resources. On AWS, also activate
each key as a cost allocation tag in the billing console. Activation isn't retroactive by
itself. You can request a backfill of up to 12 months, but it can only use tags the resources
actually had.

Measure allocation like any other SLO:

```sql
-- FOCUS export. Map access syntax varies by engine; this is Trino/Athena with a map column.
SELECT
  COALESCE(element_at(Tags, 'team'), 'UNALLOCATED') AS team,
  SUM(EffectiveCost)                                AS cost,
  SUM(EffectiveCost) * 100.0 / SUM(SUM(EffectiveCost)) OVER () AS pct
FROM focus_billing
WHERE ChargePeriodStart >= TIMESTAMP '2026-11-01 00:00:00'
  AND ChargePeriodStart <  TIMESTAMP '2026-12-01 00:00:00'
GROUP BY 1
ORDER BY cost DESC;
```

Above 90% allocated is a workable target. The last few percent cost more to chase than
they're worth.

## Splitting shared costs

A Kubernetes node is one line on the bill and forty teams' pods. Charge each pod for the larger
of what it requested and what it used:

```text
pod_cost = max(request, usage) × unit_price × hours      (per resource: CPU, memory)
```

Charging on usage alone rewards oversized requests, since a pod that reserves 8 cores and uses
half a core pays for half. [OpenCost](https://opencost.io/) implements this model.

That leaves idle cost, the part of the cluster nobody requested. Three choices:

| Approach | Effect |
|----------|--------|
| Split in proportion to each team's cost | Totals match the bill, but teams pay for things they can't fix |
| Charge to the platform team | The people who control bin-packing have a reason to improve it |
| Show it as its own line | Visible, and nobody is accountable |

The second is the best incentive. The platform team controls node shape and consolidation, so
the idle number is their scorecard. Publish the rule whichever you pick. A slightly unfair rule
everyone knows beats a precise one nobody can reproduce.

For a shared database, split by a measure of work (query time, rows read, or storage) and don't
spend a quarter refining it. For tenants rather than teams, see
[cost per tenant](../multi-tenant-architecture/operating-multi-tenant-systems.md#cost-per-tenant).

## Showback or chargeback

Showback reports the cost. Chargeback moves it to the team's budget. Start with showback. Under
chargeback every allocation error becomes a dispute with money attached, so the data has to be
good first. Many companies stop at showback and do fine.

## Unit economics

Divide cost by something the business sells:

```text
                         September     October    Change
effective cost            $84,000      $99,100      +18%
orders                  2,100,000    2,730,000      +30%
cost per 1,000 orders      $40.00       $36.30       −9%
```

The bill rose 18% and the system got 9% cheaper to run. A report with only the first row starts
the wrong meeting.

Choose a unit that the cost follows and the business recognizes. Orders, active users,
deliveries, video minutes streamed, documents processed. Requests are a poor unit: a client
that polls twice as often halves your cost per request and improves nothing.

Split the cost into fixed and variable parts, because they mean different things:

```text
monthly cost = fixed + variable × units

$33,667 + $0.02397 × 2,730,000 ≈ $99,100    (fits September too)
```

Fixed cost per unit falls on its own as you grow. Variable cost per unit doesn't, and if it's
above what a unit earns, growth makes it worse. That is the number to show a product manager
before launching a feature with a model call in every request.

## Budgets and anomalies

Budgets catch slow drift. Anomaly alerts catch the loop somebody deployed on Friday. You need
both, and alerts go to the owning team's channel, not a finance inbox.

| Control | Catches | Typical delay |
|---------|---------|---------------|
| CI cost estimate on infrastructure changes | Big changes before they ship | None |
| Quotas and max sizes | Runaway scaling | Immediate |
| Usage-metric alerts | Loops, leaks, traffic jumps | Minutes |
| Billing anomaly detection | Anything, including surprises | About a day |
| Monthly budget | Slow growth | Weeks |

Billing data arrives hours late, up to a day or more. For anything that can burn money in an
hour, such as GPUs, a warehouse, or an LLM API, alert on the usage metric and set a hard quota.
A budget alert is a notification. It doesn't stop anything.

A simple detector goes a long way. Compare each service with the same weekday over recent weeks,
and require both a relative and an absolute jump, so a $2 service that doubles wakes nobody:

```python
from statistics import median

def is_anomaly(today, same_weekday_history, min_ratio=1.4, min_dollars=200):
    if len(same_weekday_history) < 4:
        return False                 # too new to judge; rely on quotas
    base = median(same_weekday_history)
    return today - base >= min_dollars and today >= base * min_ratio

assert is_anomaly(1500, [900, 950, 1000, 940])
assert not is_anomaly(4, [2, 2, 2, 2])
assert not is_anomaly(1100, [900, 950, 1000, 940])
```

## The monthly review

Thirty minutes per team, with the same page each time:

1. Unit cost trend, three months or more.
2. Top five services by effective cost, and what changed.
3. Forecast against budget, and [forecast error](./demand-forecasting.md#score-your-forecasts).
4. Open savings actions, each with an owner, an expected saving, and a date.
5. Last month's actions, with the saving that showed up on the bill.

Item 5 keeps the rest honest. Recommendation tools list "potential savings" forever. Only the
bill says what happened.

Keep it blameless, as in a [postmortem](../observability-and-reliability/incidents-and-postmortems.md).
Teams that get punished for their numbers learn to hide spend in untagged resources.

## The takeaways

1. **Report effective cost.** Billed cost makes prepayments look like incidents.
2. **Prefer account boundaries over tags.** Enforce the few tags you do need.
3. **Charge the larger of request and usage.** Give cluster idle cost to the team that can fix it.
4. **Divide by a business unit.** Separate fixed from variable cost.
5. **Budgets don't stop spending.** Use quotas and usage alerts for anything fast.
6. **Verify savings on the bill.** An estimated saving isn't one yet.

---

[< Back](./provisioning-and-autoscaling.md) | [Index](./README.md) | [Next: Cost Optimization >](./cost-optimization.md)

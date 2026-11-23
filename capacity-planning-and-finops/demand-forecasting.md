# Demand Forecasting: Growth, Seasonality & Launches

[< Back](./capacity-and-cost-fundamentals.md) | [Index](./README.md) | [Next: Provisioning & Autoscaling >](./provisioning-and-autoscaling.md)

---

Autoscaling didn't make forecasting obsolete. It took over the next ten minutes. You still need
a forecast for anything with a lead time: quota increases, database size, annual commitments,
GPU reservations, and the point where the current design stops scaling at all.

The forecast doesn't have to be clever. It has to be written down, carry a range, and be
compared with what happened.

## How far ahead to look

Forecast to the lead time of the decision, and no further.

| Decision | Typical lead time | Forecast needed |
|----------|-------------------|-----------------|
| Add pods | Seconds to a minute | None, the autoscaler handles it |
| Add nodes | One to several minutes | The next hour, for known peaks |
| Resize a database | Days, with a maintenance window | The next quarter |
| Raise a cloud quota | Hours to weeks | The next quarter |
| Buy a 1-year commitment | Minutes to buy, a year to live with | The next year, the *low* end |
| Reserve scarce GPUs | Weeks to months | Two quarters |
| Re-shard or re-architect | Quarters | Until the current design's limit |

The commitment row points the other way from the rest. When you provision, being short is the
risk, so plan to the high end. When you commit money, overbuying is the risk, so plan to the
low end. One forecast, two ends.

## Forecast the driver, then convert

CPU is a poor thing to forecast. It changes with every release. Forecast what the business
does, then multiply by a measured ratio:

```mermaid
flowchart LR
    U["Daily active users"] --> O["Orders per user"]
    O --> Q["API requests<br/>per order"]
    Q --> R["CPU-ms per request,<br/>bytes per order"]
    R --> C["vCPUs, TB, IOPS"]
    style U fill:#e7f3ff,stroke:#004085
    style C fill:#d4edda,stroke:#28a745
```

```text
orders/day at peak season         400,000
share in the peak hour                12%   = 48,000 orders/hour = 13.3/s
peak-minute factor within hour       1.8    = 24 orders/s
API requests per order                 90   = 2,160 rps
CPU per request                     35 ms   = 75.6 vCPUs busy
utilization target                    60%   = 126 vCPUs
```

Each ratio has an owner and can be checked on its own. If requests per order jumps from 90 to
140, a release did that, and you find it in the ratio instead of arguing about the forecast.
Storage works the same way, with one difference: it accumulates, so forecast the daily write
volume and the retention period, then add replicas, indexes, and backups.

## Peak, not average

Average load is for estimating the bill. Peak load is for sizing. The ratio between them says
how much elasticity is worth:

```text
peak-to-average = peak-minute rate / daily mean rate
```

A B2B tool used in office hours in one time zone can be 4:1 or worse. A global consumer product
is flatter, because someone is always awake. At 1.3:1 autoscaling saves little and commitments
save a lot. At 5:1 it's the reverse.

Choose the window with care. A 5-minute average hides a 20-second burst, and users feel the
burst. Use 1-minute peaks for request-driven services and check per-second data for anything
with a cron job on the hour.

## A trend you can defend

For a steadily growing service, compound growth is a reasonable model. Fit a straight line to
the logarithm of weekly peaks. The standard library is enough:

```python
import math
from statistics import linear_regression, stdev

peaks = [4100, 4230, 4190, 4420, 4510, 4480, 4700, 4820, 4790, 5010, 5080, 5230]
weeks = list(range(len(peaks)))

slope, intercept = linear_regression(weeks, [math.log(p) for p in peaks])
resid = [math.log(p) - (intercept + slope * w) for w, p in zip(weeks, peaks)]
spread = stdev(resid)

print(f"{math.exp(slope) - 1:.2%} per week")
for ahead in (4, 13, 26):
    mid = intercept + slope * (weeks[-1] + ahead)
    print(ahead, round(math.exp(mid)), round(math.exp(mid + 2 * spread)))
```

```text
2.20% per week
4 5677 5818
13 6906 7077
26 9165 9392
```

That second column is tempting and wrong as an upper bound. It only measures how noisy the
past was around the line. It assumes the growth rate itself won't change, and over 26 weeks
that's the whole question. Vary the rate instead:

| Scenario | Growth assumption | Peak in 26 weeks |
|----------|------------------|------------------|
| Low | Half the current log-growth rate | 6,906 |
| Base | Current rate | 9,165 |
| High | 1.5× | 12,163 |
| Very high | 2× | 16,142 |

The honest range is about 7,000 to 12,000, not 9,165 ± 2%. If the design breaks at 10,000, the
base case says you're fine and the range says start now.

## Seasonality

Twelve weeks of data can't show you December. For anything with a yearly cycle, start with the
simplest model that contains it:

```text
forecast(week) = same week last year × (recent 4 weeks / same 4 weeks last year)
```

This is called seasonal naive with drift, and it's hard to beat on a single year of history.
Compare anything fancier against it on held-out weeks, and drop the fancy model if it loses.

Calendar effects don't line up by date. Diwali and Easter move, Black Friday moves by a few
days, and paydays depend on the country. Align by event rather than by week number. Mark
outages and one-off promotions in the history, or last year's incident becomes this year's dip.

## Launches and events

No history predicts a thing that hasn't happened. For launches, ask the people who know:

- How many people will see the announcement, through which channels, and when?
- What fraction act on it, based on past campaigns?
- Over how many minutes? A push notification to 5 million phones is a spike. An email sent over
  six hours is a hill.
- What does one visit cost, in requests to each service?

```text
push recipients             5,000,000
open rate in first 5 min           4%   = 200,000 opens
requests per cold open             15   = 3,000,000 requests
over 300 seconds                        = 10,000 rps mean
peak within the window           2.5×   = 25,000 rps
```

The cheapest fix in that example is sending the push over 30 minutes instead of 5. Changing
the demand is a legitimate capacity plan: stagger sends, add jitter to client polling, queue
checkouts in a waiting room, move batch work to the night.

Then have a plan for being wrong. Decide beforehand which features get turned off, at what load,
and by whom. [Load shedding](../distributed-systems/failure-handling.md) that was designed
in a meeting works better than one improvised at peak.

## Load the forecast forgets

- **Retries.** A failing dependency can multiply traffic to itself by the number of attempts at
  each layer. Three layers with three attempts each is 27×.
- **Cache loss.** At a 95% hit rate the origin sees 5% of reads. Flush the cache and it sees
  20 times that.
- **Failover.** The other region's users, on top of yours. See
  [regional failover](../global-traffic-management/regional-failover-and-traffic-shifting.md#capacity-headroom-the-n1-math).
- **Internal traffic.** Backfills, reindexing, crawlers, and the analytics job somebody points at
  the primary.

None of these shows up in a growth trend. List them next to the forecast with a decision for
each: provision for it, limit it, or accept it.

## Score your forecasts

Save every forecast with its date. When the week arrives, record the error:

```text
error = (actual − forecast) / forecast
```

| Forecast made | For | Forecast | Actual | Error |
|---------------|-----|----------|--------|-------|
| 13 weeks ahead | Week 30 | 6,900 | 7,310 | +5.9% |
| 13 weeks ahead | Week 31 | 7,050 | 7,190 | +2.0% |
| 13 weeks ahead | Week 32 | 7,200 | 8,420 | +16.9% |

Keep the sign. Errors that are always positive mean the model is biased, and a bias is easy to
correct. Scatter on both sides is real uncertainty, and that is the number to use as the
forecast-error line in your [headroom](./capacity-and-cost-fundamentals.md#safe-limit-headroom-and-utilization-target).

## The takeaways

1. **Forecast to the lead time.** Autoscaling covers minutes. Quotas, databases, and
   commitments need months.
2. **Forecast business drivers.** Convert to resources with ratios you measure.
3. **Size on peaks, budget on averages.** Use 1-minute windows or finer.
4. **Give a range.** Vary the growth rate. Provision to the high end, commit to the low end.
5. **Launches come from people.** Ask for reach, rate, and timing, and consider moving the demand.
6. **Keep score.** Past error, with its sign, is next quarter's safety margin.

---

[< Back](./capacity-and-cost-fundamentals.md) | [Index](./README.md) | [Next: Provisioning & Autoscaling >](./provisioning-and-autoscaling.md)

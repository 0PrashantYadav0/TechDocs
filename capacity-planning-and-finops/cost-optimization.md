# Cost Optimization: Waste, Commitments, Spot & Architecture

[< Back](./cost-allocation-and-unit-economics.md) | [Index](./README.md)

---

There are two ways to cut a bill: use less, or pay less for what you use. Do them in that order.
A three-year commitment on an oversized fleet locks the waste in at a discount.

```mermaid
flowchart LR
    D["1. Delete<br/>(idle, orphaned)"] --> S["2. Shrink<br/>(right-size,<br/>schedule)"]
    S --> A["3. Re-architect<br/>(transfer, storage,<br/>caching)"]
    A --> R["4. Rate<br/>(commit, spot)"]
    style D fill:#d4edda,stroke:#28a745
    style S fill:#e7f3ff,stroke:#004085
    style A fill:#fff3e0,stroke:#e65100
    style R fill:#f3e7ff,stroke:#6f42c1
```

You don't have to finish step 3 before starting step 4. Commit to the part of the baseline you're
sure will survive, and raise it later. Prices below are AWS us-east-1 list prices, rounded, to
show relative size. Check current ones before you act.

## Delete and shrink

| Look for | Check before deleting |
|----------|-----------------------|
| Unattached volumes, old snapshots | Snapshot the volume, check retention rules |
| Load balancers with no healthy targets | DNS records pointing at them |
| Idle NAT gateways and public IPv4 addresses | Route tables. AWS bills $0.005/hour for each IPv4 address |
| Stopped instances | Their volumes still bill |
| Log groups with no expiry | Compliance retention |
| gp2 volumes | gp3 is about 20% cheaper per GB, with separate IOPS. Big gp2 volumes may need extra IOPS bought |
| Non-production running all night | Who works odd hours |

Scheduling is simple arithmetic. Running a dev environment 12 hours a day, 5 days a week is 60
of 168 hours, which removes 64% of its compute. Storage bills around the clock regardless.

For right-sizing, look at p95 or p99 over at least two weeks, with memory and network included.
Average CPU alone will shrink a database that was using its RAM for cache. Change one size at a
time and watch the latency SLO.

Deletion is irreversible, so take a snapshot, detach or stop first, and wait a week or two. The
quarterly batch job finds you within that time, usually.

## Data transfer

Transfer is the line that surprises people, because no diagram shows it.

| Path | Approximate price |
|------|-------------------|
| Same zone, private IPs | Free |
| Between zones | $0.01/GB each direction, so $0.02/GB |
| Between US regions | $0.01 to $0.02/GB |
| Out to the internet | $0.09/GB for the first 10 TB a month, falling with volume |
| Through a NAT gateway | $0.045/GB processed, plus the hourly charge and any transfer |
| S3 through a gateway endpoint, same region | Free |

A worked example. A cluster in private subnets pulls 50 TB a month from S3 in the same region,
through a NAT gateway:

```text
50,000 GB × $0.045 = $2,250/month
S3 gateway endpoint  =     $0
```

The fix is one resource and a route table association. Before doing anything else about
transfer, add the S3 and DynamoDB gateway endpoints.

Cross-zone traffic is harder. With three zones and random load balancing, two thirds of calls
cross a zone. A service pair exchanging 100 TB a month pays for about 67 TB of crossing:

```text
66,700 GB × $0.02 = $1,334/month
```

Zone-aware routing (Kubernetes `trafficDistribution: PreferClose`, or
[mesh locality rules](../service-mesh/README.md)) keeps traffic in-zone. Two costs come with it:
zones can become unevenly loaded, and you need enough replicas in each one. Check the managed
services too. Kafka consumers can fetch from a same-zone replica if rack awareness is set up.

Compression is the dull answer that often wins. It cuts every row of the table at once.

## Storage

Storage classes trade a lower monthly price for retrieval fees and minimum durations:

| S3 class | $/GB-month | Minimum duration | Retrieval fee |
|----------|-----------|------------------|---------------|
| Standard | 0.023 | None | None |
| Standard-IA | 0.0125 | 30 days | $0.01/GB |
| Glacier Instant Retrieval | 0.004 | 90 days | $0.03/GB |
| Glacier Deep Archive | 0.00099 | 180 days | Hours to restore, per-GB fee |

IA saves $0.0105 per GB-month and charges $0.01 per GB read. Read every byte once a month and
the saving is nearly gone. Read it twice and you pay more than Standard. Lifecycle transitions
also bill per object, and IA and Glacier Instant Retrieval bill small objects as 128 KB, so
moving a billion 4 KB files can cost more than it ever saves. Bundle them first. If access is
unpredictable, Intelligent-Tiering decides for you for a monitoring fee per object.

Don't forget the copies nobody lists: old versions in versioned buckets, incomplete multipart
uploads, and backups of backups. Two lifecycle rules handle the first pair:

```json
{
  "Rules": [{
    "ID": "cleanup",
    "Status": "Enabled",
    "Filter": {},
    "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
  }]
}
```

Agree the 30 days with whoever relies on versioning for recovery. It's their undo window.

## Commitments

A commitment is a discount for promising an hourly amount, used or not. The break-even is
short:

```text
break-even utilization = 1 − discount

28% discount: worth it if you use more than 72% of what you committed
50% discount: worth it if you use more than 50%
```

The harder question is how much to commit, since usage goes up and down daily. Every extra
dollar of commitment covers a higher, less frequently used slice. Keep adding while that slice
is in use more than `1 − discount` of the time. This is a percentile lookup:

```python
def best_commitment(hourly_on_demand_cost, discount):
    """Return (committed $/hour, total cost). Input: on-demand cost per hour, no commitments."""
    def total(commit):
        covers = commit / (1 - discount)          # on-demand dollars it can absorb
        return sum(commit + max(0, h - covers) for h in hourly_on_demand_cost)
    options = [0] + [h * (1 - discount) for h in hourly_on_demand_cost]
    best = min(options, key=total)
    return best, total(best)

day = [40] * 8 + [70] * 4 + [100] * 8 + [70] * 4   # $/hour over one day
commit, cost = best_commitment(day, discount=0.28)
print(f"commit ${commit:.2f}/h, ${cost:.2f} vs ${sum(day)} on demand")
assert commit == 40 * 0.72
```

```text
commit $28.80/h, $1411.20 vs $1680 on demand
```

Usage is at least $70 for 16 of 24 hours, 67% of the time. That's under the 72% break-even, so
the best commitment covers only the $40 floor. At a 50% discount it would cover $70. The saving
is 16%, well short of the headline 28%, because most of the load isn't committed. And
the loop ignores growth and migration plans, so feed it the *low* forecast.

| Instrument | Flexibility | Discount |
|-----------|------------|----------|
| AWS Compute Savings Plan | Any family, size, region, plus Fargate and Lambda | Lower |
| AWS EC2 Instance Savings Plan | One family in one region | Higher |
| Reserved Instances (RDS, ElastiCache, others) | Tied to engine and family | Varies |
| GCP resource-based CUDs | vCPU and memory in a region and family | Higher |
| GCP flexible CUDs | Spend, across eligible families and regions | Lower |
| Azure savings plan / reservations | Spend / specific SKU | Lower / higher |

Buy in layers. A quarter of the target every three months means something expires each quarter,
and you can shrink without waiting a year. Track two numbers together: coverage (how much usage
is discounted) and utilization (how much commitment is used). High coverage with 85% utilization
means you overbought. Utilization of 100% with 40% coverage means you could buy more.

One more distinction: most discounts don't reserve capacity. If you need instances to exist during
a regional failover, buy a capacity reservation as well. The price and the hardware are separate
promises.

## Spot

Spot capacity is sold at a discount that can reach 90%, and can be taken back. AWS gives a
two-minute warning. Google Cloud and Azure give around 30 seconds.

Good fits are CI, batch, stream processing with checkpoints, and stateless web tiers with
on-demand underneath. Bad fits are databases, anything with quorum, and long jobs without
checkpoints.

Interruption changes the effective price. For a job that restarts from scratch:

```text
effective price = spot price / fraction of work not lost

70% discount, 20% of work redone:  0.30 / 0.80 = 0.375   still 62.5% off
70% discount, 75% of work redone:  0.30 / 0.25 = 1.20    more than on-demand
```

Checkpointing is what moves you from the second line to the first. Spread across many instance
types and zones, use the price-capacity-optimized allocation strategy, handle SIGTERM inside the
notice period, and test what happens when all of it disappears at once. Spot shortages hit
everybody in a zone together, so a fallback to on-demand competes with everyone else's fallback.

## Architecture

Rates have a floor. Past it, the design decides the cost:

- **Serverless or servers.** Pay-per-request wins when idle time is high. Work out the crossover
  from your own traffic, including the operating time each option needs.
- **Logs and metrics.** Observability bills grow with cardinality and volume. Sample successful
  traces, drop debug logs at the source, and review any label with user IDs in it.
- **Caching.** Compare the price of the cache with the origin work it removes. At a 30% hit rate it may
  lose.
- **ARM instances.** Often 10 to 20% cheaper at similar or better speed. Benchmark your own
  workload, and watch native dependencies.
- **Batching.** 100 events per call instead of one cuts request charges, connections, and CPU.
- **Model calls.** Token cost is variable cost. Use a smaller model where evaluation says it's
  good enough, and cache repeated prompts.

Charge engineering time to the saving. A project taking two engineers a month at $15,000 each has to
return more than $30,000 before it starts paying. At $1,000 a month saved, that's 30 months, and
the service may not exist by then.

## Don't cut the thing holding you up

Some savings are risks with a delay. Reject a proposal that removes zone redundancy, drops a
failover region's headroom, shortens backups below the recovery target, or cuts the telemetry you
use in incidents, unless the owner of the SLO agrees in writing. Record the new risk next to the
saving. "We saved $4,000 a month and now a zone failure takes down checkout" might be acceptable.
It shouldn't be discovered.

## A first-quarter plan

| Weeks | Work |
|-------|------|
| 1-2 | Effective cost by team and service, top ten lines, quotas and anomaly alerts |
| 3-4 | Delete orphans, schedule non-production, gateway endpoints, log retention |
| 5-8 | Right-size the ten largest workloads, storage lifecycle, zone-aware routing |
| 9-10 | First commitment layer on the remaining floor |
| 11-12 | Spot for CI and batch, unit cost on the team dashboard, verify savings on the bill |

## The takeaways

1. **Use less before paying less.** Don't commit to waste.
2. **Read the transfer lines.** Gateway endpoints are close to free money.
3. **Cold storage has fees.** Check read rate and object size first.
4. **Commit while the slice is used more than `1 − discount` of the time.** Layer purchases.
5. **Spot needs checkpoints and diversity.** Otherwise the discount is spent on rework.
6. **Count engineering time and risk.** A saving that breaks the SLO is a loan.

---

[< Back](./cost-allocation-and-unit-economics.md) | [Index](./README.md)

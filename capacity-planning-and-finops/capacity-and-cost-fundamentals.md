# Capacity & Cost Fundamentals: Utilization, Queueing & Headroom

[Index](./README.md) | [Next: Demand Forecasting >](./demand-forecasting.md)

---

Capacity planning asks whether the system can carry the load that's coming. FinOps asks
whether the money spent carrying it was worth it. Most companies give those questions to
different people, and the two groups then work against each other. One adds servers after
every incident. The other removes them after every invoice.

They're the same question. Every idle server is either headroom somebody chose to pay for
or waste nobody noticed, and the only way to tell them apart is to know how much headroom
you need. This chapter covers the arithmetic behind that number. It assumes you know
[percentiles and latency budgets](../performance-engineering/latency-and-budgets.md).

## The planning loop

```mermaid
flowchart LR
    M["Measure<br/>(usage, safe limit,<br/>cost)"] --> F["Forecast<br/>(demand)"]
    F --> P["Plan<br/>(capacity + headroom)"]
    P --> B["Buy<br/>(on-demand, commit,<br/>spot)"]
    B --> O["Operate<br/>(scale, shed)"]
    O --> R["Review<br/>(forecast vs actual,<br/>unit cost)"]
    R --> M
    style M fill:#e7f3ff,stroke:#004085
    style P fill:#fff3e0,stroke:#e65100
    style B fill:#d4edda,stroke:#28a745
    style R fill:#f3e7ff,stroke:#6f42c1
```

The review step is the one teams skip. Without it you never learn whether last quarter's
forecast was off by 5% or 50%, so you can't say how much safety margin this quarter's needs.

## Find the resource that runs out first

A service has one binding constraint at a time. Doubling anything else buys nothing.

| Resource | Saturation signal | Easy to miss because |
|----------|------------------|----------------------|
| CPU | Run queue length, cgroup throttling | Average CPU looks fine while a container is throttled |
| Memory | Reclaim activity, OOM kills | Page cache makes "used" memory look full all the time |
| Disk | IOPS or throughput cap, queue depth | Burst credits hide the limit until they run out |
| Network | Packets per second, conntrack entries | Bandwidth graphs don't show packet limits |
| Connection pool | Wait time to get a connection | CPU stays low while requests queue |
| Thread or worker pool | Active workers at max | Same as above |
| Cloud quota | vCPUs, ENIs, IPs, API rate | Nothing fails until the launch that hits it |
| Downstream API | 429 responses | It's someone else's dashboard |

Quotas and IP space deserve a line in every plan. A cluster that autoscales beautifully up to
the account's vCPU quota fails at the worst possible time, and the quota increase needs a
support ticket.

## Little's Law

For any stable system, average concurrency equals throughput times average time in the system:

```text
L = λ × W

λ = 2,000 requests/second
W = 0.050 seconds (mean)
L = 100 requests in flight, on average
```

It holds for any arrival pattern and any service time distribution, which makes it a good way
to check other numbers. If a pool has 40 connections and each query holds one for 8 ms, the
pool tops out at 40 / 0.008 = 5,000 queries per second. A plan that needs 6,000 doesn't work,
whatever the database's CPU says.

Two warnings. W is the mean, not the p99. And if the dependency slows from 8 ms to 80 ms, that
same pool now tops out at 500 queries per second. A latency problem downstream is a capacity
problem upstream, which is how one slow database takes out a fleet of healthy servers.

## Why you can't run at 100%

Requests arrive at random times and take random amounts of time. When a burst arrives, some
of them wait. With one server, random (Poisson) arrivals and exponential service times, the
mean wait is:

```text
wait = service_time × ρ / (1 − ρ)        ρ = utilization
```

With more servers sharing one queue, a newly freed server picks up whoever is waiting, so the
wait is much lower. The Erlang C formula gives the mean wait as a multiple of service time:

| Utilization | 1 server | 4 servers | 16 servers | 64 servers |
|-------------|----------|-----------|------------|------------|
| 50% | 1.00 | 0.09 | 0.00 | 0.00 |
| 70% | 2.33 | 0.36 | 0.03 | 0.00 |
| 80% | 4.00 | 0.75 | 0.10 | 0.00 |
| 90% | 9.00 | 1.97 | 0.37 | 0.05 |
| 95% | 19.00 | 4.46 | 0.98 | 0.18 |

```python
def erlang_c_wait(servers, utilization):
    """Mean queue wait, in multiples of the mean service time. 0 < utilization < 1."""
    load = servers * utilization
    blocking = 1.0
    for n in range(1, servers + 1):
        blocking = load * blocking / (n + load * blocking)
    p_wait = blocking / (1 - utilization * (1 - blocking))
    return p_wait / (servers * (1 - utilization))
```

Two things follow from the table. The curve is a hockey stick, so going from 80% to 90% costs
far more than going from 50% to 60%. And big pools can run hotter than small ones: 64 workers
at 90% wait less than 4 workers at 50%. Splitting one pool into sixteen small pools, whether
by tenant, by feature, or by microservice, uses up capacity even if total load stays the same.

Real traffic is burstier than Poisson and real service times have fat tails. Treat the table
as the optimistic case, and let a load test find your actual limit.

## More servers, less than more throughput

Linear scaling assumes nodes never wait for each other. Neil Gunther's Universal Scalability
Law adds two penalties: contention (σ), for work that has to happen one at a time, and
coherency (κ), for nodes keeping each other informed.

```text
X(N) = λN / (1 + σ(N − 1) + κN(N − 1))
```

With λ = 1,000 requests/second for one node, σ = 0.03, and κ = 0.0005:

| Nodes | Throughput | Per node |
|-------|-----------|----------|
| 1 | 1,000 | 1,000 |
| 4 | 3,650 | 913 |
| 8 | 6,462 | 808 |
| 16 | 10,191 | 637 |
| 32 | 13,190 | 412 |
| 48 | 13,567 | 283 |
| 64 | 13,045 | 204 |

The peak is at √((1 − σ) / κ), about 44 nodes here. Past that, each node you add makes the
system slower. Going from 32 to 48 nodes costs 50% more and returns 3%. Measure throughput at
four or more sizes, fit the curve, and you'll know where buying stops working. After that point
the options are sharding, caching, or removing the shared thing.

## Safe limit, headroom, and utilization target

Keep three numbers per service:

1. **Breaking point.** Load at which it falls over, from a stress test.
2. **Safe limit.** The most load at which it still meets its SLO. Always lower.
3. **Planned peak.** The load you intend to run it at. Lower again, by the headroom.

Headroom pays for specific things, so write them down. A single "30%" can't be defended or cut.

| Headroom for | How to size it |
|--------------|----------------|
| Losing a zone | With Z zones, run each at no more than (Z − 1)/Z of its safe limit |
| Scale-up lag | Growth rate × time until new capacity serves traffic |
| Deploys | Pods out of service at once during a rollout |
| Forecast error | Your measured error from past quarters |

Losing one of three zones means the survivors take 150% of their normal load, so each zone's
ceiling is 67% of the safe limit. With two zones it's 50%. A fleet spread over three zones
needs 1.5× the peak, and over two zones 2×, which is why the third zone often saves money.

### A worked example

```text
planned peak             12,000 rps
safe limit per instance     400 rps   (load test, p99 at SLO)

bare minimum             12,000 / 400          = 30 instances
+ 10% forecast error     13,200 / 400          = 33
survive one zone of 3    33 must fit in 2 zones: ceil(33 / 2) = 17 per zone
total                    17 × 3                = 51 instances

peak utilization         12,000 / (51 × 400)   = 59% of the safe limit
```

Someone will see 59% on a dashboard and ask to cut the fleet. With this arithmetic written down
the conversation is about whether to accept an outage when a zone fails, which is a decision a
product owner can make.

## Vocabulary

| Term | Meaning |
|------|---------|
| Utilization | Fraction of time, or of a limit, in use |
| Saturation | Work waiting because a resource is full |
| Safe limit | Highest load that still meets the SLO |
| Headroom | Capacity above planned peak, held for a named reason |
| Right-sizing | Matching instance or request size to measured use |
| Commitment | A promise to spend or use a fixed amount, in exchange for a discount |
| Coverage | Share of eligible usage paid for at a committed rate |
| Commitment utilization | Share of the commitment you actually used |
| Unit cost | Cost divided by a unit of business output |

## The takeaways

1. **Headroom and waste look identical on a graph.** Only a written reason separates them.
2. **Find the binding constraint.** Include pools, quotas, and downstream limits.
3. **Use Little's Law to check every pool.** Slow dependencies shrink capacity.
4. **Waiting explodes near 100%.** Large shared pools can run hotter than small ones.
5. **Scaling has a peak.** Measure it before budgeting for more nodes.
6. **Plan for a lost zone.** Two thirds of the safe limit with three zones, half with two.

---

[Index](./README.md) | [Next: Demand Forecasting >](./demand-forecasting.md)

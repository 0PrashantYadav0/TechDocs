# Provisioning & Autoscaling: Lag, Right-Sizing & Stateful Limits

[< Back](./demand-forecasting.md) | [Index](./README.md) | [Next: Cost Allocation & Unit Economics >](./cost-allocation-and-unit-economics.md)

---

Autoscaling replaces a decision a human makes monthly with one a controller makes every few
seconds. The controller is faster, and it's only as good as its metric. A bad metric gets you
a fleet that scales up after the users have left and scales down into the next spike.

This chapter covers choosing the metric, measuring the lag, setting Kubernetes requests, and
the parts that don't autoscale. [Production patterns](../containers-and-orchestration/production-patterns.md)
introduces probes, requests, and limits.

## The lag is the design input

```mermaid
sequenceDiagram
    participant L as Load
    participant M as Metrics
    participant H as HPA
    participant N as Node autoscaler
    participant P as New pod
    L->>M: Traffic doubles
    M->>H: Visible after scrape + window
    H->>N: Pods pending, no room
    N->>N: Launch and join node
    N->>P: Schedule, pull image
    P->>P: Start, warm up, pass readiness
    P->>L: Takes traffic
```

Measure each step in your own system. A plausible budget:

```text
metric scrape and averaging window     30 s
HPA sync period                        15 s
node launch and join                   60 s     (skipped if a node has room)
image pull                             20 s     (skipped if cached)
process start and warm-up              25 s
readiness passes                       10 s
total                                 160 s
```

If traffic can grow 20% a minute, 160 seconds is 2.67 minutes, and 1.2^2.67 = 1.63. You need
63% spare capacity in the steady state, or a shorter lag. Cutting lag is usually cheaper than
paying for headroom around the clock:

- Keep low-priority placeholder pods running. Real pods evict them and start immediately while
  a replacement node boots.
- Shrink images, or pre-pull them on the nodes.
- Scale on a signal that moves before the resource saturates.
- Schedule the scale-up for peaks you can predict.

## Choosing the metric

A good scaling metric goes down when you add replicas. That test rules out more than you'd
expect.

| Metric | Falls when you add replicas? | Use for |
|--------|------------------------------|---------|
| CPU utilization | Yes, if the service is CPU-bound | CPU-bound stateless services |
| Requests per replica | Yes | Uniform request cost |
| Concurrency per replica | Yes | I/O-bound services, mixed request cost |
| Queue backlog per replica | Yes | Workers |
| Oldest message age | Yes, with a delay | Worker SLO alerts, and as a second trigger |
| p99 latency | Only if you're the bottleneck | Alerts, not scaling |
| Memory | Often not, many runtimes keep their heap | Sizing, not scaling |
| Error rate | No | Alerts |

Latency is the trap. If the database is slow, p99 rises, the autoscaler adds replicas, the
replicas open more connections, and the database gets slower. Scaling on CPU has the opposite
failure: the same slow database leaves CPU low, so the autoscaler *removes* replicas while
requests queue. Concurrency per replica sees the queue, but still needs a maximum that
the database can survive.

## The HPA formula

Kubernetes' Horizontal Pod Autoscaler computes:

```text
desired = ceil(current × currentMetric / targetMetric)

10 pods at 84% CPU, target 60%:   ceil(10 × 84 / 60) = 14 pods
```

Inside a tolerance (10% by default) it does nothing. With several metrics it computes each one
and takes the highest. CPU utilization is measured against the pod's *request*, not its limit or
the node, so a wrong request silently moves the target.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: checkout }
  minReplicas: 6                 # two per zone, survives one zone
  maxReplicas: 60                # database connection budget, see below
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 60 }
    - type: Pods
      pods:
        metric: { name: http_requests_in_flight }
        target: { type: AverageValue, averageValue: "20" }
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - { type: Percent, value: 100, periodSeconds: 15 }
    scaleDown:
      stabilizationWindowSeconds: 600   # default is 300
      policies:
        - { type: Percent, value: 10, periodSeconds: 60 }
```

Scale up fast, scale down slowly. Being late on the way up is an outage. Being late on the way
down costs a few minutes of compute. The in-flight metric needs a custom metrics adapter such
as prometheus-adapter or [KEDA](https://keda.sh/).

Set `maxReplicas` on purpose. It's a circuit breaker for your bill and for everything
downstream. Alert when you're at 80% of it, since an autoscaler at its max looks healthy right
until it isn't.

## Queue workers

For workers, size on how long the backlog takes to clear:

```text
replicas = ceil((arrival_rate + backlog / target_drain_time) / rate_per_replica)

arrival 300 msg/s, backlog 36,000, drain within 120 s, 25 msg/s each:
ceil((300 + 36,000 / 120) / 25) = ceil(600 / 25) = 24 replicas
```

Once drained, 300 / 25 = 12 replicas hold steady. Kafka adds a ceiling: within a consumer
group, consumers beyond the partition count sit idle. See
[queues vs streams](../messaging-and-streaming/README.md).

## Requests and limits

The scheduler packs nodes by requests, and you pay for nodes. So the bill follows what pods ask
for, not what they use. Two separate gaps hide the waste:

```text
cluster capacity   1,000 vCPU   (what you pay for)
requested            700 vCPU   (30% unallocated: node bin-packing)
used                 210 vCPU   (70% of requests unused: oversized requests)
```

Fixing oversized requests does nothing for the bill until the node autoscaler removes the nodes
that empty out. Fixing bin-packing does nothing if requests stay 3× too big. Do both.

Memory and CPU need different rules. Run out of CPU and the kernel slows you down. Run out
of memory and it kills you.

| Setting | Starting point | Why |
|---------|---------------|-----|
| CPU request | p90 to p95 of usage over two weeks | Guaranteed share under contention |
| CPU limit | Often none for latency-sensitive services | A limit throttles even when the node is idle |
| Memory request | Peak usage plus 15 to 20% | Eviction order depends on it |
| Memory limit | Equal to the request | Stops one pod's leak from hurting neighbours |

Skipping CPU limits is a real argument with people on both sides. On shared multi-tenant
clusters, limits keep usage predictable. On a cluster you own, with honest requests, they
mostly add tail latency.

```promql
# requested CPU that p95 usage doesn't need, per container
sum by (namespace, pod, container) (
  kube_pod_container_resource_requests{resource="cpu"}
)
- on (namespace, pod, container)
sum by (namespace, pod, container) (
  quantile_over_time(0.95,
    rate(container_cpu_usage_seconds_total{container!=""}[5m])[14d:5m])
)
```

That subquery is expensive. Run it as a weekly report, not on a dashboard. VPA in
recommendation mode (`updateMode: "Off"`) does similar work continuously. Don't let VPA and HPA
both act on CPU for the same workload, since each reacts to the other.

## Nodes

Cluster Autoscaler grows predefined node groups. Karpenter picks instance types to fit the
pending pods and consolidates underused nodes afterwards. Either way, these keep nodes from
being removed:

- PodDisruptionBudgets that allow zero disruptions
- Pods with local storage, depending on autoscaler settings
- Do-not-evict annotations somebody added during an incident
- Topology spread rules with a single valid placement

Bigger nodes waste less on DaemonSets and system reservations. Smaller nodes lose less when one
dies. Give Karpenter a wide list of instance families, especially if you use spot, since a
narrow list means running out of capacity in all of them at once.

## What doesn't autoscale

Stateless services are the easy half. The database is where the plan gets tested.

```text
max_connections on the primary         500
reserved for admin, replication         50
available to apps                      450
pool size per checkout pod               6
other services' share                   90

max checkout pods = (450 − 90) / 6 = 60
```

That's where `maxReplicas: 60` came from. Without that line, a traffic spike becomes a
connection storm. Deploys count too: a rollout with 25% surge runs 75 pods for a while, so
either leave room or put a [connection pooler](../databases/README.md) such as PgBouncer in
between.

For stateful systems, plan in calendar time. Keep a table per datastore with the current
value, the limit, the growth rate, and the date you reach 70% of the limit, then work back from
that date by the lead time for the fix. Resharding a database that's 95% full is a different
project from resharding one that's at 60%, because the copy itself needs capacity.

## Test the scaling

1. Ramp load at the fastest rate you've seen, and measure time to the first new pod serving.
2. Go to `maxReplicas` in a load test. Find out what breaks there before your users do.
3. Kill a zone at peak and watch whether survivors meet the SLO before scaling catches up.
4. Break the metrics pipeline. HPA holds its replica count when it can't read its metrics,
   so check that it's one you can live with.

[GameDays](../chaos-engineering/gamedays.md) are a good place for the last two.

## The takeaways

1. **Measure the lag end to end.** It sets how much standing headroom you need.
2. **Scale on a metric that falls when you add replicas.** Latency and error rate don't qualify.
3. **Up fast, down slow.** And treat the maximum as a safety limit with an alert.
4. **You pay for requests.** Right-size them, then make sure nodes actually go away.
5. **Derive the maximum from the database.** Include rollout surge in the count.
6. **Stateful capacity is a date.** Work back from it by the lead time.

---

[< Back](./demand-forecasting.md) | [Index](./README.md) | [Next: Cost Allocation & Unit Economics >](./cost-allocation-and-unit-economics.md)

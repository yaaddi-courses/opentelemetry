# Turning telemetry into answers

**Covers:** SLI, SLO, golden signals, percentile, exemplar

## What the data is for {#overview}
Collecting telemetry is only the first half. The second half is asking it questions: is the service healthy, is it good enough for its users, and where is the slow part? A few ideas do most of that work.

## SLI {#sli}
An SLI, or service level indicator, is a measured number that shows how good a service is from the user's side. Typical examples are the share of requests that succeed and the share that finish within 300 milliseconds.

## SLO {#slo}
An SLO, or service level objective, is the target for an indicator over a period, such as "99.9 percent of requests succeed over 30 days". The gap between the target and 100 percent is called the error budget. An SLA, a service level agreement, is different: it is a promise to customers with consequences if it is missed.

## Golden signals {#golden-signals}
Four measures give a good first view of a user-facing service. Latency is how long requests take. Traffic is how much demand there is, such as requests per second. Errors is how often requests fail. Saturation is how full a resource is, such as memory or a queue. Related checklists are RED (rate, errors, duration) for services and USE (utilisation, saturation, errors) for resources.

## Percentile {#percentile}
A percentile is the value that a given share of measurements stays within. If the 95th percentile of latency is 300 ms, then 95 percent of requests finished within 300 ms and 5 percent took longer. An average hides that slow tail. Histograms provide the data for percentiles.

## Exemplar {#exemplar}
An exemplar is one recorded measurement kept alongside an aggregated metric, with the trace ID and span ID that were active when it was recorded. When a latency graph jumps, an exemplar lets you open a real trace from that spike.

## A worked example {#example}
A service gets 1,000,000 requests in 30 days, and its SLO is 99.9 percent success. The error budget is 0.1 percent, which is 1,000 failed requests. If 400 have failed after 10 days, 40 percent of the budget is used in a third of the period, so the pace is slightly too high.

## A common mistake {#mistake}
A common slip is to watch only averages. A mean of 120 ms can hide one request in a hundred that takes 5 seconds.

## Key points {#key-points}
- An SLI is the measurement; an SLO is the target.
- Latency, traffic, errors and saturation are the golden signals.
- Percentiles show the slow tail, and exemplars lead from a metric to a trace.

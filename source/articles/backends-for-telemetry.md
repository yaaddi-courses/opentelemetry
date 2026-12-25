# Backends for telemetry

**Covers:** backend, Prometheus, Jaeger, Grafana

## Where the data ends up {#overview}
Instrumentation produces telemetry, but something has to keep it and answer questions about it. In this article we look at that destination and at three tools you will hear about often.

## Backend {#backend}
A backend is the system at the end of the journey. It stores the telemetry and lets you search it, draw graphs and set alerts. It is also written "back end". Backends differ in which signals they store, so check that first.

A backend is not part of your application. Your code creates telemetry, an exporter sends it, often by way of a Collector, and the backend receives it. Because these steps are separate, you can change where the data goes without editing the code that produces it.

Teams compare backends on a few practical points: which signals they store, how long they keep data, how they are queried, who runs them and what they cost as traffic grows. A tool that is free to download still needs machines, storage and someone to look after it. A hosted service removes that work and charges for it instead.

## Prometheus {#prometheus}
Prometheus is an open-source system that collects, stores and queries metrics. It does not store traces.

It keeps each combination of metric name and label values as a time series, which is why a label with very many values is expensive. You query the data with a language called PromQL, for example to ask how fast the number of errors is rising. It can also raise alerts when a query crosses a limit you set.

## Jaeger {#jaeger}
Jaeger is an open-source system that stores distributed traces and shows them as timelines. Metrics and logs need other storage.

You search it by service, operation, duration or attribute, then open one trace to see its spans laid out in time. The longest bar is usually where to look first. Current versions of Jaeger are built on the OpenTelemetry Collector and receive OTLP directly.

## Grafana {#grafana}
Grafana is a dashboard tool. It reads from data sources such as Prometheus and draws graphs; it is not where the telemetry is produced.

One dashboard can combine several data sources, so request rates from a metrics system can sit next to a list of slow traces. If a graph looks wrong, check the data source before the dashboard: Grafana only shows what it is given.

## A worked example {#example}
A small team wants request rates and slow request details.

| Question | Tool |
|---|---|
| Are errors rising this week? | Prometheus, shown in Grafana |
| Which step made this request slow? | Jaeger |

The team first looks at the graph and sees that the error rate rose at 10:15. Then it searches Jaeger for failed requests from that time and opens one. The trace shows that the call to the payment service returned an error. The metric said that something was wrong, and the trace said where.

One application instrumented with OpenTelemetry can feed both. Changing either destination is a change to exporter or Collector configuration, not to the application code.

## A common mistake {#mistake}
A common slip is to pick a tool for its dashboards and find later that it cannot store one of the signals you produce. List your signals first, then compare.

## Key points {#key-points}
- A backend stores and searches telemetry.
- Prometheus is for metrics and Jaeger is for traces.
- Grafana displays data held elsewhere.

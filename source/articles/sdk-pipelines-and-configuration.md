# Inside the SDK: data, pipelines and settings

**Covers:** TracerProvider, instrumentation scope, SpanContext, tracestate, SeverityNumber, log appender, asynchronous instrument, metric view, exponential histogram, BatchSpanProcessor, MetricReader, declarative configuration, ParentBased, TraceIdRatioBased, propagator, eBPF

## From a call to an export {#overview}
Your code calls the API. The SDK turns those calls into data, processes it and sends it out. Each signal has the same shape: a provider hands out an entry object, a processor or reader handles the data, and an exporter sends it. You can replace any of those parts with your own.

## TracerProvider {#tracerprovider}
The TracerProvider holds the tracing setup: the resource, the sampler and the span processors. You ask it for a Tracer. Metrics have a MeterProvider that hands out Meters, and logs have a LoggerProvider.

## Instrumentation scope {#instrumentation-scope}
The instrumentation scope names the code that produced the telemetry, usually a library or module. It has a name and can have a version, a schema URL and attributes. It is different from the resource, which describes the whole service.

## SpanContext {#spancontext}
SpanContext is the part of a span that is passed on: the trace ID (16 bytes), the span ID (8 bytes), the trace flags, which include the sampled flag, and the trace state. It cannot be changed once created.

## tracestate {#tracestate}
`tracestate` is the second W3C header. It carries key-value pairs that belong to particular tracing systems, next to `traceparent`.

## SeverityNumber {#severity-number}
A log record has a Timestamp (when it happened), an ObservedTimestamp (when it was observed), a SeverityText, a SeverityNumber, a Body, Attributes, a Resource, an instrumentation scope and, when available, a TraceId and SpanId. SeverityNumber runs from 1 to 24: TRACE 1-4, DEBUG 5-8, INFO 9-12, WARN 13-16, ERROR 17-20 and FATAL 21-24.

## Log appender {#log-appender}
Most applications already use a logging library. A log appender, or bridge, takes that library's records and passes them to the OpenTelemetry Logs SDK, so the code keeps logging as before. Log records then go through a LogRecordProcessor to an exporter.

## Asynchronous instrument {#asynchronous-instrument}
With a synchronous instrument you record a value when something happens. With an asynchronous, or observable, instrument you register a callback, and the SDK calls it at collection time. There are observable versions of Counter, UpDownCounter and Gauge.

## Metric view {#metric-view}
A view is an SDK rule that matches instruments and changes their output: the name, the attributes that are kept, the aggregation or bucket boundaries, or dropping the metric altogether.

## Exponential histogram {#exponential-histogram}
A normal histogram uses a list of boundaries you choose. An exponential histogram derives its boundaries from a scale, so it adapts to the range of values. The default aggregations are Sum for counters, Last Value for gauges and explicit bucket Histogram for histograms.

## BatchSpanProcessor {#batch-span-processor}
A span processor is called when a span starts and ends. The SimpleSpanProcessor exports each span as it ends, which suits debugging. The BatchSpanProcessor queues spans and exports them in groups: by default every 5 seconds, up to 512 spans a batch, with a queue of 2048. A full queue drops spans. Call shutdown at exit so that queued spans are flushed. You can also write your own processor, for example to add an attribute to every span.

## MetricReader {#metric-reader}
A MetricReader collects metrics from the SDK. The periodic reader pushes them on a timer, every 60 seconds by default. A Prometheus exporter is a pull reader: it waits to be scraped.

## ParentBased {#parentbased}
The ParentBased sampler looks at the parent span. With a parent, it follows the parent's sampled flag; with none, it uses its root sampler. The default, `parentbased_always_on`, samples every new trace.

## TraceIdRatioBased {#traceidratiobased}
This sampler keeps a share of traces, computed from the trace ID. `OTEL_TRACES_SAMPLER=parentbased_traceidratio` with `OTEL_TRACES_SAMPLER_ARG=0.25` keeps about a quarter of new traces.

## Declarative configuration {#declarative-configuration}
Besides code and environment variables, an SDK can be set up from a YAML file named by `OTEL_CONFIG_FILE`. Support is still experimental in some languages. When a file is used, other `OTEL_` variables are ignored unless the file substitutes them.

## Propagator {#propagator}
A propagator injects context into a carrier, such as request headers, and extracts it on the other side. The default list is `tracecontext,baggage`. Others, such as `b3` and `jaeger`, can be named in `OTEL_PROPAGATORS`. Both sides must share a format.

## eBPF {#ebpf}
eBPF lets small, checked programs run inside the Linux kernel. Some zero-code tools use it to observe compiled programs, such as Go services, without changing them. Java instead uses a `-javaagent` JAR, and Python the `opentelemetry-instrument` command.

## A worked example {#example}
These settings configure a service without touching its code:

```bash
export OTEL_SERVICE_NAME=checkout
export OTEL_RESOURCE_ATTRIBUTES="deployment.environment.name=production"
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.25
export OTEL_PROPAGATORS=tracecontext,baggage
```

The spans are labelled `checkout`, about a quarter of new traces are kept, and calls that arrive with a sampled parent are kept too.

## A common mistake {#mistake}
A common slip is to use a ratio sampler without ParentBased on downstream services with different ratios, which produces traces with missing parts.

## Key points {#key-points}
- A provider creates the entry object; processors or readers and exporters move the data.
- SpanContext is what propagates. Views shape metrics.
- Settings come from code, environment variables or a configuration file.

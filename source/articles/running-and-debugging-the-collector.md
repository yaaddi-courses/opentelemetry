# Running, debugging and maintaining the Collector

**Covers:** connector, zpages, health_check, ocb, OTTL, k8s_attributes, file_storage, debug exporter, schema URL

## Keeping the pipeline healthy {#overview}
A Collector has to be configured, extended, watched and repaired. This article covers the tools for that.

## Connector {#connector}
A component is only defined under `receivers`, `processors`, `exporters` or `connectors`. It is switched on by naming it in a pipeline under `service`. Extensions are listed under `service.extensions`. A connector is the exporter of one pipeline and the receiver of another, for example to make metrics from spans. It is different from a pipeline with several exporters, where each exporter simply gets a copy.

## health_check {#health-check}
The `health_check` extension offers a status endpoint, by default on port 13133, that a Kubernetes probe can call.

## zpages {#zpages}
The `zpages` extension serves debug pages, by default on port 55679, with live information about pipelines and recent trace data. The `pprof` extension offers performance profiles.

## ocb {#ocb}
Ready-made distributions bundle chosen components: the core one is small, and contrib is much larger. The OpenTelemetry Collector Builder, `ocb`, builds your own binary from a manifest that lists the components.

## OTTL {#ottl}
The OpenTelemetry Transformation Language describes changes such as `delete_key(span.attributes, "user.email")`. The transform processor runs such statements, and the filter processor uses OTTL conditions to drop data. The simpler attributes processor can insert, update, delete or hash attributes.

## k8s_attributes {#k8sattributes}
The `k8s_attributes` processor adds details such as pod name and namespace. The `resource_detection` processor reads details of the host or cloud. Current releases write these names with underscores; older configurations use `k8sattributes` and `resourcedetection`, and older names such as `hostmetrics`, `filelog`, `spanmetrics` and `loadbalancing` changed the same way.

## file_storage {#file-storage}
Exporters keep a sending queue and retry failed sends with growing pauses (`retry_on_failure`), by default for up to 5 minutes. A full queue drops data. With the `file_storage` extension, the queue is written to disk and survives a restart.

## Debug exporter {#debug-exporter}
The `debug` exporter prints what passes through a pipeline. Set `verbosity` to `detailed` to see whole records. Run `otelcol validate --config=config.yaml` to check a configuration.

The Collector also reports on itself. By default it serves metrics on port 8888 and writes logs to stderr. Compare what receivers accepted and refused with what exporters sent and failed to send, and watch queue size against capacity.

## Schema URL {#schema-url}
Attribute names change between versions of the semantic conventions. A telemetry schema lists those changes, and each version has its own schema URL, carried with a resource or instrumentation scope. A consumer or a Collector processor can use it to translate old names to new ones.

## A worked example {#example}
Spans reach the Collector but never appear in the backend. Add a `debug` exporter to the traces pipeline and run `otelcol validate`. If the spans are printed, the receiver and processors work. Then check the exporter's `send_failed` metric and the error log, which often show a wrong endpoint or missing credentials.

## A common mistake {#mistake}
A common slip is to define a new processor and forget to add it to a pipeline. The Collector starts, and nothing changes.

## Key points {#key-points}
- Enable components in `service`.
- Debug with the debug exporter, internal metrics and extensions.
- Queues, retries and file storage limit data loss.
- Schema URLs let naming changes be translated.

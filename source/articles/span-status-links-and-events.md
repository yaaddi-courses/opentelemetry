# Span status, links and events

**Covers:** Span status, Unset, Ok, Span link, Span event

## Three things a span can say besides its timing {#overview}
A span records how long something took. It can also say whether the work failed, point to other work that caused it, and note a moment along the way. In this article we take those three in turn.

## Span status {#span-status}
Status answers one question: did this piece of work go wrong? A tracing tool uses the answer to colour failed spans and to count how often an operation fails. A duration cannot tell you that, since a request can fail very quickly or succeed very slowly.

Every span has a status. It is `Unset` by default, which means no error was reported. `Error` means the operation failed. `Ok` is an explicit statement that it succeeded, and you rarely need it. For HTTP server spans, a 5xx response sets `Error`, while a 4xx leaves the status `Unset`, because the mistake was the caller's.

Instrumentation libraries set `Error` for you in the common cases, such as an unhandled exception or a failed outgoing call. In your own code you set it when you know the work failed, and you can add a short description that says why. Leave the status alone when the work finished normally.

A 404 seen from the calling side is different. There the request your service made did not succeed, so a client span for it is marked as an error. The same response can therefore mean an error on one span and not on the other.

## Span link {#span-link}
Parent and child describe a simple story: this work started that work. Some systems are not that simple. A scheduled job may collect many orders placed over an hour and ship them together, and no single order is the cause.

A span link points from one span to another span's context, even in a different trace. It records a relationship without making either span the parent. Links suit work that gathers many inputs, such as a consumer that processes a batch of messages: a span has at most one parent, but it can carry many links.

A link carries the other span's context, which means its trace ID and span ID, and it can carry attributes that describe the relationship. Messaging instrumentation uses links by default to connect the sending side with the processing side. For a single message, a library may also use the sender's span as the parent.

## Span event {#span-event}
A span event is a timestamped note attached to a span, such as an exception. OpenTelemetry is deprecating the API that records them (`AddEvent` and `RecordException`). New code should emit events and exceptions as log records, correlated with the active span. Existing span events still appear in tools.

The reason for the change is that there were two ways to record a moment in time: span events and log records. Keeping one of them means one format to search and one set of names to learn. A log record written while a span is active carries the trace ID and span ID, so you still see which piece of work it belongs to.

## A worked example {#example}
A worker reads three messages and writes one report. Its spans might look like this:

| What happened | How it is recorded |
|---|---|
| The report was written | A span with status `Unset` |
| Three requests caused it | Three span links, one to each producer span |
| A retry failed once, then worked | A log record with the exception, tied to the active span |
| The database write failed for good | A span with status `Error` |

If you had picked one of the three producers as the parent, the other two would be invisible in the trace view. With links, all three stay connected.

## A common mistake {#mistake}
A common slip is to mark every successful span `Ok`. It adds nothing, since `Unset` already means no error was reported. Another slip is to treat every 404 as a server failure, which fills error graphs with other people's typos.

## Key points {#key-points}
- Status is `Unset` by default. Use `Error` for failures.
- Links relate spans without a parent and child relationship.
- Record new exceptions as log records, not as span events.

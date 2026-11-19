# OpenTelemetry Docker demo

Telemetrygen sends traces to the Datadog Agent's embedded OpenTelemetry Collector over OTLP/HTTP. The collector forwards traces to Datadog and Jaeger. Jaeger is available at <http://localhost:16686>.

## Redact specific sensitive attributes

The generator deliberately adds synthetic `user.name`, `user.email`, and `user.id` span attributes. `otel-config.yaml` includes an opt-in `transform/redact_sensitive` processor for a before-and-after demo. **Redaction is disabled until the processor is added to the traces pipeline.**

| Span attribute | Before | After enabling redaction |
| --- | --- | --- |
| `user.name` | `John Doe` | `[REDACTED]` |
| `user.email` | `john.doe@example.com` | `[REDACTED]` |
| `user.id` | `1234567890` | Attribute removed |

The rules use OpenTelemetry's transform processor and OTTL:

```yaml
processors:
  transform/redact_sensitive:
    error_mode: propagate
    trace_statements:
      - set(span.attributes["user.name"], "[REDACTED]") where span.attributes["user.name"] != nil
      - set(span.attributes["user.email"], "[REDACTED]") where span.attributes["user.email"] != nil
      - delete_key(span.attributes, "user.id")
```

To enable it, edit the existing `service.pipelines.traces.processors` list in `otel-config.yaml`:

```yaml
processors: [infraattributes, transform/redact_sensitive, batch]
```

This runs redaction before batching and all three trace destinations: the Datadog connector, Datadog exporter, and Jaeger exporter. `error_mode: propagate` rejects a payload if a transformation fails instead of forwarding it with unprocessed attributes.

Apply the change from this directory, then start a fresh generator run:

```sh
docker compose restart datadog-agent
docker compose up -d --wait --wait-timeout 120 datadog-agent
docker compose up -d --force-recreate api
```

The Agent and its embedded collector must start successfully first. Check `docker compose logs --tail=100 datadog-agent` for collector startup errors before testing redaction.

In Jaeger, search for service `api` and open a trace created **after** the restart. Its spans should have the masked name and email, with no `user.id`. Existing stored traces retain their original values. The generator stops normally after 10 minutes.

To repeat the baseline comparison with synthetic data, remove `transform/redact_sensitive` from the pipeline list and repeat the commands above.

### Customize the rules

Replace a key in a `set(...)` statement to mask another attribute; add `delete_key(span.attributes, "your.attribute")` to remove one. The `where` conditions avoid creating attributes on spans that did not originally contain them.

These rules target exact keys on spans. Resource attributes, span events, log bodies, and metrics need their own rules and pipeline configuration. For a sensitive resource attribute on traces, use a statement such as `delete_key(resource.attributes, "user.email")` under `trace_statements`.

Source: [official OpenTelemetry transform processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.159.0/processor/transformprocessor/README.md).

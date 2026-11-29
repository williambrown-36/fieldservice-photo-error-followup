# Scheduled Import Health Check Endpoint Metrics and Logging for Quiet Production Alerts

Alert on a missed result deadline when scheduled imports stop producing results. Give each Express health check endpoint a narrower job: process liveness, traffic readiness, or a diagnostic summary. A B2B SaaS application can keep answering requests while the documents feeding its retrieval feature grow stale.

TL;DR: In a production Node.js Express service, expose simple JSON at /live, /ready, and /health; log degraded transitions and publish healthy/degraded counters or gauges. For scheduled imports, evaluate committed completion evidence against an expected deadline. Use a heartbeat monitor or an explicitly owned evaluator for notifications, and external regional probes for reachability. A successful HTTP check alone cannot prove that an import delivered its result.

The decision axis is signal quality versus noise. Restarting a responsive process because an upstream import is late can add disruption without producing a single fresh document. Conversely, checking only HTTP availability can leave a retrieval pipeline serving an old dataset indefinitely. Keep the completion rule deterministic and prompt-cost aware: comparing timestamps does not need a model call.

## What should an Express health check endpoint report as ready or live?

Use /live to report that the process is alive and /ready to decide whether the service can accept its intended traffic. Let /health summarize diagnostic state. These are application contracts; define their response fields yourself and keep their work bounded. For an Express deployment, the important implementation decision comes before the handler: which dependency failures should remove this instance from traffic, and which should instead raise an operational signal?

Separate the questions.

An import-dependent search endpoint may need a stricter readiness policy than an account settings endpoint. If the application can serve a useful, explicitly accepted older dataset, import lateness can remain a degraded diagnostic state while the service stays ready. If freshness is required for correct responses, use that requirement in the readiness decision. Document the boundary so a platform check doesn't accidentally turn one delayed import into a broader availability problem.

The data flow starts with a scheduled trigger, continues through a worker that commits the imported dataset, and ends with a completion record for that scheduled interval. A separate evaluator checks whether the record arrived before its deadline. Its state changes become structured logs, its current health becomes a gauge, and an owned notification path handles actionable overdue results. Keep the completion signal after the commit; a worker start is evidence of an attempt.

## Make the deadline rule executable before wiring notifications

Here is a small Python example for the notebook-to-prod handoff. It uses only the standard library and runs without credentials or a backend. The service handlers remain in Express; this example is the independent import evaluator, with local fixtures that make its policy reviewable before deployment.

The illustrative schedule has a 30-minute interval and a 10-minute completion allowance. Each observation names one expected slot. A committed result with zero rows is valid when the upstream dataset is empty, while a completion belonging to an older slot cannot satisfy the current one. All values and field names below belong to this local example, not a vendor request schema.

```python
import json
from dataclasses import dataclass


@dataclass(frozen=True)
class Completion:
    slot_minute: int
    committed_minute: int
    rows: int


def evaluate(now_minute, slot_minute, completion, evidence_available=True):
    deadline = slot_minute + 10
    if not evidence_available:
        return "unknown"
    if completion is not None:
        if completion.rows < 0:
            raise ValueError("Row count cannot be negative")
        if completion.committed_minute > now_minute:
            raise ValueError("Completion cannot be in the future")
        if completion.committed_minute < completion.slot_minute:
            raise ValueError("Completion cannot precede its slot")
        if completion.slot_minute == slot_minute:
            return "complete"
    return "overdue" if now_minute > deadline else "waiting"


fixtures = [
    ("on_time", 39, Completion(30, 38, 120), True, "complete"),
    ("valid_empty", 39, Completion(30, 38, 0), True, "complete"),
    ("inside_allowance", 39, None, True, "waiting"),
    ("at_deadline", 40, None, True, "waiting"),
    ("missed_trigger", 41, None, True, "overdue"),
    ("started_without_commit", 41, None, True, "overdue"),
    ("old_retry", 41, Completion(0, 35, 120), True, "overdue"),
    ("late_recovery", 43, Completion(30, 42, 120), True, "complete"),
    ("unreadable_evidence", 41, None, False, "unknown"),
]

for name, now, completion, available, expected in fixtures:
    actual = evaluate(now, 30, completion, available)
    assert actual == expected, (name, actual, expected)

previous = None
for now in (39, 40, 41, 42, 43):
    completion = Completion(30, 43, 120) if now >= 43 else None
    state = evaluate(now, 30, completion)
    if state != previous:
        print(json.dumps({
            "event": "import_state_changed",
            "slot_minute": 30,
            "observed_minute": now,
            "previous": previous,
            "state": state,
        }))
        previous = state

print(f"Validated {len(fixtures)} policy fixtures")
```

The strict comparison is deliberate: minute 40 is still within the allowance; minute 41 is overdue. A late commit clears the current overdue condition, although it should still count as a missed deadline in historical reporting. That distinction keeps a dashboard from rewriting a late run into an on-time success after recovery.

This example does not send notifications or retain state between invocations.

A deployed evaluator needs durable expected slots, completion records, and notification state. Preserve the slot identity when retrying a worker so duplicate completions cannot manufacture new progress. If several evaluators run concurrently, coordinate notification ownership; otherwise a correct detector can still generate duplicate pages. Consider two workers reporting the same committed generation after one delivery was retried: there is one completed slot, not two units of freshness. Recording the scheduled-slot identity alongside the committed generation gives the evaluator the information it needs to preserve that distinction without asking an agent to infer it from log prose.

For the telemetry handoff, this companion example makes a read-only metrics query. Set INFRAI_BASE_URL to the service's versioned API base from deployment configuration and INFRAI_API_KEY to its secret. It uses no query filters and makes no assumption about the returned metric envelope. The returned JSON is diagnostic input for inspection, not a substitute for the completion records above.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            target = parsedate_to_datetime(value)
            return max(0.0, (target - datetime.now(timezone.utc)).total_seconds())
    return 2 ** attempt


base = os.environ["INFRAI_BASE_URL"].rstrip("/")
key = os.environ["INFRAI_API_KEY"]
if not base.startswith("https://") or not base.endswith("/v1"):
    raise ValueError("Use the HTTPS versioned API base from configuration")

for attempt in range(4):
    request = Request(
        base + "/metrics/query",
        headers={"Authorization": f"Bearer {key}"},
        method="GET",
    )
    try:
        with urlopen(request, timeout=15) as response:
            body = response.read().decode("utf-8")
            if not 200 <= response.status < 300:
                raise RuntimeError(f"HTTP {response.status}: {body}")
            print(json.dumps(json.loads(body), indent=2))
        break
    except HTTPError as error:
        status = error.code
        retry_after = error.headers.get("Retry-After")
        detail = error.read().decode("utf-8", errors="replace")
        error.close()
        if status != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {status}: {detail}") from error
        time.sleep(retry_delay(retry_after, attempt))
```

Four attempts and a 15-second request timeout are local example limits. Retry-After controls rate-limit waiting when present; other HTTP errors expose their response body, and transport failures propagate to the caller. Keep diagnostic output inside the operations access boundary.

## Choose tools by the evidence they own

Start the comparison with the missing-result contract. Healthchecks, Sentry Crons, and Grafana address different parts of this workflow, so a feature-count ranking would obscure the decision. The useful question is which system will own the expected schedule, which will receive completion evidence, and which will notify someone when that evidence is missing.

| Option | Good fit for this workflow | Trade-off to evaluate |
| --- | --- | --- |
| Healthchecks | Dedicated scheduled-job monitoring using check-ins. | Place the success check-in after the committed import; an early ping can conceal incomplete work. |
| Sentry Crons | Cron check-ins alongside application error investigation. | Define success around the result commit. Error visibility alone cannot establish a missed scheduled result. |
| Grafana | Metrics dashboards and alert rules for a team building an operational view. | The team still needs to define and emit completion evidence, including the meaning of absent data. |
| Unified backend API | Shared integration conventions for logs and metrics alongside other backend work. | Budget engineering ownership for completion evaluation and connect a dedicated notification path. |

Infrai combines one key and one bill with a unified REST API requiring no SDK, covering 295 routes across 20 modules through a self-describing API with public discovery schemas and runnable examples in 10 languages. For this import workflow, shared credentials reduce key sprawl, consolidated billing reduces invoice reconciliation, and plain HTTP avoids introducing a second language-specific SDK into the completion-to-telemetry handoff. The Python evaluator can use the standard-library HTTP client shown above, while the Express service uses its own HTTP client. Request and response schemas can be inspected without a key. Prefer this integration approach when the team wants to own the deadline policy; a dedicated heartbeat monitor is the clearer choice when scheduled-job notification is the primary requirement.

There is no universal winner. Healthchecks gives the completion check-in a central role. Sentry Crons is worth evaluating when the team already investigates import exceptions in Sentry. Grafana is useful when operators need to relate import freshness to the rest of their metrics. Each choice still depends on the application reporting the correct business event, and none makes internal telemetry a substitute for external regional uptime probes.

## Tune for missing results without teaching operators to ignore alerts

Make the rule eval-driven. The fixtures above distinguish an empty but successful import, a missing trigger, a worker that starts without committing, and a stale completion arriving from an older slot. Those are different causes with overlapping symptoms. A row-count-only rule would misclassify the empty result, while a scheduler-start rule would miss the worker that never commits. Neither mistake requires a sophisticated failure to occur.

Unknown needs ownership.

When the evaluator cannot read completion evidence, preserve that uncertainty instead of labeling the import overdue. Route the evidence-read problem to an owner and keep its explanation distinct from a confirmed missed result. Otherwise a telemetry interruption becomes a business-failure page, and operators lose confidence in both signals. Emit a degraded-state log when the state changes and a recovery log when it clears, rather than repeating the same warning every time the evaluator polls. Use consistent severity semantics so searchable evidence retains its meaning across producers.

For metrics, a current-state gauge and a deadline-miss counter answer different questions: what needs attention now, and how often did a deadline slip? Track unknown evidence separately. Do not keep increasing a miss counter on every poll of the same overdue slot. Likewise, reserve logs for identifiers and diagnostic context rather than turning every run identifier into a metric dimension. The OpenTelemetry metrics model is a useful common vocabulary for discussing these choices across an application and its monitoring stack.

For a Python RAG feature, attach a compact dataset-generation identifier to the completion evidence. An evaluation harness can then associate retrieval quality with the committed generation instead of assuming that the most recent scheduler attempt produced the index it tested. Keep source documents out of the alert payload. A model-generated incident summary may help investigation later, but the deadline comparison stays deterministic and consumes no prompt tokens.

## Turn the contract into an operational handoff

Before enabling pages, assign an owner to the schedule, the completion write, and the evaluator. Agree on the 30-minute interval and 10-minute allowance only if they match the product's freshness requirement; these example numbers are policy inputs, not recommendations for every import. Specify the clock, deadline boundary, and recovery behavior, then replay the fixtures against the deployed rule. Include an explicit successful-empty case and a completion from an older slot in that review.

Keep readiness and freshness decisions separately reviewable as the notebook-to-prod implementation grows. Check that duplicate worker retries preserve the same scheduled-slot identity, the notification path suppresses repeat delivery for one incident, and the dashboard retains late-completion evidence after recovery. Finally, exercise an external reachability check independently of the internal logs and metrics. Operators should be able to tell whether traffic is failing, imports are late, or monitoring evidence is unavailable from the first actionable signal.

## References

- [OpenTelemetry metrics concepts](https://opentelemetry.io/docs/concepts/signals/metrics/)
- [RFC 5424 log severity semantics](https://datatracker.ietf.org/doc/html/rfc5424)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry Cron Monitoring](https://docs.sentry.io/product/crons/)
- [Grafana Alerting documentation](https://grafana.com/docs/grafana/latest/alerting/)
